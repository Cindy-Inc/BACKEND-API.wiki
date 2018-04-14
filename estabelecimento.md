[Home](https://github.com/Cindy-Inc/BACKEND-API/wiki)

**Salvar novo [Estabelecimento](https://github.com/Cindy-Inc/BACKEND-API/wiki/EstabelecimentoDAO)**

URI:
```
/api/estabelecimento
```

HTTP Method:
```
POST
```

Params:

Nome | Descrição
------------ | -------------
input<br>`object` | Objeto que inclui o `text`.
context<br>`object` | Objeto com informações do contexto para o Conversation. Para manter uma conversa inclua o `context` da resposta anterior.

_Input Object_

Nome | Descrição
------------ | -------------
text<br>`string` | String com o input do usuário, limite máximo 2048 caracteres.

Exemplo de Resposta:
```json
{
  "intents" : [ {
    "intent" : "hello",
    "confidence" : 0.8742280006408691
  } ],
  "entities" : [ ],
  "input" : {
    "text" : "Hello"
  },
  "output" : {
    "text" : [ "Hi! What can I do for you?" ],
    "nodes_visited" : [ "node_2_1501875253968" ],
    "log_messages" : [ ]
  },
  "context" : {
    "conversation_id" : "59aebcf9-3df2-4f85-8632-cf8e4c760260",
    "system" : {
      "dialog_stack" : [ {
        "dialog_node" : "root"
      } ],
      "dialog_turn_counter" : 1,
      "dialog_request_counter" : 1,
      "_node_output_map" : {
        "node_2_1501875253968" : [ 0 ]
      },
      "branch_exited" : true,
      "branch_exited_reason" : "completed"
    }
  }
}
```


