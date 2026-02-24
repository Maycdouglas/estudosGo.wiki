# 📦 Padronizando Respostas JSON em Go

Em APIs robustas, é uma boa prática que todas as respostas (sejam de sucesso ou de erro) sigam uma mesma estrutura contratual (Payload). Isso facilita o tratamento de dados no Front-end (React, Vue, etc).

## 1. A Estrutura Base (Payload) e a Tag `omitempty`
Criaremos uma *struct* genérica `Response` que abrigará tanto a mensagem de erro quanto os dados de sucesso (usando a interface vazia `any` para suportar qualquer tipo de dado).



Para evitar que o cliente receba um campo "Erro" vazio em caso de sucesso, ou um campo "Data" nulo em caso de erro, usamos a *struct tag* `,omitempty` (Omitir se Vazio). 

* **Comportamento:** Durante o `json.Marshal`, se a variável contiver o "Zero Value" do seu tipo (ex: `""` para strings, `nil` para ponteiros ou interfaces), o Go **não incluirá** a chave correspondente no JSON final.

```go
type Response struct {
    // Se o erro estiver vazio (""), a chave "erro" não aparecerá no JSON
    Error string `json:"erro,omitempty"` 
    
    // Se os dados forem nulos (nil), a chave "data" não aparecerá no JSON
    Data  any    `json:"data,omitempty"` 
}
```
## 2. Centralizando a Lógica de Resposta JSON
Escrever a conversão com `json.Marshal`, tratar o erro de serialização e usar o `w.Write` em todos os endpoints gera muito código repetido (*Boilerplate*). O ideal é abstrair isso em uma função ajudante (*Helper Function*).

Nesta função, se a própria serialização do JSON falhar (por um tipo incompatível, por exemplo), nós chamamos a própria função recursivamente para retornar um erro `500 Internal Server Error` genérico.

```go
import (
    "encoding/json"
    "fmt"
    "net/http"
)

// Helper function para padronizar e enviar JSON
func sendJSON(w http.ResponseWriter, resp Response, status int) {
    w.Header().Set("Content-Type", "application/json")

    // Tenta serializar o objeto Response
    data, err := json.Marshal(resp)
    
    if err != nil {
        // Se a serialização falhar, loga no servidor e retorna Erro 500
        fmt.Println("Erro ao serializar JSON:", err)
        
        // Chamada recursiva controlada para enviar mensagem genérica de erro
        sendJSON(w, Response{Error: "Internal Server Error"}, http.StatusInternalServerError)
        return
    }

    w.WriteHeader(status)
    w.Write(data)
}
```
## 3. Limpando os Handlers
Com a função de ajuda pronta, nossos roteadores (*handlers*) ficam extremamente enxutos, focados apenas na regra de negócio, delegando a responsabilidade de "como escrever na rede" para o `sendJSON`.

```go
func handleGetUser(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "id")
    
    // Simula uma busca onde o usuário "1" não foi encontrado
    if id == "1" {
        sendJSON(w, Response{Error: "Usuário não encontrado"}, http.StatusNotFound)
        return
    }

    // Em caso de sucesso, o campo Error é omitido do JSON automaticamente
    usuario := User{ID: "2", Username: "pedro"}
    sendJSON(w, Response{Data: usuario}, http.StatusOK)
}
```