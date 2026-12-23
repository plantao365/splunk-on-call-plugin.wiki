# Desenvolvimento

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `plantao365.plugin.json` | Manifesto: id `splunk-on-call`, `kernelApi`, `navGroups`, permissões |
| `server/index.ts` | `definePlugin`: rotas, jobs e eventos |
| `server/sync.ts` | `syncTeam` e `reconcile` (função pura) |
| `server/job.ts` | `findDueTeams`, `runDueTeams` (60 s, debounce 2 min, releitura e retentativas por equipe, plantões além dos 90 dias) |
| `server/events.ts` | Handlers dos três eventos da escala que marcam `sync_requested_at` |
| `server/refresh.ts` | Horizonte (padrão 14 dias, teto 365; `SPLUNK_MAX_AHEAD_DAYS` = 90), lotes (padrão 30, de 7 a 90), frequência da sincronização (`SYNC_SCHEDULE_LIMITS`), fuso `America/Sao_Paulo` |
| `server/policy.ts` | `buildSteps`, `applyPolicy` |
| `server/rotation.ts`, `rotation-plan.ts`, `rotation-people.ts` | Rotation do plantão e rotação com as pessoas |
| `server/routing-key.ts`, `routing-mode.ts`, `business-hours.ts` | Routing key e horário comercial |
| `server/unified.ts` | Policy única |
| `server/workhours.ts` | Jornada de trabalho |
| `server/coverage.ts`, `release.ts`, `today.ts` | Janelas de cobertura, esvaziar a cobertura e plantão de hoje |
| `server/members.ts` | Vínculo e convite de membros |
| `server/reminders.ts`, `settings.ts` | Avisos por e-mail e configurações por equipe |
| `server/staleness.ts` | Alerta de integração parada |
| `server/provider/` | Contrato `OnCallProvider` e implementação VictorOps (Splunk On-Call) |
| `server/config.ts`, `crypto.ts`, `runs.ts` | Configuração, adaptador de `ctx.crypto` (cifra do core), histórico |
| `server/core.ts`, `locks.ts` | Leitor do `ctx.core` (acessos do `requires`) e travas de provisionamento (`integration_locks`) |
| `web/` | Telas React: `SplunkPage` (abas), `ConfigForm` (etapas `conn`, `team`, `esc`, `rot` e ajustes `sync`), `ReviewStep`, `TeamPeople`, `RotationStep`, `MembersPage`, `RemindersList` e `ReminderForm`, `SentRemindersPage`, `HistoryPage`, `RunDetailPage`, `StatusPage`; paths em `paths.ts` |
| `migrations/` | Pares `NNNN_nome.up.sql`/`.down.sql` |
| `vendor/` | SDKs `@plantao365/plugin-sdk` e `web-sdk` 1.30.0 (tgz) |

O contrato `OnCallProvider` isola o Splunk: trocar de provedor de on-call significa uma nova implementação, sem mexer em `sync.ts`.

As telas seguem o design system do app (`@plantao365/web-sdk`); o checklist de listagem e formulário está no `CLAUDE.md` do repositório.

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

`npx plantao-plugin install <arquivo>.p365 --url <host> --token "$PLANTAO365_PLUGIN_TOKEN" --accept-risk --grant-all` (ou **Configuração > Plugins > Instalar de arquivo**). O app 2.0 não verifica assinatura de pacote: a barreira é o aceite do risco (`--accept-risk`, ou o diálogo na tela). `--grant-all` autoriza os três acessos ao core do `requires`; sem ele nenhum é autorizado e o `setup` do plugin falha. Depois, um gestor habilita em **Configuração > Plugins** (ou marca **Habilitar após instalar**).

## Contribuição e release

Commits Gitmoji + Conventional Commits; versão e `CHANGELOG.md` saem do semantic-release (não edite à mão). Veja o [CONTRIBUTING](https://github.com/plantao365/splunk-on-call-plugin/blob/main/CONTRIBUTING.md).
