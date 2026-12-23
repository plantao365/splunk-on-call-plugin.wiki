# Política de escalonamento dedicada

![Policy](images/05-policy.png)

## Estrutura

| Passo | Quando | Quem |
|---|---|---|
| 1 | Imediato (timeout 0) | Usuário base, ou a rotation `Plantão365 - <equipe>` quando ela existe. Os overrides do plugin recaem sobre ele |
| 2 | Depois do atraso de fallback (0 a 1440 min, padrão 5) | Usuários de fallback, se houver (sem repetir o base) |

Cada usuário de fallback precisa ter conta no Splunk, achada pelo e-mail. Se algum não tiver, a aplicação falha com `fallback_user_missing` (422).

## Criar ou usar uma policy

- **Criar pelo plugin** (recomendado): em **Configuração > Time e pessoas**, escolha o time do Splunk e o usuário base; em **Revisar e ativar**, clique em **Ativar integração**. O plugin faz `POST /policies` (nome padrão `Plantão365 - <equipe>`) e grava o slug (`pol-...`). A mesma ação cria a **rotation** do plantão e a **routing key** `plantao365-<equipe>`, ligada à policy.
- **Usar uma existente**: em **Avançado: usar uma política que já existe**, informe o slug. Os alertas que devem seguir a escala precisam rotear para essa policy.

![Time e pessoas](images/tela-config-time.png)

## Rotation do plantão

A rotation `Plantão365 - <equipe>` (usuário base como único membro) define só a **janela de cobertura**, lida do cadastro de escala (por dia da semana; dias com o mesmo horário viram um turno; plantão de 24 h termina um minuto antes do início). Quem atende em cada plantão continua sendo decidido pelos overrides.

- O plantão que cruza a meia-noite vai ao Splunk em **dois turnos** (até 00:00 e a partir de 00:00 do dia seguinte), porque o Splunk descarta em silêncio turno que atravessa a virada.
- **Feriados** não cabem na máscara da rotation (só dia da semana e horário): quem cobre o feriado é o override gerado do plantão publicado.
- A API pública do Splunk não atualiza rotation. Se os horários da escala ou o usuário base mudarem depois, a etapa **Revisar e ativar** avisa que o Splunk ficou com os antigos: ajuste os turnos em Teams > Rotations no Splunk, ou exclua a rotation lá e use **Aplicar no Splunk**.
- Se a criação da rotation falhar, a policy segue com o usuário base e a próxima aplicação tenta de novo. Rotation que o Splunk devolve sem turnos é recriada.

## Routing key

Criada junto com a política e salva na configuração (a key salva à mão, se houver, tem prioridade). A etapa **Time e pessoas** mostra se está ligada e permite conferir, trocar ou **Religar**.

## Aplicar de novo

Ao **salvar** uma mudança de fallback ou de atraso em Escalonamento, o plugin reaplica a policy sozinho (desde a 1.25.2). Se não conseguir (passos que o plugin não criou, ou erro do Splunk), a configuração fica salva e a tela avisa que a política não foi reaplicada: use então **Aplicar no Splunk** em Revisar e ativar (`POST /policy`). Em policy existente o plugin usa `PUT`, que **substitui todos os passos**. Por isso:

- se a policy tem passos com rotação, webhook, e-mail ou outra policy, a API responde **409 `policy_has_custom_steps`** a menos que `confirmReplace: true`;
- a tela sempre pede confirmação antes ("Substituir os passos da política?").

Se a policy foi criada mas o slug não pôde ser salvo, o erro `slug_not_saved` traz o slug para informar na configuração.
