---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 01 - Terminadas em 1

### Enunciado

Construa um AFD sobre $\Sigma = \{0,1\}$ que aceite as palavras terminadas em $1$.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias binárias terminadas em 1](../Figuras/afd-01.svg)
>
> **Definição formal.**
>
> $$
> M_1=(Q_1,\Sigma_1,\delta_1,q_0,F_1)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_1$ | $\{q_0,q_1\}$ |
> | $\Sigma_1$ | $\{0,1\}$ |
> | $\delta_1$ | $Q_1\times\Sigma_1\longrightarrow Q_1$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_1$ | $\{q_1\}$ |
>
> **Tabela de transições $\delta_1$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $q_0$ | $q_1$ |
> | $q_1$ | $q_0$ | $q_1$ |
