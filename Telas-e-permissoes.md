# Telas e permissões

Capturas do plugin rodando no Plantão365 (menu **Integrações > Splunk**). Os dados são de demonstração: equipe, pessoas, credenciais e histórico são fictícios.

Rotas do plugin: `/ext/splunk-on-call` (Status), `/config`, `/history`, `/history/:id`.

## Instalação

O plugin é instalado de arquivo `.p365` em **Configuração > Plugins** (ou pela CLI) e habilitado por um gestor.

![Plugins instalados](images/tela-plugins-instalado.png)

## Status

Situação da integração, próxima leitura da escala, última sincronização e as ações **Testar conexão** e **Sincronizar agora**. **Configurar** abre o formulário; o botão **Histórico de sincronizações** leva ao histórico.

![Status](images/tela-status.png)

## Configuração

Formulário em rota própria, por equipe: conexão (endereço e credenciais, que nunca voltam para a tela, só os 4 últimos caracteres), política no Splunk, momento da troca, fallback e ativação.

![Configuração](images/tela-configuracao.png)

## Histórico

Cada tentativa de trocar quem recebe a chamada, com origem (agendada, manual ou mudança na escala), resultado, se trocou, período e detalhe. Busca textual, filtro por resultado e paginação.

![Histórico](images/tela-historico.png)

## Detalhe da execução

Cada item do lote: turno, plantonista, usuário no Splunk, ação (criado, mantido, removido, ignorado, falhou) e o erro. Neste exemplo, execução **parcial**: um turno ignorado por começar em menos de 30 min e um plantonista sem conta no Splunk.

![Detalhe da execução](images/tela-detalhe-parcial.png)

## Permissões

O kernel prefixa com `splunk-on-call.` e o Admin as atribui aos papéis em **Configuração > Papéis**.

| Permissão | Libera |
|---|---|
| `config:manage` | Credenciais, política, troca e fallback |
| `history:view` | Status e histórico |
| `sync:run` | Sincronizar agora e testar conexão |

## Estados do Status

- *Integração indisponível*: `SPLUNK_PLUGIN_KEK` ausente ou inválida no servidor.
- *Integração não configurada*: faltam endereço, credenciais, política ou usuário base.
- *Credenciais configuradas, mas desativada*.
- *Integração ativa*: mostra o deslocamento e a próxima leitura da escala.
