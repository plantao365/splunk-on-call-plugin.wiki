# API e modelo de dados

## Endpoints do plugin

Montados sob o prefixo do plugin no host, sempre com a equipe selecionada (sem equipe: 400 `team_required`).

| Método e rota | Permissão | O que faz |
|---|---|---|
| `GET /status` | `history:view` | Disponível, configurada, ativa, deslocamento, última execução, próxima leitura |
| `GET /runs` | `history:view` | Lista de execuções |
| `GET /runs/:id` | `history:view` | Detalhe com itens |
| `POST /test` | `sync:run` | Testa credenciais e policy (`healthCheck`) |
| `POST /sync` | `sync:run` | Sincronização manual |
| `GET /config` · `PUT /config` | `config:manage` | Lê e grava a configuração (valida e audita) |
| `GET /members` | `config:manage` | Membros da equipe (para o fallback) |
| `GET /policy/teams` | `config:manage` | Times do Splunk |
| `POST /policy` | `config:manage` | Cria ou aplica a policy (`name`, `teamSlug`, `confirmReplace`) |

Erros do Splunk viram `splunk_<código>` (502) ou 422 quando `not_found`/`invalid`. Ações de gestor gravam auditoria (`connection.test`, `config.update`, `policy.create`, `policy.update`, `sync.run`).

## Tabelas (schema `plugin_splunk_on_call`)

| Tabela | Conteúdo |
|---|---|
| `team_config` | Uma linha por equipe: `enabled`, `api_url`, segredos cifrados e dicas, `escalation_policy`, `base_username`, `handoff_offset_minutes`, `fallback_user_ids`, `fallback_delay_minutes`, `sync_lock_until`, `sync_requested_at` |
| `sync_runs` | Histórico: `trigger` (`scheduled`/`manual`/`schedule-impact`), período, `status`, `changed`, `fallback_applied`, `assignments` (JSON), erro, início e fim |
| `managed_overrides` | Overrides criados pelo plugin: `public_id`, policy, usuário base, usuário atribuído, início, fim |

Migrações: `0001_init`, `0002_secret_hints`, `0003_sync`, `0004_sync_requested`, `0005_handoff_offset` (a troca passou a seguir o início do plantão; saíram `cadence` e `run_hour`).

## Chamadas ao Splunk On-Call (`/api-public`)

| Chamada | Uso |
|---|---|
| `GET /v1/policies/{slug}` | Existe a policy? (health check e leitura de passos) |
| `GET /v2/user?email=` | Usuário pelo e-mail |
| `POST /v1/overrides` | Cria override do usuário base |
| `PUT /v1/overrides/{id}/assignments/{policy}` | Atribui ao plantonista |
| `DELETE /v1/overrides/{id}` | Remove (404 conta como removido) |
| `GET /v1/team` | Lista times |
| `POST /v1/policies` · `PUT /v1/policies/{slug}` | Cria policy · substitui passos |
