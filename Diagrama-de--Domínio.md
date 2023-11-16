![diagrama3](https://github.com/ThauanViana/Motiro/assets/97410682/c43cc024-83f5-457d-89a7-74dda24bb47d)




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
| Número_solicitação | Número único da solicitação. |
| Endereço | Endereço do solicitante |
| Período_cuidado | Período em que o solicitante necessita do cuidado (Dia(s) e horário) |
| Tipo_inabilidade | Tipo de inabilidade que o solicitante ou a pessoa para a qual ele está solicitando possui |
| Laudo | Laudo médico comprovando a inabilidade |
| Informações_adicionais | Informações adicionais da solicitação |
| Status_solicitação | Status da solicitação (Pagamento pendente; em andamento; concluída) |
| Avaliação_serviço | O solicitante avalia o cuidador ao final do serviço |
---
# Classe Pagamento

### A classe pagamento armazena as informações de cada pagamento 

| Atores | Descrição |
| -------- | ------- |
| Número_transação | Número único da transação |
| Tipo_pagamento | Método de pagamento |
| Valor | Valor a ser pago |
---
# Classe Cartão de Crédito

### A classe cartão de crédito armazena as informações do cartão de crédito do solicitante.

| Atores | Descrição |
| -------- | ------- |
| Número do Cartão | Número do cartão de crédito |
| CVV | Valor de verificação do cartão de crédito |
| Data de vencimento | Data de vencimento do cartão |
---
# Classe PIX

### A classe PIX armazena as informações do método de pagamento PIX do solicitante.

| Atores | Descrição |
| -------- | ------- |
| Código PIX | Chave PIX do solicitante |
---
# Classe Conta Bancária

### A classe conta bancária representa as informações bancárias do cuidador.

| Atores | Descrição |
| -------- | ------- |
| Número da Conta | Número da conta bancária do cuidador |
| Agência | Número da agência bancária do cuidador |
---
# Classe Cuidador

### A classe cuidador armazena as informações do cuidador

| Atores | Descrição |
| -------- | ------- |
| Nome | Nome completo do cuidador |
| Endereço | Endereço do cuidador |
| CPF | CPF do cuidador |
| Telefone | Telefone do cuidador |
| RG | Número de RG do cuidador |
---
# Classe Agenda_cuidador

### A classe agenda_cuidador armazena os dias em que o cuidador pretende oferecer seus cuidados.

| Atores | Descrição |
| -------- | ------- |
| Dias_disponivel | Dias em que o cuidador estará disponível para oferecer seus serviços |
---
# Classe Pedido_Afiliação

### A classe pedido_afiliação armazena as informações do processo de afiliação do cuidador à plataforma.

| Atores | Descrição |
| -------- | ------- |
| Número do pedido | Número único do pedido de afiliação |
| Status | Status do pedido. (Concluído; Em andamento; Recusado) |
---
# Classe Avaliador

### A classe avaliador armazena as informações da pessoa que avalia os pedidos de afiliação.

| Atores | Descrição |
| -------- | ------- |
| Nome | Nome completo do avaliador |
| Funcional | Número de identificação do avaliador na empresa |
| E-mail | E-mail do avaliador |

