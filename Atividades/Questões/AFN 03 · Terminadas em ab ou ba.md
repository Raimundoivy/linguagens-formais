---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 03 - Terminadas em ab ou ba

### Enunciado

Construa um AFN sobre $\Sigma = \{a,b\}$ que aceite todas as palavras que terminam em $ab$ ou $ba$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras terminadas em ab ou ba](../Figuras/afn-03.svg)
>
> **Definição formal.**
>
> $$
> M_3=(Q_3,\Sigma_3,\delta_3,q_0,F_3)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_3$ | $\{q_0,q_a,q_b,q_f\}$ |
> | $\Sigma_3$ | $\{a,b\}$ |
> | $\delta_3$ | $Q_3\times\Sigma_3\longrightarrow\mathcal{P}(Q_3)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_3$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_3$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_0,q_a\}$ | $\{q_0,q_b\}$ |
> | $q_a$ | $\varnothing$ | $\{q_f\}$ |
> | $q_b$ | $\{q_f\}$ | $\varnothing$ |
> | $q_f$ | $\varnothing$ | $\varnothing$ |
