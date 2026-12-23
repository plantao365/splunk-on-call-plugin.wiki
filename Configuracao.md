# Configuração

Em **Integrações > Splunk > Configuração** (permissão `splunk-on-call.config:manage`). A configuração é **por equipe** (a equipe ativa). A **Visão geral** mostra a *Preparação da integração* (Conexão, Time e pessoas, Escalonamento, Modo de chamada e Revisar e ativar, mais Membros como opcional), cada uma com um link **Abrir** (ou **Resolver**) para a tela. Os **Ajustes avançados** têm padrões e não entram nessa lista.

![Visão geral](images/tela-visao-geral.png)

## Etapas

Nada precisa ser cadastrado à mão no Splunk On-Call. Todas as etapas têm a mesma barra: **Voltar**, **Sair** e **Salvar e continuar** (com a integração ativa, **Salvar e aplicar**). O menu ao lado mostra o estado de cada uma.

### 1. Conexão

Endereço da API (padrão `https://api.victorops.com`), **API ID** e **API key**. Vêm de Integrations > API no Splunk; só admins do Splunk criam, e a chave precisa de escrita. O botão ⓘ ao lado de cada campo explica como obter. Credencial nova precisa passar em **Testar conexão** antes de avançar.

![Conexão](images/tela-config-conexao.png)

| Campo | Regra |
|---|---|
| Endereço da API | Só `https`, sem credenciais embutidas e sem destino interno (localhost, IP literal, `.local`, `.internal`) |
| API ID / API key | Cifrados em repouso. A tela mostra só os 4 últimos caracteres |

### 2. Time e pessoas

Escolha o **time do Splunk** e o **usuário base** (lista dos usuários do time; salvo na hora). Em **Pessoas no Splunk** aparece quem da equipe está vinculado, com convite pendente ou sem conta, e o botão **Convidar**. Depois de a política existir, a etapa mostra também a routing key. Em **Avançado** dá para informar uma política que já existe. Veja [Política de escalonamento](Politica-de-escalonamento).

![Time e pessoas](images/tela-config-time.png)

### 3. Escalonamento

- **Escalar para o fallback após (minutos)**: tempo que a chamada toca para o plantonista antes de ir para o fallback (passo 2). De 0 a 1440, padrão 5.
- **Membros do fallback**: membros da equipe (até 20). Recebem e-mail quando a sincronização falha e são o passo 2 da policy. Com a política criada, salvar uma mudança de fallback ou de atraso reaplica a policy no Splunk; se não conseguir (por exemplo, passos que o plugin não criou), a tela avisa.
- **Fallback de plantão**: quem recebe a segunda chamada quando o fallback é o próprio plantonista do turno (próximo da lista ou gestor).

![Escalonamento](images/tela-config-escalonamento.png)

### 4. Modo de chamada

Mostra os horários do plantão da equipe (lidos de **Gestão > Escala**, sem edição aqui), o **modo de chamada**, a **rotação com as pessoas** e a prévia da semana. Antes da primeira ativação a tela sugere a **Policy única**; o modo escolhido é aplicado na ativação. Veja [Modos de chamada](Modos-de-chamada).

![Modo de chamada](images/tela-config-modo.png)

### 5. Revisar e ativar

Resumo das quatro etapas, cada uma com **Editar**. **Ativar integração** (depois de ativa, **Aplicar no Splunk**) só libera com Conexão e Time e pessoas concluídas. Ele cria ou atualiza a rotação e a política, aplica o modo de chamada, ativa a integração, liga a routing key e sincroniza, mostrando o resultado de cada item. Se a política já existe, pede confirmação antes de substituir os passos. **Desativar integração** fica na mesma barra.

![Revisar e ativar](images/tela-config-revisao.png)

![Resultado da ativação](images/tela-config-ativacao.png)

### Ajustes avançados

Fora do assistente, pelo botão no menu das etapas. Quanto da escala o plugin acompanha, com que frequência (veja [Como funciona](Como-funciona#janela-de-sincronização) e [Gatilhos de sincronização](Gatilhos-de-sincronizacao#releitura-periódica-scheduled)) e o horário da troca.

![Ajustes avançados](images/tela-config-ajustes.png)

| Campo | Padrão | Limite |
|---|---|---|
| **Janela de leitura** (dias à frente) | 14 | 1 a 365. O Splunk só agenda 90 dias à frente: o que passa disso fica pendente e é agendado sozinho quando entra na janela |
| **Tamanho do lote** (dias) | 30 | 7 a 90 |
| **Reler a escala periodicamente** / reler a cada (minutos) | ligada, 360 | 15 a 1440 |
| **Tentar de novo depois de uma falha** / nova tentativa após (minutos) | ligada, 60 | 5 a 1440 |
| **Equipe sem turnos publicados** (minutos) | 360 | 15 a 1440 |
| **Horário da troca no Splunk** | no início do plantão | até 720 minutos antes ou depois |

A nova tentativa só vale com a releitura ligada. Desligada a releitura, o alerta de sincronização parada deixa de valer para a equipe. A seção *Resumo* da tela descreve em uma frase o que a configuração faz.

## Passo a passo de ativação

1. Defina `ENCRYPTION_KEY` no servidor do Plantão365 (veja [Credenciais e criptografia](Credenciais-e-criptografia)).
2. Garanta que cada plantonista tem **o mesmo e-mail** no Plantão365 e no Splunk (verificado).
3. Percorra as etapas **Conexão**, **Time e pessoas** (convide quem falta), **Escalonamento** e **Modo de chamada**.
4. Em **Revisar e ativar**, clique em **Ativar integração** e confira o resultado de cada item.

A auditoria de `config.update` registra quais campos mudaram, nunca os valores das credenciais.
