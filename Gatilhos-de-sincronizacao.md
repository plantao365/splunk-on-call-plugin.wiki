# Gatilhos de sincronização

![Gatilhos](images/04-gatilhos.png)

## Por mudança na escala

O plugin ouve **só os eventos da própria escala**. Cada um marca a equipe para ressincronizar (`team_config.sync_requested_at = now()`, só para equipes com a integração ativa):

| Evento | Quando |
|---|---|
| `schedule.published` | Escala publicada |
| `schedule.changed` | Edição de plantão, troca aprovada ou recálculo de feriado |
| `schedule.deleted` | Escala excluída (o payload traz `teamId`) |

Férias, exceções, feriados e horários **não são ouvidos**: o Plantão365 gera as críticas na escala e, quando ela muda, publica `schedule.changed`. A jornada do dia é reavaliada pelo job de 1 minuto. Desde a 1.13.0 o plugin não ouve mais os eventos de férias, folga, jornada, exceção de horário, troca, feriado e impacto.

O handler só marca o pedido (barato e atômico com o evento). Payload fora do formato vira no-op, para o kernel não repetir a entrega.

O **job `sync`** roda a cada **60 s**, sincroniza quem tem pedido com **2 minutos ou mais** (debounce, para juntar várias edições em uma só chamada ao Splunk) e depois avalia a jornada de trabalho e a integração parada.

## Releitura periódica (`scheduled`)

Rede de segurança (escala publicada sem evento, override apagado à mão no Splunk). Vence quando o último sucesso tem **6 h ou mais**, ou nunca houve. Depois de uma tentativa sem sucesso, espera **1 h** antes de tentar de novo (**6 h** se o último resultado foi `skipped`, pois o gestor pode estar montando a escala).

## Manual (`manual`)

Botão **Sincronizar agora** na Visão geral (`POST /sync`, permissão `sync:run`). Ignora debounce e intervalos, mas respeita a trava de execução concorrente.

## Retentativa

Execução por evento que termina `failed` ou `partial` reagenda: `sync_requested_at = agora + 58 min`, então o job tenta de novo em cerca de 1 hora.

## Outros jobs

| Job | O que faz |
|---|---|
| `sync` | Sincronização por pedido e releitura, jornada de trabalho e alerta de integração parada (a cada 15 min) |
| `business-routing` | Virada da routing key no modo horário comercial |
| `reminders` | Avisos por e-mail do plantão (não depende do Splunk nem das credenciais) |

Sem `SPLUNK_PLUGIN_KEK`, só o job de avisos é registrado.

## Limites do Splunk respeitados

- 2 chamadas por segundo: o provider espera **550 ms** entre chamadas, serializadas.
- 429, 5xx e falhas de rede são refeitos com espera; erro final vira `rate_limited` ou `unavailable`.
- Override só com mais de 30 min de antecedência (folga de 5 min: `MIN_LEAD_MS` = 35 min).
