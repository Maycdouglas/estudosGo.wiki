# 📦 Organização de Roteadores e Respostas em JSON

À medida que a API cresce, manter as funções anônimas (inline) diretamente na declaração das rotas torna o código ilegível. O primeiro passo para uma arquitetura limpa é extrair a lógica para funções nomeadas (Handlers).

## 1. Injeção de Dependências com Funções de Ordem Superior
A assinatura padrão de um handler no Go exige estritamente `(w http.ResponseWriter, r *http.Request)`. Mas como fazemos para passar o acesso ao Banco de Dados (neste exemplo, um `map` simulado) para dentro do handler sem quebrar essa regra ou recorrer a variáveis globais (*Singletons*)?



A solução mais elegante é usar uma **Higher-Order Function** (Função de Ordem Superior). Criamos uma função que recebe o banco de dados como parâmetro e **retorna** a função handler configurada. O handler retornado lembrará do banco de dados graças ao conceito de *Closure*.

```go
import (
    "fmt"
    "net/http"
)

type User struct {
    ID       int64
    Username string
    Password string
    Role     string
}

// A função recebe a dependência (DB) e retorna o Handler HTTP
func handleGetUsers(db map[int64]User) http.HandlerFunc {
    // Retorna a função com a assinatura nativa
    return func(w http.ResponseWriter, r *http.Request) {
        // Aqui dentro temos acesso tanto ao 'w' e 'r', quanto ao 'db'
        fmt.Fprintln(w, "Acesso ao DB liberado!")
    }
}

func main() {
    // Simulando um banco de dados
    db := map[int64]User{
        1: {ID: 1, Username: "admin", Password: "123", Role: "admin"},
    }

    mux := http.NewServeMux()
    // Injetando a dependência na montagem da rota
    mux.HandleFunc("GET /users/{id:[0-9]+}", handleGetUsers(db))
}
```
## 2. Extração de Parâmetros e o Perigo de Ignorar Erros
Para buscar o usuário, precisamos extrair o ID da URL. Como o valor vem como `string`, usamos o pacote `strconv` para convertê-lo em `int64`.

⚠️ **Alerta de Segurança:** Mesmo que o Regex na rota (`[0-9]+`) garanta que o cliente enviará apenas números, você **nunca deve ignorar o erro** do `strconv.ParseInt` usando o *blank identifier* (`_`). Se o cliente enviar um número absurdamente grande que ultrapasse o limite de 64 bits (Overflow), a conversão falhará, retornará um erro `out of range` e o valor da sua variável será zerado, causando comportamentos inesperados (ou crashes) no sistema.

```go
import (
    "net/http"
    "strconv"
)

func handleGetUsers(db map[int64]User) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        idStr := r.PathValue("id") // ou chi.URLParam(r, "id")
        
        // Conversão de String para Int64 (Base 10, 64 bits)
        id, err := strconv.ParseInt(idStr, 10, 64)
        if err != nil {
            // Tratamento correto do erro de conversão (ex: número gigantesco)
            http.Error(w, "ID inválido", http.StatusBadRequest)
            return
        }
        
        // Busca no banco de dados (map)
        usuario, ok := db[id]
        if !ok {
            http.Error(w, "Usuário não encontrado", http.StatusNotFound)
            return
        }
    }
}
```
## 3. Retornando JSON e Configurando Cabeçalhos
Para enviar o usuário de volta ao cliente em formato JSON, usamos a função `json.Marshal()`, que transforma a nossa *Struct* num slice de bytes (`[]byte`). Em seguida, escrevemos esses bytes na resposta usando o `w.Write()`.

Para que o cliente (ou o navegador) saiba que está recebendo um JSON e não um texto comum, precisamos obrigatoriamente setar o cabeçalho `Content-Type` para `application/json`. Para não repetir isso em todas as rotas da API, a melhor prática é colocar essa instrução de cabeçalho dentro de um **Middleware**.

```go
import (
    "encoding/json"
    "net/http"
)

// Middleware que força a resposta como JSON
func JSONMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        next.ServeHTTP(w, r)
    })
}

func handleGetUsers(db map[int64]User) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        // ... (lógica de extração e busca omitida para brevidade) ...
        usuario := db[1] 

        // Converte a struct Go para JSON
        data, err := json.Marshal(usuario)
        if err != nil {
            panic(err) // Em produção, retorne um Erro 500
        }

        // Escreve os bytes do JSON de volta para o cliente
        w.Write(data)
    }
}
```
## 4. Otimização Profissional com JSON Struct Tags
Por padrão, o `json.Marshal` serializa todos os campos exportados (com letra maiúscula) da Struct. Isso pode causar vazamento de dados sensíveis ou bugs de tipagem no lado do cliente. Usamos as *Struct Tags* para controlar a serialização.



### A. Ocultando Dados Sensíveis (`json:"-"`)
Nunca devemos retornar a senha do usuário na requisição. A tag `-` instrui o serializador do Go a **ignorar completamente** o campo.

### B. O Problema da Perda de Precisão Numérica (`json:",string"`)
Este é um problema clássico de arquitetura de sistemas distribuídos: a especificação do formato JSON não define tipos numéricos rígidos (tudo é tratado como número de ponto flutuante de precisão dupla no JavaScript do lado do cliente). 

Se você enviar um `int64` muito grande (como os IDs de bancos de dados modernos ou os *Snowflakes* do Discord), o JavaScript do navegador vai truncar o número e corromper o ID. Para evitar isso, adicionamos a flag `,string` na tag. Ela diz ao Go para manter a variável como `int64` no backend, mas serializá-la como `string` (entre aspas) no payload do JSON.

```go
// Estrutura blindada para tráfego seguro de dados
type User struct {
    // Envia a chave "id" como string no JSON ("id": "9223372036854775807")
    ID       int64  `json:"id,string"` 
    
    // Altera a chave para minúsculo no JSON ("username": "admin")
    Username string `json:"username"`  
    
    // Ignora o campo na serialização (A senha não vaza no JSON)
    Password string `json:"-"`         
    
    Role     string `json:"role"`
}
```