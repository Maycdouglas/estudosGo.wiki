# 🖥️ Criando um Servidor HTTP Nativo em Go

Uma das grandes belezas da linguagem Go é que sua biblioteca padrão é tão completa e robusta que você não precisa instalar frameworks de terceiros (como Express no Node.js ou Spring no Java) para subir um servidor web funcional e pronto para produção.

Você pode expor o servidor Go diretamente para a internet ou colocá-lo atrás de um *Reverse Proxy* (como Nginx ou Apache).

## 1. O Roteador (Multiplexer / Mux)
Para que o servidor saiba o que fazer quando receber uma requisição em uma rota específica (ex: `/healthcheck`), precisamos de um roteador. No Go, a biblioteca padrão chama isso de **ServeMux** (Multiplexer).



Criamos o roteador e registramos nossas rotas usando o método `HandleFunc`. Toda função que responde a uma requisição HTTP em Go deve obrigatoriamente receber dois parâmetros:
1.  **`http.ResponseWriter` (`w`)**: A "caneta" que usamos para escrever a resposta que será enviada de volta ao cliente.
2.  **`*http.Request` (`r`)**: Os dados da requisição que o cliente enviou (URL, headers, corpo, parâmetros).

```go
import (
    "fmt"
    "net/http"
)

func main() {
    // 1. Instancia um novo Multiplexer (Roteador)
    mux := http.NewServeMux()

    // 2. Registra a rota e a função que irá lidar com ela (Handler)
    mux.HandleFunc("/healthcheck", func(w http.ResponseWriter, r *http.Request) {
        // Escreve "Hello World" na resposta do cliente
        fmt.Fprintln(w, "Hello World")
    })
}
```
## 2. Configurando o Servidor e Timeouts (Segurança)
Com o roteador pronto, precisamos instanciar o servidor em si através da estrutura `http.Server`. Nela, definimos a porta de acesso e acoplamos o nosso `mux`.



⚠️ **Atenção aos Timeouts:** Se você for expor seu servidor na internet, é **obrigatório** configurar os *timeouts*. Se você deixar os valores zerados (infinitos), usuários mal-intencionados podem abrir conexões e enviar dados de forma extremamente lenta (ataques como o *Slowloris*), travando todos os recursos do seu servidor.

* **`ReadTimeout`**: Tempo máximo para ler a requisição inteira do cliente (headers + body).
* **`WriteTimeout`**: Tempo máximo permitido para escrever a resposta de volta.
* **`IdleTimeout`**: Tempo que uma conexão TCP pode ficar aberta sem fazer nada, aguardando uma próxima requisição do mesmo cliente (reutilização de conexão).

```go
import "time"

// ... continuação da função main ...

    // 3. Configura a estrutura do Servidor
    srv := &http.Server{
        Addr:         ":8080", // Ouve na porta 8080 (em qualquer IP)
        Handler:      mux,     // Delega o controle de rotas para o nosso Mux
        ReadTimeout:  10 * time.Second, // Proteção contra requisições lentas
        WriteTimeout: 10 * time.Second,
        IdleTimeout:  1 * time.Minute,  // Mantém a conexão viva por 1 min para eficiência
    }
```
## 3. Iniciando o Servidor e Tratamento de Fechamento
Para fazer o servidor começar a escutar as requisições na porta definida, chamamos o método `ListenAndServe()`.

* **Comportamento de Bloqueio (Blocking):** Essa função trava a execução do código. Qualquer linha escrita depois dela só será executada se o servidor for desligado.
* **Tratando o Erro de Fechamento:** O método sempre retorna um erro quando para de rodar. Se o servidor for desligado intencionalmente (via código ou ao derrubar o programa), o erro retornado será `http.ErrServerClosed`. Precisamos usar `errors.Is` para ignorar esse erro específico, garantindo que a aplicação não cause um *panic* durante um desligamento normal (*graceful shutdown*).

```go
import "errors"

// ... continuação da função main ...

    // 4. Inicia o servidor (a execução do programa trava nesta linha)
    err := srv.ListenAndServe()

    // 5. Tratamento para evitar pânico durante um desligamento esperado
    if err != nil {
        if errors.Is(err, http.ErrServerClosed) {
            fmt.Println("Servidor foi fechado com sucesso.")
        } else {
            // Se for outro erro de rede (ex: porta já em uso), gera o pânico
            panic(err)
        }
    }
}
```