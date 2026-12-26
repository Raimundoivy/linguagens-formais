---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 0.5
---
## Questão 03b - MT para $ww$

### Enunciado

$L = \{\, ww \mid w \in (a + b)^* \,\}$ exige verificar se a segunda metade da cadeia é idêntica à primeira na mesma ordem. A pilha inverte a ordem ao desempilhar (LIFO), o que serve para palíndromos ($ww^R$), mas não para repetição direta, pois não consegue identificar onde começa a segunda metade da cadeia. Desenvolva uma máquina de Turing para esta linguagem.

> [!success]- Resposta
>
> ![MT de ww](../Figuras/q3b-mt-ww.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, \ldots, q_9\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{a, b, A, B, C, D, X, Y, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_9\}$
>
> | $\delta$ | $a$ | $b$ | $A$ | $B$ | $C$ | $D$ | $X$ | $Y$ | $\square$ |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, A, R)$ | $(q_1, B, R)$ | — | — | $(q_4, C, L)$ | $(q_4, D, L)$ | — | — | $(q_4, \square, L)$ |
> | $q_1$ | $(q_1, a, R)$ | $(q_1, b, R)$ | — | — | $(q_2, C, L)$ | $(q_2, D, L)$ | — | — | $(q_2, \square, L)$ |
> | $q_2$ | $(q_3, C, L)$ | $(q_3, D, L)$ | — | — | — | — | — | — | — |
> | $q_3$ | $(q_3, a, L)$ | $(q_3, b, L)$ | $(q_0, A, R)$ | $(q_0, B, R)$ | — | — | — | — | — |
> | $q_4$ | — | — | $(q_4, A, L)$ | $(q_4, B, L)$ | — | — | — | — | $(q_5, \square, R)$ |
> | $q_5$ | — | — | $(q_6, X, R)$ | $(q_7, X, R)$ | — | — | — | $(q_9, Y, R)$ | $(q_9, \square, R)$ |
> | $q_6$ | — | — | $(q_6, A, R)$ | $(q_6, B, R)$ | $(q_8, Y, L)$ | — | — | $(q_6, Y, R)$ | — |
> | $q_7$ | — | — | $(q_7, A, R)$ | $(q_7, B, R)$ | — | $(q_8, Y, L)$ | — | $(q_7, Y, R)$ | — |
> | $q_8$ | — | — | $(q_8, A, L)$ | $(q_8, B, L)$ | — | — | $(q_5, X, R)$ | $(q_8, Y, L)$ | — |
> | \* $q_9$ | — | — | — | — | — | — | — | — | — |
