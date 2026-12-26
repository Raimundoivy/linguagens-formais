---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 04 - Árvore de $aabb$

### Enunciado

Para $G = (\{S\}, \{a,b\}, \{S \to aSb \mid \varepsilon\}, S)$, que gera $L(G) = \{\, a^nb^n \mid n \geq 0 \,\}$, dê a árvore de derivação da sentença $aabb$.

> [!success]- Resposta
>
> ```
>       S
>     / | \
>    a  S  b
>     / | \
>    a  S  b
>       |
>       ε
> ```
