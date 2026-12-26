---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 02 - Exatamente dois 1s

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que contêm exatamente dois $1$s. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{2} = 0^*10^*10^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $11$ | aceita |
> | $101$ | aceita |
> | $0010100$ | aceita |
> | $\varepsilon$ | rejeita |
> | $1$ | rejeita |
> | $111$ | rejeita |
> | $1011$ | rejeita |
