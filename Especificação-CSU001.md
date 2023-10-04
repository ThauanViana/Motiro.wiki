|  | **CSU001 - Realizar Cadastro** |
| -------- | ------- |
| Atores | Cliente/Motirõ  |
| Sumário | Realizar o cadastro no sistema    |
| Pré-condições | A Motirõ exibe a página de cadastro requisitando as informações pessoais através das caixas de texto     |
| Pós-condições  | A Motirõ armazena as informações do usuário, e libera o acesso à plataforma  |


---
## CSU001 - Fluxo Principal
| Ações do Cliente | Ações da Motirõ |
| -------- | ------- |
| 1 - O cliente acessa o sistema | 2 - A Motirõ requisita as informações pessoais. |
| 3 - O cliente informa os dados | 4 - A Motirõ realiza a validação dos dados. |
| | 5 - A Motirõ armazena as informações. |
| 6 - O cliente tem acesso ao sistema liberado.  |  |


---
## CSU001 - Fluxo Alternativo
| Ações do Cliente | Ações da Motirõ |
| -------- | ------- |
|  | 4.1 - Os dados foram inseridos incorretamente. |
|  | 4.1.2 - A Motirõ informa quais dados foram inseridos incorretamente. |
| | 4.1.3 - Retorna passo 3 do fluxo principal |
---
## CSU001 - Fluxo Alternativo
| Ações do Cliente | Ações da Motirõ |
| -------- | ------- |
| 3.1 - O cliente não finaliza o preenchimento de todos dados requisitados. |  |
|  | 3.1.2 - A Motirõ informa quais dados estão faltando. |
| | 4.1.3 - Retorna passo 3 do fluxo principal |
