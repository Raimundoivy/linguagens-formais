---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 10 - Não termina em 00

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que **não** terminam em $00$. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{10} = \varepsilon + 0 + (0+1)^*(1 + 10)
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $\varepsilon$ | aceita |
> | $0$ | aceita |
> | $1$ | aceita |
> | $01$ | aceita |
> | $10$ | aceita |
> | $0010$ | aceita |
> | $00$ | rejeita |
> | $100$ | rejeita |
> | $1000$ | rejeita |
