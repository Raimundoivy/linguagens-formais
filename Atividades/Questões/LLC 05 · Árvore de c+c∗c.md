---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 05 - Árvore de $c+c*c$

### Enunciado

Para $G = (\{E\}, \{c,+,*\}, \{E \to E+E \mid E*E \mid (E) \mid c\}, E)$, verifique se a sentença $c+c*c$ pertence à linguagem.

> [!success]- Resposta
>
> Sim, $c+c*c \in L(G)$:
>
> $$E \Rightarrow E*E \Rightarrow E+E*E \Rightarrow c+E*E \Rightarrow c+c*E \Rightarrow c+c*c$$
