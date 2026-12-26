---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 10 - Múltiplos de 4 em base 4

### Enunciado

Construa um AFD sobre $\Sigma = \{0,1,2,3\}$ que aceite as cadeias cujo valor decimal é múltiplo de $4$.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias sobre 0, 1, 2 e 3 que são múltiplos de 4](../Figuras/afd-10.svg)
>
> **Definição formal.**
>
> $$
> M_{10}=(Q_{10},\Sigma_{10},\delta_{10},q_0,F_{10})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{10}$ | $\{q_0,q_1,q_2,q_3\}$ |
> | $\Sigma_{10}$ | $\{0,1,2,3\}$ |
> | $\delta_{10}$ | $Q_{10}\times\Sigma_{10}\longrightarrow Q_{10}$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_{10}$ | $\{q_0\}$ |
>
> **Tabela de transições $\delta_{10}$.**
>
> | Estado | $0$ | $1$ | $2$ | $3$ |
> | --- | --- | --- | --- | --- |
> | $q_0$ | $q_0$ | $q_1$ | $q_2$ | $q_3$ |
> | $q_1$ | $q_2$ | $q_3$ | $q_0$ | $q_1$ |
> | $q_2$ | $q_0$ | $q_1$ | $q_2$ | $q_3$ |
> | $q_3$ | $q_2$ | $q_3$ | $q_0$ | $q_1$ |
