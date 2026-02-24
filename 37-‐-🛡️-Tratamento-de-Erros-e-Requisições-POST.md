# 🛡️ Tratamento de Erros e Requisições POST

Ao construir uma API, não basta focar no "caminho feliz". Precisamos tratar adequadamente os cenários onde o cliente envia dados inválidos, busca recursos inexistentes ou tenta sobrecarregar o servidor.

## 1. Retornando Erros em Handlers HTTP
A biblioteca padrão do Go possui a função utilitária `http.Error`, que facilita o envio de uma mensagem de erro acompanhada de um Status Code (ex: `404 Not Found` ou `500 Internal Server Error`).

⚠️ **Atenção ao Content-Type:** A função `http.Error` altera automaticamente o cabeçalho `Content-Type` para `text/plain`. Se a sua API precisa responder estritamente em JSON, você deve construir a resposta de erro manualmente usando `w.WriteHeader` e `w.Write`.

```go
import (
    "encoding/json"
    "net/http"
)

func getUserHandler(w http.ResponseWriter, r *http.Request) {
    // Exemplo 1: Usando http.Error (Retorna texto puro)
    // http.Error(w, "Usuário não encontrado", http.StatusNotFound)
    // return

    // Exemplo 2: Retornando um Erro em formato JSON manualmente
    w.WriteHeader(http.StatusNotFound)
    respostaJSON := []byte(`{"erro": "Usuário não encontrado"}`)
    w.Write(respostaJSON)
}
```
## 2. Lendo o Corpo (Body) de Requisições POST e Segurança
Para criar um recurso (como um novo usuário), o cliente envia os dados no corpo (Body) da requisição POST. 



**O Perigo do `io.ReadAll`:** Nunca leia o corpo de uma requisição diretamente com `io.ReadAll` sem impor limites. Um cliente mal-intencionado pode enviar um payload de Gigabytes para esgotar a memória RAM do servidor.

**A Solução:** Use `http.MaxBytesReader` para "envelopar" o corpo da requisição e impor um limite rígido de tamanho (ex: 10.000 bytes). Se o limite for ultrapassado, ele interrompe a leitura e retorna um erro específico.

```go
import (
    "encoding/json"
    "errors"
    "net/http"
)

func createUserHandler(w http.ResponseWriter, r *http.Request) {
    // Limita a leitura do Body a no máximo 10.000 bytes
    r.Body = http.MaxBytesReader(w, r.Body, 10000)

    var user User // Sua struct de usuário
    
    // O json.NewDecoder já lê o Body e faz o parse diretamente para a struct
    err := json.NewDecoder(r.Body).Decode(&user)
    
    if err != nil {
        // Verifica se o erro foi causado pelo excesso de tamanho (Payload Too Large)
        var maxBytesErr *http.MaxBytesError
        if errors.As(err, &maxBytesErr) {
            http.Error(w, "Corpo da requisição muito grande", http.StatusRequestEntityTooLarge)
            return
        }
        
        // Outros erros de parse (ex: JSON mal formatado)
        http.Error(w, "JSON inválido", http.StatusUnprocessableEntity)
        return
    }

    // Sucesso na criação: Retorna 201 Created
    w.WriteHeader(http.StatusCreated)
}
```
## 3. O Alerta Vermelho: Condição de Corrida (Race Condition)
No exemplo da aula, simulamos um "banco de dados" usando um mapa (`map[int64]User`) em memória.



O servidor HTTP do Go é incrivelmente rápido e eficiente porque **cada requisição recebida é processada em sua própria Goroutine**. Ou seja, múltiplas requisições rodam de forma concorrente.

Se dois clientes fizerem uma requisição ao mesmo tempo: um tentando ler do mapa (GET) e outro tentando escrever no mapa (POST), ocorrerá uma **Condição de Corrida**. Mapas nativos do Go **não são seguros para concorrência (thread-safe)**. Essa operação simultânea causará um *Panic* fatal e derrubará o servidor instantaneamente. Em aplicações reais, resolvemos isso usando banco de dados reais ou mecanismos de sincronização (como *Mutexes*), que serão abordados nas próximas aulas.

```go
// ATENÇÃO: Código perigoso em um handler HTTP sem proteção de concorrência!

// map global ou injetado simulando um DB
// db[user.ID] = user // <- ESCREVER aqui enquanto outra Goroutine lê causará PANIC
```