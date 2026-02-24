# 🎛️ Customizando Requisições HTTP em Go

Quando usamos as funções simplificadas como `http.Get()` ou `http.Post()`, perdemos o controle sobre os detalhes da requisição (como cabeçalhos de autenticação, formato de resposta esperado, etc.). Para ter controle total, precisamos construir o objeto `Request` manualmente antes de enviá-lo.

## 1. Construindo um Request Manualmente
Para criar uma requisição detalhada, usamos `http.NewRequest()`. 

> **Dica de Boa Prática:** Em vez de digitar strings como `"GET"` ou `"POST"`, use as constantes nativas do pacote HTTP (como `http.MethodGet`). Isso evita erros de digitação.

```go
import (
    "fmt"
    "net/http"
)

func criarRequest() {
    // Parâmetros: Método, URL e Body (nulo neste caso)
    req, err := http.NewRequest(http.MethodGet, "[https://google.com](https://google.com)", nil)
    if err != nil {
        panic(err)
    }
    
    // O objeto 'req' agora está pronto para ser configurado antes do envio
    fmt.Println(req.Method)
}
```
## 2. Configurando Cabeçalhos (Headers)
Com o objeto `Request` em mãos, podemos acessar o campo `req.Header` para configurar os metadados da nossa chamada. Os Headers **não são case-sensitive** (maiusculas ou minúsculas não importam).

Existem dois métodos principais para manipular Headers:
* **`Set(chave, valor)`**: Cria o header. Se ele já existir, **sobrescreve** o valor anterior.
* **`Add(chave, valor)`**: Adiciona um novo valor ao header. Se ele já existir, mantém o anterior e cria uma lista de valores para aquela chave.

```go
func configurarHeaders(req *http.Request) {
    // Informa ao servidor que o cliente espera uma resposta em JSON
    req.Header.Set("Accept", "application/json")
    
    // Envia um token de autenticação
    req.Header.Set("Authorization", "Bearer meu-token-super-secreto")
}
```
## 3. Executando o Request Customizado
Como não estamos mais usando a função `http.Get()`, precisamos de um "Cliente" para executar o nosso Request recém-montado. O Go fornece um cliente padrão pronto para uso: o `http.DefaultClient`.

Usamos o método `Do()` do cliente, passando o nosso Request como argumento. A partir daí, o fluxo de leitura da resposta é idêntico ao que já conhecemos.

```go
import (
    "io"
    "net/http"
)

func executarRequest(req *http.Request) {
    // O cliente pega a requisição configurada e a envia pela rede
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        panic(err)
    }
    
    // Sempre feche o body!
    defer resp.Body.Close()
    
    data, _ := io.ReadAll(resp.Body)
    fmt.Println(string(data))
}
```
## 4. O Request Atrelado a um Contexto (Timeouts)
Um problema sério em sistemas distribuídos ocorre quando você faz uma requisição para um servidor que travou. Se ele não fechar a conexão, seu código ficará preso ("pendurado") indefinidamente esperando uma resposta. 

Para evitar isso, **sempre** atrele suas requisições a um `Context` com limite de tempo (*Timeout*). Em vez de `http.NewRequest`, usamos `http.NewRequestWithContext`.

```go
import (
    "context"
    "errors"
    "net/http"
    "time"
)

func requestComTimeout() {
    // Cria um contexto que expira automaticamente em 5 segundos
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel() // Libera recursos do contexto ao fim da função

    // Atrela a requisição a este contexto
    req, _ := http.NewRequestWithContext(ctx, http.MethodGet, "https://api-demorada.com", nil)

    // Se o servidor demorar mais de 5 segundos, o .Do() retornará um erro imediatamente
    resp, err := http.DefaultClient.Do(req)
    
    if err != nil {
        // Verifica se o erro foi causado especificamente pelo estouro do tempo
        if errors.Is(err, context.DeadlineExceeded) {
            fmt.Println("Erro: O servidor demorou demais para responder (Timeout)!")
            return
        }
        panic(err)
    }
    defer resp.Body.Close()
}
```