---
lista: "[[01 - AFD#Questões|Lista I]]"
resolvida: true
---
## Questão 13 - Não contém aa

### Enunciado

Construa um AFD sobre $\Sigma = \{a,b\}$ que aceite as palavras que não contêm $aa$.

> [!success]- Resposta
>
> ![AFD que reconhece cadeias sobre a e b que não contêm aa](../Figuras/afd-13.svg)
>
> **Definição formal.**
>
> $$
> M_{13}=(Q_{13},\Sigma_{13},\delta_{13},q_0,F_{13})
> $$
>
> | Componente | Valor |
> | --- | --- |
> | $Q_{13}$ | $\{q_0,q_a,q_d\}$ |
> | $\Sigma_{13}$ | $\{a,b\}$ |
> | $\delta_{13}$ | $Q_{13}\times\Sigma_{13}\longrightarrow Q_{13}$, definida na tabela |
> | Estado inicial | $q_0$ |
> | $F_{13}$ | $\{q_0,q_a\}$ |
>
> **Tabela de transições $\delta_{13}$.**
>
> | Estado | $a$ | $b$ |
> | --- | --- | --- |
> | $q_0$ | $q_a$ | $q_0$ |
> | $q_a$ | $q_d$ | $q_0$ |
> | $q_d$ | $q_d$ | $q_d$ |
