# Operação e solução de problemas

## Onde olhar

**Splunk > Histórico** e o detalhe da execução: cada item mostra o turno, o plantonista, o usuário no Splunk e a ação (`created`, `kept`, `removed`, `skipped`, `failed`) com a mensagem.

![Detalhe de uma execução parcial](images/tela-detalhe-parcial.png)

## Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| "Integração indisponível" | `SPLUNK_PLUGIN_KEK` ausente ou inválida | Definir a chave no host e reiniciar |
| Execução `skipped`: "Integração desativada ou incompleta" | Falta endereço, política, usuário base ou credencial | Completar e ativar |
| `skipped`: "já em andamento" | Trava de 15 min de outra execução | Aguardar |
| `skipped`: "Nenhum turno publicado no período" | Escala não publicada na janela | Publicar a escala |
| Item `failed`: "Usuário não encontrado no Splunk" | E-mail do plantonista sem conta verificada no Splunk | Alinhar e-mail nos dois sistemas |
| Item `skipped`: "começa em menos de 30 minutos" | Turno sem cobertura já iniciado ou iminente | Ajustar manualmente no Splunk; vale a partir do próximo turno |
| Erro `auth` | API ID/key inválidos | Regravar credenciais |
| Erro `forbidden` | Chave sem permissão de escrita | Usar chave de admin com escrita |
| `rate_limited` / `unavailable` | Limite de 2 chamadas/s ou Splunk fora | Nova tentativa automática em ~1 h |
| 409 `policy_has_custom_steps` | Policy tem rotação, webhook, e-mail ou outra policy | Confirmar a substituição ou criar policy nova |
| 422 `fallback_user_missing` | Fallback sem conta no Splunk | Criar a conta ou remover da lista |

## Fallback

Quando uma execução termina `failed` ou `partial`, os membros de fallback recebem e-mail, **uma vez por dia por pessoa** (`email_outbox`, `dedupeKey` por equipe, dia e pessoa). O fallback de chamada no próprio Splunk é o passo 2 da policy.

## Lembretes

- Overrides apagados à mão no Splunk são recriados na releitura periódica (até 6 h).
- Desativar a integração não remove overrides futuros já criados no Splunk.
