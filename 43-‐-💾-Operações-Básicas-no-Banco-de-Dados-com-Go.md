# 💾 Operações Básicas no Banco de Dados com Go

Após abrir a conexão com o banco usando `sql.Open`, podemos começar a executar comandos reais. A biblioteca `database/sql` divide as operações em duas categorias principais: comandos que **não retornam linhas** (como `CREATE`, `INSERT`, `UPDATE`, `DELETE`) e comandos que **retornam dados** (como `SELECT`).

## 1. Executando Comandos de Mutação (`Exec`)
Para alterar o estado do banco de dados, utilizamos o método `db.Exec()`. Ele recebe a string da query SQL e os argumentos necessários. 

*(Nota de compatibilidade: O Go possui os métodos `Exec` e `ExecContext`. O ideal em aplicações modernas é sempre priorizar o `ExecContext` para repassar o contexto da requisição HTTP e evitar que queries lentas travem o servidor. O `Exec` normal foi mantido apenas para garantir compatibilidade com códigos Go muito antigos).*

O método `Exec` não retorna dados do banco, mas sim uma interface `Result`, que permite verificar:
* `RowsAffected()`: Quantas linhas foram alteradas/inseridas.
* `LastInsertId()`: O ID gerado para o novo registro (embora não seja suportado nativamente por todos os bancos).

```go
import (
    "database/sql"
    "fmt"
    
    _ "[github.com/mattn/go-sqlite3](https://github.com/mattn/go-sqlite3)"
)

func criarEInserir(db *sql.DB) {
    // 1. Criando uma tabela
    createTableSQL := `
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER NOT NULL PRIMARY KEY,
            name TEXT
        );`
        
    _, err := db.Exec(createTableSQL)
    if err != nil {
        panic(err)
    }

    // 2. Inserindo um dado estático
    insertSQL := `INSERT INTO users (id, name) VALUES (1, 'Pedro');`
    
    resultado, err := db.Exec(insertSQL)
    if err != nil {
        panic(err)
    }

    linhasAfetadas, _ := resultado.RowsAffected()
    fmt.Println("Linhas afetadas pela inserção:", linhasAfetadas)
}
```
## 2. Buscando Dados e Mapeamento (`QueryRow` e `Scan`)
Para buscar informações, usamos os métodos da família Query. Quando sabemos que a busca retornará **exatamente um registro** (como buscar um usuário por ID), usamos o `db.QueryRow()`. Se fossem múltiplos registros, usaríamos apenas `db.Query()`.



### Placeholders (Parâmetros Dinâmicos)
Nunca concatene strings (ex: `"... WHERE id = " + idString`) para montar suas queries! Isso abre brechas graves de segurança. O correto é usar **Placeholders**, que o driver do banco processará com segurança. No SQLite (e no MySQL), o placeholder é o sinal de interrogação `?`.

### A Regra do Ponteiro no `Scan`
O método `Scan` é o responsável por extrair os dados da linha retornada pelo banco e injetá-los na sua *Struct* Go. **É obrigatório passar o endereço de memória (ponteiro `&`)** das variáveis de destino; caso contrário, o método `Scan` receberia apenas uma cópia dos campos e as suas variáveis originais continuariam vazias.

```go
type User struct {
    ID   int64
    Name string
}

func buscarUsuario(db *sql.DB, userID int) {
    var u User
    
    // A query usa '?' como placeholder dinâmico. 
    // O valor 'userID' é passado como argumento extra na chamada do método.
    querySQL := `SELECT id, name FROM users WHERE id = ?;`
    
    row := db.QueryRow(querySQL, userID)

    // O método Scan popula a struct. É vital usar '&' para passar o ponteiro!
    err := row.Scan(&u.ID, &u.Name)
    
    if err != nil {
        panic(err)
    }

    fmt.Printf("Usuário encontrado: ID=%d, Nome=%s\n", u.ID, u.Name)
}
```
## 3. A Importância da Compatibilidade
Quando dizemos que o driver do `sqlite3` é "compatível com a Standard Library", significa que ele implementa as interfaces ocultas que fazem todos esses métodos (`Open`, `Exec`, `QueryRow`, `Scan`) funcionarem perfeitamente no padrão exigido pelo pacote nativo `database/sql`. 

Saber diferenciar o uso do `Exec` para mutações e `QueryRow` para leituras, bem como dominar a obrigatoriedade dos ponteiros no método `Scan`, formam uma base técnica muito forte. Isso é exatamente o tipo de fundamento validado em processos seletivos de engenharia backend de alto nível, como os do iFood. Criar alguns novos cards no seu Anki especificamente focados na sintaxe de injeção de ponteiros do `Scan()` e no conceito de *Placeholders* vai blindar esse conhecimento para futuras entrevistas ou para a montagem de simuladores de sorteios mais complexos e seguros.
```