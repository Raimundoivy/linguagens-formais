---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 05 - Tamanho igual a 3

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras de tamanho $3$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras de tamanho exatamente 3](../Figuras/afd-05.svg)
>
> **Definição formal.**
>
> $$
> M_5=(Q_5,\Sigma_5,\delta_5,q_0,F_5)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_5$ | $\{q_0,q_1,q_2,q_3,q_d\}$ |
> | $\Sigma_5$ | $\{a,b\}$ |
> | $\delta_5$ | $Q_5\times\Sigma_5\longrightarrow Q_5$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_5$ | $\{q_3\}$ |
>
> **Tabela de transições $\delta_5$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_1$ | $q_1$ |
> | $q_1$ | $q_2$ | $q_2$ |
> | $q_2$ | $q_3$ | $q_3$ |
> | $q_3$ | $q_d$ | $q_d$ |
> | $q_d$ | $q_d$ | $q_d$ |
