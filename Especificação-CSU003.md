|  | **CSU003 - Realizar pagamento** |
| -------- | ------- |
| Atores | Cliente/Motirõ |
| Sumário | Realiza o pagamento de uma solicitação. |
| Pré-condições | O cliente deve estar acessando o aplicativo a partir de uma conta cadastrada e ter uma solicitação aceita pelo cuidador escolhido num dado limite de tempo. |
| Pós-condições  | O cliente tem um comprovante do pagamento da solicitação. A Motirõ tem o registro do pagamento da solicitação. |


---
## CSU003 - Fluxo Principal
| Ações do Cliente | Ações da Motirõ |
| -------- | ------- |
| | 1 - Notifica o cliente sobre a solicitação ter sido aceita pelo cuidador. |
| | 2 - Solicita o pagamento da solicitação do cliente. |
| 3 - Realiza o pagamento. | 4 - Pede a confirmação da realização do pagamento. |
| 5 - O sistema confirma a realização do pagamento. | 6 - Verifica o pagamento. |
| | 7 - Registra o pagamento. |
| 8 - Recebe o comprovante do pagamento. | **Fim do caso de uso.**|


---
## CSU003 - Fluxo Alternativo
6.1 - Cliente cancela confirmação do pagamento.
* 6.1.1 - Notifica o cliente que o pagamento não foi efetuado.
* 6.1.2 - Volta ao passo 2.

7.1 - Pagamento não realizado por erro no processo de transação
* 7.1.1 - Notifica o cliente da não efetuação do pagamento por algum problema.
* 7.1.2 - Informa a natureza do problema (conexão, informações de pagamento inválidas, etc) e possíveis formas de o corrigir.
* 7.1.3 - Retorna ao passo 2.


---
## CSU003 - Fluxo de exceção
4.1 - Pagamento não realizado até o tempo limite.
* 4.1.1 - A solicitação referente ao pagamento é cancelada. Notifica ao cliente e ao cuidador que a solicitação foi cancelada.

4.2 - Cliente cancela o pagamento.
* 4.2.1 - A solicitação referente ao pagamento é cancelada. Notifica ao cliente e ao cuidador que a solicitação foi cancelada.

6.2 - Confirmação do pagamento não realizada até o tempo limite.
* 6.2.1 - A solicitação referente ao pagamento é cancelada. Notifica ao cliente e ao cuidador que a solicitação foi cancelada.