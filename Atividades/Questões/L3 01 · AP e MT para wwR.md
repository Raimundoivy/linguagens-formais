---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 1
---
## Questão 01 - AP e MT para $ww^R$

### Enunciado

Para a linguagem das palavras palíndromas $L = \{\, ww^R \mid w \in \{0,1\}^* \,\}$, construa o autômato com pilha e a máquina de Turing que reconhecem as palavras.

> [!success]- Resposta
>
> ### AP
>
> ![AP de wwᴿ](../Figuras/q1-ap-wwr.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, q_2, q_3\}$
> - $\Sigma = \{0, 1\}$
> - $\Gamma = \{0, 1, \$\}$
> - $q_0$ é o estado inicial
> - $F = \{q_3\}$
>
> | Entrada | $0$ |  |  |  | $1$ |  |  |  | $\lambda$ |  |  |  |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | **Pilha** | $0$ | $1$ | $\$$ | $\lambda$ | $0$ | $1$ | $\$$ | $\lambda$ | $0$ | $1$ | $\$$ | $\lambda$ |
> | $q_0$ | — | — | — | — | — | — | — | — | — | — | — | $\{(q_1, \$)\}$ |
> | $q_1$ | — | — | — | $\{(q_1, 0)\}$ | — | — | — | $\{(q_1, 1)\}$ | — | — | — | $\{(q_2, \lambda)\}$ |
> | $q_2$ | $\{(q_2, \lambda)\}$ | — | — | — | — | $\{(q_2, \lambda)\}$ | — | — | — | — | $\{(q_3, \lambda)\}$ | — |
> | $q_3$ | — | — | — | — | — | — | — | — | — | — | — | — |
>
> ### MT
>
> ![MT de wwᴿ](../Figuras/q1-mt-wwr.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4, q_5, q_6\}$
> - $\Sigma = \{0, 1\}$
> - $\Gamma = \{0, 1, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_6\}$
>
> | $\delta$ | $0$ | $1$ | $\square$ |
> | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, \square, R)$ | $(q_2, \square, R)$ | $(q_6, \square, R)$ |
> | $q_1$ | $(q_1, 0, R)$ | $(q_1, 1, R)$ | $(q_3, \square, L)$ |
> | $q_2$ | $(q_2, 0, R)$ | $(q_2, 1, R)$ | $(q_4, \square, L)$ |
> | $q_3$ | $(q_5, \square, L)$ | — | — |
> | $q_4$ | — | $(q_5, \square, L)$ | — |
> | $q_5$ | $(q_5, 0, L)$ | $(q_5, 1, L)$ | $(q_0, \square, R)$ |
> | \* $q_6$ | — | — | — |
