![diagrama3](https://github.com/ThauanViana/Motiro/assets/97410682/c43cc024-83f5-457d-89a7-74dda24bb47d)




# Classe Solicitante

### A classe solicitante armazena as informações do solicitante  

| Atores | Descrição |
| -------- | ------- |
| ID_solicitante | ID único do solicitante |
| Nome | Nome completo do solicitante |
| E-mail | E-mail do solicitante |
| Telefone | Telefone do solicitante |
---
# Classe Solicitação_Cuidado

### A classe solicitação_cuidado armazena as informações referentes a cada solicitação  

| Atores | Descrição |
| -------- | ------- |
| ID_solicitação| ID único da solicitação |
| Endereço | Endereço do solicitante |
| Período_cuidado | Período em que o solicitante necessita do cuidado (Dia(s) e horário) |
| Tipo_inabilidade | Tipo de inabilidade que o solicitante ou a pessoa para a qual ele está solicitando possui |
| Laudo | Laudo médico comprovando a inabilidade |
| Informações_adicionais | Informações adicionais da solicitação |
| Status_solicitação | Status da solicitação (Pagamento pendente; em andamento; concluída) |
| Avaliação_serviço | O solicitante avalia o cuidador ao final do serviço. |
---
# Classe Pagamento

### A classe pagamento armazena as informações de cada pagamento 

| Atores | Descrição |
| -------- | ------- |
| ID_pagamento | ID único do pagamento |
| Tipo_pagamento | Método de pagamento |
| Valor | Valor a ser pago |
---
# Classe Cuidador

### A classe cuidador armazena as informações do cuidador

| Atores | Descrição |
| -------- | ------- |
| ID_cuidador | ID único do cuidador |
| Nome | Nome completo do cuidador |
| Endereço | Endereço do cuidador |
| CPF | CPF do cuidador |
| Telefone | Telefone do cuidador |
---
# Classe Agenda_cuidador

### A classe agenda_cuidador armazena os dias em que o cuidador pretende oferecer seus cuidados.

| Atores | Descrição |
| -------- | ------- |
| ID_agenda | ID único da agenda |
| Dias_disponivel | Dias em que o cuidador estará disponível para oferecer seus serviços.|
---
# Classe Pedido_Afiliação

### A classe pedido_afiliação armazena as informações do processo de afiliação do cuidador à plataforma.

| Atores | Descrição |
| -------- | ------- |
| ID_pedido | ID único do pedido de afiliação |
| Status | Status do pedido. (Concluído; Em andamento; Recusado) |
---
# Classe Avaliador

### A classe avaliador armazena as informações da pessoa que avalia os pedidos de afiliação.

| Atores | Descrição |
| -------- | ------- |
| ID_avaliador | ID único do avaliador |
| Nome | Nome Completo do avaliador. |

