# ⏳ Defer em Go

A palavra-chave `defer` é utilizada para adiar a execução de uma função até o momento em que a função "mãe" (a função que a envolve) termine e retorne. É uma ferramenta essencial para garantir a limpeza de recursos.

## 1. Funcionamento Básico
O `defer` agenda a execução da função para o último momento possível antes do retorno da função principal.

```go
func main() {
    defer fmt.Println("Mundo")
    fmt.Println("Olá")
    
    // Saída:
    // Olá
    // Mundo
}
```
## 2. Ordem de Execução: LIFO (Stack)
Quando múltiplos `defer` são declarados na mesma função, eles são executados na ordem **LIFO** (*Last In, First Out*). Ou seja, o último `defer` declarado será o primeiro a ser executado na hora do retorno.

```go
func main() {
    fmt.Println("Início")
    
    defer fmt.Println("1")
    defer fmt.Println("2")
    defer fmt.Println("3")
    
    // Saída: Início, 3, 2, 1
}
```
## 3. Avaliação Imediata dos Argumentos
Embora a execução da função seja adiada, os **argumentos** passados para a função no `defer` são avaliados **imediatamente** no exato momento da declaração.

```go
func main() {
    x := 10
    
    // O valor '10' é avaliado e salvo neste exato momento
    defer fmt.Println("Valor de x no defer:", x) 
    
    x = 50
    fmt.Println("Valor final de x:", x)
    
    // Saída:
    // Valor final de x: 50
    // Valor de x no defer: 10
}
```
## 4. O Escopo do Defer e as Pegadinhas

O `defer` está **sempre atrelado ao escopo da função inteira**, e não ao escopo de blocos internos (como loops ou if-else). Isso gera dois erros muito comuns em Go:

### Pegadinha A: Defer dentro de Loops
Se você usar `defer` dentro de um `for`, os `defers` ficarão acumulados na memória e só executarão quando a função terminar. Se abrir 1.000 arquivos num loop e usar `defer file.Close()`, terá 1.000 arquivos abertos simultaneamente.

**A Solução:** Isolar a lógica do loop em uma função anônima (closure). Assim, o `defer` respeita o retorno daquela função interna.

```go
func processarArquivos(arquivos []string) {
    for _, nome := range arquivos {
        
        // Isolando o escopo com uma função anônima
        func() {
            file, _ := os.Open(nome)
            defer file.Close() // Fecha o arquivo assim que a função anônima acabar
            
            // Lógica de leitura do arquivo...
        }()
        
    }
}
```
### Pegadinha B: Fechar Recursos Cedo Demais
Outro erro é usar `defer` para fechar um recurso (como banco de dados) na mesma função cujo objetivo é **retornar** essa conexão aberta para o resto do sistema usar. O `defer` fechará a conexão antes que ela chegue ao destino.

```go
// ❌ ERRADO: A conexão será fechada antes do return ser efetivado!
func connectToDB() *sql.DB {
    db, _ := sql.Open("postgres", "...")
    
    defer db.Close() // O banco morre aqui
    
    return db // Retorna uma conexão fechada e inútil
}
```
## 5. O Poder do Defer
* **Limpeza de Recursos:** Excelente para fechar arquivos, conexões, e liberar `Mutex locks`, evitando repetição de código em cada possível `return` ou erro da sua função (adeus `goto` do C).
* **Garantia contra Pânico:** O `defer` é tão robusto que **sempre será executado**, mesmo que a sua função sofra um `panic` (um erro fatal durante a execução).