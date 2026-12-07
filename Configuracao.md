# Configuração

Em **Integrações > Splunk > Configuração** (permissão `splunk-on-call.config:manage`). A configuração é **por equipe** (a equipe ativa). A **Visão geral** mostra a *Preparação da integração*, com as etapas na ordem abaixo e um link **Abrir** para a tela de cada uma.

![Visão geral](images/tela-visao-geral.png)

## Etapas

Nada precisa ser cadastrado à mão no Splunk On-Call. Em ordem:

### 1. Conexão

Endereço da API (padrão `https://api.victorops.com`), **API ID** e **API key**. Vêm de Integrations > API no Splunk; só admins do Splunk criam, e a chave precisa de escrita. O botão ⓘ ao lado de cada campo explica como obter. **Testar conexão** confere as credenciais e lista os times.

![Conexão](images/tela-config-conexao.png)

| Campo | Regra |
|---|---|
| Endereço da API | Só `https`, sem credenciais embutidas e sem destino interno (localhost, IP literal, `.local`, `.internal`) |
| API ID / API key | Cifrados em repouso. A tela mostra só os 4 últimos caracteres |
| Integração ativa | Só ativa com política e usuário base definidos |

### 2. Time e política

Escolha o **time do Splunk** e o **usuário base** (lista dos usuários do time; salvo na hora) e crie a política. Veja [Política de escalonamento](Politica-de-escalonamento).

### 3. Rotação

Mostra os horários do plantão da equipe (lidos de **Gestão > Escala**, sem edição aqui), avisa se a rotation do Splunk ficou desatualizada, e traz o **modo de chamada** e a **rotação com as pessoas**. Veja [Modos de chamada](Modos-de-chamada).

![Rotação](images/tela-config-rotacao.png)

### 4. Escalonamento

- **Janela de sincronização**: dias à frente que o plugin lê e agenda (padrão 14, de 1 a 90).
- **Escalar para o fallback após (minutos)**: tempo que a chamada toca para o plantonista antes de ir para o fallback (passo 2). De 0 a 1440, padrão 5.
- **Membros do fallback**: membros da equipe (só da equipe). Recebem e-mail quando a sincronização falha e são o passo 2 da policy.
- **Avançado: horário da troca no Splunk**: deslocamento de -720 a +720 minutos.

![Escalonamento](images/tela-config-escalonamento.png)

## Passo a passo de ativação

1. Defina `SPLUNK_PLUGIN_KEK` no host (veja [Credenciais e criptografia](Credenciais-e-criptografia)).
2. Em **Conexão**: endereço, API ID e API key. Salve e teste.
3. Em **Time e política**: escolha o time e o usuário base, e **Criar política no Splunk**.
4. Em **Escalonamento**: janela, atraso e membros do fallback. Salve.
5. Em **Conexão**, marque **Integração ativa** e salve.
6. Em **Membros**, convide quem ainda não tem conta no Splunk (veja [Membros](Membros)).
7. Na **Visão geral**, use **Testar conexão** e depois **Sincronizar agora**.
8. Garanta que cada plantonista tem **o mesmo e-mail** no Plantão365 e no Splunk (verificado).

A auditoria de `config.update` registra quais campos mudaram, nunca os valores das credenciais.
