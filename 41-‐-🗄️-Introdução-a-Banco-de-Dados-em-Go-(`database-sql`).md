# 🗄️ Introdução a Banco de Dados em Go (`database/sql`)

A biblioteca padrão do Go possui o pacote `database/sql` para lidar com bancos de dados relacionais. No entanto, existe uma diferença fundamental de design em relação a outros pacotes (como o `net/http`): o `database/sql` **não implementa os protocolos de banco de dados**.

Ele fornece apenas uma **Interface Genérica**. Para que o Go consiga de fato conversar com o Postgres, MySQL ou SQLite, você obrigatoriamente precisa usar um **Driver** de terceiros. O driver é quem faz o "trabalho sujo" de traduzir os comandos do Go para o protocolo de comunicação exato daquele banco específico.



> **O Pool de Conexões:** Uma enorme vantagem desse pacote é que o tipo nativo `sql.DB` já gerencia um *Pool de Conexões* (Connection Pool) automaticamente. Ele é seguro para uso simultâneo (*thread-safe*), permitindo que múltiplas *Goroutines* acessem o banco de dados ao mesmo tempo sem que você precise implementar semáforos ou *locks* manualmente.

```go
import (
    "database/sql"
    
    // O driver é importado usando o blank identifier (_)
    // Isso garante que a função init() do driver seja executada e o registre 
    // no pacote database/sql, sem precisarmos chamar funções dele diretamente.
    _ "[github.com/lib/pq](https://github.com/lib/pq)" 
)

func conectarDB() {
    // Abertura genérica. O motor 'postgres' é fornecido pelo driver importado acima
    db, err := sql.Open("postgres", "url_de_conexao")
}
```

## 1. Lendo Dados do Banco: A Interface `Scanner`
Quando fazemos uma busca (Query), o banco nos retorna linhas e colunas brutas. O pacote SQL precisa saber como converter (fazer o *parse*) desses bytes do banco para os tipos estáticos do Go (inteiros, strings, booleanos). 

Isso ocorre através da interface **`Scanner`**. O método `Rows.Scan` pega os dados da linha atual e tenta injetá-los nas variáveis de destino.



* **Tipos Especiais para Valores Nulos:** Bancos de dados aceitam campos vazios (NULL). O Go não pode atribuir um `NULL` de banco a uma `string` primitíva. Para lidar com isso, o pacote `database/sql` fornece "wrappers" (como `sql.NullTime`, `sql.NullString`), que são tipos especiais que implementam a interface `Scanner` e conseguem interpretar a ausência de valor sem causar um *Panic*.

```go
import "database/sql"

// Exemplo conceitual da leitura de dados usando o Scanner implicitamente
func lerUsuario(db *sql.DB) {
    rows, _ := db.Query("SELECT id, nome, data_nascimento FROM usuarios")
    defer rows.Close()

    for rows.Next() {
        var id int
        var nome string
        // Usamos NullTime caso o usuário não tenha data de nascimento cadastrada (NULL)
        var dataNascimento sql.NullTime 

        // O Scan usa a interface Scanner por baixo dos panos para converter os tipos
        rows.Scan(&id, &nome, &dataNascimento)
    }
}
```
## 2. Escrevendo Dados no Banco: A Interface `Valuer`
Se o `Scanner` traz os dados do banco para o Go, a interface **`Valuer`** (localizada no subpacote `database/sql/driver`) faz o caminho oposto.

Ao implementar o método exigido pela interface `Valuer` em um tipo customizado (uma *struct* sua), você ensina o driver do banco de dados a converter o seu objeto complexo em um formato primitivo que o banco de dados consiga entender e salvar de forma nativa.

## 3. Resultado de Execuções: A Interface `Result`
Quando executamos comandos de mutação/escrita (como `INSERT`, `UPDATE` ou `DELETE`), não recebemos linhas de volta, mas sim um objeto que implementa a interface `Result`. Ela resume o que aconteceu no banco através de dois métodos:

1. **`RowsAffected()`**: Retorna o número de linhas que foram modificadas pelo seu comando.
2. **`LastInsertId()`**: Retorna o ID gerado automaticamente para a última linha inserida.

⚠️ **Limitação e "Gambiarras" de Driver:** Como a interface `Result` tenta padronizar comportamentos, ela esbarra nas diferenças arquiteturais de cada banco. O PostgreSQL, por exemplo, não suporta nativamente a devolução do `LastInsertId` via protocolo padrão (ele exige a cláusula `RETURNING` no SQL). O driver do Postgres no Go precisa usar meios alternativos e "workarounds" para tentar satisfazer essa interface, o que nem sempre funciona perfeitamente.

```go
import (
    "database/sql"
    "fmt"
)

func deletarUsuario(db *sql.DB, id int) {
    // Usamos Exec() para operações que não retornam linhas de dados
    res, err := db.Exec("DELETE FROM usuarios WHERE id = $1", id)
    if err != nil {
        panic(err)
    }

    // O objeto 'res' implementa a interface Result
    linhasAfetadas, _ := res.RowsAffected()
    fmt.Printf("A operação removeu %d usuários.\n", linhasAfetadas)
}
```
