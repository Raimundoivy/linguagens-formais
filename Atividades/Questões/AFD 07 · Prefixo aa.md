---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 07 - Prefixo aa

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras com prefixo $aa$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras com prefixo aa](../Figuras/afd-07.svg)
>
> **Definição formal.**
>
> $$
> M_7=(Q_7,\Sigma_7,\delta_7,q_0,F_7)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_7$ | $\{q_0,q_1,q_2,q_d\}$ |
> | $\Sigma_7$ | $\{a,b\}$ |
> | $\delta_7$ | $Q_7\times\Sigma_7\longrightarrow Q_7$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_7$ | $\{q_2\}$ |
>
> **Tabela de transições $\delta_7$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_1$ | $q_d$ |
> | $q_1$ | $q_2$ | $q_d$ |
> | $q_2$ | $q_2$ | $q_2$ |
> | $q_d$ | $q_d$ | $q_d$ |
