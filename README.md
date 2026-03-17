# Condições Lógicas no Portugol

| Operador | Significado | Ideia                                          |
| -------- | ----------- | ---------------------------------------------- |
| `e`      | AND         | Todas as condições precisam ser verdadeiras    |
| `ou`     | OR          | Pelo menos uma condição precisa ser verdadeira |

---

## Tabela Verdade — Operador **E**

| Condição A | Condição B | Resultado  |
| ---------- | ---------- | ---------- |
| verdadeiro | verdadeiro | verdadeiro |
| verdadeiro | falso      | falso      |
| falso      | verdadeiro | falso      |
| falso      | falso      | falso      |

**Só é verdadeiro quando as duas condições são verdadeiras**

---

# Operador **OU**

## Tabela Verdade — Operador **OU**

| Condição A | Condição B | Resultado  |
| ---------- | ---------- | ---------- |
| verdadeiro | verdadeiro | verdadeiro |
| verdadeiro | falso      | verdadeiro |
| falso      | verdadeiro | verdadeiro |
| falso      | falso      | falso      |

**Só é falso quando todas as condições são falsas**

---

# Exemplo combinando **E + OU**

```portugol
  algoritmo "entrada_evento"
  var
    idade: inteiro
    tem_convite: logico
    funcionario: logico
  
    inicio
      escreva("Digite sua idade: ")
      leia(idade)
  
      escreva("Tem convite? (verdadeiro/falso): ")
      leia(tem_convite)
      
      escreva("É funcionário do evento? (verdadeiro/falso): ")
      leia(funcionario)
      se ((idade >= 18) e (tem_convite)) ou (funcionario) entao
        escreva("Entrada permitida")
      senao
        escreva("Entrada negada")
      fimse
    fimalgoritmo
```

---

# Resumo

| Operador | Regra                                       |
| -------- | ------------------------------------------- |
| **E**    | Todas as condições precisam ser verdadeiras |
| **OU**   | Apenas uma condição precisa ser verdadeira  |
