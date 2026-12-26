---
lista: "[[05 - Gramáticas livres de contexto#Linguagens livres de contexto|Linguagens livres de contexto]]"
resolvida: true
---
## Questão 08 - Linguagem inerentemente ambígua

### Enunciado

Seja $L(G) = \{\, a^ib^jc^k \mid i,j,k \geq 0 \text{ e } (i=j \text{ ou } j=k) \,\}$. Considere a gramática

$$P: \quad S \to C \mid B, \quad A \to aAB \mid \varepsilon, \quad C \to Cc \mid A, \quad B \to aB \mid D, \quad D \to bDc \mid \varepsilon$$

Mostre que $G$ é ambígua e explique por que $L$ é inerentemente ambígua.

> [!success]- Resposta
>
> **$G$ é ambígua.** $\varepsilon$ tem duas derivações mais à esquerda:
>
> $$S \Rightarrow C \Rightarrow A \Rightarrow \varepsilon \qquad S \Rightarrow B \Rightarrow D \Rightarrow \varepsilon$$
>
> **$L$ é inerentemente ambígua.** As cadeias $a^nb^nc^n$ cumprem as duas condições, $i=j$ e $j=k$. Em toda GLC que gera $L$, alguma delas sai pelos dois casos, com duas derivações mais à esquerda diferentes. Logo, toda GLC que gera $L$ é ambígua.
