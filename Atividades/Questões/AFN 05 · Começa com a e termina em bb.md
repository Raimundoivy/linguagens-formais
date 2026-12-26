---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 05 - Começa com a e termina em bb

### Enunciado

Construa um AFN sobre $\Sigma = \{a,b\}$ que aceite as palavras que começam com $a$ e terminam com $bb$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras iniciadas por a e terminadas em bb](../Figuras/afn-05.svg)
>
> **Definição formal.**
>
> $$
> M_5=(Q_5,\Sigma_5,\delta_5,q_0,F_5)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_5$ | $\{q_0,q_1,q_2,q_f\}$ |
> | $\Sigma_5$ | $\{a,b\}$ |
> | $\delta_5$ | $Q_5\times\Sigma_5\longrightarrow\mathcal{P}(Q_5)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_5$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_5$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_1\}$ | $\varnothing$ |
> | $q_1$ | $\{q_1\}$ | $\{q_1,q_2\}$ |
> | $q_2$ | $\varnothing$ | $\{q_f\}$ |
> | $q_f$ | $\varnothing$ | $\varnothing$ |
