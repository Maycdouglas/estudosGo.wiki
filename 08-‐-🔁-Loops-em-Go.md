# 🔁 Loops em Go

Em Go, **existe apenas uma palavra-chave para loops:** o `for`. Não existem `while` ou `do-while`. No entanto, o `for` é flexível o suficiente para cobrir todos esses casos.

## 1. Estrutura Clássica
O loop básico possui três componentes separados por ponto e vírgula:
1.  **Init Statement:** Executado antes da primeira iteração (ex: declaração de variável).
2.  **Condition Expression:** Avaliado antes de cada iteração. Se `false`, o loop para.
3.  **Post Statement:** Executado ao final de cada iteração.

**Regras de Sintaxe:**
* Não se usa parênteses `()` em volta dos componentes.
* As chaves `{}` são obrigatórias.

```go
func main() {
    // Inicialização; Condição; Pós-execução
    for i := 0; i < 10; i++ {
        // Bloco de código
    }
}
```
## 2. Omitindo Componentes (O "While" do Go)
Todos os três componentes do `for` são opcionais. Se você omitir a inicialização e a pós-execução, o `for` se comporta exatamente como um `while` de outras linguagens.

```go
func main() {
    i := 0
    
    // Funciona como um "while (i < 10)"
    for i < 10 {
        println(i)
        i++
    }
}
```
## 3. Loop Infinito
Se você omitir a condição (ou todos os componentes), cria-se um loop infinito. Ele roda indefinidamente até que um `break` seja executado ou o programa encerre.

```go
func main() {
    // Loop infinito (equivalente a "while true")
    for {
        println("Rodando...")
        
        // É necessário uma condição de saída interna
        break 
    }
}
```
## 4. Range Loop (Iterando Coleções)
Para iterar sobre Arrays, Slices, Maps ou Strings, utiliza-se a palavra-chave `range`.

O `range` retorna dois valores:
1.  O **Índice** (index).
2.  O **Valor** (value) - *cópia do elemento*.

```go
func main() {
    nums := []int{10, 20, 30}

    // Capturando índice e valor
    for i, v := range nums {
        println(i, v) 
    }
}
```
## 5. Ignorando Valores (Blank Identifier)
Go não permite variáveis declaradas e não usadas. Se você precisar apenas do valor e não do índice (ou vice-versa), deve usar o **Blank Identifier** (`_`) para descartar o retorno indesejado.

```go
func main() {
    nums := []int{10, 20, 30}

    // Ignorando o índice, pegando apenas o valor
    for _, v := range nums {
        println(v)
    }

    // Se quiser apenas o índice, basta não declarar o segundo argumento
    for i := range nums {
        println(i)
    }
}
```
## 6. Novidades do Go 1.22: Range em Inteiros
A partir da versão **Go 1.22**, é possível fazer um `range` diretamente sobre um número inteiro. Isso simplifica loops que precisam apenas contar de 0 a N.

* Itera de 0 até N-1.
* Só aceita uma variável (o índice).

```go
func main() {
    // Itera 10 vezes (0 a 9)
    // Funcionalidade exclusiva do Go 1.22+
    for i := range 10 {
        println(i)
    }
}
```
## 7. Mudança Crítica no Go 1.22: Escopo de Variáveis
Houve uma mudança fundamental em como as variáveis são alocadas na memória durante loops.

* **Antes do Go 1.22:** A variável do loop (`i` ou `v`) era criada **uma única vez** e seu valor era atualizado a cada iteração. Isso causava bugs graves em concorrência (Goroutines), pois todas as execuções apontavam para o mesmo endereço de memória (geralmente pegando apenas o último valor do loop).
* **A partir do Go 1.22:** O compilador cria uma **nova variável** para cada iteração do loop.

**Conclusão:** Se estiver usando Go 1.22+, você não precisa mais fazer "shadowing" (`i := i`) para passar variáveis de loop para Goroutines ou Closures com segurança.

```go
func main() {
    // Em Go 1.22+, cada iteração tem seu próprio endereço de memória para 'i'
    for i := range 3 {
        fmt.Println(&i) // Imprimirá endereços diferentes
    }
}
```