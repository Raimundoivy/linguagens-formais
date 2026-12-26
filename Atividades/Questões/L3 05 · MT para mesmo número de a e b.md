---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 1
---
## Questão 05 - MT para mesmo número de $a$ e $b$

### Enunciado

Crie uma máquina de Turing para reconhecer palavras com o mesmo número de $a$'s e $b$'s. Exemplos de palavras: $abab$, $abbaab$, $baab$, $bbabaa$.

> [!success]- Resposta
>
> ![MT de mesmo número de a e b](../Figuras/q5-mt-mesmo-numero-ab.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{a, b, X, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_4\}$
>
> | $\delta$ | $a$ | $b$ | $X$ | $\square$ |
> | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, X, R)$ | $(q_2, X, R)$ | $(q_0, X, R)$ | $(q_4, \square, R)$ |
> | $q_1$ | $(q_1, a, R)$ | $(q_3, X, L)$ | $(q_1, X, R)$ | — |
> | $q_2$ | $(q_3, X, L)$ | $(q_2, b, R)$ | $(q_2, X, R)$ | — |
> | $q_3$ | $(q_3, a, L)$ | $(q_3, b, L)$ | $(q_3, X, L)$ | $(q_0, \square, R)$ |
> | \* $q_4$ | — | — | — | — |
