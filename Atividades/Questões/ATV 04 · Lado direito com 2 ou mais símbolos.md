---
lista: "[[05 - Gramáticas livres de contexto#Atividades de simplificação e FNC|Atividades de simplificação e FNC]]"
resolvida: true
---
## Questão 04 - Lado direito com 2 ou mais símbolos

### Enunciado

Aplique às gramáticas abaixo o passo 2 da FNC: trocar os terminais dos lados direitos com 2 ou mais símbolos.

**(a)** $S \to Ab$

**(b)** $S \to ABa$

**(c)** $S \to ABa$, $A \to aab$, $B \to Ac$

> [!success]- Resposta
>
> - **(a)** $S \to AB_b$, $B_b \to b$
> - **(b)** $S \to ABC_a$, $C_a \to a$
> - **(c)** $S \to ABB_a$, $A \to B_aB_aB_b$, $B \to AB_c$, $B_a \to a$, $B_b \to b$, $B_c \to c$
