# 💎 Variáveis em Go

Em Go, a manipulação de variáveis possui regras estritas de tipagem, inicialização e escopo.

## 1. Declaração Padrão (`var`)

Utiliza-se a palavra-chave `var`. Pode-se declarar uma ou mais variáveis na mesma linha.

* **Sintaxe:** `var nome Tipo`
* **Múltiplas variáveis:** `var nome, sobrenome string`

```go
var nome string
var idade int
var a, b string // Lista de variáveis do mesmo tipo
```

## 2. Zero Values (Valores Zero)

Em Go, não existem variáveis não inicializadas (com lixo de memória). Se você declarar uma variável sem atribuir valor, ela recebe automaticamente o "Zero Value" do seu tipo:

* `int`, `float`: **0**
* `string`: **""** (string vazia)
* `bool`: **false**
* `pointers`, `interfaces`, `maps`, `slices`: **nil**

```go
var x int // x vale 0 automaticamente
```

## 3. Inicialização e Inferência de Tipo

É possível atribuir valor na declaração. Se o valor for atribuído, o tipo pode ser omitido (**Inferência de Tipo**).

```go
// Declaração explícita
var nome string = "Pedro"

// Inferência de tipo (o compilador entende que é string)
var sobrenome = "Pessoa"

// Bloco de declaração (para agrupar variáveis)
var (
    user  = "admin"
    email = "admin@email.com"
)
```

## 4. Short Variable Declaration (`:=`)

É a forma curta e mais comum de declarar variáveis, mas possui regras estritas.

* **Sintaxe:** `nome := valor`
* **Regra 1:** Declara a variável e atribui o valor simultaneamente.
* **Regra 2:** O tipo é sempre inferido (não pode ser explícito).
* **Regra 3:** ⚠️ Só funciona dentro de funções. Não pode ser usada para variáveis de pacote (escopo global).

```go
func main() {
    nome := "Pedro" // Cria a variável string "nome" com valor "Pedro"
    idade := 30     // Cria a variável int "idade" com valor 30
}
```

## 5. Regras de Escopo e Uso

### Variáveis Locais (Função)
* **Regra de Ouro:** Toda variável declarada dentro de uma função **DEVE** ser utilizada.
* Se você declarar e não usar, o Go gera um erro de compilação (*declared and not used*).

### Variáveis de Pacote (Globais)
* Declaradas fora das funções.
* Podem ser declaradas e não utilizadas sem gerar erro.
* Não aceitam a sintaxe `:=`.

```go
package main

var versao = 1.0 // Variável de pacote (pode não ser usada)

func main() {
    x := 10 // Erro de compilação se 'x' não for lido posteriormente
}
```

## 6. Declarações Múltiplas com Tipos Diferentes

Para declarar tipos diferentes na mesma linha, é obrigatório atribuir os valores (o compilador infere os tipos separadamente).

```go
var a, b = "texto", 50 // 'a' é string, 'b' é int
```

> **Atenção:** A sintaxe `var a int, b string` (sem atribuição) é inválida.

## 7. Tipos Específicos

A inferência de tipo para números inteiros geralmente assume `int`. Se você precisa de um tipo específico (como `int8`, `uint64`), deve usar a declaração `var` explícita.

```go
x := 10          // O compilador infere como 'int'
var y int8 = 10  // Força o tipo 'int8'
```