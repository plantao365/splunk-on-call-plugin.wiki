<p align="center"><img src="images/splunk-on-call-icon.png" width="96" alt="Plantão365 + Splunk On-Call" /></p>

# Splunk On-Call: plugin do Plantão365

Troca quem recebe a chamada no **Splunk On-Call** conforme a escala de plantão publicada no Plantão365, com fallback, avisos por e-mail e histórico de cada execução.

![Arquitetura](images/01-arquitetura.png)

![Visão geral do plugin](images/tela-visao-geral.png)

## Em uma frase

O Splunk On-Call não tem "definir quem está de plantão". O plugin cria **overrides agendados** do *usuário base* de uma **policy dedicada**, atribuídos ao plantonista de cada turno, e mantém isso reconciliado sempre que a escala muda.

## Índice

| Página | Conteúdo |
|---|---|
| [Como funciona](Como-funciona) | Modelo de overrides, horizonte (até 365 dias, lotes e pendentes) e fluxo da sincronização |
| [Gatilhos de sincronização](Gatilhos-de-sincronizacao) | Eventos da escala, job, releitura periódica e retentativas configuráveis, manual |
| [Política de escalonamento](Politica-de-escalonamento) | Passo 1 (base) e passo 2 (fallback), rotation e routing key |
| [Configuração](Configuracao) | Etapas Conexão, Time e pessoas, Escalonamento, Modo de chamada e Revisar e ativar, mais os Ajustes avançados |
| [Membros](Membros) | Vínculo de cada membro com o Splunk e convites |
| [Modos de chamada](Modos-de-chamada) | Só plantão, horário comercial, policy única e rotação com as pessoas |
| [Jornada de trabalho](Jornada-de-trabalho) | Todos são chamados durante a jornada da equipe |
| [Avisos por e-mail](Avisos-por-email) | Regras de aviso do plantão e avisos enviados |
| [Telas e permissões](Telas-e-permissoes) | Abas do plugin (capturas) e permissões |
| [Credenciais e criptografia](Credenciais-e-criptografia) | Envelope AES-256-GCM, `ENCRYPTION_KEY` do core, rotação, migração 2.0 |
| [API e modelo de dados](API-e-modelo-de-dados) | Rotas do plugin, tabelas, chamadas ao Splunk |
| [Operação e solução de problemas](Operacao-e-solucao-de-problemas) | Estados, erros comuns, limites do Splunk |
| [Desenvolvimento](Desenvolvimento) | Estrutura do código, testes, build, release |

## Requisitos

- Plantão365 ([plantao365/app](https://github.com/plantao365/app); o app 2.0.0 traz o kernel 2.5.0) com kernel de plugins **2.5.0 ou mais novo** (`kernelApi` `^2.5.0`). O menu **Integrações > Splunk** vem de `navGroups` (kernel 2.1.0); a ressincronização usa os eventos `schedule.published`, `schedule.changed` (kernel 2.5.0) e `schedule.deleted` (com `teamId`, kernel 2.4.0). Em kernel anterior o plugin não instala. O app 2.0 não verifica assinatura do pacote `.p365`: a barreira é o aceite do risco na instalação.
- Node 22 ou mais novo.
- Cinco acessos ao core, declarados em `requires` no manifesto e autorizados pelo administrador na instalação: `schedule:read` (plantões publicados), `members:read` (quem participa do rodízio e pode ser fallback) `members:email` (casar o membro com o usuário do Splunk e enviar os avisos), `crypto:encrypt` e `crypto:decrypt` (cifrar e decifrar as credenciais com a chave do core). Sem eles o `setup` falha com mensagem clara. O plugin lê esses dados pelo `ctx.core`, não direto das tabelas.
- `ENCRYPTION_KEY` no servidor do Plantão365 (kernel 2.6 ou mais novo). Sem ela o plugin sobe, mas a integração fica indisponível.
- No Splunk: API ID e API key **com escrita** (só admins do Splunk criam, em Integrations > API). O usuário base é escolhido na própria tela, na lista de usuários do time.

Licença: AGPL-3.0-only. Repositório: [plantao365/splunk-on-call-plugin](https://github.com/plantao365/splunk-on-call-plugin).
