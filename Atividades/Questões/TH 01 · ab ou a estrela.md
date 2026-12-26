---
lista: "[[04 - Algoritmo de Thompson#Questões|Algoritmo de Thompson]]"
resolvida: true
---
## Questão 01 - ER $ab + a^*$

### Enunciado

Converter a ER $ab \cup a^*$ para um AF.

> [!success]- Resposta
>
> ![AFN-ε de Thompson da atividade 1](../Figuras/th-01.svg)
>
> **Definição formal.**
>
> $$
> M_{1}=(Q_{1},\Sigma_{1},\delta_{1},q_0,F_{1})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{1}$ | $\{q_0,\ldots,q_{9}\}$ |
> | $\Sigma_{1}$ | $\{a,b\}$ |
> | $\delta_{1}$ | $Q_{1}\times(\Sigma_{1}\cup\{\varepsilon\})\longrightarrow\mathcal{P}(Q_{1})$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_{1}$ | $\{q_{9}\}$ |
>
> **Tabela de transições $\delta_{1}$.**
>
> | Estado | $a$ | $b$ | $\varepsilon$ |
> | --- | --- | --- | --- |
> | $q_{0}$ | $\varnothing$ | $\varnothing$ | $\{q_{1},q_{5}\}$ |
> | $q_{1}$ | $\{q_{2}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{2}$ | $\varnothing$ | $\varnothing$ | $\{q_{3}\}$ |
> | $q_{3}$ | $\varnothing$ | $\{q_{4}\}$ | $\varnothing$ |
> | $q_{4}$ | $\varnothing$ | $\varnothing$ | $\{q_{9}\}$ |
> | $q_{5}$ | $\varnothing$ | $\varnothing$ | $\{q_{6},q_{8}\}$ |
> | $q_{6}$ | $\{q_{7}\}$ | $\varnothing$ | $\varnothing$ |
> | $q_{7}$ | $\varnothing$ | $\varnothing$ | $\{q_{6},q_{8}\}$ |
> | $q_{8}$ | $\varnothing$ | $\varnothing$ | $\{q_{9}\}$ |
> | $q_{9}$ | $\varnothing$ | $\varnothing$ | $\varnothing$ |
