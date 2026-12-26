---
lista: "[[07 - Máquinas de Turing#Questões|Máquinas de Turing]]"
resolvida: true
---
## Questão 01 - Linguagem do exemplo 1

### Enunciado

Que linguagem a máquina de Turing abaixo reconhece? Rastreie $001$ e $000$.

$M = (\{q_0, q_1\}, \{0, 1\}, \{0, 1, B\}, \delta, q_0, \{q_1\})$

| $\delta$ | $0$ | $1$ |
| --- | --- | --- |
| $q_0$ | $(q_0, 0, R)$ | $(q_1, 1, R)$ |
| $q_1$ | $(q_1, 0, R)$ | $(q_1, 1, R)$ |

> [!success]- Resposta
>
> $$L = \{\, w \in \{0, 1\}^* \mid w \text{ tem pelo menos um } 1 \,\} = 0^*1(0 + 1)^*$$
>
> - $001$, aceita:
>
> $$q_0\,001 \vdash 0\,q_0\,01 \vdash 00\,q_0\,1 \vdash 001\,q_1\,{\square}$$
>
> - $000$, rejeitada:
>
> $$q_0\,000 \vdash 0\,q_0\,00 \vdash 00\,q_0\,0 \vdash 000\,q_0\,{\square}$$
