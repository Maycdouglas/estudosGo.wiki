# 🔀 Switch Statements em Go

O `switch` em Go é uma estrutura de controle de fluxo excelente para simplificar cadeias complexas de `if-else`. Ele possui comportamentos específicos que evitam bugs comuns em outras linguagens.

## 1. Comportamento Padrão (Sem `break`)
Em linguagens como C ou Java, se você esquecer um `break` no final de um `case`, a execução "vaza" para o próximo. Em Go, **isso não acontece**. O Go insere um `break` implicitamente. Apenas o caso correspondente é executado.

## 2. A Palavra-chave `fallthrough`
Se você *precisar* do comportamento clássico de continuar a execução no próximo `case` (mesmo que a condição dele não seja verdadeira), deve usar a palavra-chave explícita `fallthrough`.

```go
func avaliarNumero(x int) {
    switch x {
    case 1:
        fmt.Println("Caiu no 1")
        fallthrough // Força a execução do código do 'case 2' em seguida
    case 2:
        fmt.Println("Caiu no 2 também")
    default:
        fmt.Println("Outro número")
    }
}
```
## 3. Múltiplos Casos e Switch Sem Condição (`switch true`)
Você não está limitado a usar apenas constantes ou inteiros nos casos. Além disso, pode usar um `switch` sem passar nenhuma variável para ele. Quando feito assim, ele funciona como um grande bloco de `if-else`, avaliando a expressão booleana de cada `case`. 

Você também pode agrupar múltiplos valores em uma mesma linha separando-os por vírgula.

```go
func isWeekend(t time.Time) bool {
    // Switch sem condição (avalia a primeira expressão que retornar 'true')
    switch {
    case t.Weekday() == time.Saturday, t.Weekday() == time.Sunday:
        // Múltiplos casos na mesma linha separados por vírgula
        return true
    default:
        return false
    }
}
```
## 4. Switch com Inicialização (Short Statement)
Da mesma forma que o `if`, o `switch` permite uma declaração curta antes da condição. Isso é ótimo para manter o escopo das variáveis limpo e restrito ao próprio bloco do `switch`.

```go
// Declara 'x' e, em seguida, usa 'x' como a condição do switch
switch x := math.Sqrt(4); x {
case 2:
    fmt.Println("A raiz é 2")
default:
    fmt.Println("A raiz não é 2")
}
```
## 5. Type Switch (Switch de Tipo)
Esta é uma funcionalidade avançada, muito utilizada quando se trabalha com interfaces ou tipos genéricos (`any`). Em vez de comparar valores, você compara **tipos**.

```go
func descobrirTipo(x any) {
    // x.(type) é uma sintaxe especial restrita a blocos switch
    switch t := x.(type) {
    case string:
        fmt.Println("É uma string com valor:", t) // 't' assume o tipo string
    case int:
        fmt.Println("É um inteiro com valor:", t) // 't' assume o tipo int
    default:
        fmt.Println("Tipo não reconhecido")
    }
}
```
## 6. Performance: Switch vs If-Else
Diferente de algumas linguagens mais antigas, não há necessidade de micro-otimizar a escolha entre `switch` ou `if-else`. O compilador do Go é inteligente e gera instruções de Assembly (`lookup tables` e `jumps`) de forma incrivelmente semelhante para ambas as estruturas.
* **A Regra de Ouro:** Não baseie a escolha em performance. Escreva a estrutura que deixar o seu código mais **claro, limpo e legível**.