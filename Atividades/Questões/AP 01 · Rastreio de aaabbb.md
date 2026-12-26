---
lista: "[[06 - Autômatos com pilha#Questões|Autômatos com pilha]]"
resolvida: true
---
## Questão 01 - Rastreio de $aaabbb$

### Enunciado

Dada a linguagem $L = \{\, a^nb^n \mid n \geq 0 \,\}$, verificar se a palavra $aaabbb$ pertence a essa linguagem, usando o AP abaixo.

![AP de aⁿbⁿ](../Figuras/ap-01-aaabbb.svg)

$Q = \{q_0, q_1, q_2, q_3\}$, $\Sigma = \{a, b\}$, $\Gamma = \{\$, X\}$, estado inicial $q_0$, $F = \{q_0, q_3\}$.

> [!success]- Resposta
>
> | Passo | Transição usada | Estado | Resto da fita | Pilha (topo à esquerda) |
> |--:|---|---|---|---|
> | 0 | início | $q_0$ | $aaabbb$ | vazia |
> | 1 | $\lambda,\ \lambda\ ;\ \$$ | $q_1$ | $aaabbb$ | $\$$ |
> | 2 | $a,\ \lambda\ ;\ X$ | $q_1$ | $aabbb$ | $X\$$ |
> | 3 | $a,\ \lambda\ ;\ X$ | $q_1$ | $abbb$ | $XX\$$ |
> | 4 | $a,\ \lambda\ ;\ X$ | $q_1$ | $bbb$ | $XXX\$$ |
> | 5 | $b,\ X\ ;\ \lambda$ | $q_2$ | $bb$ | $XX\$$ |
> | 6 | $b,\ X\ ;\ \lambda$ | $q_2$ | $b$ | $X\$$ |
> | 7 | $b,\ X\ ;\ \lambda$ | $q_2$ | $\varepsilon$ | $\$$ |
> | 8 | $\lambda,\ \$\ ;\ \lambda$ | $q_3$ | $\varepsilon$ | vazia |
>
> Sim, $aaabbb \in L$: a entrada acaba em $q_3 \in F$ com a pilha vazia.
