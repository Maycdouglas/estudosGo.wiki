# 🐘 Integração do Go com PostgreSQL e o Driver PGX

Para trabalhar com PostgreSQL de forma limpa, subimos um contêiner utilizando o Docker Compose, garantindo a persistência dos dados através do mapeamento de volumes.

```yaml
version: '3'
services:
  db:
    image: postgres:latest
    restart: always
    environment:
      POSTGRES_USER: pg
      POSTGRES_PASSWORD: password
      POSTGRES_DB: testes
    ports:
      - "5432:5432" # Expõe a porta padrão para a máquina hospedeira
    volumes:
      - db:/var/lib/postgresql/data

volumes:
  db:
    driver: local
```
## 1. Escolhendo o Driver: `libpq` vs `pgx`
No ecossistema Go, existem duas opções dominantes para operar o Postgres:
* **`libpq`**: É o driver clássico, 100% compatível com a biblioteca padrão `database/sql`.
* **`pgx`**: É a forte recomendação da comunidade moderna de engenharia backend de alto desempenho. Embora tenha uma interface própria (fugindo levemente da `database/sql`), ele é mais rápido, suporta mais de 70 tipos nativos do Postgres (como JSON e JSONB), permite injeção de loggers customizados e possui uma integração perfeita com ferramentas avançadas como o `sqlc`. O `pgx` é totalmente escrito em Go, livrando a aplicação do uso de CGO.

Para instalar a versão major mais recente do `pgx`:
```bash
go get -u github.com/jackc/pgx/v5
```
## 2. Configurando um Pool de Conexões (`pgxpool`)
Diferente da biblioteca padrão `database/sql` que cria um pool de conexões automaticamente, se você utilizar o pacote `pgx` base, ele abrirá estritamente *uma única conexão*.

Para arquiteturas robustas que precisam lidar com alta concorrência sem derrubar o banco, o uso de um **Pool de Conexões** é mandatório. Para isso, instanciamos a conexão através do subpacote `pgxpool`. 



Outro detalhe vital: a API do `pgx` exige a passagem explícita de um `context.Context` em todas as operações de banco, o que garante excelente controle sobre timeouts e cancelamentos de requisições.

```go
import (
    "context"
    "fmt"
    
    // Importando o gerenciador de Pool do pgx
    "[github.com/jackc/pgx/v5/pgxpool](https://github.com/jackc/pgx/v5/pgxpool)"
)

func conectarPostgres() *pgxpool.Pool {
    ctx := context.Background()
    // String de conexão: postgres://usuario:senha@host:porta/banco
    url := "postgres://pg:password@localhost:5432/testes"

    // Inicializa o Pool de Conexões
    db, err := pgxpool.New(ctx, url)
    if err != nil {
        panic(err)
    }

    // Ping para verificar a saúde da comunicação
    if err := db.Ping(ctx); err != nil {
        panic(err)
    }

    fmt.Println("Conectado ao Postgres via Pool de Conexões!")
    return db
}
```
## 3. Diferenças Críticas de Sintaxe (MySQL vs Postgres)
Se você estiver migrando queries do MySQL ou SQLite para o Postgres, notará duas mudanças fundamentais na sintaxe SQL esperada pelo banco:

1.  **Placeholders (Parâmetros Dinâmicos):** O Postgres **não utiliza a interrogação (`?`)**. A injeção segura de valores é feita pelo símbolo de cifrão seguido do índice do argumento (`$1`, `$2`, `$3`...). A grande vantagem é que você pode usar a mesma variável várias vezes na query referenciando o mesmo índice, sem precisar repetir o argumento no código Go.
2.  **Auto Incremento:** O Postgres não entende a cláusula `AUTO_INCREMENT`. Para criar identificadores únicos sequenciais, usamos o pseudo-tipo nativo `BIGSERIAL` (ou `SERIAL`).

```go
type FooBar struct {
    ID  int64
    Bar string
}

func operacoesPostgres(db *pgxpool.Pool) {
    ctx := context.Background()

    // 1. Criação da tabela usando BIGSERIAL para auto-incremento
    _, err := db.Exec(ctx, `
        CREATE TABLE IF NOT EXISTS foo (
            id BIGSERIAL PRIMARY KEY,
            bar VARCHAR(255)
        );
    `)
    if err != nil { panic(err) }

    // 2. Inserção protegida usando o placeholder do Postgres ($1)
    _, err = db.Exec(ctx, "INSERT INTO foo (bar) VALUES ($1)", "ABCDEF")
    if err != nil { panic(err) }

    // 3. Busca de dados 
    var resultado FooBar
    query := "SELECT id, bar FROM foo LIMIT 1"
    
    // Extraindo a linha via Scan (exigência de injeção por ponteiros)
    err = db.QueryRow(ctx, query).Scan(&resultado.ID, &resultado.Bar)
    if err != nil { panic(err) }

    // Imprime detalhadamente a estrutura populada
    fmt.Printf("%#v\n", resultado)
}
```