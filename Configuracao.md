# Configuração

Em **Integrações > Splunk > Configuração** (permissão `splunk-on-call.config:manage`). A configuração é **por equipe** (a equipe ativa). A **Visão geral** mostra a *Preparação da integração* (Conexão, Time e política, Rotação, Escalonamento e Ativação, mais Membros como opcional), cada uma com um link **Abrir** (ou **Resolver**) para a tela. A etapa **Sincronização** tem padrões e não entra nessa lista.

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
| Integração ativa | Só ativa com endereço, política, usuário base, API ID e API key definidos |

### 2. Time e política

Escolha o **time do Splunk** e o **usuário base** (lista dos usuários do time; salvo na hora) e crie a política. Veja [Política de escalonamento](Politica-de-escalonamento).

### 3. Rotação

Mostra os horários do plantão da equipe (lidos de **Gestão > Escala**, sem edição aqui), avisa se a rotation do Splunk ficou desatualizada, e traz o **modo de chamada** e a **rotação com as pessoas**. Veja [Modos de chamada](Modos-de-chamada).

![Rotação](images/tela-config-rotacao.png)

### 4. Sincronização

Quanto da escala o plugin acompanha e com que frequência (parâmetros por equipe; veja [Como funciona](Como-funciona#janela-de-sincronização) e [Gatilhos de sincronização](Gatilhos-de-sincronizacao#releitura-periódica-scheduled)).

![Sincronização](images/tela-config-sincronizacao.png)

| Campo | Padrão | Limite |
|---|---|---|
| **Janela de leitura** (dias à frente) | 14 | 1 a 365. O Splunk só agenda 90 dias à frente: o que passa disso fica pendente e é agendado sozinho quando entra na janela |
| **Tamanho do lote** (dias) | 30 | 7 a 90 |
| **Reler a escala periodicamente** / reler a cada (minutos) | ligada, 360 | 15 a 1440 |
| **Tentar de novo depois de uma falha** / nova tentativa após (minutos) | ligada, 60 | 5 a 1440 |
| **Equipe sem turnos publicados** (minutos) | 360 | 15 a 1440 |

A nova tentativa só vale com a releitura ligada. Desligada a releitura, o alerta de sincronização parada deixa de valer para a equipe. A seção *Resumo* da tela descreve em uma frase o que a configuração faz.

### 5. Escalonamento

- **Escalar para o fallback após (minutos)**: tempo que a chamada toca para o plantonista antes de ir para o fallback (passo 2). De 0 a 1440, padrão 5.
- **Membros do fallback**: membros da equipe (só da equipe, até 20). Recebem e-mail quando a sincronização falha e são o passo 2 da policy. Ao salvar uma mudança de fallback ou de atraso, o plugin reaplica a policy no Splunk; se não conseguir (por exemplo, passos que o plugin não criou), a tela avisa que a política não foi reaplicada.
- **Avançado: horário da troca no Splunk**: deslocamento de -720 a +720 minutos.

![Escalonamento](images/tela-config-escalonamento.png)

## Passo a passo de ativação

1. Defina `ENCRYPTION_KEY` no servidor do Plantão365 (veja [Credenciais e criptografia](Credenciais-e-criptografia)).
2. Em **Conexão**: endereço, API ID e API key. Salve e teste.
3. Em **Time e política**: escolha o time e o usuário base, e **Criar política no Splunk**.
4. Em **Sincronização**: janela, lotes e frequência (os padrões servem). Salve.
5. Em **Escalonamento**: atraso e membros do fallback. Salve.
6. Em **Conexão**, marque **Integração ativa** e salve.
7. Em **Membros**, convide quem ainda não tem conta no Splunk (veja [Membros](Membros)).
8. Na **Visão geral**, use **Testar conexão** e depois **Sincronizar agora**.
9. Garanta que cada plantonista tem **o mesmo e-mail** no Plantão365 e no Splunk (verificado).

A auditoria de `config.update` registra quais campos mudaram, nunca os valores das credenciais.
