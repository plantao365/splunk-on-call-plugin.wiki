# Configuração

Em **Splunk > Configurar** (permissão `splunk-on-call.config:manage`, por equipe). A configuração é **por equipe**. Capturas da tela em [Telas e permissões](Telas-e-permissoes).

![Tela de configuração](images/tela-configuracao.png)

| Campo | Regra |
|---|---|
| Endereço da API | Padrão `https://api.victorops.com`. Só `https`, sem credenciais embutidas e sem destino interno |
| API ID / API key | Cifrados em repouso. A chave precisa de escrita. A tela mostra só os 4 últimos caracteres |
| Routing key | Também cifrada |
| Política (slug) | Até 100 caracteres. Pode ser criada pelo plugin |
| Usuário base | Até 100 caracteres. Usuário já existente no Splunk (ex.: `plantao365-base`) |
| Deslocamento da troca | -720 a +720 minutos; 0 = no início do plantão |
| Fallback | Membros da equipe (só membros dela) |
| Atraso do fallback | 0 a 1440 minutos (padrão 5) |
| Ativa | Para ativar: endereço, política, usuário base e credenciais precisam estar preenchidos |

## Passo a passo

1. Defina `SPLUNK_PLUGIN_KEK` no host (veja [Credenciais e criptografia](Credenciais-e-criptografia)).
2. No Splunk, crie um usuário base e uma API key com escrita.
3. Em **Configurar**: endereço, API ID, API key, usuário base. Salve.
4. Em **Política no Splunk**: crie a policy num time do Splunk (ou informe um slug existente).
5. Escolha o deslocamento da troca e os membros de fallback; aplique a policy de novo se houver fallback.
6. Marque **Ativa** e salve.
7. Em **Status**, use **Testar conexão** e depois **Sincronizar agora**.
8. Garanta que cada plantonista tem **o mesmo e-mail** no Plantão365 e no Splunk (verificado).

A auditoria de `config.update` registra quais campos mudaram, nunca os valores das credenciais.
