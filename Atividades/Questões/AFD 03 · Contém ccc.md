---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 03 - Contém ccc

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b,c\}$ que aceite as palavras que contêm $ccc$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras contendo pelo menos três símbolos c consecutivos](../Figuras/afd-03.svg)
>
> **Definição formal.**
>
> $$
> M_3=(Q_3,\Sigma_3,\delta_3,q_0,F_3)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_3$ | $\{q_0,q_1,q_2,q_3\}$ |
> | $\Sigma_3$ | $\{a,b,c\}$ |
> | $\delta_3$ | $Q_3\times\Sigma_3\longrightarrow Q_3$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_3$ | $\{q_3\}$ |
>
> **Tabela de transições $\delta_3$.**
>
> | Estado | $a$ | $b$ | $c$ |
> | --- | --- | --- | --- |
> | $q_0$ | $q_0$ | $q_0$ | $q_1$ |
> | $q_1$ | $q_0$ | $q_0$ | $q_2$ |
> | $q_2$ | $q_0$ | $q_0$ | $q_3$ |
> | $q_3$ | $q_3$ | $q_3$ | $q_3$ |
