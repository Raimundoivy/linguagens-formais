---
lista: "[[06 - Autômatos com pilha#Questões|Autômatos com pilha]]"
resolvida: true
---
## Questão 05 - AP para $a^nb^ma^{n+m}$

### Enunciado

Construa um AP para $L = \{\, a^nb^ma^{n+m} \mid n \geq 0 \text{ e } m \geq 0 \,\}$.

> [!success]- Resposta
>
> ![AP de aⁿbᵐaⁿ⁺ᵐ](../Figuras/ap-05-anbman-m.svg)
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{X, \$\}$
> - estado inicial $q_0$
> - $F = \{q_4\}$
>
> $$\delta(q_0, \lambda, \lambda) = \{(q_1, \$)\} \qquad \delta(q_1, a, \lambda) = \{(q_1, X)\} \qquad \delta(q_1, \lambda, \lambda) = \{(q_2, \lambda)\}$$
>
> $$\delta(q_2, b, \lambda) = \{(q_2, X)\} \qquad \delta(q_2, \lambda, \lambda) = \{(q_3, \lambda)\}$$
>
> $$\delta(q_3, a, X) = \{(q_3, \lambda)\} \qquad \delta(q_3, \lambda, \$) = \{(q_4, \lambda)\}$$
