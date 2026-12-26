---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 06 - Tamanho maior que 3

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras de tamanho maior que $3$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras de tamanho maior que 3](../Figuras/afd-06.svg)
>
> **Definição formal.**
>
> $$
> M_6=(Q_6,\Sigma_6,\delta_6,q_0,F_6)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_6$ | $\{q_0,q_1,q_2,q_3,q_4\}$ |
> | $\Sigma_6$ | $\{a,b\}$ |
> | $\delta_6$ | $Q_6\times\Sigma_6\longrightarrow Q_6$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_6$ | $\{q_4\}$ |
>
> **Tabela de transições $\delta_6$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_1$ | $q_1$ |
> | $q_1$ | $q_2$ | $q_2$ |
> | $q_2$ | $q_3$ | $q_3$ |
> | $q_3$ | $q_4$ | $q_4$ |
> | $q_4$ | $q_4$ | $q_4$ |
