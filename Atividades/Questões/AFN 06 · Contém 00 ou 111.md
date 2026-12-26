---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 06 - Contém 00 ou 111

### Enunciado

Construa um AFN sobre $\Sigma = \{0,1\}$ que aceite palavras que contenham $00$ ou $111$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras binárias contendo 00 ou 111](../Figuras/afn-06.svg)
>
> **Definição formal.**
>
> $$
> M_6=(Q_6,\Sigma_6,\delta_6,q_0,F_6)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_6$ | $\{q_0,q_1,q_2,q_3,q_f\}$ |
> | $\Sigma_6$ | $\{0,1\}$ |
> | $\delta_6$ | $Q_6\times\Sigma_6\longrightarrow\mathcal{P}(Q_6)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_6$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_6$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_0,q_1\}$ | $\{q_0,q_2\}$ |
> | $q_1$ | $\{q_f\}$ | $\varnothing$ |
> | $q_2$ | $\varnothing$ | $\{q_3\}$ |
> | $q_3$ | $\varnothing$ | $\{q_f\}$ |
> | $q_f$ | $\{q_f\}$ | $\{q_f\}$ |
