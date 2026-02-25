# 🗃️ SQLite em Go e o Paradigma do CGO

O SQLite é amplamente utilizado por sua simplicidade: ele não exige a instalação e configuração de um servidor de banco de dados rodando em uma porta de rede (como ocorre no Postgres ou MySQL). Em vez disso, o SQLite é uma **biblioteca nativa escrita em C** que roda de forma embutida (*embedded*) diretamente no processo da sua aplicação, salvando os dados em um simples arquivo local.



Aí entra o grande desafio no Go: como o SQLite é escrito em C, o Go precisa de um mecanismo de interoperabilidade para compilar e "linkar" essa biblioteca C dentro do seu binário Go. Esse mecanismo se chama **CGO**.

## 1. Pré-requisitos para usar CGO
Para que o CGO funcione e consiga compilar a biblioteca do SQLite junto com o seu código, o seu ambiente precisa de duas coisas:
1. A variável de ambiente `CGO_ENABLED` deve estar ativada (`1`).
2. Um compilador C (como o `gcc`) deve estar instalado e acessível no seu sistema (*path*). No Linux, isso geralmente é resolvido instalando o pacote `build-essential`. No Windows, exige ferramentas extras, como o MinGW.

```bash
# Verificando se o CGO está habilitado no seu ambiente Go
go env CGO_ENABLED

# Verificando a instalação do compilador C
gcc -v

# Instalando o GCC no Linux (Ubuntu/Debian)
sudo apt install build-essential

# Baixando o driver do SQLite que utiliza CGO
go get [github.com/mattn/go-sqlite3](https://github.com/mattn/go-sqlite3)
```
## 2. As Desvantagens do CGO ("CGO is not Go")
Apesar de resolver o problema de integração, habilitar o CGO traz penalidades significativas para o ecossistema do Go (frequentemente discutidas em artigos famosos da comunidade, como *"Cgo is not Go"*, de Dave Cheney):

* **Tempo de Compilação (Build Time):** Fica drasticamente mais lento, pois agora o processo precisa compilar todo o código C além do código Go.
* **Cross-Compilation Quebrada:** Uma das maiores vantagens do Go é compilar facilmente para Windows estando no Mac, ou para Linux estando no Windows (`GOOS=linux GOARCH=amd64 go build`). Com o CGO ativado, isso se torna extremamente complexo, exigindo *toolchains* de compilação cruzada específicas para C.
* **Perda de Ferramentas Nativas:** O uso de código em C pode limitar o uso de ferramentas nativas de profiling, verificação de cobertura (coverage) e *fuzz testing* da linguagem.

## 3. Conectando ao SQLite via CGO
Para iniciar a conexão no código, importamos o pacote nativo `database/sql` e o driver do SQLite. 

Usamos o *blank identifier* (`_`) na importação do driver. Isso garante que a função `init()` interna do pacote seja executada, registrando o driver "sqlite3" no pacote nativo de SQL do Go sem que precisemos usar o pacote diretamente no código.

```go
import (
    "database/sql"
    
    // Blank import para registrar o driver do SQLite3
    _ "github.com/mattn/go-sqlite3"
)

func main() {
    // Inicializa a conexão com o banco de dados.
    // O primeiro parâmetro é o nome do driver e o segundo é o nome/local do arquivo do banco.
    db, err := sql.Open("sqlite3", "meu_banco.db")
    if err != nil {
        panic(err)
    }
    
    // Ignorando a variável temporariamente para evitar erros de compilação
    _ = db
    
    // O banco de dados está pronto para ser manipulado!
}
```
> **Atenção ao tempo de compilação:** Ao rodar `go run` ou `go build` pela primeira vez após importar este pacote, o comando parecerá "travado" por vários segundos sem exibir nada no console. Isso é completamente normal! O sistema está compilando os binários do código C por debaixo dos panos. Nas execuções seguintes, o sistema usará o cache e a compilação voltará a ser quase instantânea.