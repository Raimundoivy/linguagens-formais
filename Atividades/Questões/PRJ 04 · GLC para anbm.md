---
lista: "[[05 - Gramáticas livres de contexto#Projetando GLCs|Projetando GLCs]]"
resolvida: true
---
## Questão 04 - GLC para $a^nb^m$

### Enunciado

Construa uma GLC para $L(G) = \{\, w \in \{a,b\}^* \mid w = a^nb^m,\ n, m \geq 0 \,\}$.

> [!success]- Resposta
>
> $$S \to AB \qquad A \to aA \mid \varepsilon \qquad B \to bB \mid \varepsilon$$
