---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 09 - Múltiplos de 3 em base 3

### Enunciado

Construa um AFD sobre $\Sigma = \{0,1,2\}$ que aceite as cadeias cujo valor decimal é múltiplo de $3$.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias sobre 0, 1 e 2 que são múltiplos de 3](../Figuras/afd-09.svg)
>
> **Definição formal.**
>
> $$
> M_9=(Q_9,\Sigma_9,\delta_9,q_0,F_9)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_9$ | $\{q_0,q_1,q_2\}$ |
> | $\Sigma_9$ | $\{0,1,2\}$ |
> | $\delta_9$ | $Q_9\times\Sigma_9\longrightarrow Q_9$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_9$ | $\{q_0\}$ |
>
> **Tabela de transições $\delta_9$.**
>
> | Estado | $0$ | $1$ | $2$ |
> | --- | --- | --- | --- |
> | $q_0$ | $q_0$ | $q_1$ | $q_2$ |
> | $q_1$ | $q_1$ | $q_2$ | $q_0$ |
> | $q_2$ | $q_2$ | $q_0$ | $q_1$ |
