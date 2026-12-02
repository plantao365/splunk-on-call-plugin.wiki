<p align="center"><img src="images/splunk-on-call-icon.png" width="96" alt="Plantão365 + Splunk On-Call" /></p>

# Splunk On-Call: plugin do Plantão365

Troca quem recebe a chamada no **Splunk On-Call** conforme a escala de plantão publicada no Plantão365, com fallback por e-mail e histórico de cada execução.

![Arquitetura](images/01-arquitetura.png)

![Tela de status do plugin](images/tela-status.png)

## Em uma frase

O Splunk On-Call não tem "definir quem está de plantão". O plugin cria **overrides agendados** do *usuário base* de uma **policy dedicada**, atribuídos ao plantonista de cada turno, e mantém isso reconciliado sempre que a escala muda.

## Índice

| Página | Conteúdo |
|---|---|
| [Como funciona](Como-funciona) | Modelo de overrides e fluxo da sincronização |
| [Gatilhos de sincronização](Gatilhos-de-sincronizacao) | Eventos, job, releitura periódica, manual, retentativas |
| [Política de escalonamento](Politica-de-escalonamento) | Passo 1 (base) e passo 2 (fallback), criar e aplicar |
| [Configuração](Configuracao) | Campos, validações e passo a passo de ativação |
| [Telas e permissões](Telas-e-permissoes) | Status, Configuração, Histórico, Detalhe (capturas reais) |
| [Credenciais e criptografia](Credenciais-e-criptografia) | Envelope AES-256-GCM, `SPLUNK_PLUGIN_KEK`, rotação |
| [API e modelo de dados](API-e-modelo-de-dados) | Endpoints do plugin, tabelas, integração com o Splunk |
| [Operação e solução de problemas](Operacao-e-solucao-de-problemas) | Estados, erros comuns, limites do Splunk |
| [Desenvolvimento](Desenvolvimento) | Estrutura do código, testes, build, release |

## Requisitos

- Plantão365 com kernel de plugins **>= 2.1.0** (`kernelApi` `^2.1.0`); o menu **Integrações > Splunk** vem de `navGroups` do manifesto.
- Node 22 ou mais novo.
- `SPLUNK_PLUGIN_KEK` no ambiente do host. Sem ela o plugin sobe, mas a integração fica indisponível.
- No Splunk: API ID e API key **com escrita** (só admins criam) e um **usuário base** já existente.

Licença: AGPL-3.0-only. Repositório: [plantao365/splunk-on-call-plugin](https://github.com/plantao365/splunk-on-call-plugin).
