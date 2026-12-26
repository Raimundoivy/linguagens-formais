---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 05 - Quantidade par de a

### Enunciado

Para $\Sigma = \{a,b\}$, construa uma expressão regular para a linguagem das palavras com quantidade par de $a$s. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{5} = b^*(ab^*ab^*)^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $\varepsilon$ | aceita |
> | $b$ | aceita |
> | $aa$ | aceita |
> | $baba$ | aceita |
> | $abab$ | aceita |
> | $aab$ | aceita |
> | $abababa$ | aceita |
> | $a$ | rejeita |
> | $bab$ | rejeita |
> | $ab$ | rejeita |
> | $aaa$ | rejeita |
