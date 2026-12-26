---
lista: "[[04 - Algoritmo de Thompson#Questões|Algoritmo de Thompson]]"
resolvida: true
---
## Questão 02 - ER $(a + b)^*$

### Enunciado

Converter a ER $(a+b)^*$ para um AF.

> [!success]- Resposta
>
> ![AFN-ε de Thompson da atividade 2](../Figuras/th-02.svg)
>
> **Definição formal.**
>
> $$
> M_{2}=(Q_{2},\Sigma_{2},\delta_{2},q_0,F_{2})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{2}$ | $\{q_0,\ldots,q_{7}\}$ |
> | $\Sigma_{2}$ | $\{a,b\}$ |
> | $\delta_{2}$ | $Q_{2}\times(\Sigma_{2}\cup\{\varepsilon\})\longrightarrow\mathcal{P}(Q_{2})$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_{2}$ | $\{q_{7}\}$ |
>
> **Tabela de transições $\delta_{2}$.**
>
> | Estado | $a$ | $b$ | $\varepsilon$ |
> | --- | --- | --- | --- |
> | $q_{0}$ | $\varnothing$ | $\varnothing$ | $\{q_{1},q_{7}\}$ |
> | $q_{1}$ | $\varnothing$ | $\varnothing$ | $\{q_{2},q_{4}\}$ |
> | $q_{2}$ | $\{q_{3}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{3}$ | $\varnothing$ | $\varnothing$ | $\{q_{6}\}$ |
> | $q_{4}$ | $\varnothing$ | $\{q_{5}\}$ | $\varnothing$ |
> | $q_{5}$ | $\varnothing$ | $\varnothing$ | $\{q_{6}\}$ |
> | $q_{6}$ | $\varnothing$ | $\varnothing$ | $\{q_{1},q_{7}\}$ |
> | $q_{7}$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
