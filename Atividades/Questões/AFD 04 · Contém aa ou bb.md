---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 04 - Contém aa ou bb

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras que contêm $aa$ ou $bb$.

> [!success]- Resposta
>
> ![AFD que reconhece palavras contendo aa ou bb](../Figuras/afd-04.svg)
>
> **Definição formal.**
>
> $$
> M_4=(Q_4,\Sigma_4,\delta_4,q_0,F_4)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_4$ | $\{q_0,q_a,q_b,q_f\}$ |
> | $\Sigma_4$ | $\{a,b\}$ |
> | $\delta_4$ | $Q_4\times\Sigma_4\longrightarrow Q_4$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_4$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_4$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_a$ | $q_b$ |
> | $q_a$ | $q_f$ | $q_b$ |
> | $q_b$ | $q_a$ | $q_f$ |
> | $q_f$ | $q_f$ | $q_f$ |
