# Desenvolvimento

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `plantao365.plugin.json` | Manifesto: id `splunk-on-call`, `kernelApi`, `navGroups`, permissões |
| `server/index.ts` | `definePlugin`: rotas, job e eventos |
| `server/sync.ts` | `syncTeam` e `reconcile` (função pura) |
| `server/job.ts` | `findDueTeams`, `runDueTeams` (60 s, debounce 2 min, retentativas) |
| `server/events.ts` | Handlers que marcam `sync_requested_at` |
| `server/refresh.ts` | Janela (14 dias), releitura (6 h), fuso `America/Sao_Paulo` |
| `server/policy.ts` | `buildSteps`, `applyPolicy` |
| `server/provider/` | Contrato `OnCallProvider` e implementação VictorOps (Splunk On-Call) |
| `server/config.ts`, `crypto.ts`, `runs.ts` | Configuração, criptografia, histórico |
| `web/` | Telas React (Status, ConfigForm, History, RunDetail) |
| `migrations/` | Pares `NNNN_nome.up.sql`/`.down.sql` |
| `vendor/` | SDKs `@plantao365/plugin-sdk` e `web-sdk` (tgz) |

O contrato `OnCallProvider` isola o Splunk: trocar de provedor de on-call significa uma nova implementação, sem mexer em `sync.ts`.

## Comandos

```sh
npm ci
npm run typecheck
npm test
npm run build   # compila server e web, lint de estilo e gera o .p365
```

## Teste de integração com banco

`server/db.integration.test.ts` só roda com `TEST_DATABASE_URL`. O banco precisa das migrações do app (`shifts`, `schedules`, `users`, `team_members`, `teams`, `roles`); o teste cria e remove o schema `plugin_splunk_on_call`.

```sh
TEST_DATABASE_URL=postgres://usuario@localhost:5432/plantao_test npx vitest run server/db.integration
```

## Instalar no host

`npx plantao-plugin install <arquivo>.p365 --url <host> --token "$PLANTAO365_PLUGIN_TOKEN" --accept-risk` (ou **Configuração > Plugins > Instalar de arquivo**). Depois, um gestor habilita em **Configuração > Plugins**.

## Contribuição e release

Commits Gitmoji + Conventional Commits; versão e `CHANGELOG.md` saem do semantic-release (não edite à mão). Veja o [CONTRIBUTING](https://github.com/plantao365/splunk-on-call-plugin/blob/main/CONTRIBUTING.md).
