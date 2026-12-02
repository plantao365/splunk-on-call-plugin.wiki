# Gatilhos de sincronização

![Gatilhos](images/04-gatilhos.png)

## Por mudança na escala (`schedule-impact`)

Estes eventos do core marcam a equipe para ressincronizar (`team_config.sync_requested_at = now()`, só para equipes com a integração ativa):

| Evento | Equipe vem de |
|---|---|
| `schedule.published` | escala (`schedule.id`) |
| `shift.changed` | escala (`schedule.id`) |
| `swap.approved` | plantão (`swap.requesterShift.id`) |
| `shifts.recalculated` | plantões (`notices[].shiftId`) |
| `schedule.impact` | `teams[].teamId` |

O handler só marca o pedido (barato e atômico com o evento). Payload fora do formato vira no-op, para o kernel não repetir a entrega.

O **job `sync`** roda a cada **60 s** e sincroniza quem tem pedido com **2 minutos ou mais** (debounce): várias edições seguidas viram uma só chamada ao Splunk.

## Releitura periódica (`scheduled`)

Rede de segurança (escala publicada sem evento, override apagado à mão no Splunk). Vence quando o último sucesso tem **6 h ou mais**, ou nunca houve. Depois de uma tentativa sem sucesso, espera **1 h** antes de tentar de novo (**6 h** se o último resultado foi `skipped`, pois o gestor pode estar montando a escala).

## Manual (`manual`)

Botão **Sincronizar agora** (`POST /sync`, permissão `sync:run`). Ignora debounce e intervalos, mas respeita a trava de execução concorrente.

## Retentativa

Execução por evento que termina `failed` ou `partial` reagenda: `sync_requested_at = agora + 58 min`, então o job tenta de novo em cerca de 1 hora.

## Limites do Splunk respeitados

- 2 chamadas por segundo: o provider espera **550 ms** entre chamadas, serializadas.
- 429, 5xx e falhas de rede são refeitos com espera; erro final vira `rate_limited` ou `unavailable`.
- Override só com mais de 30 min de antecedência (folga de 5 min: `MIN_LEAD_MS` = 35 min).
