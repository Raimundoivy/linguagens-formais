---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 0.5
---
## Questão 03c - MT para $a^nb^mc^{nm}$

### Enunciado

$L = \{\, a^nb^mc^{nm} \mid n, m \geq 1 \,\}$ exige multiplicação ou contagem cruzada de blocos, algo que a fita da máquina de Turing consegue fazer. Desenvolva uma máquina de Turing para esta linguagem.

> [!success]- Resposta
>
> ![MT de aⁿbᵐcⁿᵐ](../Figuras/q3c-mt-anbmcnm.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, \ldots, q_9\}$
> - $\Sigma = \{a, b, c\}$
> - $\Gamma = \{a, b, c, X, Y, Z, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_9\}$
>
> | $\delta$ | $a$ | $b$ | $c$ | $X$ | $Y$ | $Z$ | $\square$ |
> | --- | --- | --- | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, X, R)$ | — | — | — | — | — | — |
> | $q_1$ | $(q_1, a, R)$ | $(q_2, Y, R)$ | — | — | — | — | — |
> | $q_2$ | — | $(q_2, b, R)$ | $(q_3, Z, L)$ | — | — | $(q_2, Z, R)$ | — |
> | $q_3$ | — | $(q_3, b, L)$ | — | — | $(q_4, Y, R)$ | $(q_3, Z, L)$ | — |
> | $q_4$ | — | $(q_2, Y, R)$ | — | — | — | $(q_5, Z, L)$ | — |
> | $q_5$ | $(q_5, a, L)$ | — | — | $(q_6, X, R)$ | $(q_5, b, L)$ | — | — |
> | $q_6$ | $(q_1, X, R)$ | $(q_7, b, R)$ | — | — | — | — | — |
> | $q_7$ | — | $(q_7, b, R)$ | — | — | — | $(q_8, Z, R)$ | — |
> | $q_8$ | — | — | — | — | — | $(q_8, Z, R)$ | $(q_9, \square, L)$ |
> | \* $q_9$ | — | — | — | — | — | — | — |
