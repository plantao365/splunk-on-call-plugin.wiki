# API e modelo de dados

## Endpoints do plugin

Montados em `/api/extensions/splunk-on-call`, sempre com a equipe selecionada (sem equipe: 400 `team_required`).

| Método e rota | Permissão | O que faz |
|---|---|---|
| `GET /status` | `history:view` | Disponível, configurada, ativa, `horizonDays`, `batchDays`, `splunkMaxAheadDays` (90), `horizonEndsOn`, `pendingBeyondLimit` (`{ shifts, nextWindowAt }`), troca da chamada, última execução, `nextSyncAt` (nulo com a releitura desligada), plantão de hoje (`onCall`), `stale` e `queue` (`pending`: `{ requestedAt, runsAt }` ou `null`; `running`: execução em andamento ou `null`) |
| `GET /runs` · `GET /runs/:id` | `history:view` | Lista (200 mais recentes) e detalhe com itens |
| `GET /reminders/log` | `history:view` | Avisos enviados (100 mais recentes) |
| `POST /test` | `sync:run` | Testa credenciais e policy (`healthCheck`) |
| `POST /sync` | `sync:run` | Sincronização manual |
| `GET /config` · `PUT /config` | `config:manage` | Lê e grava a configuração (valida e audita; reaplica a policy se fallback ou atraso mudaram e devolve `policy` com o aviso, se falhar) |
| `POST /connection/test` | `config:manage` | Testa a conexão e lista os times |
| `GET /policy/teams` | `config:manage` | Times do Splunk |
| `PUT /splunk-team` | `config:manage` | Time do Splunk da equipe |
| `GET /splunk/team-users` · `PUT /base-user` | `config:manage` | Usuários do time e usuário base |
| `POST /policy` | `config:manage` | Cria ou aplica a policy (`name`, `teamSlug`, `confirmReplace`) |
| `POST /rotation` | `config:manage` | Cria a rotation do plantão |
| `POST /routing-key` | `config:manage` | Cria, liga ou religa a routing key |
| `PUT /business-hours` | `config:manage` | Liga ou desliga o horário comercial |
| `PUT /people-rotation` | `config:manage` | Liga ou desliga a rotação com as pessoas |
| `PUT /unified-policy` | `config:manage` | Liga ou desliga a policy única |
| `PUT /reminders` | `config:manage` | Grava as regras de aviso |
| `GET /members` | `config:manage` | Membros da equipe (para o fallback) |
| `GET /splunk/members` | `config:manage` | Membros e a situação de cada um no Splunk |
| `POST /splunk/members/:userId/invite` | `config:manage` | Convida e adiciona ao time |

Erros do Splunk viram `splunk_<código>` (502) ou 422 quando `not_found` ou `invalid`. Validação: 422 `validation_error` (com `details`) e `config_incomplete`. Operação de provisionamento igual em andamento na equipe: 409 `operation_in_progress`. Sem a chave de criptografia: 503 `encryption_unavailable`. Ações de gestor gravam auditoria (`connection.test`, `config.update`, `policy.create`, `policy.update`, `splunk-team.update`, `base-user.update`, `member.invite`, `rotation.create`, `rotation.people`, `business-hours.update`, `policy.unified`, `routing-key.link`, `reminders.update`, `sync.run`).

## Tabelas (schema `plugin_splunk_on_call`)

| Tabela | Conteúdo |
|---|---|
| `team_config` | Uma linha por equipe: `enabled`, `api_url`, segredos cifrados e dicas (`api_id_enc`, `api_key_enc`, `routing_key_enc`, `*_hint`), `escalation_policy`, `base_username`, `splunk_team_slug`, `splunk_team_name`, `rotation_slug`, `rotation_applied`, `handoff_offset_minutes`, `horizon_days` (1 a 365), `batch_days`, `pending_shifts`, `next_window_at`, `refresh_enabled`, `refresh_interval_minutes`, `retry_enabled`, `retry_interval_minutes`, `skipped_retry_minutes`, `fallback_user_ids`, `fallback_delay_minutes`, `reminders`, `routing_key_linked_at`, `routing_mode`, `business_hours_enabled`, `business_policy`, `routing_attempt_at`, `people_rotation`, `unified_policy`, `workhours_applied`, `coverage_released`, `sync_lock_until`, `sync_requested_at` |
| `sync_runs` | Histórico: `trigger` (`scheduled`, `manual`, `schedule-impact`), período, `status` (`running`, `success`, `partial`, `failed`, `skipped`), `changed`, `fallback_applied`, `assignments` (JSON), erro, `requested_at` (quando o pedido nasceu; só nas execuções por mudança na escala), início e fim |
| `managed_overrides` | Overrides criados pelo plugin: `public_id`, `policy_slug`, `base_username` (usuário base ou o substituído), `assigned_username`, `starts_at`, `ends_at` |
| `reminder_log` | Avisos de plantão já enviados, por turno, regra e pessoa |
| `integration_locks` | Travas de execução por equipe e escopo |

Migrações: `0001` a `0018` (par `NNNN_nome.up.sql` e `.down.sql`, idempotentes). Marcos: `0005` troca segue o início do plantão (saíram `cadence` e `run_hour`), `0006` avisos e rotação, `0010` janela configurável, `0011` horário comercial, `0013` rotação com as pessoas, `0014` policy única, `0015` execução em andamento (`running`), `0016` `sync_runs.requested_at`, `0017` frequência da sincronização por equipe, `0018` horizonte até 365 dias, lotes e pendentes.

## Chamadas ao Splunk On-Call (`/api-public`)

| Chamada | Uso |
|---|---|
| `GET /v1/policies/{slug}` · `GET /v1/policies` | Existe a policy? Leitura de passos e listagem |
| `POST /v1/policies` · `PUT /v1/policies/{slug}` · `DELETE /v1/policies/{slug}` | Cria, substitui os passos e apaga (a do horário comercial) |
| `GET /v2/user?email=` (com `requireVerified=false` na tela de membros) | Usuário pelo e-mail |
| `POST /v1/user` | Convida um usuário |
| `GET`·`POST /v1/team/{team}/members` | Membros do time e adição |
| `GET /v1/team` | Lista times |
| `POST`·`GET /v1/overrides` · `PUT /v1/overrides/{id}/assignments/{policy}` · `DELETE /v1/overrides/{id}` | Cria, lista, atribui ao plantonista e remove (404 conta como removido) |
| `GET`·`POST /v1/teams/{team}/rotations` · `DELETE …/rotations/{id}` | Rotations do time |
| `GET`·`POST /v1/org/routing-keys` · `PUT /v1/org/routing-keys/{key}` | Routing key para a policy |
