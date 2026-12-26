---
lista: "[[04 - Algoritmo de Thompson#Questões|Algoritmo de Thompson]]"
resolvida: true
---
## Questão 04 - ER $a(a + b)^*b$

### Enunciado

Converter a ER $a(a+b)^*b$ para um AF.

> [!success]- Resposta
>
> ![AFN-ε de Thompson da atividade 4](../Figuras/th-04.svg)
>
> **Definição formal.**
>
> $$
> M_{4}=(Q_{4},\Sigma_{4},\delta_{4},q_0,F_{4})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{4}$ | $\{q_0,\ldots,q_{11}\}$ |
> | $\Sigma_{4}$ | $\{a,b\}$ |
> | $\delta_{4}$ | $Q_{4}\times(\Sigma_{4}\cup\{\varepsilon\})\longrightarrow\mathcal{P}(Q_{4})$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_{4}$ | $\{q_{11}\}$ |
>
> **Tabela de transições $\delta_{4}$.**
>
> | Estado | $a$ | $b$ | $\varepsilon$ |
> | --- | --- | --- | --- |
> | $q_{0}$ | $\{q_{1}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{1}$ | $\varnothing$ | $\varnothing$ | $\{q_{2}\}$ |
> | $q_{2}$ | $\varnothing$ | $\varnothing$ | $\{q_{3},q_{9}\}$ |
> | $q_{3}$ | $\varnothing$ | $\varnothing$ | $\{q_{4},q_{6}\}$ |
> | $q_{4}$ | $\{q_{5}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{5}$ | $\varnothing$ | $\varnothing$ | $\{q_{8}\}$ |
> | $q_{6}$ | $\varnothing$ | $\{q_{7}\}$ | $\varnothing$ |
> | $q_{7}$ | $\varnothing$ | $\varnothing$ | $\{q_{8}\}$ |
> | $q_{8}$ | $\varnothing$ | $\varnothing$ | $\{q_{3},q_{9}\}$ |
> | $q_{9}$ | $\varnothing$ | $\varnothing$ | $\{q_{10}\}$ |
> | $q_{10}$ | $\varnothing$ | $\{q_{11}\}$ | $\varnothing$ |
> | $q_{11}$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
