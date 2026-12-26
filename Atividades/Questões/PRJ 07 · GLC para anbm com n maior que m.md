---
lista: "[[05 - Gramáticas livres de contexto#Projetando GLCs|Projetando GLCs]]"
resolvida: true
---
## Questão 07 - GLC para $a^nb^m$ com $n > m$

### Enunciado

Construa uma GLC para $L(G) = \{\, w \in \{a,b\}^* \mid w = a^nb^m,\ n > m \geq 0 \,\}$.

> [!success]- Resposta
>
> $$S \to AX \qquad A \to aA \mid a \qquad X \to aXb \mid \varepsilon$$
