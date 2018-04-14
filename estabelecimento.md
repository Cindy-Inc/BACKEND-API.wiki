[Home](https://github.com/Cindy-Inc/BACKEND-API/wiki)

**Salvar novo [Estabelecimento](https://github.com/Cindy-Inc/BACKEND-API/wiki/EstabelecimentoDAO)**

> URI:
```
/api/estabelecimento
```

> HTTP Method:
```
POST
```

> Params:

Nome | Descrição
------------ | -------------
_user<br>`ObjectID`<br>`required` | ID usuário dono do estabelecimento.
nome<br>`string`<br>`required` | String com nome do estabelecimento.
type<br>`string`<br>`required` | String com tipo de estabelecimento.
address<br>`string`<br>`required` | String com endereço.
complement<br>`string` | String com complemento do endereço.
zip<br>`string`<br>`required` | String com CEP do estabelecimento.
state<br>`string`<br>`required` | String com a sigla do estado.
city<br>`string`<br>`required` | String com a cidade.
phone<br>`string`<br>`required` | String com telefone do estabelecimento.
cnpj<br>`string`<br>`required` | String com CNPJ do estabelecimento.

Exemplo de Resposta:

_status 200 OK_

```json
{
 "_id": "64873e3dd3ojiomdew321",
 "nome": "Cindy Inc."
}
```


