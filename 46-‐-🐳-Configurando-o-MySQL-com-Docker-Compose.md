# 🐳 Configurando o MySQL com Docker Compose

Para não precisarmos instalar o banco de dados diretamente na máquina local, utilizaremos o Docker e o Docker Compose. Isso facilita muito o gerenciamento do ambiente e a persistência de dados.



O arquivo `docker-compose.yml` precisa configurar a imagem oficial do MySQL, definir variáveis de ambiente para a senha e o banco inicial (`testes`), expor a porta padrão `3306` para a rede local e, fundamentalmente, mapear um **Volume** (`/var/lib/mysql`) para garantir que os dados não sejam apagados quando o container for desligado.

```yaml
version: '3'
services:
  banco_de_dados:
    image: mysql:latest
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: testes
    ports:
      - "3306:3306"
    volumes:
      - db:/var/lib/mysql

volumes:
  db:
    driver: local
```
## 1. Conectando o Go ao MySQL e Configurando o Pool

Com o banco rodando, precisamos importar o driver específico (`github.com/go-sql-driver/mysql`) usando o *blank identifier* (`_`). 

Um conceito crucial do pacote nativo `database/sql` é que ele gerencia um **Pool de Conexões** automaticamente. Para evitar sobrecarregar o banco de dados (abrindo conexões infinitamente) ou perder performance (abrindo e fechando conexões a cada query), devemos configurar os limites desse Pool usando métodos nativos.

* **`SetConnMaxLifetime`**: Tempo máximo de vida de uma conexão.
* **`SetMaxOpenConns`**: Limite máximo de conexões trabalhando simultaneamente.
* **`SetMaxIdleConns`**: Limite máximo de conexões "em espera" (idle) prontas para serem reaproveitadas.

```go
import (
    "database/sql"
    "fmt"
    "time"

    // Blank import para acionar o init() do driver do MySQL
    _ "github.com/go-sql-driver/mysql"
)

func conectarBanco() *sql.DB {
    // String de conexão: usuario:senha@tcp(host:porta)/nome_do_banco
    db, err := sql.Open("mysql", "root:password@tcp(localhost:3306)/testes")
    if err != nil {
        panic(err)
    }

    // Configuração do Pool de Conexões
    db.SetConnMaxLifetime(3 * time.Minute)
    db.SetMaxOpenConns(10)
    db.SetMaxIdleConns(10)

    // O db.Ping() tenta uma comunicação real para garantir que a conexão funciona
    if err := db.Ping(); err != nil {
        panic(err)
    }

    fmt.Println("Conectado ao MySQL com sucesso!")
    return db
}
```
## 2. Parâmetros Avançados e Operações no Banco

A string de conexão pode receber parâmetros extras (como `?multiStatements=true` ou `interpolateParams=true`) para cenários avançados onde você precisa rodar múltiplas queries em uma única string de comando.

### Executando Queries e Lendo Dados
* **Criação e Inserção (`Exec`):** Sempre utilize Placeholders (`?`) para inserir variáveis. Isso delega a sanitização ao driver e blinda seu sistema contra *SQL Injection*.
* **Leitura (`QueryRow` e `Scan`):** É estritamente obrigatório passar o **ponteiro (`&`)** da sua variável para o método `Scan`, caso contrário, o Go passará apenas uma cópia e sua variável continuará vazia.
* **Debug Eficiente:** O verbo de formatação `%#v` no pacote `fmt` é excelente para imprimir a estrutura completa de um objeto com os nomes dos campos de forma visual.

```go
type FooBar struct {
    ID  int64
    Bar string
}

func operacoesBanco(db *sql.DB) {
    // 1. Criando Tabela 
    createTableSQL := `CREATE TABLE IF NOT EXISTS foo (
        id BIGINT AUTO_INCREMENT PRIMARY KEY,
        bar VARCHAR(255)
    );`
    _, err := db.Exec(createTableSQL)
    if err != nil { panic(err) }

    // 2. Inserindo dados de forma segura (Placeholder '?')
    insertSQL := `INSERT INTO foo (bar) VALUES (?);`
    _, err = db.Exec(insertSQL, "ABCDEF")
    if err != nil { panic(err) }

    // 3. Lendo os dados gerados
    querySQL := `SELECT id, bar FROM foo LIMIT 1;`
    var resultado FooBar
    
    // O Scan exige ponteiros (&) para mapear o retorno na Struct!
    err = db.QueryRow(querySQL).Scan(&resultado.ID, &resultado.Bar)
    if err != nil { panic(err) }

    // Imprime o resultado completo usando o verbo de formatação %#v
    fmt.Printf("%#v\n", resultado)
}
```
## 3. A Importância dos Volumes do Docker
Após realizar as operações acima, se você derrubar o banco de dados no terminal usando `docker compose down` e subir novamente com `docker compose up -d`, você notará que não haverá erro de "Tabela já existente". Os dados foram preservados porque o volume `db:/var/lib/mysql` salvou o estado do banco diretamente no disco rígido do seu computador host.