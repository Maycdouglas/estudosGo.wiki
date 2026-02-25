# ⚙️ Geração de Código com `sqlc`

O `sqlc` não é um ORM (Object-Relational Mapper). Ele é um **gerador de código** que compila suas queries SQL puras em código Go com tipagem segura (*Type-Safe*). 

A grande vantagem dessa abordagem é que você escreve SQL nativo (mantendo total controle sobre a performance e as consultas) e o `sqlc` lê seu esquema de banco de dados, entende os tipos e gera as *structs* e métodos Go correspondentes. Se houver um erro de sintaxe no seu SQL, o erro será pego em **tempo de compilação**, antes mesmo do seu programa rodar.



## 1. Configuração do `sqlc.yaml`
Para que o `sqlc` funcione, ele precisa de um arquivo de configuração `sqlc.yaml` na raiz do projeto. Neste arquivo, você define qual é a *engine* do banco (ex: postgres), onde estão os arquivos de esquema (tabelas/migrations) e onde estão as queries que você deseja transformar em código.

```yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "query.sql"
    schema: "001_create_table_authors.sql" # Pode ser também um diretório de migrations
    gen:
      go:
        package: "main"
        out: "."
```
## 2. Escrevendo Queries com Anotações
Com as tabelas criadas (o que pode ser feito usando ferramentas de migração como `tern`, `goose` ou `golang-migrate`), você escreve suas queries em um arquivo `.sql`. 

O "pulo do gato" do `sqlc` é o uso de comentários mágicos (`-- name: NomeDoMetodo :tipo`). O tipo diz ao gerador o que a query retorna:
* `:one`: Retorna apenas um registro.
* `:many`: Retorna múltiplos registros (um slice).
* `:exec`: Não retorna registros (útil para INSERT, UPDATE, DELETE genéricos).

```sql
-- name: GetAuthor :one
SELECT * FROM authors
WHERE id = $1 LIMIT 1;

-- name: ListAuthors :many
SELECT * FROM authors
ORDER BY name;

-- name: CreateAuthor :one
INSERT INTO authors (
  name, bio
) VALUES (
  $1, $2
)
RETURNING *;
```
## 3. Gerando e Utilizando o Código em Go
Após rodar o comando `sqlc generate` no terminal, a ferramenta criará três arquivos no seu projeto:
1. `models.go`: Contém as *Structs* espelhando suas tabelas.
2. `db.go`: Contém a interface do banco e o objeto `Queries`.
3. `query.sql.go`: Contém a implementação dos métodos em Go.

### Tipagem Segura e Tipos Nulos (`pgtype`)
Ao integrar o código gerado com o driver `pgx`, os campos do banco que aceitam `NULL` (como uma "biografia" opcional) não são convertidos para strings comuns, mas sim para tipos especiais do `pgx` como `pgtype.Text`. Isso evita os famosos *Null Pointer Exceptions*, exigindo que você informe explicitamente a *string* e um campo booleano `Valid: true` indicando que o dado existe.

```go
import (
    "context"
    "fmt"
    
    "[github.com/jackc/pgx/v5/pgtype](https://github.com/jackc/pgx/v5/pgtype)"
    "[github.com/jackc/pgx/v5/pgxpool](https://github.com/jackc/pgx/v5/pgxpool)"
)

func main() {
    ctx := context.Background()
    
    // Conecta ao Postgres usando o pgxpool
    db, err := pgxpool.New(ctx, "postgres://pg:password@localhost:8541/teste")
    if err != nil {
        panic(err)
    }
    defer db.Close()

    // Instancia as queries geradas automaticamente pelo sqlc
    queries := New(db)

    // Inserindo um dado utilizando o código gerado
    author, err := queries.CreateAuthor(ctx, CreateAuthorParams{
        Name: "Pedro Pessoa",
        Bio: pgtype.Text{
            String: "Professor",
            Valid:  true, // Informa que o campo Bio não é Nulo
        },
    })
    if err != nil {
        panic(err)
    }

    fmt.Printf("Autor Criado: %#v\n", author)
}
```
# 4. O Diferencial do `pgx` para o `sqlc`
No vídeo anterior, foi mencionado que o `pgx` era superior ao clássico `libpq` para arquiteturas modernas. O motivo principal brilha aqui: o `sqlc` possui funcionalidades avançadas como `:batch` (para inserções em massa - *Batch Exec*) e a funcionalidade nativa do PostgreSQL de `copyfrom`. 

Essas operações de altíssimo desempenho **exigem** o uso do `pgx` nas versões 4 ou 5, pois o `libpq` não suporta esses protocolos nativos do Postgres.