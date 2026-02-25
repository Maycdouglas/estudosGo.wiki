# 🛡️ Segurança: Prevenindo SQL Injection

O **SQL Injection** é uma das vulnerabilidades mais antigas e perigosas do desenvolvimento web. Ele ocorre quando um aplicativo pega uma entrada (input) do usuário e a insere diretamente dentro de uma query SQL sem nenhum tratamento. Isso permite que usuários mal-intencionados "injetem" comandos SQL arbitrários, podendo roubar, alterar ou até deletar o banco de dados inteiro.

## 1. O Exemplo do Ataque (Como NÃO fazer)
No Go, a formatação de strings usando `fmt.Sprintf` é excelente para montar textos dinâmicos, mas é um **erro fatal** se usada para montar queries SQL.

Imagine que o sistema espera receber um ID para deletar um usuário:

```go
import (
    "database/sql"
    "fmt"
)

func deletarVulneravel(db *sql.DB, inputUsuario string) {
    // ERRO CRÍTICO: Concatenando a entrada do usuário diretamente na string SQL
    queryInsegura := fmt.Sprintf("DELETE FROM usuarios WHERE id = %s", inputUsuario)
    
    // Se o usuário passar apenas "1", a query será:
    // DELETE FROM usuarios WHERE id = 1  (Tudo normal)

    // MAS, se um hacker enviar a string "1 OR 1=1", a query resultante será:
    // DELETE FROM usuarios WHERE id = 1 OR 1=1
    
    // Como "1=1" é sempre verdadeiro, a condição do WHERE será ignorada 
    // e TODOS os usuários do banco de dados serão deletados!
    db.Exec(queryInsegura)
}
```
## 2. A Solução: Placeholders (Parâmetros Dinâmicos)
A regra de ouro da segurança em banco de dados é **nunca confiar no input do usuário**. Em vez de formatar a string no código, devemos enviar o formato da query e os dados *separadamente* para o banco de dados processar. 

Isso é feito utilizando **Placeholders**. O símbolo varia de acordo com o banco (no SQLite e MySQL é `?`, no Postgres é `$1`), mas a lógica é a mesma: o driver do banco de dados intercepta o valor fornecido, aplica *escape* e o trata **estritamente como um valor**, jamais como um comando executável.

```go
import "database/sql"

func deletarSeguro(db *sql.DB, inputUsuario string) {
    // A query é fixa. O '?' indica onde o valor entrará.
    querySegura := "DELETE FROM usuarios WHERE id = ?"
    
    // O valor do input é passado como argumento extra na chamada do método.
    // O Driver do banco se certificará de neutralizar qualquer tentativa de injeção.
    db.Exec(querySegura, inputUsuario)
    
    // Se o hacker tentar enviar "1 OR 1=1" agora, o banco tentará achar
    // literalmente um usuário cujo ID seja o texto "1 OR 1=1", e não deletará ninguém.
}
```
