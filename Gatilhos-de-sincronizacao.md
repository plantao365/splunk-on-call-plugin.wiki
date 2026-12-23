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

### Fila de pedidos

Entre o evento e a execução existe um pedido pendente: `team_config.sync_requested_at`. Ele é a **fila de processamento** da equipe e aparece na Visão geral como **Pendente** (veja [Telas e permissões](Telas-e-permissoes#fila-de-sincronização)).

| Fase | Onde fica o dado |
|---|---|
| Pendente | `team_config.sync_requested_at` (um por equipe; novo evento sobrescreve com a hora mais recente) |
| Processando | linha em `sync_runs` com `status = running`; ao começar, o pedido é limpo e a hora dele vai para `sync_runs.requested_at` |
| Concluída, parcial, falha ou ignorada | `sync_runs` (aba Histórico) |

- O pedido vence 2 minutos depois do último evento (`EVENT_DEBOUNCE_MS`); o job de 60 s o pega no ciclo seguinte.
- Itens adiados por limite de tempo da execução (10 min): o pedido é recriado na hora e volta como Pendente, para continuar o que sobrou.
- Execução por mudança na escala que termina `failed` ou `partial`: o pedido é recriado para **cerca de 1 hora depois** (nova tentativa). Na fila ele aparece como Pendente com *Criado em* e *Início previsto* no futuro.
- Execuções `manual` e `scheduled` não têm pedido: *Criado em* é igual ao início. Uma execução manual consome o pedido pendente da equipe, se houver (a mudança entra na própria execução).

## Releitura periódica (`scheduled`)

Rede de segurança (escala publicada sem evento, override apagado à mão no Splunk). A frequência é **por equipe**, em **Configuração > Ajustes avançados** (colunas `refresh_*`, `retry_*` e `skipped_retry_minutes` de `team_config`):

| Ajuste | Padrão | Limite |
|---|---|---|
| Releitura periódica (liga/desliga e intervalo) | ligada, 360 min (6 h) | 15 a 1440 min |
| Nova tentativa após falha (liga/desliga e intervalo) | ligada, 60 min | 5 a 1440 min |
| Espera de equipe sem turnos publicados (`skipped`) | 360 min | 15 a 1440 min |

A releitura vence quando o último sucesso tem o intervalo configurado ou mais, ou nunca houve. Depois de uma tentativa sem sucesso, espera o intervalo de nova tentativa antes de tentar de novo (o da equipe sem turnos, se o último resultado foi `skipped`, pois o gestor pode estar montando a escala). A nova tentativa só vale com a releitura ligada. **Desligada a releitura**, só mudança na escala, plantões pendentes além dos 90 dias e **Sincronizar agora** atualizam o Splunk, e o alerta de sincronização parada fica desligado para a equipe.

Há ainda um gatilho `scheduled` para os **plantões além dos 90 dias**: quando chega o `next_window_at` da equipe, o job sincroniza sem esperar a releitura.

## Manual (`manual`)

Botão **Sincronizar agora** na Visão geral (`POST /sync`, permissão `sync:run`). Ignora debounce e intervalos, mas respeita a trava de execução concorrente.

## Retentativa

Execução por evento que termina `failed` ou `partial` reagenda: `sync_requested_at = agora + 58 min`, então o job tenta de novo em cerca de 1 hora. Esse prazo é fixo e não segue o intervalo configurado em Sincronização (que vale para a releitura `scheduled`).

## Outros jobs

| Job | O que faz |
|---|---|
| `sync` | Roda a cada 60 s: sincronização por pedido e releitura, jornada de trabalho e, a cada 15 min, o alerta de integração parada |
| `business-routing` | Virada da routing key no modo horário comercial |
| `reminders` | Avisos por e-mail do plantão (não depende do Splunk nem das credenciais) |

Sem `ENCRYPTION_KEY` no core, só o job de avisos é registrado.

## Limites do Splunk respeitados

- 2 chamadas por segundo: o provider espera **550 ms** entre chamadas, serializadas.
- 429, 5xx e falhas de rede são refeitos até 2 vezes, com espera de cerca de 1 s e 3 s (respeita `Retry-After` até 15 s); erro final vira `rate_limited` ou `unavailable`. POST que falha por 5xx ou rede não é repetido (o recurso pode ter sido criado); a próxima execução reconcilia. Falhas sistêmicas seguidas abrem uma pausa (`circuit_open`, 2 a 15 min; 15 min para `auth`).
- O Splunk só agenda override até 90 dias à frente: o horizonte acima disso fica pendente (veja [Como funciona](Como-funciona#janela-de-sincronização)).
- Override só com mais de 30 min de antecedência (folga de 5 min: `MIN_LEAD_MS` = 35 min).
