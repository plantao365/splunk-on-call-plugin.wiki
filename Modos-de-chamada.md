# Modos de chamada

Em **Configuração > Modo de chamada**, o **modo de chamada** escolhe como o Splunk chama as pessoas. A prévia da semana mostra quem toca em cada janela.

![Modos de chamada](images/06-modos-de-chamada.png)

| Modo | O que muda |
|---|---|
| **Só plantão** | A routing key aponta sempre para a policy do plantão |
| **Plantão e horário comercial** | No expediente toca o time todo; a routing key vira sozinha na troca de horário |
| **Policy única** | Uma policy só: expediente para todos e plantão para cada pessoa na sua janela |

![Etapa Modo de chamada](images/tela-config-modo.png)

## Rotação com as pessoas (opcional)

Em **Configuração > Modo de chamada > Rotação com as pessoas** (desligada por padrão, por equipe), as telas Rotations e On-Call Schedule do Splunk passam a mostrar quem está de plantão em cada dia.

- Cada janela regular do plantão (por dia da semana, dividida na meia-noite) vira um turno de um só dia da semana com `duration` de 7 dias, e a lista de membros traz o plantonista de cada semana, na ordem. As listas cobrem a janela enviada ao Splunk (o horizonte, limitado a 90 dias) mais uma semana.
- O que foge da janela regular (feriado, exceção de data como 24/12 e 31/12, férias coletivas, troca de horário) não cabe na máscara: a posição daquela semana leva o usuário base e o plantão real continua como **override** sobre ele. Para o override ter quem substituir, turnos de **cobertura base** (usuário base) cobrem os intervalos fora das janelas regulares; nesses horários o horário comercial roteia para a policy do time todo.
- A API pública não atualiza rotation: quando a escala muda (plantonista, janela ou fim da cobertura das listas), o plugin cria uma rotation nova (`Plantão365 - <equipe> (data hora)`), liga o passo 1 da policy a ela e só então apaga a antiga. Se não conseguir criar a nova, os overrides cobrem todos os plantões, como com a opção desligada.
- Ao ligar, a próxima sincronização cria a rotation e passa a criar overrides só para o que foge do padrão; os overrides regulares antigos ainda não iniciados são removidos.

> **Não validado no Splunk real:** que a lista avança por semana de calendário com máscara de um dia e `duration = 7`, e que o override substitui o usuário base nos turnos de cobertura. Ligue primeiro numa equipe de teste e confira em Teams > Rotations e Scheduled Overrides.

## Horário comercial (time todo) e plantão

Opcional, em **Configuração > Modo de chamada**, modo **Plantão e horário comercial**. No expediente a chamada toca para **todos os membros vinculados da equipe ao mesmo tempo**; fora dele, em fins de semana e feriados, só o plantonista e o fallback.

- **Como:** duas policies e uma routing key. Ligar cria a policy `Plantão365 - <equipe> (horário comercial)` (passo 1 com todos os membros vinculados; fallback no passo 2 só se não for do time) e aponta a routing key para a policy certa conforme o horário. Overrides não servem para isso: eles só trocam uma pessoa por outra, não mudam quem é acionado.
- **Quando é expediente:** vem do Plantão365, sem configuração nova. É o que sobra fora da janela do plantão da equipe (Gestão > Escala > Horário do plantão; padrão: dias úteis 8h às 18h). Segue a mesma precedência do core: **exceção de horário da data** (ex.: 24/12 com plantão a partir das 12h), **feriado** (horário de feriado de Gestão > Escala, 8h às 8h por padrão) e, por fim, o horário do dia da semana. Fuso `America/Sao_Paulo`.
- **A virada:** o job (a cada 1 minuto) compara o modo vigente com o último aplicado e só chama o Splunk quando muda (atualiza a routing key; falha tenta de novo em 5 minutos). Só troca as duas policies do plugin nos targets da key; outros targets são preservados.
- **Overrides** continuam sobre a policy do plantão e não mudam.
- **Desligar** devolve a routing key à policy do plantão antes de desativar (se falhar, continua ligado).
- **Limites:** a policy do horário comercial é reaplicada só ao clicar em **Atualizar membros** (quando alguém entra ou sai, ou é convidado). Se alguém mudar a routing key à mão no Splunk, a correção vem na próxima virada. O Rules Engine do Splunk não é usado (não está na API pública).

## Policy única (opcional)

Em **Configuração > Modo de chamada**, modo **Policy única** (sugerido antes da primeira ativação; exige a política e o time do Splunk). Uma policy só carrega tudo, e a routing key fica sempre nela.

- A rotation com as pessoas ganha, nos intervalos fora do plantão, **um turno por membro** (`Comercial HH:MM-HH:MM (usuário)`); turnos de um membro só sobrepostos tocam todos. Membros seguem as regras do core (veja [Membros](Membros)); quem não tem conta no Splunk fica de fora. Mudar os membros recria a rotation.
- **Feriado, exceção de data (24/12, 31/12) e troca de horário** que caem no horário comercial viram override: cada membro é substituído pelo plantonista no trecho, então só ele (e o fallback) recebe. O trecho dentro da janela do plantão segue como no modo de rotação com as pessoas.
- **Férias, folga ou outra ausência** do membro viram override trocando-o por outro membro disponível no horário comercial do dia (onde o plantão de exceção já cobre, ele prevalece). Férias coletivas não geram override.
- A policy **"(horário comercial)"** criada pelo plugin é **apagada** ao ligar (e a sincronização tenta de novo se falhar), mas só depois de desligada e sem routing key apontando para ela. Policy que o plugin não criou não é tocada. Com a policy única ligada, o horário comercial por virada de key fica indisponível (a rota recusa com 409).
- Quando o usuário base também é membro, ele tem um único turno (de membro, sem `Cobertura base`) e o override do plantão sobre ele já cobre o horário comercial.
- Ao ligar, a routing key volta para a policy do plantão, o horário comercial por virada de key é desligado e a **jornada de trabalho** (troca do passo 1) e o job de virada deixam de rodar para a equipe; a sincronização religa o passo 1 à rotation. Ligar também liga a rotação com as pessoas. Desligar só devolve o controle aos jobs antigos (o horário comercial não volta sozinho).
- **Idempotência:** a sincronização repetida não muda nada. Se a lista de membros não carrega, a rotation não é atualizada ou a policy não pode ser religada (passo com webhook, e-mail ou outra policy), a execução **falha com a mensagem** e não altera mais nada: overrides já criados não são apagados e a próxima execução repete do mesmo ponto.
- O override do Splunk exige 30 minutos de antecedência: ausência ou exceção cadastrada em cima da hora só vale a partir do próximo horário.
- Os overrides de membro guardam o usuário substituído em `managed_overrides.base_username`. O usuário base continua nos turnos de cobertura para os overrides do plantão: use uma **conta de serviço dedicada** (ela também recebe chamada no horário comercial).

> **Não validado no Splunk real:** o mesmo da rotação com as pessoas, mais que um override de membro com o plantonista já de plantão no trecho não gera chamada duplicada. Teste primeiro numa equipe de teste.

## Limites conhecidos

A rotation não tem endpoint de atualização na API pública do Splunk On-Call: a do plugin é criada de novo quando preciso, ou ajustada à mão em Teams > Rotations. Não há rotation de feriado (a máscara só tem dia da semana e horário); feriados ficam por conta dos overrides gerados do plantão publicado.
