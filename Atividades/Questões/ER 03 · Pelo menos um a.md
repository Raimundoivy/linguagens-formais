---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 03 - Pelo menos um a

### Enunciado

Para $\Sigma = \{a,b\}$, construa uma expressão regular para a linguagem das palavras que possuem pelo menos um símbolo $a$, permitindo qualquer prefixo ou sufixo. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{3} = (a+b)^*a(a+b)^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $a$ | aceita |
> | $ab$ | aceita |
> | $ba$ | aceita |
> | $aaa$ | aceita |
> | $bbabb$ | aceita |
> | $bba$ | aceita |
> | $\varepsilon$ | rejeita |
> | $b$ | rejeita |
> | $bb$ | rejeita |
> | $bbb$ | rejeita |
