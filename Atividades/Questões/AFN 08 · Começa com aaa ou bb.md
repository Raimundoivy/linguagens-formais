---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 08 - Começa com aaa ou bb

### Enunciado

Construa um AFN para a linguagem $L(G) = \{w \in \{a,b\} \mid w \text{ tem como prefixo } aaa \text{ ou } bb\}$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras com prefixo aaa ou bb](../Figuras/afn-08.svg)
>
> **Definição formal.**
>
> $$
> M_8=(Q_8,\Sigma_8,\delta_8,q_0,F_8)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_8$ | $\{q_0,q_1,q_2,q_3,q_f\}$ |
> | $\Sigma_8$ | $\{a,b\}$ |
> | $\delta_8$ | $Q_8\times\Sigma_8\longrightarrow\mathcal{P}(Q_8)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_8$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_8$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_1\}$ | $\{q_3\}$ |
> | $q_1$ | $\{q_2\}$ | $\varnothing$ |
> | $q_2$ | $\{q_f\}$ | $\varnothing$ |
> | $q_3$ | $\varnothing$ | $\{q_f\}$ |
> | $q_f$ | $\{q_f\}$ | $\{q_f\}$ |
