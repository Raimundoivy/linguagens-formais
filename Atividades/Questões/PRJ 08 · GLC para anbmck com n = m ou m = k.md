---
lista: "[[05 - Gramáticas livres de contexto#Projetando GLCs|Projetando GLCs]]"
resolvida: true
---
## Questão 08 - GLC para $a^nb^mc^k$ com $n = m$ ou $m = k$

### Enunciado

Construa uma GLC para $L(G) = \{\, w \in \{a,b,c\}^* \mid w = a^nb^mc^k \text{ com } n = m \text{ ou } m = k,\ n,m,k \geq 0 \,\}$.

> [!success]- Resposta
>
> $$\begin{gathered} S \to S_1 \mid S_2 \\ S_1 \to XC \qquad X \to aXb \mid \varepsilon \qquad C \to cC \mid \varepsilon \\ S_2 \to AY \qquad A \to aA \mid \varepsilon \qquad Y \to bYc \mid \varepsilon \end{gathered}$$
