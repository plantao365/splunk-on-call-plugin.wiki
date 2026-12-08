# Operação e solução de problemas

## Onde olhar

**Integrações > Splunk > Histórico** e o detalhe da execução: cada item mostra o turno, o plantonista, o usuário no Splunk e a ação (`created`, `kept`, `removed`, `skipped`, `failed`) com a mensagem. A **Visão geral** mostra a última execução, o estado de cada etapa de preparação e a **fila de sincronização** (o que está *Pendente* ou *Processando*; veja [Telas e permissões](Telas-e-permissoes#fila-de-sincronização)).

Pedido que continua *Pendente* bem além do início previsto: o job roda a cada 60 s, então confira se a integração está ativa, se há outra execução em andamento (a trava é por equipe) e o log do servidor (`Job do Splunk falhou`). Execução *Processando* por muito tempo: a próxima execução da equipe a encerra como falha (`interrupted`) quando a trava vence.

![Detalhe de uma execução parcial](images/tela-execucao.png)

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| "Integração indisponível" | `SPLUNK_PLUGIN_KEK` ausente ou inválida | Definir a chave no host e reiniciar |
| Execução `skipped`: "Integração desativada ou incompleta" | Falta endereço, política, usuário base ou credencial | Completar e ativar |
| `skipped`: "já em andamento" | Trava de outra execução | Aguardar |
| `skipped`: "Nenhum turno publicado no período" | Escala não publicada na janela | Publicar a escala, ou aumentar a janela em Escalonamento |
| Item `failed`: "Usuário não encontrado no Splunk" | E-mail do plantonista sem conta verificada no Splunk | Convidar em **Membros** e alinhar o e-mail nos dois sistemas |
| Item `skipped`: "começa em menos de 30 minutos" | Turno sem cobertura já iniciado ou iminente | Ajustar manualmente no Splunk; vale a partir do próximo turno |
| Erro `auth` | API ID/key inválidos | Regravar credenciais |
| Erro `forbidden` | Chave sem permissão de escrita | Usar chave de admin com escrita |
| `rate_limited` / `unavailable` | Limite de 2 chamadas/s ou Splunk fora | Nova tentativa automática em ~1 h |
| 409 `policy_has_custom_steps` | Policy tem rotação, webhook, e-mail ou outra policy | Confirmar a substituição ou criar policy nova |
| 422 `fallback_user_missing` | Fallback sem conta no Splunk | Criar a conta ou remover da lista |
| Etapa Rotação avisa "rotação desatualizada" | Horários da escala ou usuário base mudaram depois da criação | Ajustar em Teams > Rotations, ou excluir a rotation lá e **Reaplicar passos** |
| Alerta de "nenhum plantão cobre hoje" | Sem turno publicado para hoje | Publicar ou corrigir a escala; sem turnos a cobertura do Splunk é esvaziada (veja [Como funciona](Como-funciona)) |
| 409 ao ligar horário comercial | Policy única ligada | Desligar a policy única antes (veja [Modos de chamada](Modos-de-chamada)) |
| Plantonista não aparece na rotation do Splunk | Rotação com as pessoas desligada | Ligar em Configuração > Rotação (ainda não validado no Splunk real) |

## Fallback

Quando uma execução termina `failed` ou `partial`, os membros de fallback recebem e-mail, **uma vez por dia por pessoa** (`email_outbox`, `dedupeKey` por equipe, dia e pessoa). O fallback de chamada no próprio Splunk é o passo 2 da policy.

Há também um alerta de **integração parada ou defasada** (sem sincronização com sucesso há mais de 12 h, ou plantão iminente sem override), verificado a cada 15 minutos, no máximo um e-mail por pessoa, tipo e dia.

## Lembretes

- Overrides apagados à mão no Splunk são recriados na releitura periódica (até 6 h).
- Desativar a integração não remove overrides futuros já criados no Splunk.
- Policy ou rotation que o plugin não criou não é alterada nem apagada.
