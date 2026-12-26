---
lista: "[[08 - Lista III, AP e MT#Questões|Lista III]]"
resolvida: true
pontos: 0.5
---
## Questão 03a - MT para $a^nb^nc^n$

### Enunciado

Um autômato com pilha reconhece apenas linguagens livres de contexto (e regulares), porque sua memória segue a ordem LIFO (o último a entrar é o primeiro a sair). Contudo, como a máquina de Turing tem uma fita com acesso livre para frente e para trás, ela permite comparar símbolos em posições distantes ou contar mais de dois grupos simultaneamente e reconhecer as linguagens que os APs não conseguem.

$L = \{\, a^nb^nc^n \mid n \geq 1 \,\}$ exige comparar três quantidades iguais em sequência. Uma pilha consegue empilhar $a$'s e desempilhar com $b$'s, mas não guarda a contagem para conferir os $c$'s depois. Desenvolva uma máquina de Turing para esta linguagem.

> [!success]- Resposta
>
> ![MT de aⁿbⁿcⁿ](../Figuras/q3a-mt-anbncn.svg)
>
> **Definição formal.**
>
> - $Q = \{q_0, q_1, q_2, q_3, q_4, q_5, q_6\}$
> - $\Sigma = \{a, b, c\}$
> - $\Gamma = \{a, b, c, X, Y, Z, \square\}$
> - $q_0$ é o estado inicial
> - $\square$ é o branco
> - $F = \{q_6\}$
>
> | $\delta$ | $a$ | $b$ | $c$ | $X$ | $Y$ | $Z$ | $\square$ |
> | --- | --- | --- | --- | --- | --- | --- | --- |
> | → $q_0$ | $(q_1, X, R)$ | — | — | — | $(q_4, Y, R)$ | — | — |
> | $q_1$ | $(q_1, a, R)$ | $(q_2, Y, R)$ | — | — | $(q_1, Y, R)$ | — | — |
> | $q_2$ | — | $(q_2, b, R)$ | $(q_3, Z, L)$ | — | — | $(q_2, Z, R)$ | — |
> | $q_3$ | $(q_3, a, L)$ | $(q_3, b, L)$ | — | $(q_0, X, R)$ | $(q_3, Y, L)$ | $(q_3, Z, L)$ | — |
> | $q_4$ | — | — | — | — | $(q_4, Y, R)$ | $(q_5, Z, R)$ | — |
> | $q_5$ | — | — | — | — | — | $(q_5, Z, R)$ | $(q_6, \square, L)$ |
> | \* $q_6$ | — | — | — | — | — | — | — |
