# 🐿️ Roteamento Avançado com o Chi Router

Para criar APIs robustas e organizadas, a biblioteca `chi` é uma excelente escolha. Ela é 100% compatível com a biblioteca padrão (`net/http`) e traz recursos essenciais de forma nativa, como agrupamento de rotas e *middlewares* prontos para uso.

## 1. Instalação e Configuração Básica
Para adicionar uma dependência externa no seu projeto Go, utilizamos o comando `go get`. Ele baixa o pacote e atualiza automaticamente os arquivos `go.mod` e `go.sum` do seu módulo.

```bash
go get [github.com/go-chi/chi/v5](https://github.com/go-chi/chi/v5)
```

Após a instalação, podemos substituir o http.NewServeMux() pelo roteador do Chi. O código se mantém familiar, mas ganhamos acesso aos métodos específicos de cada verbo HTTP (como .Get() e .Post()).

```go
import (
    "fmt"
    "net/http"
    "time"
    
    // Importa a versão 5 (major version mais recente)
    "[github.com/go-chi/chi/v5](https://github.com/go-chi/chi/v5)"
)

func main() {
    // Inicializa o roteador do Chi
    r := chi.NewRouter()

    // Registra uma rota GET simples (a assinatura do handler continua nativa)
    r.Get("/horario", func(w http.ResponseWriter, req *http.Request) {
        fmt.Fprintln(w, time.Now())
    })

    // Inicia o servidor usando o roteador do Chi
    http.ListenAndServe(":8080", r)
}
```
## 2. Middlewares Integrados
Uma das grandes vantagens de usar um roteador focado como o Chi é não precisar escrever os middlewares utilitários do zero. O subpacote `middleware` do Chi já traz dezenas de ferramentas prontas para produção:



* **`Logger`**: Registra no terminal os detalhes de cada requisição recebida (método, rota, IP, status e tempo de execução).
* **`Recoverer`**: Extremamente importante. Se algum endpoint causar um *Panic*, este middleware intercepta a falha, loga o erro e retorna um HTTP 500 para o cliente, **impedindo que o servidor inteiro crashe** e saia do ar.
* **`RequestID`**: Injeta um ID único em cada requisição para facilitar o rastreamento do fluxo nos logs.

```go
import "github.com/go-chi/chi/v5/middleware"

func main() {
    r := chi.NewRouter()

    // Injetando middlewares globalmente para interceptar todas as rotas
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger)
    r.Use(middleware.Recoverer) 

    // r.Get(...)
}
```
## 3. Agrupamento e Versionamento de Rotas (`r.Route`)
Conforme a API cresce, deixar todas as rotas soltas na função principal torna a manutenção um pesadelo. O Chi possui o método `.Route()`, que permite agrupar rotas sob um mesmo prefixo de URL (como `/api/v1`), criando sub-roteadores muito organizados.

```go
func main() {
    r := chi.NewRouter()

    // Cria um grupo sob o prefixo "/api"
    r.Route("/api", func(r chi.Router) {
        
        // Subgrupo para versionamento de API (fica: /api/v1/...)
        r.Route("/v1", func(r chi.Router) {
            
            // Esta rota responde exclusivamente em: GET /api/v1/users
            r.Get("/users", func(w http.ResponseWriter, req *http.Request) {
                w.Write([]byte("Lista de usuários V1"))
            })
        })
    })
}
```
## 4. Agrupamento por Comportamento (`r.Group` e Basic Auth)
Às vezes você não quer criar um prefixo na URL, mas quer agrupar rotas para aplicar um middleware apenas a um grupo específico (por exemplo: separar rotas públicas de rotas restritas que exigem login).



Podemos usar o `r.Group()` para criar um bloco isolado e aplicar o middleware `BasicAuth` nativo do Chi. O *Basic Auth* lê o cabeçalho `Authorization` da requisição e valida o usuário e a senha fornecidos.

```go
func main() {
    r := chi.NewRouter()

    // Rota Pública (não passa pela autenticação)
    r.Get("/publico", func(w http.ResponseWriter, req *http.Request) {
        w.Write([]byte("Todos podem ver!"))
    })

    // Grupo de Rotas Protegidas
    r.Group(func(a chi.Router) {
        // Aplica o middleware de Autenticação Básica APENAS para quem está dentro deste Group
        // O mapa define credenciais válidas: Usuário "admin", Senha "admin"
        a.Use(middleware.BasicAuth("Área Restrita", map[string]string{
            "admin": "admin",
        }))

        // Rota Privada (Para testar via curl: curl -u admin:admin localhost:8080/admin/ping)
        a.Get("/admin/ping", func(w http.ResponseWriter, req *http.Request) {
            w.Write([]byte("Acesso autorizado (Status 200 OK)"))
        })
    })
}
```

