---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 02 - Número ímpar de 1s

### Enunciado

Construa um AFD sobre $\Sigma = \{0,1\}$ que aceite as palavras com número ímpar de símbolos $1$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras com número ímpar de símbolos 1](../Figuras/afd-02.svg)
>
> **Definição formal.**
>
> $$
> M_2=(Q_2,\Sigma_2,\delta_2,q_{\mathrm{par}},F_2)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_2$ | $\{q_{\mathrm{par}},q_{\mathrm{ímpar}}\}$ |
> | $\Sigma_2$ | $\{0,1\}$ |
> | $\delta_2$ | $Q_2\times\Sigma_2\longrightarrow Q_2$, definida na tabela |
> | Estado inicial | $q_{\mathrm{par}}$ |
> | $F_2$ | $\{q_{\mathrm{ímpar}}\}$ |
>
> **Tabela de transições $\delta_2$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_{\mathrm{par}}$ | $q_{\mathrm{par}}$ | $q_{\mathrm{ímpar}}$ |
> | $q_{\mathrm{ímpar}}$ | $q_{\mathrm{ímpar}}$ | $q_{\mathrm{par}}$ |
