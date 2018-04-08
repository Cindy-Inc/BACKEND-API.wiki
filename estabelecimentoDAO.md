[Home](https://github.com/Cindy-Inc/BACKEND-API/wiki)

#### **Elementos:**
***
```
    _user: ID usuário dono do estabelecimento

    name: Nome do estabelecimento

    type: Tipo de estabelecimento

    address: Endereço

    zip: CEP do estabelecimento

    state: Estado

    city: Cidade

    phone: Telefone do estabelecimento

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
    }
}
```