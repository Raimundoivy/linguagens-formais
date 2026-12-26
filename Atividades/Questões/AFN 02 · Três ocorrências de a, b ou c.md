---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 02 - Três ocorrências de a, b ou c

### Enunciado

$L(G) =$ conjunto de palavras com, no mínimo, 3 ocorrências de $a$'s ou 3 ocorrências de $b$'s ou 3 ocorrências de $c$'s.

> [!success]- Resposta
>
> ![AFN que reconhece palavras com ao menos três ocorrências de a, b ou c](../Figuras/afn-02.svg)
>
> **Definição formal.**
>
> $$
> M_2=(Q_2,\Sigma_2,\delta_2,q_0,F_2)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_2$ | $\{q_0,q_{a,1},q_{a,2},q_{a,3},q_{b,1},q_{b,2},q_{b,3},q_{c,1},q_{c,2},q_{c,3}\}$ |
> | $\Sigma_2$ | $\{a,b,c\}$ |
> | $\delta_2$ | $Q_2\times\Sigma_2\longrightarrow\mathcal{P}(Q_2)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_2$ | $\{q_{a,3},q_{b,3},q_{c,3}\}$ |
>
> **Tabela de transições $\delta_2$.**
>
> | Estado | $a$ | $b$ | $c$ |
> | --- | --- | --- | --- |
> | $q_0$ | $\{q_0,q_{a,1}\}$ | $\{q_0,q_{b,1}\}$ | $\{q_0,q_{c,1}\}$ |
> | $q_{a,1}$ | $\{q_{a,2}\}$ | $\{q_{a,1}\}$ | $\{q_{a,1}\}$ |
> | $q_{a,2}$ | $\{q_{a,3}\}$ | $\{q_{a,2}\}$ | $\{q_{a,2}\}$ |
> | $q_{a,3}$ | $\{q_{a,3}\}$ | $\{q_{a,3}\}$ | $\{q_{a,3}\}$ |
> | $q_{b,1}$ | $\{q_{b,1}\}$ | $\{q_{b,2}\}$ | $\{q_{b,1}\}$ |
> | $q_{b,2}$ | $\{q_{b,2}\}$ | $\{q_{b,3}\}$ | $\{q_{b,2}\}$ |
> | $q_{b,3}$ | $\{q_{b,3}\}$ | $\{q_{b,3}\}$ | $\{q_{b,3}\}$ |
> | $q_{c,1}$ | $\{q_{c,1}\}$ | $\{q_{c,1}\}$ | $\{q_{c,2}\}$ |
> | $q_{c,2}$ | $\{q_{c,2}\}$ | $\{q_{c,2}\}$ | $\{q_{c,3}\}$ |
> | $q_{c,3}$ | $\{q_{c,3}\}$ | $\{q_{c,3}\}$ | $\{q_{c,3}\}$ |
