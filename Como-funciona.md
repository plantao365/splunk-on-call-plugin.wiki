# Como funciona

## Modelo: overrides sobre o usuário base

A policy dedicada tem, no passo 1, só o **usuário base** (ou a rotation do plugin, que tem o usuário base como único membro). Para cada turno publicado, o plugin cria um **override** desse usuário no intervalo do turno e **atribui** o override ao plantonista, achado no Splunk pelo **e-mail** (que precisa existir e estar verificado). Dentro do turno, a chamada vai para o plantonista; fora de qualquer turno, cai no usuário base.

![Modelo de overrides](images/02-modelo-overrides.png)

Use uma **conta de serviço dedicada** como usuário base, não a de uma pessoa.

### Deslocamento da troca

A troca segue o **início de cada plantão**, somado a um deslocamento configurável de **-720 a +720 minutos** (negativo antecipa, positivo atrasa). Está em **Configuração > Ajustes avançados > Avançado: horário da troca no Splunk**. Início e fim do override andam juntos, então turnos consecutivos continuam sem lacuna nem sobreposição.

### Janela de sincronização

Cada sincronização lê os turnos dos próximos **N dias** (o *horizonte*), configurável por equipe em **Configuração > Ajustes avançados** (padrão sugerido: 14; de 1 a 365). A **Visão geral** mostra o N em uso e a data até a qual a escala é enviada ao Splunk. Escalas publicadas além do horizonte aparecem como "Nenhum turno publicado no período" e só entram quando o horizonte as alcançar.

O Splunk só agenda override até **90 dias à frente**. Com horizonte maior, o plugin envia só os 90 primeiros dias e o resto fica **pendente**: a Visão geral mostra quantos plantões estão pendentes e quando o primeiro passa a caber na janela (`team_config.pending_shifts` e `next_window_at`), e o job sincroniza nesse momento, mesmo com a releitura periódica desligada.

O envio é feito em **lotes** de dias (padrão 30, de 7 a 90, por equipe), do plantão mais próximo para o mais distante; o log da execução registra os lotes. Horizontes maiores fazem mais chamadas por sincronização (550 ms cada). Uma execução tem no máximo **10 minutos**: o que sobrar fica como item `deferred` (Adiado), o pedido é recriado e a execução seguinte continua dali.

## Fluxo da sincronização

`syncTeam` roda em três fases e nunca lança exceção: o resultado, inclusive falha, vai para o histórico.

![Fluxo da sincronização](images/03-fluxo-sincronizacao.png)

**Fase A (transação curta).** Trava a equipe (impede execuções concorrentes; a trava dura 15 min e é renovada durante o trabalho), zera `sync_requested_at`, carrega config, segredos, turnos publicados da janela e `managed_overrides`. O registro da execução nasce aqui, com status `running`. Se não conseguiu a trava ou a integração está desativada ou incompleta, devolve `skipped`.

**Fase B (sem transação aberta).** Fala com o Splunk:

1. `healthCheck` da policy.
2. Busca do usuário pelo e-mail de cada plantonista (com cache por e-mail na execução). Sem conta: item `failed`.
3. `reconcile(desejado, existente, agora)`, função pura que classifica:
   - **manter**: já existe override igual (início, fim, usuário);
   - **criar**: falta e começa daqui a mais de 35 min;
   - **ignorar** (`skipped`): começa em menos de 35 min (o Splunk exige mais de 30 min de antecedência) e não tem cobertura;
   - **remover**: override do plugin que deixou de valer e ainda não começou.
4. Criar = criar o override + atribuir + gravar em `managed_overrides`. Se falhar depois de criar, apaga o override (não deixa órfão).
5. Erro **sistêmico** (`auth`, `forbidden`, `rate_limited`, `unavailable`, `circuit_open`) interrompe tudo. Erro de item só marca o item. Um 5xx do Splunk **só na atribuição** do override falha apenas aquele turno (o override recém-criado é apagado e a execução segue). A mensagem de um 5xx informa o endpoint e o motivo devolvido pelo Splunk (por exemplo `HTTP 500 em PUT /api-public/v1/overrides/...: motivo`). Depois de falhas sistêmicas repetidas o provider pausa as chamadas por 2 a 15 min (`circuit_open`).

**Fase C.** Calcula o status, avisa o fallback se `failed` ou `partial`, conclui o registro em `sync_runs`, grava os pendentes além dos 90 dias e libera a trava.

| Status | Quando |
|---|---|
| `running` | Execução em andamento |
| `success` | Todos os itens aplicados ou mantidos |
| `partial` | Parte dos itens falhou ou foi ignorada |
| `failed` | Todos falharam, ou erro sistêmico |
| `skipped` | Sem turnos no período, integração desativada ou incompleta, ou sincronização já em andamento |

## Sem escala publicada

Quando a sincronização não encontra nenhum turno no período, o plugin **esvazia a cobertura** no Splunk: o passo 1 da policy passa a ser só o fallback (sem usuário base) e a rotation `Plantão365 - <equipe>` é apagada, para o Splunk não mostrar nem acionar alguém sem escala.

- Equipe que nunca teve turno processado (escala ainda sendo montada) não é esvaziada.
- Sem fallback com conta no Splunk, ou com passos que o plugin não criou, nada é esvaziado e o histórico diz o motivo.
- Quando uma escala é publicada de novo, a sincronização reaplica a policy: recria a rotation e o passo do usuário base.
- Overrides que já começaram ou terminaram não são removidos (o Splunk não permite).
- Se o Splunk recusar apagar a rotation, ela fica órfã (fora da policy, sem efeito) e o slug é mantido para a restauração reaproveitá-la.

A **Visão geral** mostra um alerta quando nenhum plantão publicado cobre o dia de hoje.

## Idempotência

O plugin só mexe no que criou (`managed_overrides`). Rodar de novo mantém o que está certo, cria o que falta e remove só o que ele mesmo criou e deixou de valer. Overrides criados à mão no Splunk nunca são tocados.
