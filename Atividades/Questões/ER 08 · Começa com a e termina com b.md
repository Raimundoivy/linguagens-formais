---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 08 - Começa com a e termina com b

### Enunciado

Para $\Sigma = \{a,b\}$, construa uma expressão regular para a linguagem das palavras que começam com $a$ e terminam com $b$. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{8} = a(a+b)^*b
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $ab$ | aceita |
> | $aab$ | aceita |
> | $abb$ | aceita |
> | $abab$ | aceita |
> | $\varepsilon$ | rejeita |
> | $a$ | rejeita |
> | $b$ | rejeita |
> | $ba$ | rejeita |
> | $aba$ | rejeita |
