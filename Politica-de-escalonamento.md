# Política de escalonamento dedicada

![Policy](images/05-policy.png)

## Estrutura

| Passo | Quando | Quem |
|---|---|---|
| 1 | Imediato (timeout 0) | Usuário base. Os overrides do plugin recaem sobre ele |
| 2 | Depois do atraso de fallback (0 a 1440 min, padrão 5) | Usuários de fallback, se houver (sem repetir o base) |

Cada usuário de fallback precisa ter conta no Splunk, achada pelo e-mail. Se algum não tiver, a aplicação falha com `fallback_user_missing`.

## Criar ou usar uma policy

- **Criar pelo plugin**: em **Splunk > Configurar > Política no Splunk**, escolha o time do Splunk (lista de `GET /policy/teams`) e o nome (padrão `Plantão365 - <equipe>`, mínimo 3 caracteres). O plugin faz `POST /policies` e grava o slug (`pol-...`) na configuração.
- **Usar uma existente**: crie a policy à mão e informe o slug. Os alertas que devem seguir a escala precisam rotear para essa policy.

## Aplicar de novo

Quando o fallback mudar, **aplique de novo** (`POST /policy`). Em policy existente o plugin usa `PUT`, que **substitui todos os passos**. Por isso:

- se a policy tem passos com rotação, webhook, e-mail ou outra policy, a API responde **409 `policy_has_custom_steps`** a menos que `confirmReplace: true`;
- a tela sempre pede confirmação antes ("Substituir os passos da política?").

Se a policy foi criada mas o slug não pôde ser salvo, o erro `slug_not_saved` traz o slug para informar na configuração.
