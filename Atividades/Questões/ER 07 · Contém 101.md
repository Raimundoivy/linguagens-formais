---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 07 - Contém 101

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que contêm $101$. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{7} = (0+1)^*101(0+1)^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $101$ | aceita |
> | $1101$ | aceita |
> | $0101$ | aceita |
> | $10100$ | aceita |
> | $10101$ | aceita |
> | $\varepsilon$ | rejeita |
> | $10$ | rejeita |
> | $1001$ | rejeita |
> | $111$ | rejeita |
> | $0110$ | rejeita |
