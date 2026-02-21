# 🔌 Interfaces em Go: Abstração e Polimorfismo

Interfaces em Go fornecem uma maneira de especificar o comportamento (métodos) de um objeto. Se um tipo "sabe fazer" o que a interface pede, então ele é compatível com ela.

## 1. Implementação Implícita (O grande diferencial do Go)
Diferente de Java ou C# onde você precisa declarar explicitamente `class Dog implements Animal`, em Go a implementação é **implícita e automática**. 

Se uma Struct (ou qualquer outro tipo) possui todos os métodos com a exata assinatura exigida pela Interface, o compilador automaticamente considera que esse tipo implementa a Interface. Isso gera um baixo acoplamento absurdo: o tipo que implementa o comportamento não precisa nem saber que a interface existe.

```go
// Definindo o comportamento esperado
type Animal interface {
    Sound() string
}

// O tipo Dog não cita a interface Animal em nenhum lugar
type Dog struct{}

// Basta implementar o método exigido
func (d Dog) Sound() string {
    return "Au Au"
}

// Essa função aceita qualquer coisa que saiba fazer um Sound()
func emitirSom(a Animal) {
    fmt.Println(a.Sound())
}

func main() {
    meuCachorro := Dog{}
    emitirSom(meuCachorro) // Funciona perfeitamente
}
```
## 2. A Interface Vazia (`any`)
Uma interface define os métodos obrigatórios. O que acontece se tivermos uma interface que não exige nenhum método? 
`interface{}` (ou seu alias `any`, introduzido no Go 1.18).

Como ela não exige nada, **absolutamente todos os tipos do Go** implementam a interface vazia. Ela é usada em funções que precisam aceitar literalmente qualquer tipo de dado (como a função `fmt.Println`, por exemplo).

```go
// Essa função aceita strings, ints, structs, ponteiros... qualquer coisa!
func imprimirQualquerCoisa(valor any) {
    fmt.Println(valor)
}
```
## 3. Interfaces vs. O Tipo Concreto (O Perigo do `nil`)

O comportamento mais confuso das interfaces em Go acontece quando lidamos com valores nulos (`nil`). Por debaixo dos panos, uma variável do tipo interface guarda duas informações:
1. O **Valor** (Os dados do tipo concreto).
2. O **Tipo** (Qual é o tipo concreto que está guardado ali).

### Interface Puramente Nula
Se você apenas declara uma interface e não atribui nada a ela, tanto o Valor quanto o Tipo são nulos. Chamar um método nela gera um `panic: nil pointer dereference`.

```go
var a Animal // Interface puramente nula
fmt.Println(a == nil) // true

// a.Sound() -> PANIC! Não há tipo para invocar o método.
```
### Interface Válida com Tipo Nulo
Aqui está a pegadinha: Se você atribui um ponteiro nulo (`nil`) de um tipo específico a uma interface, **a interface não é mais considerada nula**, porque agora ela possui um "Tipo Concreto" conhecido (embora os dados desse tipo estejam nulos).

Neste cenário peculiar, é possível chamar os métodos através da interface sem gerar pânico, contanto que o método em si não tente acessar dados daquela struct nula.

```go
var cachorroNulo *Dog = nil 

var a Animal = cachorroNulo // Atribuindo um ponteiro nulo à interface

// A interface 'a' não é mais nula, pois ela "sabe" que guarda um tipo '*Dog'
fmt.Println(a == nil) // Imprime: FALSE!

// Isso NÃO CAUSA PANIC por padrão. O Go vai invocar o método Sound() do Dog.
// Só causará panic se, lá dentro, o método tentar ler campos da struct (ex: d.Nome).
a.Sound()
```