---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 12 - Rejeita par de 0s e ímpar de 1s

### Enunciado

Construa um AFD sobre $\Sigma = \{0,1\}$ que rejeite somente as palavras com número par de $0$'s e número ímpar de $1$'s.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias que não têm simultaneamente número par de 0s e número ímpar de 1s](../Figuras/afd-12.svg)
>
> **Definição formal.**
>
> $$
> M_{12}=(Q_{12},\Sigma_{12},\delta_{12},q_{PP},F_{12})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{12}$ | $\{q_{PP},q_{PI},q_{IP},q_{II}\}$ |
> | $\Sigma_{12}$ | $\{0,1\}$ |
> | $\delta_{12}$ | $Q_{12}\times\Sigma_{12}\longrightarrow Q_{12}$, definida na tabela |
> | Estado inicial | $q_{PP}$ |
> | $F_{12}$ | $\{q_{PP},q_{IP},q_{II}\}$ |
>
> **Tabela de transições $\delta_{12}$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_{PP}$ | $q_{IP}$ | $q_{PI}$ |
> | $q_{PI}$ | $q_{II}$ | $q_{PP}$ |
> | $q_{IP}$ | $q_{PP}$ | $q_{II}$ |
> | $q_{II}$ | $q_{PI}$ | $q_{IP}$ |
