---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 06 - Quantidade ímpar de 1s

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que possuem quantidade ímpar de $1$s. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{6} = 0^*10^*(10^*10^*)^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $1$ | aceita |
> | $01$ | aceita |
> | $0100$ | aceita |
> | $111$ | aceita |
> | $10101$ | aceita |
> | $\varepsilon$ | rejeita |
> | $0$ | rejeita |
> | $11$ | rejeita |
> | $0110$ | rejeita |
