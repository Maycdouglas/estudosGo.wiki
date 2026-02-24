# 📋 Logs Estruturados em Go (`slog`)

Imprimir erros e informações usando `fmt.Println` não é uma boa prática em aplicações de produção. Sistemas modernos precisam de **Logs Estruturados** (geralmente em formato JSON) para que ferramentas de monitoramento (como Datadog, Kibana ou Grafana) consigam indexar, buscar e gerar métricas a partir desses dados.



Até a versão 1.21, o Go dependia de bibliotecas de terceiros para isso (como *Logrus*, *Zerolog* ou o excelente e hiper-performático *Uber Zap*). A partir da versão 1.21, a linguagem introduziu nativamente o pacote `log/slog`, que traz ferramentas robustas para logs estruturados direto na biblioteca padrão.

## 1. Uso Básico e Níveis de Log
O pacote `slog` trabalha com os níveis de severidade padrão do mercado (`Info`, `Warn`, `Error`, `Debug`). Você pode enviar a mensagem do log seguida de pares de **Chave e Valor** para adicionar contexto estruturado.

> **Regra dos Pares:** Ao passar campos extras, você deve obrigatoriamente passá-los em pares (uma `string` para a chave e qualquer tipo para o valor).

```go
import "log/slog"

func main() {
    // Log de Informação
    slog.Info("Serviço sendo iniciado", 
        "versao", "1.0.0", 
        "ambiente", "producao",
    )

    // Log de Erro com a injeção da variável de erro real
    err := obterErroDoBanco()
    slog.Error("Falha ao ler o usuário", 
        "erro", err,
    )
}
```
## 2. Formatando a Saída para JSON
Por padrão, o `slog` imprime em texto plano. Para facilitar a ingestão desses logs por ferramentas de observabilidade, podemos alterar o *Handler* (o responsável por formatar a saída) para JSON.

Para que essa configuração afete a aplicação inteira sem precisarmos passar a variável do logger para todo lado, usamos o `slog.SetDefault()`.

```go
import (
    "log/slog"
    "os"
)

func configurarLogger() {
    // Cria um novo handler que escreve em formato JSON na saída padrão do sistema
    jsonHandler := slog.NewJSONHandler(os.Stdout, nil)
    
    // Instancia o logger com esse handler
    logger := slog.New(jsonHandler)
    
    // Define este logger como o padrão global da aplicação
    slog.SetDefault(logger)

    // A partir de agora, qualquer chamada slog.Info() sairá em formato JSON
    slog.Info("Logger configurado com sucesso!")
}
```
## 3. Compatibilidade com a Biblioteca Antiga (`log`)
A estrutura `http.Server` do Go é mais antiga que o pacote `slog`. Se houver um erro interno no servidor (como falha ao fechar uma conexão), ele tentará usar a biblioteca de log clássica (`log.Logger`).

Para forçar o servidor HTTP antigo a usar nosso novo formato de log estruturado (JSON), o `slog` fornece uma "ponte de compatibilidade" chamada `NewLogLogger`.

```go
import (
    "log/slog"
    "net/http"
    "os"
)

func iniciarServidor() {
    jsonHandler := slog.NewJSONHandler(os.Stdout, nil)
    
    // Cria uma "ponte" do log antigo para o slog, definindo o nível como Error
    serverLogger := slog.NewLogLogger(jsonHandler, slog.LevelError)

    srv := &http.Server{
        Addr:     ":8080",
        ErrorLog: serverLogger, // O servidor HTTP agora cuspirá erros em JSON!
    }
    
    srv.ListenAndServe()
}
```
## 4. Segurança de Tipos (Type Safety) com Atributos
Passar chaves e valores soltos (`"idade", 25`) abre margem para erros de digitação e perda de tipagem (ex: passar acidentalmente uma string onde deveria ser um código HTTP inteiro).

Para garantir segurança de tipos em tempo de compilação, o `slog` fornece a tipagem estrita via **Atributos** (`slog.String()`, `slog.Int()`, `slog.Duration()`, etc.). Para garantir que todos os campos sejam atributos estritos, podemos usar o método `LogAttrs`.

```go
import (
    "context"
    "log/slog"
    "net/http"
    "time"
)

func logarRequisicao(metodo string, duracao time.Duration) {
    logger := slog.Default()

    // O LogAttrs obriga o uso de atributos tipados em vez de pares soltos
    logger.LogAttrs(
        context.Background(),
        slog.LevelInfo,
        "HTTP Request processado",
        slog.String("metodo", metodo),
        slog.Duration("tempo_execucao", duracao),
        slog.Int("status_code", http.StatusOK),
    )
}
```