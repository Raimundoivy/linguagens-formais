---
lista: "[[04 - Algoritmo de Thompson#Questões|Algoritmo de Thompson]]"
resolvida: true
---
## Questão 03 - ER $(0 + 1)^*01$

### Enunciado

Converter a ER $(0+1)^*01$ para um AF.

> [!success]- Resposta
>
> ![AFN-ε de Thompson da atividade 3](../Figuras/th-03.svg)
>
> **Definição formal.**
>
> $$
> M_{3}=(Q_{3},\Sigma_{3},\delta_{3},q_0,F_{3})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{3}$ | $\{q_0,\ldots,q_{11}\}$ |
> | $\Sigma_{3}$ | $\{0,1\}$ |
> | $\delta_{3}$ | $Q_{3}\times(\Sigma_{3}\cup\{\varepsilon\})\longrightarrow\mathcal{P}(Q_{3})$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_{3}$ | $\{q_{11}\}$ |
>
> **Tabela de transições $\delta_{3}$.**
>
> | Estado | $0$ | $1$ | $\varepsilon$ |
> | --- | --- | --- | --- |
> | $q_{0}$ | $\varnothing$ | $\varnothing$ | $\{q_{1},q_{7}\}$ |
> | $q_{1}$ | $\varnothing$ | $\varnothing$ | $\{q_{2},q_{4}\}$ |
> | $q_{2}$ | $\{q_{3}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{3}$ | $\varnothing$ | $\varnothing$ | $\{q_{6}\}$ |
> | $q_{4}$ | $\varnothing$ | $\{q_{5}\}$ | $\varnothing$ |
> | $q_{5}$ | $\varnothing$ | $\varnothing$ | $\{q_{6}\}$ |
> | $q_{6}$ | $\varnothing$ | $\varnothing$ | $\{q_{1},q_{7}\}$ |
> | $q_{7}$ | $\varnothing$ | $\varnothing$ | $\{q_{8}\}$ |
> | $q_{8}$ | $\{q_{9}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{9}$ | $\varnothing$ | $\varnothing$ | $\{q_{10}\}$ |
> | $q_{10}$ | $\varnothing$ | $\{q_{11}\}$ | $\varnothing$ |
> | $q_{11}$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
