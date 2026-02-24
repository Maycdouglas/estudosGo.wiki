# 🔀 Rotas Avançadas e Parâmetros com Chi

Ao construir APIs, é extremamente comum precisarmos extrair variáveis dinâmicas diretamente da URL (os chamados *Path Parameters*, como um ID de usuário ou produto). O roteador `chi` facilita bastante esse processo de extração.

Para resgatar o valor de um parâmetro de caminho, definimos a chave entre chaves na rota (`{id}`) e utilizamos a função `chi.URLParam()`, passando o request e o nome exato da chave.

```go
import (
    "fmt"
    "net/http"
    "[github.com/go-chi/chi/v5](https://github.com/go-chi/chi/v5)"
)

func main() {
    r := chi.NewRouter()

    // Rota esperando um parâmetro chamado "id"
    r.Get("/api/users/{id}", func(w http.ResponseWriter, req *http.Request) {
        // Extrai o parâmetro "id" da URL
        userID := chi.URLParam(req, "id")
        
        fmt.Println("O ID processado foi:", userID)
    })
    
    http.ListenAndServe(":8080", r)
}
```
## Validação de Rotas com Expressões Regulares (Regex)

O código anterior resolve o problema da extração, mas possui uma falha lógica de validação: ele aceita *qualquer* valor. Se um cliente enviar `/api/users/abc`, o valor alfanumérico "abc" será processado como um ID. Se o seu banco de dados espera que o ID seja estritamente um número, isso gerará erros na sua aplicação.



Para blindar sua API logo na camada de roteamento, o `chi` permite embutir **Expressões Regulares (Regex)** diretamente na definição da rota. A sintaxe é simples: coloque dois pontos (`:`) após o nome do parâmetro, seguido da sua regra Regex.

```go
func main() {
    r := chi.NewRouter()

    // O parâmetro "id" agora exige obrigatoriamente dígitos de 0 a 9 (um ou mais)
    // O sinal '+' significa que deve haver pelo menos um dígito
    r.Get("/api/users/{id:[0-9]+}", func(w http.ResponseWriter, req *http.Request) {
        userID := chi.URLParam(req, "id")
        
        w.Write([]byte("Buscando usuário numérico: " + userID))
    })
}
```
### O Comportamento Automático do Roteador

A aplicação de Regex traz um comportamento muito elegante para o controle de fluxo da requisição:
* Se a requisição for para `/api/users/123`, a regra dá *match* perfeitamente e o *handler* é acionado.
* Se a requisição for para `/api/users/abc`, a regra falha. O roteador entende que simplesmente **não existe** uma rota configurada para aquele caminho específico e retorna automaticamente um erro **HTTP 404 (Page Not Found)**.

Essa técnica tira a responsabilidade de dentro do seu *handler*. Você não precisa mais escrever código manual (`if id não é numero { return 400 }`) apenas para checar formatos de URL básicos, deixando suas funções muito mais limpas.