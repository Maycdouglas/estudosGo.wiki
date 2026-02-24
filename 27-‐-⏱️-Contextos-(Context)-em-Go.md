# ⏱️ Contextos (Context) em Go

O pacote `context` fornece uma interface padronizada e incrivelmente poderosa para gerenciar concorrência, propagar sinais de cancelamento e definir prazos (*timeouts* e *deadlines*) entre múltiplas Goroutines.



## 1. Criando e Cancelando Contextos
A raiz de toda árvore de contextos começa com o `context.Background()`. A partir dele, derivamos novos contextos com comportamentos específicos.

Para evitar que uma operação trave o sistema indefinidamente (ex: uma API externa fora do ar), usamos o `context.WithTimeout`. Ele retorna um novo contexto e uma **função de cancelamento**, que deve ser chamada no final (usualmente via `defer`) para liberar os recursos atrelados a ele.

```go
import (
    "context"
    "time"
)

func main() {
    // Cria um contexto base (vazio)
    ctxBase := context.Background()

    // Deriva um contexto com limite de tempo (5 segundos)
    ctx, cancel := context.WithTimeout(ctxBase, 5*time.Second)
    
    // É fundamental chamar a função de cancelamento para evitar vazamento de memória
    defer cancel() 
}
```
## 2. Atrelando Contextos a Requisições HTTP
Para que o limite de tempo faça efeito numa requisição de rede, não podemos usar métodos curtos como `http.Get`. Precisamos montar a requisição manualmente e "injetar" o contexto nela através da função `http.NewRequestWithContext`.



```go
import (
    "context"
    "net/http"
)

func fazerRequisicao(ctx context.Context, url string) {
    // Cria a requisição atrelada ao contexto com timeout
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        panic(err)
    }

    // Executa a requisição usando o cliente HTTP padrão
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        // O erro vai cair aqui caso o timeout seja atingido antes do servidor responder
        panic(err)
    }
    
    // Boa prática: fechar o body para liberar a conexão no final
    defer resp.Body.Close()
}
```
## 3. Simulando Lentidão em Testes com `httptest`
Para testar fluxos de concorrência e *timeouts* de forma confiável, o Go possui o pacote nativo `net/http/httptest`. Ele permite subir um servidor HTTP de mentira durante a execução do programa.

Com o `time.Sleep`, podemos forçar esse servidor a demorar para responder, garantindo que o nosso timeout de teste estoure com sucesso.

```go
import (
    "fmt"
    "net/http"
    "net/http/httptest"
    "time"
)

func criarServidorLento() *httptest.Server {
    // Cria um servidor de teste que dorme por 10 segundos antes de responder
    return httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        time.Sleep(10 * time.Second)
        fmt.Fprintln(w, "Hello World")
    }))
}
```
## 4. Tratamento Específico do Erro de Timeout
Quando o tempo do contexto expira, a operação de rede é interrompida e retorna um erro. Em vez de simplesmente gerar um pânico genérico, a prática correta (conforme aprendemos na aula de Erros) é identificar se a falha foi especificamente um *timeout*.

Fazemos isso comparando o erro recebido com o erro sentinela `context.DeadlineExceeded` usando a função `errors.Is`.

```go
import (
    "context"
    "errors"
    "fmt"
)

func tratarErro(err error) {
    if err != nil {
        // Verifica especificamente se a falha foi por causa do tempo excedido
        if errors.Is(err, context.DeadlineExceeded) {
            fmt.Println("A requisição demorou demais (Timeout)!")
            return
        }
        
        // Fluxo para outros erros genéricos de rede/servidor
        fmt.Println("Erro desconhecido:", err)
    }
}
```
