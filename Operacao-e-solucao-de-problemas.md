# Operação e solução de problemas

## Onde olhar

**Integrações > Splunk > Histórico** e o detalhe da execução: cada item mostra o turno, o plantonista, o usuário no Splunk e a ação (`created`, `kept`, `removed`, `skipped`, `failed`, `deferred`) com a mensagem. A **Visão geral** mostra a última execução, o estado de cada etapa de preparação e a **fila de sincronização** (o que está *Pendente* ou *Processando*; veja [Telas e permissões](Telas-e-permissoes#fila-de-sincronização)).

Pedido que continua *Pendente* bem além do início previsto: o job roda a cada 60 s, então confira se a integração está ativa, se há outra execução em andamento (a trava é por equipe) e o log do servidor (`Job do Splunk falhou`). Execução *Processando* por muito tempo: a próxima execução da equipe a encerra como falha (`interrupted`) quando a trava vence.

![Detalhe de uma execução parcial](images/tela-execucao.png)

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| "Integração indisponível" | `ENCRYPTION_KEY` do core ausente ou inválida | Definir a chave no servidor do Plantão365 e reiniciar a API |
| Execução `skipped`: "Integração desativada ou incompleta" | Falta endereço, política, usuário base ou credencial | Completar e ativar |
| `skipped`: "já em andamento" | Trava de outra execução | Aguardar |
| `skipped`: "Nenhum turno publicado no período" | Escala não publicada na janela | Publicar a escala, ou aumentar a janela em Ajustes avançados |
| Item `failed`: "Usuário não encontrado no Splunk" | E-mail do plantonista sem conta verificada no Splunk | Convidar em **Membros** e alinhar o e-mail nos dois sistemas |
| Item `skipped`: "começa em menos de 30 minutos" | Turno sem cobertura já iniciado ou iminente | Ajustar manualmente no Splunk; vale a partir do próximo turno |
| Erro `auth` | API ID/key inválidos | Regravar credenciais (as chamadas pausam por 15 min após o 401) |
| Erro `forbidden` | Chave sem permissão de escrita | Usar chave de admin com escrita |
| `rate_limited` / `unavailable` | Limite de 2 chamadas/s ou Splunk fora (5xx, rede, tempo esgotado). A mensagem traz o endpoint e o motivo devolvido pelo Splunk | Nova tentativa automática (~1 h na execução por mudança na escala; ou conforme a frequência configurada em Sincronização) |
| `circuit_open` | Pausa de 2 a 15 min depois de falhas repetidas do Splunk | Aguardar; a próxima execução tenta de novo |
| Item `failed`: "Atribuição para ... recusada pelo Splunk" | 5xx na atribuição do override: falha só aquele turno | Ver o motivo na mensagem; a nova tentativa recria o item |
| Itens `deferred` ("adiados para a próxima execução") | A execução passou de 10 min (horizonte grande, muitos turnos) | Nada: o pedido volta como Pendente e continua sozinho |
| Plantões pendentes na Visão geral | Horizonte acima de 90 dias: o Splunk não agenda além disso | Nada: são agendados no dia em que o primeiro passa a caber na janela |
| 409 `policy_has_custom_steps` | Policy tem rotação, webhook, e-mail ou outra policy | Confirmar a substituição ou criar policy nova |
| 422 `fallback_user_missing` | Fallback sem conta no Splunk | Criar a conta ou remover da lista |
| Revisar e ativar avisa "rotação desatualizada" | Horários da escala ou usuário base mudaram depois da criação | Ajustar em Teams > Rotations, ou excluir a rotation lá e **Aplicar no Splunk** |
| Alerta "Sem plantão ativo para hoje" | Sem turno publicado para hoje | Publicar ou corrigir a escala; sem turnos a cobertura do Splunk é esvaziada (veja [Como funciona](Como-funciona)) |
| 409 ao ligar horário comercial | Policy única ligada | Desligar a policy única antes (veja [Modos de chamada](Modos-de-chamada)) |
| Plantonista não aparece na rotation do Splunk | Rotação com as pessoas desligada | Ligar em Configuração > Modo de chamada (ainda não validado no Splunk real) |

## Fallback

Quando uma execução termina `failed` ou `partial`, os membros de fallback recebem e-mail, **uma vez por dia por pessoa** (`email_outbox`, `dedupeKey` por equipe, dia e pessoa). O fallback de chamada no próprio Splunk é o passo 2 da policy.

Há também um alerta de **integração parada ou defasada** (sem sincronização com sucesso há mais de 12 h, ou duas releituras se o intervalo configurado for maior que 6 h; ou plantão nas próximas 2 h sem override), verificado a cada 15 minutos, no máximo um e-mail por pessoa, tipo e dia. Com a releitura periódica desligada na equipe, o alerta de defasagem não vale.

## Lembretes

- Overrides apagados à mão no Splunk são recriados na releitura periódica (padrão 6 h, configurável por equipe; sem releitura, só em mudança na escala ou **Sincronizar agora**).
- Desativar a integração não remove overrides futuros já criados no Splunk.
- Policy ou rotation que o plugin não criou não é alterada nem apagada.
