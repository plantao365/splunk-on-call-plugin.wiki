# Credenciais e criptografia

![Criptografia](images/07-criptografia.png)

API ID, API key e routing key são cifradas em repouso com **AES-256-GCM em envelope**, pela criptografia do core (`ctx.crypto`, kernel 2.6):

- Cada valor ganha uma **DEK** aleatória, cifrada pela **KEK** (chave mestra do Plantão365).
- A **AAD** `teamId|campo|versão da KEK` amarra o blob à equipe e ao campo: copiar o blob para outra linha ou coluna falha na verificação da tag.
- Formato: `v1.<versão da KEK>.<DEK cifrada>.<valor cifrado>`, em base64url.
- A API nunca devolve o valor; a tela mostra só os últimos 4 caracteres (colunas `*_hint`, para não decifrar só para exibir).

O administrador precisa autorizar os acessos `crypto:encrypt` e `crypto:decrypt` na instalação (tela **Plugins**); sem eles o plugin não sobe. O plugin **não tem chave própria**: a chave é a env `ENCRYPTION_KEY` do servidor do Plantão365, compartilhada com os demais plugins. A `SPLUNK_PLUGIN_KEK` foi removida na 2.0.

## Gerar e guardar a chave

Feito na implantação do Plantão365 (veja *Criptografia de segredos* na wiki do core):

```sh
echo "1:$(openssl rand -base64 32)"
```

Guarde como secret do ambiente em `ENCRYPTION_KEY`, **nunca no repositório**.

## Rotação

Acrescente uma versão maior: `1:<antiga>,2:<nova>`. Novos valores usam a maior versão; os antigos continuam legíveis até serem regravados. Remova a versão antiga só depois de regravar tudo.

## Migração da 1.x para a 2.0

A 2.0 exige o Plantão365 com kernel `^2.6.0`. A versão que passa a pedir os acessos `crypto:encrypt` e `crypto:decrypt` exige kernel `^2.7.0`.

1. Atualize o Plantão365 para uma versão com `ctx.crypto`.
2. Defina `ENCRYPTION_KEY` com **o mesmo valor** que `SPLUNK_PLUGIN_KEK` tinha. O formato do blob e a AAD não mudaram: as credenciais gravadas continuam legíveis, sem regravar.
3. Instale a 2.0 e remova `SPLUNK_PLUGIN_KEK` do ambiente.

Com uma chave nova em vez da antiga, as credenciais gravadas deixam de abrir: informe API ID e API key de novo em cada equipe.

## Sem a chave

O plugin sobe, mas registra aviso, a integração fica indisponível (503 `encryption_unavailable`) e os jobs de sincronização e de virada de horário e os handlers de evento nem são registrados. O job de avisos por e-mail continua rodando, pois não depende das credenciais.
