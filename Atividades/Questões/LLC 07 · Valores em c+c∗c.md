---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 07 - Valores em $c+c*c$

### Enunciado

Aplique os valores $1$, $2$ e $3$ à sentença $c+c*c$ nas duas árvores da gramática $E \to E+E \mid E*E \mid (E) \mid c$.

> [!success]- Resposta
>
> ```
>             E                  E
>           / | \              / | \
>          E  *  E            E  +  E
>        / | \   |            |   / | \
>       E  +  E  3            1  E  *  E
>       |     |                  |     |
>       1     2                  2     3
> ```
>
> $$(1+2)*3 = 9 \qquad 1+(2*3) = 7$$
