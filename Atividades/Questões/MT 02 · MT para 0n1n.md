---
lista: "[[07 - Máquinas de Turing#Questões|Máquinas de Turing]]"
resolvida: true
---
## Questão 02 - MT para $0^n1^n$

### Enunciado

Faça uma máquina de Turing que reconheça $L = \{\, 0^n1^n \mid n \geq 0 \,\}$.

> [!success]- Resposta
>
> $M = (\{q_0, q_1, q_2, q_3, q_4\}, \{0, 1\}, \{0, 1, X, \square\}, \delta, q_0, \{q_4\})$
>
> | $\delta$ | $0$ | $1$ | $X$ | $\square$ |
> | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, X, R)$ | — | $(q_4, X, S)$ | $(q_4, \square, S)$ |
> | $q_1$ | $(q_1, 0, R)$ | $(q_1, 1, R)$ | $(q_2, X, L)$ | $(q_2, \square, L)$ |
> | $q_2$ | — | $(q_3, X, L)$ | — | — |
> | $q_3$ | $(q_3, 0, L)$ | $(q_3, 1, L)$ | $(q_0, X, R)$ | — |
> | \* $q_4$ | — | — | — | — |
