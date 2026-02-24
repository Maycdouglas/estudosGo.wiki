# 🧬 Generics em Go (Parâmetros de Tipo)

Introduzidos na versão 1.18, os Generics foram uma das adições mais pedidas (e polêmicas) da história do Go. Antes deles, para criar funções genéricas (como em Slices e Mapas), a linguagem dependia de `interface{}` (`any`) e conversões inseguras em tempo de execução. 

Os Generics permitem escrever códigos que funcionam com múltiplos tipos, mas mantendo a **segurança de tipos em tempo de compilação**.

## 1. Sintaxe Básica e a Restrição `any`
Diferente da maioria das linguagens que usam o sinal de menor/maior (`<T>`), o Go utiliza **colchetes (`[]`)** para definir os parâmetros de tipo. 
Além disso, no Go, todo parâmetro genérico precisa de uma **Restrição (Constraint)**. A restrição mais permissiva é a `any` (que aceita qualquer tipo).

```go
// T é o parâmetro de tipo genérico, e 'any' é a restrição.
func imprimirQualquerCoisa[T any](argumento T) {
    fmt.Println(argumento)
}

func main() {
    imprimirQualquerCoisa[string]("Olá") // Explícito
    imprimirQualquerCoisa(123)           // O compilador infere o tipo 'int'
}
```
## 2. Generics vs. Interface Vazia (`any`)
Por que usar `[T any]` ao invés de simplesmente receber `(arg any)`?
* **Interface `any`:** O tipo é resolvido em **tempo de execução** (Runtime). Você perde a garantia de tipo e precisa usar *Type Assertions*.
* **Generics (`[T any]`):** O tipo é resolvido em **tempo de compilação**. O compilador essencialmente reescreve a sua função para cada tipo específico que você passar (processo conhecido como Monomorfização), garantindo segurança total e melhor performance.



## 3. A Restrição `comparable`
Nem tudo em Go pode ser comparado usando `==` ou `!=` (por exemplo, Slices e Mapas não podem). Se a sua função genérica precisa fazer uma comparação de igualdade, o Go bloqueará o uso do `any`. Para isso, usamos a restrição nativa `comparable`.

```go
// Só aceita tipos que podem ser comparados com '=='
func ehIgual[T comparable](a, b T) bool {
    return a == b
}

func main() {
    ehIgual(10, 10)       // Válido (Inteiros são comparáveis)
    // ehIgual([]int{}, []int{}) // ERRO DE COMPILAÇÃO: Slices não são comparáveis
}
```
## 4. Restrições Customizadas e o Operador Til (`~`)
Você pode criar suas próprias restrições usando **Interfaces**. Isso é útil quando você quer que sua função aceite apenas um grupo específico de tipos (ex: apenas inteiros e strings).

**O problema dos tipos derivados:** Se você criar um tipo próprio `type MeuTipo string`, ele não será aceito numa restrição que pede estritamente `string`. Para contornar isso, usamos o **operador til (`~`)**, que diz ao compilador: *"Aceite qualquer tipo cujo tipo base (core type) seja este"*.

```go
// Cria uma restrição customizada que aceita inteiros ou qualquer tipo base string
type MinhaRestricao interface {
    int | ~string 
}

type MeuTexto string // O core type é 'string'

func processar[T MinhaRestricao](arg T) {
    fmt.Println(arg)
}

func main() {
    var t MeuTexto = "Teste"
    processar(t) // Funciona perfeitamente graças ao '~' na interface
}
```
> **Nota:** O Go possui o pacote `cmp` (e o pacote `golang.org/x/exp/constraints`) que já traz interfaces prontas como `constraints.Ordered` (para tipos que suportam `<`, `>`, etc.), `constraints.Integer`, `constraints.Float`, entre outras.

## 5. Generics em Structs
Você também pode aplicar Generics na criação de Estruturas. O detalhe principal aqui é que, ao instanciar a estrutura, você **deve** declarar explicitamente o tipo, pois o compilador não consegue inferir apenas pela declaração da variável.

```go
// Struct genérica
type Caixa[T any] struct {
    Conteudo T
}

func main() {
    // É obrigatório informar o tipo na instanciação
    minhaCaixa := Caixa[string]{
        Conteudo: "Um texto",
    }
}
```
## 6. Métodos Genéricos e Limitações

Para criar um método associado a uma Struct genérica, você deve incluir o parâmetro de tipo no *Receiver*.

**A Limitação Crítica:** Um método **NÃO pode** declarar novos parâmetros de tipo próprios. Ele só pode utilizar os tipos genéricos que já foram declarados na própria Struct.

```go
type Caixa[T any] struct {
    Conteudo T
}

// O receiver 'c Caixa[T]' traz o tipo genérico para o método
func (c Caixa[T]) ObterConteudo() T {
    return c.Conteudo
}

// ❌ ERRO DE COMPILAÇÃO: Métodos não podem ter type parameters adicionais
// func (c Caixa[T]) Transformar[U any](novo U) { ... }
```
Outra limitação importante é o acesso a campos e métodos dentro de uma função genérica. Mesmo que você passe os tipos `A` e `B` para a restrição e ambos tenham o método `Fazer()`, o Go não deixará você chamar `arg.Fazer()` a menos que você declare explicitamente a assinatura desse método na interface da restrição.

## 7. O Exemplo Perfeito (O Pacote `slices`)
O maior caso de sucesso dos Generics é a eliminação de código repetido. O pacote nativo `slices` do Go (introduzido no Go 1.21) utiliza Generics massivamente. A função `slices.Contains`, por exemplo, é escrita de forma genérica para verificar a existência de um elemento em qualquer fatia (Slice), desde que o tipo seja `comparable`.

```go
// Exemplo de como a lógica do slices.Contains funciona internamente
func Contains[T comparable](lista []T, elemento T) bool {
    for _, item := range lista {
        if item == elemento {
            return true
        }
    }
    return false
}
```