---
lista: "[[06 - Autômatos com pilha#Questões|Autômatos com pilha]]"
resolvida: true
---
## Questão 04 - AP para $a^nb^n$ ou $b^na^n$

### Enunciado

Construa um AP para $L = \{\, a^nb^n \text{ ou } b^na^n \mid n \geq 0 \,\}$.

> [!success]- Resposta
>
> ![AP de aⁿbⁿ ou bⁿaⁿ](../Figuras/ap-04-anbn-ou-bnan.svg)
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4, q_5, q_6\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{X, \$\}$
> - estado inicial $q_0$
> - $F = \{q_0, q_6\}$
>
> $$\delta(q_0, \lambda, \lambda) = \{(q_1, \$)\} \qquad \delta(q_1, a, \lambda) = \{(q_2, X)\} \qquad \delta(q_1, b, \lambda) = \{(q_4, X)\}$$
>
> $$\delta(q_2, a, \lambda) = \{(q_2, X)\} \qquad \delta(q_2, b, X) = \{(q_3, \lambda)\} \qquad \delta(q_3, b, X) = \{(q_3, \lambda)\} \qquad \delta(q_3, \lambda, \$) = \{(q_6, \lambda)\}$$
>
> $$\delta(q_4, b, \lambda) = \{(q_4, X)\} \qquad \delta(q_4, a, X) = \{(q_5, \lambda)\} \qquad \delta(q_5, a, X) = \{(q_5, \lambda)\} \qquad \delta(q_5, \lambda, \$) = \{(q_6, \lambda)\}$$
