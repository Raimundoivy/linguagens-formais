---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 01 - Terminadas em 01

### Enunciado

Para $\Sigma = \{0,1\}$, construa uma expressão regular para a linguagem das palavras que terminam em $01$, não importando o que vem antes. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{1} = (0+1)^*01
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $01$ | aceita |
> | $001$ | aceita |
> | $1101$ | aceita |
> | $10101$ | aceita |
> | $\varepsilon$ | rejeita |
> | $10$ | rejeita |
> | $011$ | rejeita |
> | $100$ | rejeita |
