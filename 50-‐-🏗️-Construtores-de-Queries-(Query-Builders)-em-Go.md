# 🏗️ Construtores de Queries (Query Builders) em Go

Embora escrever SQL puro ou usar ferramentas como o `sqlc` seja o ideal para a maioria dos cenários (pois SQL é uma linguagem universal que você leva para qualquer stack), existem momentos em que o SQL puro se torna um pesadelo: **Queries Dinâmicas**.



Quando você tem uma tela de busca onde o usuário pode preencher (ou não) vários filtros (ID, nome, email), montar essa query concatenando strings manualmente é confuso e abre brechas para erros. Para resolver isso, usamos pacotes focados na construção de queries:
* **Squirrel (`Masterminds/squirrel`)**: O mais clássico e utilizado (foco desta aula).
* **Goqu (`doug-martin/goqu`)**: Excelente alternativa com sintaxe própria.
* **Go SQL Builder (`huandu/go-sqlbuilder`)**: Mais moderno, atualizado frequentemente e com recursos mais avançados.

## 1. Construindo Queries Dinâmicas com Squirrel
O `squirrel` permite montar a query em partes, adicionando cláusulas `WHERE` (como `AND` ou `OR`) apenas se os campos do filtro estiverem preenchidos. 

Ele automaticamente extrai os argumentos e insere os **Placeholders** corretos para evitar *SQL Injection*.

```go
import (
    "fmt"
    sq "[github.com/Masterminds/squirrel](https://github.com/Masterminds/squirrel)"
)

// Estrutura que simula os inputs opcionais de um usuário no Front-end
type Filters struct {
    ID       int64
    Name     string
    Email    string
    Username string
}

// Função que constrói a query baseada nos filtros preenchidos
func buildDynamicQuery(f Filters) (string, []any) {
    // Inicia a construção do SELECT
    builder := sq.Select("*").From("users")

    // Cria um agrupamento de condições OR
    orConditions := sq.Or{}

    if f.ID > 0 {
        orConditions = append(orConditions, sq.Eq{"id": f.ID})
    }
    if f.Name != "" {
        orConditions = append(orConditions, sq.Like{"name": f.Name + "%"})
    }
    if f.Email != "" {
        orConditions = append(orConditions, sq.Eq{"email": f.Email})
    }
    if f.Username != "" {
        orConditions = append(orConditions, sq.Eq{"username": f.Username})
    }

    // Acopla as condições dinâmicas na query principal
    sqlString, args, err := builder.Where(orConditions).ToSql()
    if err != nil {
        panic(err) // Em produção, trate o erro adequadamente
    }

    return sqlString, args
}
```
## 2. Ajustando Placeholders para o Postgres
Por padrão, o `squirrel` gera as queries utilizando a interrogação (`?`) como placeholder, o que funciona perfeitamente para MySQL e SQLite.

Se você estiver utilizando **PostgreSQL**, o driver exigirá a sintaxe com cifrão (`$1`, `$2`, etc.). O `squirrel` possui um construtor de *statements* que permite alterar esse formato globalmente antes de compilar a query.

```go
func main() {
    filtros := Filters{
        ID:       123,
        Username: "pdro",
    }

    // Modificando o formato do placeholder para o padrão Postgres ($)
    psql := sq.StatementBuilder.PlaceholderFormat(sq.Dollar)

    // A mesma lógica de construção, mas agora usando o builder configurado
    orConditions := sq.Or{}
    if filtros.ID > 0 {
        orConditions = append(orConditions, sq.Eq{"id": filtros.ID})
    }
    if filtros.Username != "" {
        orConditions = append(orConditions, sq.Eq{"username": filtros.Username})
    }

    query, args, _ := psql.Select("*").From("users").Where(orConditions).ToSql()

    fmt.Println("Query gerada:", query)
    // Saída: SELECT * FROM users WHERE (id = $1 OR username = $2)
    
    fmt.Println("Argumentos extraídos:", args)
    // Saída: [123 pdro]
}
```
Essa abordagem garante que sua API consiga lidar com endpoints de busca complexos sem sacrificar a segurança ou a legibilidade do código Go.