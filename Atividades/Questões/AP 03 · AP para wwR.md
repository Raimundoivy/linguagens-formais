---
lista: "[[06 - Autômatos com pilha#Questões|Autômatos com pilha]]"
resolvida: true
---
## Questão 03 - AP para $ww^R$

### Enunciado

Construa um AP para $L = \{\, ww^R \mid w \in \{a,b\}^* \,\}$.

> [!success]- Resposta
>
> ![AP de wwᴿ](../Figuras/ap-03-wwr.svg)
>
> - $Q = \{q_0, q_1, q_2, q_3\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{a, b, \$\}$
> - estado inicial $q_0$
> - $F = \{q_3\}$
>
> $$\delta(q_0, \lambda, \lambda) = \{(q_1, \$)\}$$
>
> $$\delta(q_1, a, \lambda) = \{(q_1, a)\} \qquad \delta(q_1, b, \lambda) = \{(q_1, b)\} \qquad \delta(q_1, \lambda, \lambda) = \{(q_2, \lambda)\}$$
>
> $$\delta(q_2, a, a) = \{(q_2, \lambda)\} \qquad \delta(q_2, b, b) = \{(q_2, \lambda)\} \qquad \delta(q_2, \lambda, \$) = \{(q_3, \lambda)\}$$
