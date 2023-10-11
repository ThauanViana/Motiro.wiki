## (Feito por Thauan)

|  | **CSU007 - Cuidador analisa a solicitação de serviço** |
| -------- | ------- |
| Atores | Cuidador |
| Sumário | A Motirõ notifica o cuidador de que há uma solicitação pendente para ele, e o mesmo escolhe aceitá-la ou recusá-la. |
| Pré-condições | 1. O cuidador deve estar autenticado. <br>  2. Deve existir pelo menos uma solicitação pendente.  |
| Pós-condições  | A Motirõ notifica o cliente sobre o estado da solicitação. |


---
## CSU007 - Fluxo Principal
1 - O Cuidador acessa o campo de serviços.  

2 - O Sistema informa ao cuidador todas as informações dos pedidos pendentes.
* Nome do cliente; Local; Data.
* Tipo de inabilidade e informações adicionais.

3 - O Cuidador aceita a solicitação.

4 - O Sistema notifica o cliente e remove a solicitação da lista de pendentes.

5 - Fim do caso de uso.

---
## CSU007 - Fluxo Alternativo 01 - Cuidador recusa a solicitação.
3.1 - O Cuidador recusa a solicitação.
* 3.1.1 - O Sistema notifica o cliente e remove a solicitação da lista de pendentes.
* 3.1.2 - Fim do caso de uso.

## CSU007 - Fluxo Alternativo 02 - Cuidador deseja conversar com o cliente antes de aceitar ou recusar a solicitação.
3.1 - O cuidador deseja contatar o cliente. 
* 3.1.1 - O Sistema disponibiliza um meio para o cuidador conversar com o cliente e esclarecer suas dúvidas.
* 3.1.2 - Retorna para o passo 3 do fluxo principal.
---
## CSU007 - Fluxo de Exceção - Cuidador não respondeu a solicitação dentro do tempo limite (24 horas ou até 2 horas antes da solicitação)
2.1 - O cuidador não respondeu a solicitação. 
* 2.1.1 - O Sistema notifica o cliente informando que a solicitação foi cancelada e remove ela da lista de solicitações pendentes do cuidador.
* 2.1.2 - Fim do caso de uso.



