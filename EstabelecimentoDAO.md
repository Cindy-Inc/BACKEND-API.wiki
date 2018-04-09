[Home](https://github.com/Cindy-Inc/BACKEND-API/wiki)

#### **Elementos:**
***
```
    _user: ID usuário dono do estabelecimento

    name: Nome do estabelecimento

    type: Tipo de estabelecimento

    address: Endereço

    complement: Complemento do endereço (Opcional)

    zip: CEP do estabelecimento

    state: Estado

    city: Cidade

    phone: Telefone do estabelecimento

    cnpj: CNPJ do estabelecimento 

```
#### **JSON:**

***
```json
{
    "_user": {
        "type": "Schema.ObjectId",
        "required": true
    },
    "name": {
        "type": "String",
        "required": true
    },
    "type": {
        "type": "String",
        "required": true
    },
    "address": {
        "type": "String",
        "required": true
    },
    "complement": {
        "type": "String",
        "required": false
    },
    "zip": {
        "type": "String",
        "required": true
    },
    "state": {
        "type": "String",
        "required": true
    },
    "city": {
        "type": "String",
        "required": true
    },
    "phone": {
        "type": "String",
        "required": true,
        "minlength": 8
    },
    "cnpj": {
        "type": "String",
        "required": true
    }
}
```