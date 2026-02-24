# 🌐 Fundamentos de HTTP para APIs

Antes de construirmos servidores, é essencial entender o protocolo que rege a web. O **HTTP** (Hypertext Transfer Protocol) é a base da comunicação entre um **Cliente** (quem pede a informação, como um navegador ou um app) e um **Servidor** (quem processa e devolve a informação).


Embora existam outros protocolos (SMTP para e-mail, FTP para arquivos, WebSockets para tempo real), o HTTP é o padrão absoluto para APIs RESTful. No fundo, toda essa comunicação se resume a enviar e receber bytes através da rede, seguindo um formato (protocolo) que ambos os lados consigam decodificar.

```go
import "net/http"

func main() {
    // O seu programa atuando como Cliente fazendo uma requisição HTTP para um Servidor
    resposta, err := http.Get("[https://google.com](https://google.com)")
    if err != nil {
        panic(err)
    }
    defer resposta.Body.Close()
}
```
## 1. Verbos (Métodos) e Status HTTP

Toda requisição HTTP carrega uma **intenção**, definida pelo Verbo HTTP:
* **GET:** Buscar/Ler informações (não altera nada no servidor).
* **POST:** Criar um novo recurso (ex: cadastrar um novo cliente).
* **PUT/PATCH:** Atualizar um recurso existente.
* **DELETE:** Remover um recurso.

Em contrapartida, o servidor responde com um **Status Code** para indicar o que aconteceu com aquela intenção:
* **200 OK:** Sucesso.
* **201 Created:** Sucesso na criação (geralmente após um POST).
* **404 Not Found:** O recurso ou a rota não existe.
* **500 Internal Server Error:** Falha inesperada do lado do servidor.

*(Dica: A documentação da MDN Web Docs é a melhor referência para consultar a lista completa de Status e Métodos HTTP).*

```go
import (
    "fmt"
    "net/http"
)

func verificarStatus() {
    resp, _ := http.Get("https://api.exemplo.com/dados")
    
    // O Go possui constantes nativas para os Status HTTP na standard lib
    if resp.StatusCode == http.StatusOK { // 200
        fmt.Println("Sucesso absoluto!")
    } else if resp.StatusCode == http.StatusNotFound { // 404
        fmt.Println("A rota não foi encontrada.")
    }
}
```
## 2. Rotas (Endpoints) e Parâmetros

A URL diz ao servidor *onde* você quer executar a ação. Ela é dividida em **Rotas (Endpoints)** e **Parâmetros**.

Imagine que estamos construindo a API de um aplicativo de delivery.
* **Rota Base:** `/api/restaurantes` (Retorna a lista de restaurantes).
* **Path Parameters (Parâmetros de Caminho):** São dinâmicos e fazem parte da URL para identificar um recurso específico. 
    * Ex: `/api/restaurantes/123` (Busca exclusivamente o restaurante de ID 123).
* **Query Parameters (Parâmetros de Busca):** Vêm no final da URL após uma interrogação `?`, funcionando como filtros opcionais em formato chave-valor. 
    * Ex: `/api/restaurantes?limit=10&categoria=pizza` (Traz no máximo 10 restaurantes filtrados por pizza).

```go
import (
    "fmt"
    "net/http"
)

func criarRequisicao() {
    // Exemplo de montagem de URL com Path Parameter e Query Parameter
    req, _ := http.NewRequest("GET", "[https://api.delivery.com/restaurantes/123](https://api.delivery.com/restaurantes/123)", nil)
    
    // Adicionando um Query Parameter (?limit=10) programaticamente no Go
    query := req.URL.Query()
    query.Add("limit", "10")
    req.URL.RawQuery = query.Encode()
    
    fmt.Println(req.URL.String()) 
    // Saída: [https://api.delivery.com/restaurantes/123?limit=10](https://api.delivery.com/restaurantes/123?limit=10)
}
```
## 3. Headers (Cabeçalhos) e Body (Corpo)

Tanto a Requisição quanto a Resposta possuem duas áreas de dados: os Headers e o Body.



### Headers
São metadados invisíveis para o usuário final, mas cruciais para a negociação entre cliente e servidor. 
* **`Content-Type`**: Diz qual é o formato do corpo da mensagem. Se for `application/json`, o servidor sabe que precisa decodificar um JSON. Se for `text/html; charset=utf-8`, ele espera HTML na codificação UTF-8.
* **`Authorization`**: É onde enviamos tokens de segurança (como JWT) para provar que o cliente tem permissão para acessar aquele dado.

### Body
É a "carga útil" (payload). Numa requisição `GET`, geralmente o corpo é vazio. Num `POST`, o corpo carrega os dados que queremos salvar (ex: o JSON com os dados do cliente). Na Resposta, o corpo é a informação em si (o HTML do Google, a lista de restaurantes em JSON, etc.).

```go
import "net/http"

func enviarDados() {
    req, _ := http.NewRequest("POST", "https://api.delivery.com/clientes", nil)
    
    // Adicionando Headers à requisição
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Authorization", "Bearer meutoken123")
    
    // Executa a chamada...
    cliente := &http.Client{}
    cliente.Do(req)
}
```