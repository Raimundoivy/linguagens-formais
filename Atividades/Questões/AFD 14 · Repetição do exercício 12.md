---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 14 - Repetição do exercício 12

### Enunciado

Repita o exercício $12$.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias que não têm simultaneamente número par de 0s e número ímpar de 1s](../Figuras/afd-14.svg)
>
> **Definição formal.**
>
> $$
> M_{14}=(Q_{14},\Sigma_{14},\delta_{14},q_{PP},F_{14})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{14}$ | $\{q_{PP},q_{PI},q_{IP},q_{II}\}$ |
> | $\Sigma_{14}$ | $\{0,1\}$ |
> | $\delta_{14}$ | $Q_{14}\times\Sigma_{14}\longrightarrow Q_{14}$, definida na tabela |
> | Estado inicial | $q_{PP}$ |
> | $F_{14}$ | $\{q_{PP},q_{IP},q_{II}\}$ |
>
> **Tabela de transições $\delta_{14}$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_{PP}$ | $q_{IP}$ | $q_{PI}$ |
> | $q_{PI}$ | $q_{II}$ | $q_{PP}$ |
> | $q_{IP}$ | $q_{PP}$ | $q_{II}$ |
> | $q_{II}$ | $q_{PI}$ | $q_{IP}$ |
