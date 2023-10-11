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
| 1 - O cliente solicita um cuidador. | 2 - A Motirõ requisita as informações do pedido. |
| 3 - O cliente informa os dados do pedido. | 4 - A Motirõ realiza a validação dos dados. |
| | 5 - A Motirõ escolhe cuidadores disponíveis que atendem os requisitos. |
| | 6 - A Motirõ mostra as informações relevantes dos cuidadores escolhidos. |
| 7 - O cliente escolhe um dos cuidadores disponíveis. | 8 - A Motirõ notifica o cuidador. |
| | 9 - A Motirõ registra a solicitação. |
| 10 - O cliente recebe um comprovante da solicitação. | |
| **Fim do caso de uso.** ||


---
## CSU002 - Fluxo Alternativo
5.1 - Informações necessárias estão faltando.
* 5.1.1 - A Motirõ alerta o cliente sobre a falta de dados necessários para a validação da solicitação e para acrescentar os dados faltantes.
* * 5.1.1.1 - Retorna ao passo 3.

5.2 - Informações necessárias inválidas.
* 5.2.1 - A Motirõ alerta o cliente sobre a invalidade nas informações disponibilizadas pelo cliente e para corrigir os dados inválidos.
* * 5.2.1.1 - Retorna ao passo 3.

6.1 - Não existem cuidadores que atendem os requisitos.
* 6.1.1 - A Motirõ alerta o cliente sobre a falta de cuidadores que atendam os requisitos do usuário no momento e pede para reavaliar as informações do pedido.
* * 6.1.1.1 - Retorna ao passo 3.


---
## CSU002 - Fluxo de exceção