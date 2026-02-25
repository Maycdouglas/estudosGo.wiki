# 🧰 Trabalhando com Banco de Dados usando `sqlx`

Nas aulas anteriores, vimos que a biblioteca padrão `database/sql` exige que passemos manualmente um ponteiro para cada variável ao usar o `.Scan()`. Quando uma tabela tem muitas colunas, isso gera um código repetitivo e tedioso.

O `sqlc` (visto anteriormente) resolve isso gerando código em **tempo de compilação**. Já o pacote **`sqlx`** (`github.com/jmoiron/sqlx`) resolve esse mesmo problema em **tempo de execução (runtime)** utilizando *Reflection* para mapear as colunas do banco de dados diretamente para as suas Structs em Go.

## 1. Conexão e a Convenção "Must"
O `sqlx` funciona como uma camada extra (uma extensão) em cima do `database/sql` nativo. Você ainda precisa importar o driver do banco (como o `libpq` para Postgres).

Uma facilidade imediata é o `sqlx.Connect()`, que já faz o `sql.Open()` e automaticamente chama o `.Ping()` para garantir que a conexão está viva. Além disso, o pacote utiliza a convenção `Must` (ex: `MustExec`), que são funções que executam uma ação e, em caso de erro, causam um *Panic* automaticamente, poupando a verificação de `if err != nil` em scripts simples de inicialização.

```go
import (
    "fmt"
    "[github.com/jmoiron/sqlx](https://github.com/jmoiron/sqlx)"
    
    // Import do driver do Postgres
    _ "[github.com/lib/pq](https://github.com/lib/pq)" 
)

func conectarDB() *sqlx.DB {
    // String de conexão exigindo sslmode=disable para testes locais com libpq
    dsn := "user=pg password=password dbname=test sslmode=disable"
    
    // Connect já faz o Open e o Ping de uma vez só
    db, err := sqlx.Connect("postgres", dsn)
    if err != nil {
        panic(err)
    }

    // MustExec causa Panic automaticamente se a query falhar
    schema := `CREATE TABLE IF NOT EXISTS person (
        first_name text,
        last_name text,
        email text
    );`
    db.MustExec(schema)

    return db
}
```
## 2. Mapeamento Automático (Struct Scanning)
Esta é a principal vantagem do `sqlx`. Em vez de escanear variável por variável, você define *Struct Tags* com a chave `db:"nome_da_coluna"`. O `sqlx` inspeciona a struct e preenche os campos correspondentes automaticamente.



* **`db.Get()`**: Busca e mapeia **uma única linha** diretamente para uma struct.
* **`db.Select()`**: Busca e mapeia **múltiplas linhas** diretamente para um *Slice* de structs.

```go
// A tag 'db' diz ao sqlx em qual coluna buscar o valor
type Person struct {
    FirstName string `db:"first_name"`
    LastName  string `db:"last_name"`
    Email     string `db:"email"`
}

func buscarDados(db *sqlx.DB) {
    // 1. Buscando múltiplos resultados direto para um Slice (Sem precisar fazer loop manual)
    var pessoas []Person
    err := db.Select(&pessoas, "SELECT * FROM person ORDER BY first_name ASC")
    if err != nil {
        panic(err)
    }
    fmt.Println("Lista de pessoas:", pessoas)

    // 2. Buscando um único resultado
    var jason Person
    err = db.Get(&jason, "SELECT * FROM person WHERE first_name=$1", "Jason")
    if err != nil {
        panic(err)
    }
    fmt.Println("Pessoa encontrada:", jason)
}
```
## 3. Parâmetros Nomeados (Named Queries) e Batch Inserts
Em queries muito complexas com dezenas de parâmetros, usar interrogações (`?`) ou cifrões (`$1`) pode ficar muito confuso. O `sqlx` permite usar **Parâmetros Nomeados** (ex: `:first_name`).

Ele lê a query, encontra os nomes que começam com dois-pontos (`:`) e extrai os valores diretamente da struct ou do map que você forneceu.

Além disso, se você passar um *Slice* de structs para o método `NamedExec`, o `sqlx` fará um **Batch Insert** (Inserção em Lote) automaticamente, expandindo a query sem que você precise concatenar strings.

```go
func inserirDados(db *sqlx.DB) {
    // Inserindo UMA pessoa usando parâmetros nomeados
    novaPessoa := Person{FirstName: "Jane", LastName: "Citizen", Email: "jane@email.com"}
    
    // Os placeholders :first_name, :last_name batem exatamente com as tags 'db' da struct
    query := `INSERT INTO person (first_name, last_name, email) 
              VALUES (:first_name, :last_name, :email)`
              
    _, err := db.NamedExec(query, &novaPessoa)
    if err != nil {
        panic(err)
    }

    // Inserindo MÚLTIPLAS pessoas de uma vez (Batch Insert)
    grupo := []Person{
        {FirstName: "John", LastName: "Doe", Email: "john@doe.com"},
        {FirstName: "Alice", LastName: "Smith", Email: "alice@smith.com"},
    }
    
    // O mesmo método NamedExec entende o slice e insere todo mundo de uma vez!
    _, err = db.NamedExec(query, grupo)
    if err != nil {
        panic(err)
    }
}
```
## ⚠️ Dica sobre Valores Nulos
Assim como no pacote padrão, se a sua tabela tiver colunas que aceitam `NULL`, você não pode mapear isso para uma simples `string`. Você precisará usar tipos encapsulados como `sql.NullString` para que o `sqlx` consiga mapear corretamente sem causar pânico ao encontrar dados vazios.

O `sqlx` e o `sqlc` são duas abordagens fenomenais (Runtime Reflection vs Compile-time Generation). A escolha entre eles se resume ao estilo que você e sua equipe preferem.