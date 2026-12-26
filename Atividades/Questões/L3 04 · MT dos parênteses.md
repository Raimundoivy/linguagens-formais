---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 1
---
## Questão 04 - MT dos parênteses

### Enunciado

Construa uma máquina de Turing que decida se uma sequência de parênteses é bem formada. Exemplos de sequências bem formadas: $()$, $(())$, $((()))$. Mesmo se a sequência não for bem formada, crie um estado final que aceite a palavra, mas que limpe a palavra da fita e escreva na fita:

- $0$ se a sequência for mal formada;
- $1$ se a sequência for bem formada.

> [!success]- Resposta
>
> ![MT dos parênteses](../Figuras/q4-mt-parenteses.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, \ldots, q_7\}$
> - $\Sigma = \{(, )\}$
> - $\Gamma = \{(, ), X, 0, 1, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_7\}$
>
> | $\delta$ | $($ | $)$ | $X$ | $\square$ |
> | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_0, (, R)$ | $(q_1, X, L)$ | $(q_0, X, R)$ | $(q_2, \square, L)$ |
> | $q_1$ | $(q_0, X, R)$ | — | $(q_1, X, L)$ | $(q_5, \square, R)$ |
> | $q_2$ | $(q_5, (, R)$ | — | $(q_2, X, L)$ | $(q_3, \square, R)$ |
> | $q_3$ | — | — | $(q_3, X, R)$ | $(q_4, \square, L)$ |
> | $q_4$ | — | — | $(q_4, \square, L)$ | $(q_7, 1, R)$ |
> | $q_5$ | $(q_5, (, R)$ | $(q_5, ), R)$ | $(q_5, X, R)$ | $(q_6, \square, L)$ |
> | $q_6$ | $(q_6, \square, L)$ | $(q_6, \square, L)$ | $(q_6, \square, L)$ | $(q_7, 0, R)$ |
> | \* $q_7$ | — | — | — | — |
