---
lista: "[[07 - Máquinas de Turing#Questões|Máquinas de Turing]]"
resolvida: true
---
## Questão 03 - MT para palíndromos

### Enunciado

Faça uma máquina de Turing que reconheça $L = \{\, ww^R \,\}$ (palíndromos). Exemplos: $10011001$, $0110110$.

> [!success]- Resposta
>
> $M = (\{q_0, q_1, q_2, q_3, q_4, q_5, q_6\}, \{0, 1\}, \{0, 1, \square\}, \delta, q_0, \{q_6\})$
>
> | $\delta$ | $0$ | $1$ | $\square$ |
> | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, \square, R)$ | $(q_2, \square, R)$ | $(q_6, \square, R)$ |
> | $q_1$ | $(q_1, 0, R)$ | $(q_1, 1, R)$ | $(q_3, \square, L)$ |
> | $q_2$ | $(q_2, 0, R)$ | $(q_2, 1, R)$ | $(q_4, \square, L)$ |
> | $q_3$ | $(q_5, \square, L)$ | — | $(q_6, \square, R)$ |
> | $q_4$ | — | $(q_5, \square, L)$ | $(q_6, \square, R)$ |
> | $q_5$ | $(q_5, 0, L)$ | $(q_5, 1, L)$ | $(q_0, \square, R)$ |
> | \* $q_6$ | — | — | — |
