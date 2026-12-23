# Telas e permissões

Capturas do plugin rodando no Plantão365 (menu **Integrações > Splunk**, um único item de menu). Os dados são de demonstração: equipe, pessoas, credenciais e histórico são fictícios, e o Splunk é simulado.

O plugin tem um item de menu e **abas**: **Visão geral**, **Configuração** (etapas Conexão, Time e pessoas, Escalonamento, Modo de chamada e Revisar e ativar, mais os Ajustes avançados), **Membros**, **Avisos** e **Histórico**. Rota base `/ext/splunk-on-call`, com `?tab=` para a aba (`config`, `members`, `reminders`, `history`; a Visão geral é a raiz) e `?step=` para a etapa da Configuração (`conn`, `team`, `esc`, `rot`, `review` e `sync` para os ajustes avançados). Detalhe de execução em `history/:id` e formulário de aviso em `reminders/new` e `reminders/:key`.

## Instalação

O plugin é instalado de arquivo `.p365` em **Configuração > Plugins > Instalar de arquivo** (ou pela CLI) e habilitado por um gestor (a tela tem **Habilitar após instalar**). O app 2.0 **não verifica assinatura** do pacote: a única barreira é o **aceite do risco** (diálogo na tela, `--accept-risk` na CLI). Na instalação o administrador autoriza os acessos ao core que o plugin declara (`schedule:read`, `members:read` e `members:email`; na CLI, `--grant-all`); a listagem tem a coluna **Acesso ao core** para isso.

![Plugins instalados](images/tela-plugins.png)

## Visão geral

Situação da integração, janela de leitura da escala (dias à frente e data até a qual é enviada ao Splunk), troca da chamada, próxima leitura (só com a releitura periódica ligada) e a *Preparação da integração* (cada etapa com seu estado e um link para a tela). Mostra a **Fila de sincronização** (veja abaixo), a última sincronização e as ações **Sincronizar agora** e **Testar conexão**.

- **Plantões pendentes além do limite do Splunk**: com horizonte acima de 90 dias, mostra quantos plantões aguardam e quando o primeiro será agendado.
- **Sem plantão ativo para hoje**: alerta em destaque quando nenhum plantão publicado cobre o dia de hoje; informa se a cobertura do Splunk foi esvaziada (só o fallback é acionado) e o próximo plantão, ou que não há plantão publicado na janela.
- **Sem sincronização com sucesso há mais de 12 horas**: alerta de defasagem (o limite sobe para duas releituras se o intervalo configurado passar de 6 h; não vale com a releitura desligada).

![Visão geral](images/tela-visao-geral.png)

### Fila de sincronização

Seção da Visão geral com **só o que ainda não terminou**. O resultado das execuções concluídas ou com falha não aparece aqui: fica em **Histórico**.

![Fila de sincronização](images/tela-fila-sincronizacao.png)

| Situação | O que significa | Colunas |
|---|---|---|
| **Pendente** | Uma mudança na escala (publicar, alterar, excluir) foi registrada e aguarda o intervalo de 2 minutos antes de virar execução | *Criado em*: quando a mudança chegou. *Processamento*: "Início previsto" (criado em + 2 min; o job roda a cada 60 s, então pode atrasar até 1 min) |
| **Processando** | A execução já começou e está falando com o Splunk | *Criado em*: quando a mudança chegou. *Processamento*: "Iniciado em" |

- Sem nada aguardando, a seção mostra "Nada aguardando: todas as mudanças da escala já foram processadas." Esse é o estado mais comum.
- Enquanto há pedido pendente ou execução em andamento, a tela se atualiza sozinha a cada 5 segundos. Quando a execução termina, a linha some da fila e o resultado aparece em **Histórico** e em *Última sincronização*.
- Cada equipe tem no máximo **um pedido pendente**: várias mudanças dentro do intervalo se juntam em um só pedido (a hora de criação é a da última mudança). A fila mostra pedidos de sincronização, não cada evento da escala.
- Uma mudança que chega durante uma execução fica pendente e gera uma nova execução depois dela.
- Pedido de uma integração desativada não aparece.
- **Sincronizar agora** (manual) não espera o intervalo: a execução entra direto como *Processando* e consome o pedido pendente, se houver.
- Depois de uma execução por mudança na escala que termina com falha ou parcial, o plugin agenda nova tentativa para cerca de 1 hora depois: a fila mostra um *Pendente* com *Criado em* e *Início previsto* no futuro.
- Itens adiados pelo limite de tempo da execução voltam como um novo *Pendente* logo em seguida.

## Configuração

Etapas Conexão, Time e pessoas, Escalonamento, Modo de chamada e Revisar e ativar, mais os Ajustes avançados. Capturas de cada uma em [Configuração](Configuracao); veja também [Política de escalonamento](Politica-de-escalonamento) e [Modos de chamada](Modos-de-chamada).

![Revisar e ativar](images/tela-config-revisao.png)

## Membros

Vínculo de cada membro com o Splunk, pelo e-mail. Veja [Membros](Membros).

![Membros](images/tela-membros.png)

## Avisos

Regras de aviso por e-mail do plantão. Veja [Avisos por e-mail](Avisos-por-email).

![Avisos](images/tela-avisos.png)

## Histórico

Cada tentativa de trocar quem recebe a chamada, com origem (agendada, manual ou mudança na escala), resultado (sucesso, parcial, falhou ou ignorada), se trocou, período e detalhe. Lista as 200 execuções mais recentes concluídas (a em andamento aparece na Visão geral). Busca textual, filtro por resultado e paginação.

![Histórico](images/tela-historico.png)

## Detalhe da execução

Cada item do lote: turno, plantonista, usuário no Splunk, ação (criado, mantido, removido, ignorado, falhou, adiado) e o erro. *Adiado* é o item que ficou para a próxima execução porque o tempo desta (10 min) acabou. No exemplo, execução com sucesso: os turnos já estavam no Splunk e foram mantidos.

![Detalhe da execução](images/tela-execucao.png)

## Permissões

O kernel prefixa com `splunk-on-call.` e o Admin as atribui aos papéis em **Configuração > Papéis**.

| Permissão | Libera |
|---|---|
| `config:manage` | Configuração, Membros, regras de Avisos, credenciais, política, rotação e fallback |
| `history:view` | Visão geral, Histórico e Avisos enviados |
| `sync:run` | Sincronizar agora e testar conexão |

## Estados da Visão geral

- *Integração indisponível*: `ENCRYPTION_KEY` ausente ou inválida no servidor do Plantão365.
- *Integração não configurada*: faltam endereço, credenciais, política ou usuário base.
- *Credenciais configuradas, mas desativada*.
- *Integração ativa*: mostra a janela de leitura da escala, os pendentes além dos 90 dias, a próxima leitura e a fila de sincronização.
