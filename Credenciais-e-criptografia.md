# Credenciais e criptografia

![Criptografia](images/07-criptografia.png)

API ID, API key e routing key são cifradas em repouso com **AES-256-GCM em envelope**:

- Cada valor ganha uma **DEK** aleatória, cifrada pela **KEK** (chave mestra do host).
- A **AAD** `teamId|campo|versão da KEK` amarra o blob à equipe e ao campo: copiar o blob para outra linha ou coluna falha na verificação da tag.
- Formato: `v1.<versão da KEK>.<DEK cifrada>.<valor cifrado>`, em base64url.
- A API nunca devolve o valor; a tela mostra só os últimos 4 caracteres (colunas `*_hint`, para não decifrar só para exibir).

## Gerar a chave

```sh
node -e "console.log('1:' + require('crypto').randomBytes(32).toString('base64'))"
```

Guarde como secret do host em `SPLUNK_PLUGIN_KEK`, **nunca no repositório**.

## Rotação

Acrescente uma versão maior: `1:<antiga>,2:<nova>`. Novos valores usam a maior versão; os antigos continuam legíveis até serem regravados. Remova a versão antiga só depois de regravar tudo.

## Sem a chave

O plugin sobe, mas registra aviso, a integração fica indisponível (503 `encryption_unavailable`) e os jobs de sincronização e de virada de horário e os handlers de evento nem são registrados. O job de avisos por e-mail continua rodando, pois não depende das credenciais.
