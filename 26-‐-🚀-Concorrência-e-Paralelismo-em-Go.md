# 🚀 Concorrência e Paralelismo em Go

Um dos maiores diferenciais do Go é o seu modelo de concorrência nativo, construído para ser simples e eficiente. Para dominar isso, primeiro precisamos separar dois conceitos fundamentais:

## 1. Concorrência vs. Paralelismo
* **Paralelismo:** É fazer múltiplas coisas ao **mesmo tempo**. (Ex: Um banco com 3 caixas atendendo 3 clientes simultaneamente). Exige múltiplos núcleos (cores) no processador.
* **Concorrência:** É lidar com múltiplas coisas de forma inteligente, sem ficar ocioso. (Ex: Um banco com 1 caixa; enquanto o cliente 1 liga para a esposa para descobrir a senha do cartão, o caixa pausa o atendimento dele e começa a atender o cliente 2).



Se o seu código é bem escrito de forma concorrente (evitando condições de corrida onde variáveis são alteradas de forma descontrolada), ele naturalmente rodará de forma paralela se o computador tiver múltiplos núcleos.

## 2. O que são Goroutines?
No sistema operacional, invocar uma *Thread* é pesado (consome Megabytes de memória). O Go resolve isso usando **Goroutines**, que são chamadas de *Green Threads*.
* **Leves:** Uma Goroutine consome apenas de 2 a 4 KB de memória inicial.
* **Go Scheduler:** O Go possui um gerenciador próprio que mapeia milhares de Goroutines leves em cima de poucas Threads reais do Sistema Operacional.



## 3. O Problema do Código Síncrono (Sequencial)
Ao fazer requisições HTTP de forma síncrona, o programa fica ocioso esperando o servidor remoto responder antes de iniciar a próxima requisição.

```go
import (
    "fmt"
    "net/http"
    "time"
)

func main() {
    start := time.Now()

    // Requisições sequenciais (Demora ~5 segundos)
    for i := 0; i < 10; i++ {
        resp, err := http.Get("[https://google.com](https://google.com)")
        if err != nil {
            panic(err)
        }
        
        // Boa prática: Sempre feche o body para liberar a conexão
        resp.Body.Close()
        fmt.Println("OK")
    }

    fmt.Println(time.Since(start))
}
```
## 4. Invocando Goroutines com a palavra-chave `go`
Para transformar uma execução síncrona em assíncrona, basta encapsular a lógica em uma função (ou *closure*) e colocar a palavra-chave `go` na frente.

**O Problema do Abandono:** Se você apenas jogar a palavra `go` num loop, o código terminará em microsegundos, mas nenhuma requisição será concluída. Por quê? Porque a função `main` principal não vai esperar as Goroutines terminarem; ela seguirá seu fluxo e encerrará o programa.

```go
func main() {
    start := time.Now()

    for i := 0; i < 10; i++ {
        // Dispara de forma concorrente
        go func() {
            resp, err := http.Get("https://google.com")
            if err == nil {
                resp.Body.Close()
                fmt.Println("OK")
            }
        }()
    }

    // O programa vai imprimir o tempo e encerrar ANTES das requisições terminarem
    fmt.Println(time.Since(start))
}
```
## 5. Sincronização com `sync.WaitGroup`
Para avisar a função `main` que ela precisa esperar o trabalho assíncrono terminar, usamos mecanismos de sincronização. O mais comum para esse cenário é o `WaitGroup`.



Ele funciona como um contador:
* `wg.Add(n)`: Informa quantos "trabalhos" devem ser esperados.
* `wg.Done()`: Informa que um trabalho terminou (normalmente chamado com `defer` para garantir que executará mesmo em caso de erro).
* `wg.Wait()`: Trava a execução do código atual até que o contador chegue a zero.

```go
import (
    "fmt"
    "net/http"
    "sync"
    "time"
)

func main() {
    start := time.Now()
    const n = 10

    // Declara o WaitGroup
    var wg sync.WaitGroup
    
    // Adiciona a quantidade de tarefas que vamos esperar
    wg.Add(n)

    for i := 0; i < n; i++ {
        go func() {
            // Garante que o sinal de "Terminei" será enviado ao final da função
            defer wg.Done()
            
            resp, err := http.Get("[https://google.com](https://google.com)")
            if err == nil {
                resp.Body.Close()
                fmt.Println("OK")
            }
        }()
    }

    // Trava a função main até que wg.Done() seja chamado 10 vezes
    wg.Wait()
    
    // Agora executa em ~2 segundos!
    fmt.Println(time.Since(start))
}
```
## 6. Overhead: Quando usar e quando NÃO usar
Goroutines são baratas, mas **não são de graça**. O processo de preparar uma Goroutine, agendar no Scheduler e gerenciar o `WaitGroup` possui um custo (Overhead).

* **Ótimo para:** Tarefas de I/O (Input/Output) com muita espera, como requisições de rede (HTTP), leitura de arquivos e chamadas de banco de dados.
* **Ruim para:** Tarefas simples de CPU (como somar `1 + 1` ou incrementar um contador em um loop). Fazer isso de forma concorrente deixará seu código *mais lento* devido ao overhead de sincronização do que se fosse feito sequencialmente. Em caso de dúvida, escreva um *Benchmark*!