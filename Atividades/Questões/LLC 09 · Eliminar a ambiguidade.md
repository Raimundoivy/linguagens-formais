---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 09 - Eliminar a ambiguidade

### Enunciado

A gramática $G = (\{E\}, \{c,+,*\}, \{E \to E+E \mid E*E \mid (E) \mid c\}, E)$ é ambígua. Reescreva-a de modo que $1+2+3$ e $1+2*3$ tenham árvores únicas.

> [!success]- Resposta
>
> $$E \to E+T \mid T \qquad T \to T*F \mid F \qquad F \to c \mid (E)$$
