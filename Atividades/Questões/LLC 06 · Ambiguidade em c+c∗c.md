---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 06 - Ambiguidade em $c+c*c$

### Enunciado

Para a mesma gramática do exercício anterior, mostre que $c+c*c$ é ambígua.

> [!success]- Resposta
>
> $c+c*c$ tem duas árvores de derivação, logo a gramática é ambígua:
>
> ```
>             E                  E
>           / | \              / | \
>          E  *  E            E  +  E
>        / | \   |            |   / | \
>       E  +  E  c            c  E  *  E
>       |     |                  |     |
>       c     c                  c     c
> ```
