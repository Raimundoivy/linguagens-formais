---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 01 - Contém 01

### Enunciado

Construa um AFN sobre $\Sigma = \{0,1\}$ que aceite todas as palavras que contêm a sequência $01$ em alguma posição.

> [!success]- Resposta
>
> ![AFN que reconhece palavras binárias contendo 01](../Figuras/afn-01.svg)
>
> **Definição formal.**
>
> $$
> M_1=(Q_1,\Sigma_1,\delta_1,q_0,F_1)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_1$ | $\{q_0,q_1,q_2\}$ |
> | $\Sigma_1$ | $\{0,1\}$ |
> | $\delta_1$ | $Q_1\times\Sigma_1\longrightarrow\mathcal{P}(Q_1)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_1$ | $\{q_2\}$ |
>
> **Tabela de transições $\delta_1$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_0,q_1\}$ | $\{q_0\}$ |
> | $q_1$ | $\varnothing$ | $\{q_2\}$ |
> | $q_2$ | $\{q_2\}$ | $\{q_2\}$ |
