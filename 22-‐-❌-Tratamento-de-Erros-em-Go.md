# ❌ Tratamento de Erros em Go

O tratamento de erros em Go é um dos seus maiores diferenciais. Em vez de usar mecanismos de exceção ocultos (`try/catch`), Go trata os erros como **valores comuns**. 

## 1. A Interface `error`
Por debaixo dos panos, um erro no Go não é uma classe mágica ou uma anomalia do sistema; ele é simplesmente uma interface nativa da linguagem. Qualquer tipo que implemente um método chamado `Error()` que retorne uma `string` satisfaz essa interface e pode ser considerado um erro.

```go
// Esta interface já existe nativamente no Go, você não precisa declará-la
type error interface {
    Error() string
}
```
## 2. Retornando Erros (Múltiplos Retornos)
Quando construímos funções que podem falhar (como uma divisão por zero ou uma consulta ao banco de dados), a convenção é utilizar o múltiplo retorno do Go para devolver o resultado esperado e o erro lado a lado.



* **A Regra do Zero Value:** Se a função falhar, você deve retornar a instância do erro e o **Zero Value** do tipo esperado (ex: `0` para inteiros, `""` para strings, `nil` para ponteiros).
* **Pacote `errors`:** Fornece a função `errors.New()` para instanciar erros simples com mensagens de texto.

```go
import "errors"

// A assinatura deixa explícito que a função pode falhar
func dividir(a, b int) (int, error) {
    if b == 0 {
        // Falha: Retorna o Zero Value do int (0) e o erro gerado
        return 0, errors.New("não pode dividir por zero")
    }
    
    // Sucesso: Retorna o cálculo e erro nulo (nil)
    return a / b, nil
}
```
## 3. Verificando e Tratando Erros
Como a assinatura da função obriga o retorno do erro, o compilador força você a tomar uma decisão consciente sobre ele. O padrão idiomático da linguagem é checar imediatamente se a variável de erro é diferente de nulo (`err != nil`).

### O Perigo de Ignorar Erros
Em sistemas de backend robustos que processam milhares de requisições concorrentes (como numa arquitetura de microserviços de delivery), ignorar erros com o *Blank Identifier* (`_`) é uma receita para o desastre. Se uma função falha, ela geralmente retorna `nil` para o dado esperado. Tentar acessar um método ou propriedade desse dado nulo causará um `panic: nil pointer dereference`, derrubando a aplicação.

```go
type User struct {
    Name string
}

func (u *User) printName() {
    fmt.Println(u.Name)
}

func criarUsuario(deveFalhar bool) (*User, error) {
    if deveFalhar {
        return nil, errors.New("falha na criação do usuário")
    }
    return &User{Name: "Pedro"}, nil
}

func main() {
    user, err := criarUsuario(true)
    
    // Tratamento explícito e imediato do erro
    if err != nil {
        fmt.Println("Erro interceptado:", err)
        return // Encerra a execução para evitar o uso do 'user' nulo
    }
    
    // Se o 'if' acima não existisse, a linha abaixo causaria um Panic fatal
    user.printName()
}
```
## 4. Errors vs Panics
É importante distinguir a filosofia do Go em relação a falhas:
* **Errors:** São falhas *esperadas* e recuperáveis (ex: usuário digitou uma string onde deveria ser um número, sem conexão com o banco). Devem ser tratados como valores e roteados adequadamente.
* **Panics:** São falhas *fatais* e inesperadas. Devem ser usados apenas quando a aplicação atinge um estado tão corrompido que não há como continuar a execução com segurança. Causar panics intencionalmente no controle de fluxo padrão é uma má prática.