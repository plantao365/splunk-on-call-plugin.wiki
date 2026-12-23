# Jornada de trabalho: todos são chamados

Durante a **jornada de trabalho** da equipe (Gestão > Escala, aba *Jornada de trabalho*, ex.: 08:00-12:00 e 13:30-18:00) o Splunk chama **todos os membros** disponíveis, e não só o plantonista. Fica de fora quem tem **férias, folga ou outro afastamento** no dia; nas férias coletivas ninguém é trocado (vale o plantão). Fora da jornada, vale o plantão de sempre.

- O Splunk não tem horário comercial na policy: o plugin troca os passos da policy dedicada. Dentro da jornada, o passo 1 lista os membros disponíveis (o fallback fica no passo 2, só para quem não está no passo 1); fora, volta à rotation com o usuário base e os overrides.
- A jornada do dia é a **exceção por data** da equipe (Escala > exceções), se ela tiver períodos; senão, a jornada padrão em **dia útil que não seja feriado**. Fim de semana e feriado só entram por exceção.
- O job de 1 minuto reavalia e só fala com o Splunk na entrada e na saída da jornada ou quando a lista de disponíveis muda (a assinatura do último estado fica em `team_config.workhours_applied`). Férias, folga e mudanças de jornada valem em até 1 minuto, sem depender de evento.
- Membro sem conta no Splunk (pelo e-mail) fica de fora e é registrado no log. Se ninguém puder ser chamado, o passo normal é mantido. Se o Splunk falhar, tenta de novo no ciclo seguinte.
- Policy com passos que o plugin não criou (webhook, e-mail, outra policy) não é substituída; o log avisa. **Aplicar no Splunk** em Revisar e ativar regrava o estado normal e a jornada reaplica no ciclo seguinte.
- Com a **policy única** ligada, a jornada de trabalho deixa de rodar para a equipe (veja [Modos de chamada](Modos-de-chamada)).
- Limite: alertas abertos antes da troca seguem o passo em que nasceram; só os novos usam a policy atual.
