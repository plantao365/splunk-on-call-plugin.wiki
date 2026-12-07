# Avisos por e-mail do plantão

Aba **Avisos**: listagem de regras (até 10) por equipe, com cadastro em tela própria (**Novo aviso**). Cada regra é *antes de o plantão começar* (de 1 minuto a 7 dias), *no início* ou *depois que termina* (0 = no fim, até 7 dias), para o **plantonista** e/ou o **fallback** (o mesmo definido na etapa Escalonamento da Configuração). **Usar sugestão** cria três regras: 1 dia antes, 1 h antes e no início. Sem regras, nada é enviado.

![Avisos](images/tela-avisos.png)

![Novo aviso](images/tela-aviso-form.png)

- Rodam no job de 1 minuto e dependem só da escala publicada, não do Splunk nem de credenciais.
- Cada aviso sai uma vez por turno, regra e pessoa (`reminder_log`, mais `dedupeKey` na fila `email_outbox` do kernel). Editar o turno ou o job rodar de novo não repete e-mail já enviado.
- Só envia o que venceu nas últimas 2 horas: ativar uma regra não dispara e-mail de plantão antigo, e "antes" não sai depois de o turno começar.
- **Avisos enviados** (botão na aba) abre uma listagem própria, com busca, filtro por destinatário e paginação, dos 100 mais recentes.
- Editar e salvar usa a permissão `splunk-on-call.config:manage`; ver os enviados usa `splunk-on-call.history:view`.

O envio de e-mail depende da configuração de e-mail do Plantão365 (veja a documentação de implantação do app).
