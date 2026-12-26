---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 03 - Expressões com colchetes

### Enunciado

Para $G = (\{S\}, \{+,*,[,],x\}, P, S)$ com $P: S \to S+S \mid S*S \mid [S] \mid x$, verifique se a expressão $[x+x]*x$ pode ser gerada.

> [!success]- Resposta
>
> Sim, $[x+x]*x \in L(G)$:
>
> $$S \Rightarrow S*S \Rightarrow [S]*S \Rightarrow [S+S]*S \Rightarrow [x+S]*S \Rightarrow [x+x]*S \Rightarrow [x+x]*x$$
