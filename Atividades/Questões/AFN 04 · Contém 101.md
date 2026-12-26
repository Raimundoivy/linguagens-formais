---
lista: "[[02 - AFN#Questões|Lista II]]"
resolvida: true
---
## Questão 04 - Contém 101

### Enunciado

Construa um AFN sobre $\Sigma = \{0,1\}$ que aceite todas as palavras que contenham $101$.

> [!success]- Resposta
>
> ![AFN que reconhece palavras binárias contendo 101](../Figuras/afn-04.svg)
>
> **Definição formal.**
>
> $$
> M_4=(Q_4,\Sigma_4,\delta_4,q_0,F_4)
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_4$ | $\{q_0,q_1,q_2,q_f\}$ |
> | $\Sigma_4$ | $\{0,1\}$ |
> | $\delta_4$ | $Q_4\times\Sigma_4\longrightarrow\mathcal{P}(Q_4)$, definida na tabela |
> | $q_0$ | estado inicial |
> | $F_4$ | $\{q_f\}$ |
>
> **Tabela de transições $\delta_4$.**
>
> | Estado | $0$ | $1$ |
> | --- | --- | --- |
> | $q_0$ | $\{q_0\}$ | $\{q_0,q_1\}$ |
> | $q_1$ | $\{q_2\}$ | $\varnothing$ |
> | $q_2$ | $\varnothing$ | $\{q_f\}$ |
> | $q_f$ | $\{q_f\}$ | $\{q_f\}$ |
