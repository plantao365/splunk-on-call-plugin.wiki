# Como funciona

## Modelo: overrides sobre o usuário base

A policy dedicada tem, no passo 1, só o **usuário base** (ex.: `plantao365-base`). Para cada turno publicado, o plugin cria um **override** desse usuário no intervalo do turno e **atribui** o override ao plantonista (achado no Splunk pelo **e-mail**, que precisa existir e estar verificado). Resultado: dentro do turno, a chamada vai para o plantonista; fora de qualquer turno, cai no usuário base.

![Modelo de overrides](images/02-modelo-overrides.png)

### Deslocamento da troca

A troca segue o **início de cada plantão**, somado a um deslocamento configurável de **-720 a +720 minutos** (negativo antecipa, positivo atrasa). Início e fim do override andam juntos, então turnos consecutivos continuam sem lacuna nem sobreposição.

### Janela

A cada sincronização o plugin agenda os turnos de **agora até 14 dias à frente** (`HORIZON_DAYS`).

## Fluxo da sincronização

`syncTeam` roda em três fases e nunca lança exceção: o resultado, inclusive falha, vai para o histórico.

![Fluxo da sincronização](images/03-fluxo-sincronizacao.png)

**Fase A (transação curta).** Trava a equipe (`sync_lock_until` = agora + 15 min, impede execuções concorrentes), zera `sync_requested_at`, carrega config, segredos, turnos publicados da janela e `managed_overrides`. Se não conseguiu a trava ou a integração está desativada/incompleta, devolve `skipped`.

**Fase B (sem transação aberta).** Fala com o Splunk:

1. `healthCheck` da policy.
2. `findUsernameByEmail` para cada plantonista (com cache por e-mail na execução). Sem conta: item `failed`.
3. `reconcile(desejado, existente, agora)`, função pura que classifica:
   - **manter**: já existe override igual (início, fim, usuário);
   - **criar**: falta e começa daqui a mais de 35 min;
   - **ignorar** (`skipped`): começa em menos de 35 min (o Splunk exige mais de 30 min de antecedência) e não tem cobertura;
   - **remover**: override do plugin que deixou de valer e ainda não começou.
4. Criar = `createOverride` + `assignOverride` + gravar em `managed_overrides`. Se falhar depois de criar, `deleteOverride` (não deixa órfão).
5. Erro **sistêmico** (`auth`, `forbidden`, `rate_limited`, `unavailable`) interrompe tudo. Erro de item só marca o item.

**Fase C.** Calcula o status, avisa o fallback se `failed`/`partial`, grava `sync_runs`, libera a trava.

| Status | Quando |
|---|---|
| `success` | Todos os itens aplicados ou mantidos |
| `partial` | Parte dos itens falhou ou foi ignorada |
| `failed` | Todos falharam, ou erro sistêmico |
| `skipped` | Sem turnos no período, integração desativada/incompleta ou sincronização já em andamento |

## Idempotência

O plugin só mexe no que criou (`managed_overrides`). Rodar de novo mantém o que está certo, cria o que falta e remove só o que ele mesmo criou e deixou de valer. Overrides criados à mão no Splunk nunca são tocados.
