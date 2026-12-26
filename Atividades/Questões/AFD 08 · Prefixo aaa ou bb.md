---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 08 - Prefixo aaa ou bb

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras com prefixo $aaa$ ou $bb$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras com prefixo aaa ou bb](../Figuras/afd-08.svg)
>
> **Definição formal.**
>
> $$
> M_8=(Q_8,\Sigma_8,\delta_8,q_0,F_8)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_8$ | $\{q_0,q_a,q_{aa},q_b,q_f,q_d\}$ |
> | $\Sigma_8$ | $\{a,b\}$ |
> | $\delta_8$ | $Q_8\times\Sigma_8\longrightarrow Q_8$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_8$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_8$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_a$ | $q_b$ |
> | $q_a$ | $q_{aa}$ | $q_d$ |
> | $q_{aa}$ | $q_f$ | $q_d$ |
> | $q_b$ | $q_d$ | $q_f$ |
> | $q_f$ | $q_f$ | $q_f$ |
> | $q_d$ | $q_d$ | $q_d$ |
