---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 0.5
---
## Questão 02 - AP para $a^nb^ma^{n+m}$

### Enunciado

Para a linguagem $L = \{\, a^nb^ma^{n+m} \mid n \geq 0 \text{ e } m \geq 0 \,\}$, elabore um autômato com pilha que reconheça as palavras aceitas. Exemplos de palavras aceitas: $aabbaaaa$, $abaa$, $aaaabbbbaaaaaaaa$.

> [!success]- Resposta
>
> ![AP de aⁿbᵐaⁿ⁺ᵐ](../Figuras/q2-ap-anbman-m.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4\}$
> - $\Sigma = \{a, b\}$
> - $\Gamma = \{X, \$\}$
> - $q_0$ é o estado inicial
> - $F = \{q_4\}$
>
> | Entrada | $a$ |  |  | $b$ |  |  | $\lambda$ |  |  |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | **Pilha** | $X$ | $\$$ | $\lambda$ | $X$ | $\$$ | $\lambda$ | $X$ | $\$$ | $\lambda$ |
> | $q_0$ | — | — | — | — | — | — | — | — | $\{(q_1, \$)\}$ |
> | $q_1$ | — | — | $\{(q_1, X)\}$ | — | — | — | — | — | $\{(q_2, \lambda)\}$ |
> | $q_2$ | — | — | — | — | — | $\{(q_2, X)\}$ | — | — | $\{(q_3, \lambda)\}$ |
> | $q_3$ | $\{(q_3, \lambda)\}$ | — | — | — | — | — | — | $\{(q_4, \lambda)\}$ | — |
> | $q_4$ | — | — | — | — | — | — | — | — | — |
