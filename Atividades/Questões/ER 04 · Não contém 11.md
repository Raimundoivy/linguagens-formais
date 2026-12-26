---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 04 - Não contém 11

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que **não** possuem ocorrência de $11$. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{4} = (0+10)^*(\varepsilon+1)
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $\varepsilon$ | aceita |
> | $0$ | aceita |
> | $10$ | aceita |
> | $00$ | aceita |
> | $010$ | aceita |
> | $1010$ | aceita |
> | $10010$ | aceita |
> | $01$ | aceita |
> | $11$ | rejeita |
> | $011$ | rejeita |
> | $110$ | rejeita |
> | $10110$ | rejeita |
