# Membros

Aba **Membros** (permissão `splunk-on-call.config:manage`). Mostra cada membro da equipe e a situação dele no Splunk, sempre pelo **e-mail**.

![Membros](images/tela-membros.png)

| Situação | Significado | Ação |
|---|---|---|
| Vinculado: `usuario` | Tem conta verificada e está no time do Splunk | Nenhuma |
| Fora do time | Tem conta, mas não está no time do Splunk | **Adicionar ao time** |
| Convite pendente | A conta existe, mas o convite ainda não foi aceito | Aguardar o aceite no Splunk |
| Não encontrado | Não há conta com esse e-mail | **Convidar** |

- **Convidar** cria o usuário no Splunk (`POST /api-public/v1/user`; o Splunk envia o convite; o username vem do e-mail) e o adiciona ao time (`POST /api-public/v1/team/{team}/members`). Quem já tem conta só é adicionado ao time.
- **Convidar pendentes** (botão no topo, só aparece com mais de um membro por resolver) convida quem está *Não encontrado* e adiciona ao time quem está *Fora do time*, um por vez.
- A tela tem busca por nome, e-mail ou usuário, filtro por situação e paginação.
- A lista faz uma consulta ao Splunk por membro (limite de 2 por segundo); usuários verificados ficam em cache por 5 minutos.

## Quem entra nas chamadas

A chamada do Splunk só vai para quem segue as regras do core: convite aceito (pendente só com a opção de incluir pendentes), participa do rodízio e já ingressou (`joined_at`). Quem não tem conta no Splunk fica de fora e é registrado no log.
