|  | **CSU002 - Solicitar Cuidador** |
| -------- | ------- |
| Atores | Cliente/Motirõ |
| Sumário | Solicita um cuidador. |
| Pré-condições | O cliente deve estar acessando o aplicativo a partir de uma conta cadastrada. |
| Pós-condições  | O cliente tem um comprovante da solicitação. A Motirõ tem o registro da solicitação.  |


---
## CSU002 - Fluxo Principal
| Ações do Cliente | Ações da Motirõ |
| -------- | ------- |
| 1 - Solicita um cuidador. | 2 - Requisita as informações do pedido. |
| 3 - Informa os dados do pedido. | 4 - Realiza a validação dos dados. |
| | 5 - Escolhe cuidadores disponíveis que atendem os requisitos. |
| | 6 - Mostra as informações relevantes dos cuidadores escolhidos. |
| 7 - Escolhe um dos cuidadores disponíveis. | 8 - Notifica o cuidador. |
| | 9 - Registra a solicitação. |
| 10 - Recebe um comprovante da solicitação. | |
| **Fim do caso de uso.** ||


---
## CSU002 - Fluxo Alternativo
5.1 - Informações necessárias estão faltando.
* 5.1.1 - A Motirõ alerta o cliente sobre a falta de dados necessários para a validação da solicitação e para acrescentar os dados faltantes.
* 5.1.2 - Retorna ao passo 3.

5.2 - Informações necessárias inválidas.
* 5.2.1 - A Motirõ alerta o cliente sobre a invalidade nas informações disponibilizadas pelo cliente e para corrigir os dados inválidos.
* 5.2.2 - Retorna ao passo 3.

6.1 - Não existem cuidadores que atendem os requisitos.
* 6.1.1 - A Motirõ alerta o cliente sobre a falta de cuidadores que atendam os requisitos do usuário no momento e pede para reavaliar as informações do pedido.
* 6.1.2 - Retorna ao passo 3.


---
## CSU002 - Fluxo de exceção