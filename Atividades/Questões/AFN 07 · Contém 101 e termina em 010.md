---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 07 - Contém 101 e termina em 010

### Enunciado

Construa um AFN sobre $\{0,1\}$ para $L = \{w \mid w \text{ contém } 101 \text{ como substring e termina em } 010\}$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras contendo 101 e terminadas em 010](../Figuras/afn-07.svg)
>
> **Definição formal.**
>
> $$
> M_7=(Q_7,\Sigma_7,\delta_7,q_0,F_7)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_7$ | $\{q_0,q_1,q_2,q_3,q_4,q_5,q_6,q_f\}$ |
> | $\Sigma_7$ | $\{0,1\}$ |
> | $\delta_7$ | $Q_7\times\Sigma_7\longrightarrow\mathcal{P}(Q_7)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_7$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_7$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_0\}$ | $\{q_0,q_1\}$ |
> | $q_1$ | $\{q_2\}$ | $\varnothing$ |
> | $q_2$ | $\varnothing$ | $\{q_3,q_6\}$ |
> | $q_3$ | $\{q_3,q_4\}$ | $\{q_3\}$ |
> | $q_4$ | $\varnothing$ | $\{q_5\}$ |
> | $q_5$ | $\{q_f\}$ | $\varnothing$ |
> | $q_6$ | $\{q_f\}$ | $\varnothing$ |
> | $q_f$ | $\varnothing$ | $\varnothing$ |
