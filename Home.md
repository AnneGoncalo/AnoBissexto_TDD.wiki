# Plano de Testes
Caso de uso: EhBissexto

## Classes de Equivalência
| Entradas      | Condições                         | Classes Válidas                    | Classes Inválidas     |
| ------------- | --------------------------------- | ---------------------------------- | --------------------- |
| ano (int)     | ano é positivo                    | (1) ano >= 0                       | (4) ano < 0           |
|               | ano divisível por 4 e não por 100 | (2) ano % 4 == 0 && ano % 100 != 0 | (5) ano % 4 != 0      |
|               | ano divisível por 400             | (3) ano % 400 == 0                 | (6) ano % 4 == 0 && ano % 100 == 0 && ano % 400 != 0         |

## Casos de Testes
| N  | Classes  | ano       | Saída Esperada |
|--- | -------- | --------- | -------------- |
| 1  | 1 e 2    | 1732      | True           |
| 2  | 5        | 2011      | False          |
| 3  | 6        | 200       | False          |
| 4  | 1 e 3    | 1600      | True           |
| 5  | 4        | -1        | Exception      |

