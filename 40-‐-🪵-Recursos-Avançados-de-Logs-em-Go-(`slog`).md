# 🪵 Recursos Avançados de Logs em Go (`slog`)

O pacote `slog` vai muito além de apenas cuspir JSON no terminal. Para aplicações robustas e arquiteturas de alta escala, organizar o formato dos logs e proteger os dados trafegados é fundamental para a observabilidade.



## 1. Agrupamento de Atributos (`slog.Group`)
Para evitar um JSON "achatado" e confuso com dezenas de chaves misturadas, podemos aninhar atributos relacionados dentro de um grupo (ex: separar os dados da requisição HTTP dos dados do usuário).

## 2. Logs Filhos com Campos Padrão (`logger.With`)
Se você precisa que uma informação apareça em absolutamente todos os logs (como a versão da aplicação ou o ambiente de execução), não faz sentido passá-la toda vez como argumento. O método `.With()` cria uma "cópia" (um log filho) do logger original já carregando esses campos nativamente.

```go
import (
    "log/slog"
    "os"
)

func main() {
    handler := slog.NewJSONHandler(os.Stdout, nil)
    loggerBase := slog.New(handler)

    // Cria um logger filho que sempre injetará o grupo "app_info"
    logger := loggerBase.With(
        slog.Group("app_info", slog.String("version", "1.0.0")),
    )

    // Agrupando os dados dinâmicos da requisição HTTP
    logger.Info("Requisição processada",
        slog.Group("http_data",
            slog.String("method", "GET"),
            slog.Int("status", 200),
        ),
    )
}
```
## 3. Configurações de Handler (`HandlerOptions`)
Ao instanciar um Handler (seja JSON ou Texto plano), podemos passar um objeto de opções (`slog.HandlerOptions`) para alterar o comportamento do motor de logs.

* **`AddSource`**: Se `true`, injeta automaticamente o nome do arquivo, a função e o número da linha exata onde o log foi disparado. Excelente para acelerar o *debug*.
* **`Level`**: Define a "régua" de severidade. Por padrão, o `slog` ignora chamadas de `slog.Debug()`. Se quisermos ver esses logs no terminal, precisamos baixar a régua alterando o `Level` na configuração inicial.

```go
import (
    "log/slog"
    "os"
)

func configurarOpcoes() {
    opcoes := &slog.HandlerOptions{
        AddSource: true,             // Adiciona a localização do código no JSON
        Level:     slog.LevelDebug,  // Permite a exibição de logs de Debug
    }

    logger := slog.New(slog.NewJSONHandler(os.Stdout, opcoes))
    
    // Este log agora será exibido e mostrará a linha exata de origem
    logger.Debug("Inspecionando variáveis temporárias...")
}
```
## 4. Ocultando Dados Sensíveis (`slog.LogValuer`)
Um erro gravíssimo (que reprova rapidamente em testes técnicos de empresas maiores) é vazar senhas, tokens ou dados pessoais nos logs. 

Para blindar um tipo de dado específico, podemos implementar a interface `slog.LogValuer`. Sempre que o `slog` tentar imprimir aquele tipo no console, ele chamará o método `LogValue()` e imprimirá a substituição que você definiu (ex: a string `[REDACTED]`), protegendo a informação real.

> **Atenção à Limitação:** O `slog` não vasculha estruturas complexas recursivamente por padrão. Se o campo sensível estiver muito aninhado dentro de uma *struct* gigante, o pacote pode pular a proteção. Muitas vezes é necessário combinar isso com a interface `fmt.Stringer` ou tags `json:"-"`.

```go
import "log/slog"

// Criamos um tipo customizado tendo a string como base
type Password string

// Implementamos a interface exigida pelo slog para mascarar o valor
func (p Password) LogValue() slog.Value {
    return slog.StringValue("[REDACTED]")
}

func main() {
    senhaDoUsuario := Password("minha_senha_secreta_123")
    
    // O log imprimirá "[REDACTED]" na chave "senha"
    slog.Info("Tentativa de login", "senha", senhaDoUsuario)
}
```
## 5. Integrando com o Uber Zap (Alta Performance)
Embora o `slog` seja a interface nativa e oficial do Go 1.21+, o **Zap** (biblioteca open-source criada pela Uber) continua sendo o rei da performance, focado em zero alocação de memória para cenários extremos.



O mais legal é que você não precisa escolher entre um e outro. A equipe da Uber disponibiliza um pacote experimental (`zapslog`) que atua como um adaptador: você mantém a padronização e a sintaxe limpa do `slog` no seu código, mas o trabalho pesado de gravar no disco ou terminal é feito pelo motor de altíssima velocidade do Zap.

```go
import (
    "log/slog"
    "go.uber.org/zap"
    "go.uber.org/zap/exp/zapslog" // Requer "go get" extra para o pacote experimental
)

func usarZapComSlog() {
    // 1. Cria o logger focado em performance da Uber
    zapLogger, _ := zap.NewProduction()
    
    // 2. Instancia o adaptador do Zap para a interface do Slog
    zapHandler := zapslog.NewHandler(zapLogger.Core(), nil)
    
    // 3. Substitui o Handler nativo pelo motor do Zap
    logger := slog.New(zapHandler)
    
    // Escreve usando a API padrão do Go com o ganho de performance do Zap
    logger.Info("Log processado em microssegundos!")
}
```