![chrome_PIS4qgcMDq](https://github.com/ThauanViana/Motiro/assets/97410682/b8856fdd-e351-40ea-af50-402c8b2a07b7)


# Classe Solicitante

### A classe solicitante armazena as informações do solicitante  

| Atores | Descrição |
| -------- | ------- |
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
| Período_cuidado | Período em que o solicitante necessita do cuidado (Horário e dia(s)) |
| Tipo_inabilidade | Tipo de inabilidade que o solicitante ou a pessoa para a qual ele está solicitando possui |
| Laudo | Laudo médico comprovando a inabilidade |
| Informações_adicionais | Informações adicionais da solicitação |
| Status_solicitação | Status da solicitação (Pagamento pendente; em andamento; concluída) |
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