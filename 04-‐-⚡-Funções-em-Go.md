# ⚡ Funções em Go

A sintaxe das funções é explícita e possui particularidades poderosas como múltiplos retornos e closures.

## 1. Declaração Básica

Para declarar uma função, utiliza-se a palavra-chave `func`.

* **Sintaxe:** `func Nome(parametro Tipo) Retorno { ... }`
* **Parâmetros:** O nome da variável vem **antes** do tipo.
* **Tipagem:** Go é fortemente tipado. Se a função espera um `int`, não é possível passar outro tipo.

```go
func somar(a int, b int) int {
    return a + b
}

// Quando os parâmetros são do mesmo tipo, podemos omitir a repetição:
func somarSimplificado(a, b int) int {
    return a + b
}
```

## 2. Retornos

### Múltiplos Retornos
Uma característica marcante do Go é a capacidade de retornar mais de um valor. Muito utilizado para retornar o resultado e um erro (ou status).

```go
func swap(a, b int) (int, int) {
    return b, a
}

func main() {
    a, b := swap(10, 20) // a = 20, b = 10
}
```

### Retornos Nomeados (Named Returns)
Você pode nomear as variáveis de retorno na assinatura da função. Elas são inicializadas com o "zero value" do tipo automaticamente.

```go
func dividir(a, b int) (res int, rem int) {
    res = a / b
    rem = a % b
    return res, rem // Retorno explícito (melhor legibilidade)
}
```

### Retorno "Pelado" (Naked Return)
Quando se usa retornos nomeados, é possível usar apenas a palavra `return` sem argumentos. O Go retornará os valores atuais das variáveis nomeadas.

> ⚠️ **Atenção:** O uso de *Naked Returns* é desencorajado em funções grandes/complexas pois prejudica a legibilidade do código. É mais aceitável em funções pequenas.

```go
func dividirNaked(a, b int) (res int, rem int) {
    res = a / b
    rem = a % b
    return // Retorna 'res' e 'rem' implicitamente
}
```

## 3. Funções Avançadas

### Funções Anônimas
Funções sem nome que podem ser atribuídas a variáveis e executadas posteriormente.

```go
func main() {
    // Variável 'x' recebe uma função
    x := func() {
        fmt.Println("Hello World")
    }
    
    x() // Executa a função
}
```

### Higher-Order Functions
Funções que retornam outras funções ou recebem funções como parâmetro.

```go
func criarSomador() func(int) int {
    return func(x int) int {
        return x + 2
    }
}
```

### Closures
Uma *Closure* é uma função anônima que captura variáveis do escopo pai (escopo externo). O escopo filho acessa o pai, mas o pai não acessa o filho.

```go
func main() {
    total := 0
    
    incrementar := func() int {
        total++ // Captura e modifica a variável 'total' do escopo acima
        return total
    }
    
    fmt.Println(incrementar()) // 1
    fmt.Println(incrementar()) // 2
}
```

## 4. Funções Variádicas

São funções que aceitam um número variável de argumentos (de zero a N).

* **Sintaxe:** Usa-se `...Tipo` antes do tipo do argumento.
* **Comportamento:** Dentro da função, o argumento se comporta como um *slice* (lista) e pode ser iterado.
* **Regra Obrigatória:** O parâmetro variádico deve ser sempre o **último** parâmetro da função.

```go
func somarTudo(numeros ...int) int {
    total := 0
    // Itera sobre os números recebidos
    for _, n := range numeros {
        total += n
    }
    return total
}

func main() {
    somarTudo(10, 20, 30) // Retorna 60
    somarTudo(1, 2)       // Retorna 3
}
```

**Exemplo de erro (Variádico deve ser o último):**

```go
// ❌ ERRO: 'b string' não pode vir depois de '...int'
func erro(nums ...int, b string) {} 

// ✅ CORRETO
func correto(b string, nums ...int) {}
```