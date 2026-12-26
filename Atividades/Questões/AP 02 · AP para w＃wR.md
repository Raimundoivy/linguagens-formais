---
lista: "[[06 - Autômatos com pilha#Questões|Autômatos com pilha]]"
resolvida: true
---
## Questão 02 - AP para $w\#w^R$

### Enunciado

Construa um AP para $L = \{\, w\#w^R \mid w \in \{0,1\}^* \,\}$ e verifique se $101\#101$ pertence a $L$.

> [!success]- Resposta
>
> ![AP de w#wᴿ](../Figuras/ap-02-w-sustenido-wr.svg)
>
> - $Q = \{q_0, q_1, q_2, q_3\}$
> - $\Sigma = \{0, 1, \#\}$
> - $\Gamma = \{0, 1, \$\}$
> - estado inicial $q_0$
> - $F = \{q_3\}$
>
> $$\delta(q_0, \lambda, \lambda) = \{(q_1, \$)\}$$
>
> $$\delta(q_1, 0, \lambda) = \{(q_1, 0)\} \qquad \delta(q_1, 1, \lambda) = \{(q_1, 1)\} \qquad \delta(q_1, \#, \lambda) = \{(q_2, \lambda)\}$$
>
> $$\delta(q_2, 0, 0) = \{(q_2, \lambda)\} \qquad \delta(q_2, 1, 1) = \{(q_2, \lambda)\} \qquad \delta(q_2, \lambda, \$) = \{(q_3, \lambda)\}$$
>
> **Verificação de $101\#101$.**
>
> $$(q_0, 101\#101, \varepsilon) \vdash (q_1, 101\#101, \$) \vdash (q_1, 01\#101, 1\$) \vdash (q_1, 1\#101, 01\$) \vdash (q_1, \#101, 101\$)$$
>
> $$\vdash (q_2, 101, 101\$) \vdash (q_2, 01, 01\$) \vdash (q_2, 1, 1\$) \vdash (q_2, \varepsilon, \$) \vdash (q_3, \varepsilon, \varepsilon)$$
>
> Sim, $101\#101 \in L$.
