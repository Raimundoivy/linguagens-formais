---
lista: "[[03 - Expressões regulares#Questões|Expressões regulares]]"
resolvida: true
---
## Questão 09 - Não contém ab

### Enunciado

Para $\Sigma = \{a,b\}$, construa uma expressão regular para a linguagem das palavras que **não** contêm $ab$, ou seja, depois que aparecer o primeiro $a$, não pode aparecer $b$ novamente. Citar exemplos de aceitação e rejeição.

> [!success]- Resposta
>
> **Expressão regular.**
>
> $$
> R_{9} = b^*a^*
> $$
>
> **Exemplos.**
>
> | Palavra | Resultado |
> | --- | --- |
> | $\varepsilon$ | aceita |
> | $b$ | aceita |
> | $a$ | aceita |
> | $bba$ | aceita |
> | $baa$ | aceita |
> | $ab$ | rejeita |
> | $aab$ | rejeita |
> | $bab$ | rejeita |
> | $abab$ | rejeita |
