# 🚀 SQLite Puramente em Go (Adeus, CGO!)

Como vimos anteriormente, depender do CGO para rodar o SQLite traz dores de cabeça com tempo de compilação e perda de portabilidade (*cross-compilation*). A excelente notícia é que a comunidade criou o pacote `modernc.org/sqlite`, que é um *port* (uma tradução literal) do código C do SQLite inteiramente para Go.

Isso significa que você tem um driver de banco de dados nativo que dispensa a instalação do compilador `gcc` e a ativação da variável `CGO_ENABLED`. 

## 1. Usando o SQLite puro com `database/sql`
A substituição no código é quase invisível. Basta baixar o novo pacote com `go get modernc.org/sqlite` e alterar a importação e o nome do driver na função `sql.Open`.

```go
import (
    "database/sql"
    "fmt"
    
    // Importa o driver escrito puramente em Go
    _ "modernc.org/sqlite"
)

func conectarNativo() {
    // Atenção: O nome do driver agora é "sqlite" (sem o '3' no final)
    db, err := sql.Open("sqlite", "meu_banco_puro.db")
    if err != nil {
        panic(err)
    }
    
    // Testa a conexão para garantir que o arquivo foi criado/acessado
    if err := db.Ping(); err != nil {
        panic(err)
    }
    
    fmt.Println("Conectado ao SQLite sem usar CGO!")
}
```
## 2. Por que fugir do `database/sql`? (O pacote `zombiezen`)
Embora a *Standard Library* do Go seja incrível, a interface `database/sql` foi desenhada pensando em bancos de dados que rodam através da rede (orientados a conexão, como Postgres ou MySQL). 

O SQLite é um banco local (*in-process*). Forçá-lo a trabalhar dentro das regras do `database/sql` pode limitar alguns de seus melhores recursos, como:
* O uso de **parâmetros nomeados** em queries complexas (ex: `WHERE id = :id` ao invés de várias `?` confusas).
* O gerenciamento de *pool* de conexões nativo do Go é desnecessário (e às vezes problemático) para um arquivo local.

Para resolver isso, a comunidade recomenda pacotes *low-level* (baixo nível) focados exclusivamente no SQLite, como o `zombiezen.com/go/sqlite`.



### Bancos em Memória (`:memory:`)
Uma das grandes vantagens dessas bibliotecas específicas é o controle granular das *flags* do banco. Podemos, por exemplo, inicializar o SQLite inteiramente na Memória RAM. Ele agirá como um cache super rápido e estruturado, perdendo os dados apenas quando a aplicação for encerrada.

```go
import (
    "fmt"
    "zombiezen.com/go/sqlite"
    "zombiezen.com/go/sqlite/sqlitex"
)

func usarZombiezen() {
    // Cria uma conexão direta, passando flags explícitas.
    // Usar ":memory:" cria o banco na RAM ao invés do HD.
    // Para criar um arquivo normal, basta passar o nome do arquivo (ex: "banco.db")
    conn, err := sqlite.OpenConn(":memory:", sqlite.OpenReadWrite|sqlite.OpenCreate)
    if err != nil {
        panic(err)
    }
    defer conn.Close()

    // Executando uma query com a API do pacote sqlitex
    query := "SELECT 'Hello World do SQLite Avançado';"
    
    err = sqlitex.ExecuteTransient(conn, query, &sqlitex.ExecOptions{
        ResultFunc: func(stmt *sqlite.Stmt) error {
            // Lendo o resultado da primeira coluna (texto)
            fmt.Println(stmt.ColumnText(0))
            return nil
        },
    })
    
    if err != nil {
        panic(err)
    }
}
```
## 3. CGO vs Pure Go: Vale a pena? (Performance)
A dúvida clássica é: *"O código em C não é mais rápido que o traduzido para Go?"* A resposta é: **Depende**.

Testes de *benchmark* (como os discutidos na comunidade e mostrados na aula) provam que não há um vencedor absoluto:
* Para operações de escrita maciça (*Inserts*), o CGO (`mattn/go-sqlite3`) costuma ser ligeiramente mais rápido.
* Para leitura de dados (*Queries/Selects*), a implementação em Go puro (usando o `zombiezen`) é frequentemente **mais rápida** que o driver em C.

**O Veredito:** Na imensa maioria dos casos de uso comercial e desenvolvimento ágil, as dores de cabeça evitadas por não usar o CGO (builds fáceis, portabilidade, cross-compilation direta) compensam infinitamente qualquer milissegundo perdido em performance de escrita. Usar SQLite puramente em Go é a prática moderna e recomendada!
