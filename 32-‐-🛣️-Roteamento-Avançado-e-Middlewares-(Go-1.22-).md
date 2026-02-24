# 🛣️ Roteamento Avançado e Middlewares (Go 1.22+)

Até a versão 1.21 do Go, o roteador padrão (`ServeMux`) era muito básico. Se você registrasse uma rota `/healthcheck`, ela aceitaria requisições de **qualquer método** (GET, POST, DELETE...). Para restringir, você precisava criar blocos `switch` manuais inspecionando o `r.Method`. 

A partir do **Go 1.22**, a biblioteca padrão recebeu uma atualização massiva, permitindo filtrar métodos e extrair parâmetros de rota de forma nativa e limpa.



## 1. Filtragem Nativa de Métodos HTTP
Agora, você pode simplesmente colocar o verbo HTTP seguido de um espaço antes da definição da rota. O roteador fará o bloqueio automaticamente, retornando um status `405 Method Not Allowed` se o cliente usar o método errado.

```go
import (
    "fmt"
    "net/http"
)

func main() {
    mux := http.NewServeMux()

    // O roteador agora aceita apenas requisições POST nesta rota
    mux.HandleFunc("POST /healthcheck", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello World via POST")
    })
    
    // Inicia o servidor...
    http.ListenAndServe(":8080", mux)
}
```
## 2. Parâmetros de Caminho (Path Parameters)
Outra grande dor resolvida no Go 1.22 foi a extração de variáveis dinâmicas da URL (ex: `/users/123`). Antes, os desenvolvedores precisavam usar `strings.Split` para quebrar a URL e encontrar o ID.

Agora, basta usar chaves `{nome_da_variavel}` na declaração da rota e extrair o valor dentro do handler usando o método `r.PathValue()`.

```go
import (
    "fmt"
    "net/http"
)

func main() {
    mux := http.NewServeMux()

    // Rota com Path Parameter {id} definido
    mux.HandleFunc("GET /api/users/{id}", func(w http.ResponseWriter, r *http.Request) {
        // Extrai o valor dinâmico passado na URL
        userId := r.PathValue("id")
        
        fmt.Fprintf(w, "Buscando dados do usuário: %s\n", userId)
    })
}
```
## 3. Criando Middlewares Nativos
Middlewares são funções que "interceptam" a requisição antes dela chegar ao seu handler final (ou a resposta antes de voltar ao cliente). São essenciais para tarefas globais como Autenticação, Logs e tratamento de CORS.



Em Go, criamos middlewares usando o padrão de **High Order Functions** (funções que recebem e retornam outras funções). Um middleware recebe o próximo `http.Handler` da fila (`next`), faz o que precisa fazer, e chama `next.ServeHTTP(w, r)` para continuar o fluxo.

### Exemplo: Middleware de Log de Tempo de Execução

```go
import (
    "fmt"
    "net/http"
    "time"
)

// O Middleware recebe um Handler e retorna um Handler
func loggerMiddleware(next http.Handler) http.Handler {
    // Retorna uma função anônima que satisfaz a interface do Handler
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // 1. Ação ANTES do Request ser processado
        inicio := time.Now()

        // 2. Passa a bola para frente (chama o endpoint real ou o próximo middleware)
        next.ServeHTTP(w, r)

        // 3. Ação DEPOIS do Request ser processado
        duracao := time.Since(inicio)
        fmt.Printf("[%s] %s demorou %v\n", r.Method, r.URL.String(), duracao)
    })
}

func main() {
    mux := http.NewServeMux()
    mux.HandleFunc("GET /api/ping", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "pong")
    })

    // "Embrulha" (wrap) o nosso roteador principal com o middleware
    handlerComLog := loggerMiddleware(mux)

    // Passamos o roteador já embrulhado para o servidor
    http.ListenAndServe(":8080", handlerComLog)
}
```
