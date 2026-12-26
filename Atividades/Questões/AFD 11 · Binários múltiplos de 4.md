---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 11 - Binários múltiplos de 4

### Enunciado

Construa AFDs sobre $\Sigma = \{0,1\}$ que aceitem valores binários múltiplos de $4$: um para comprimento arbitrário e outro para exatamente $4$ bits.

> [!success]- Resposta
>
> **AFD 1: comprimento arbitrário.**
>
> ![AFD que reconhece cadeias binárias cujo valor é múltiplo de 4](../Figuras/afd-11.svg)
>
> **Definição formal.**
>
> $$
> M_{11,\mathrm{g}}=
> (Q_{11,\mathrm{g}},\Sigma_{11},\delta_{11,\mathrm{g}},q_0,F_{11,\mathrm{g}})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{11,\mathrm{g}}$ | $\{q_0,q_1,q_2,q_3\}$ |
> | $\Sigma_{11}$ | $\{0,1\}$ |
> | $\delta_{11,\mathrm{g}}$ | $Q_{11,\mathrm{g}}\times\Sigma_{11}\longrightarrow Q_{11,\mathrm{g}}$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_{11,\mathrm{g}}$ | $\{q_0\}$ |
>
> **Tabela de transições $\delta_{11,\mathrm{g}}$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $q_0$ | $q_1$ |
> | $q_1$ | $q_2$ | $q_3$ |
> | $q_2$ | $q_0$ | $q_1$ |
> | $q_3$ | $q_2$ | $q_3$ |
>
> **AFD 2: exatamente $4$ bits.**
>
> ![AFD que reconhece palavras de 4 bits cujo valor é múltiplo de 4](../Figuras/afd-11-4bit.svg)
>
> **Definição formal.**
>
> $$
> M_{11,4}=(Q_{11,4},\Sigma_{11},\delta_{11,4},q_0,F_{11,4})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{11,4}$ | $\{q_0,q_1,q_2,q_A,q_B,q_f,q_d\}$ |
> | $\Sigma_{11}$ | $\{0,1\}$ |
> | $\delta_{11,4}$ | $Q_{11,4}\times\Sigma_{11}\longrightarrow Q_{11,4}$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_{11,4}$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_{11,4}$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $q_1$ | $q_1$ |
> | $q_1$ | $q_2$ | $q_2$ |
> | $q_2$ | $q_A$ | $q_B$ |
> | $q_A$ | $q_f$ | $q_d$ |
> | $q_B$ | $q_d$ | $q_d$ |
> | $q_f$ | $q_d$ | $q_d$ |
> | $q_d$ | $q_d$ | $q_d$ |
