# 🛠️ Tratamento de Erros Avançado em Go

Na maioria das aplicações reais, apenas retornar uma string de erro genérica não é o suficiente. Precisamos criar, identificar e agrupar erros de forma inteligente para que a aplicação consiga tomar decisões baseadas no tipo de falha que ocorreu (ex: retornar um HTTP 404 para "Não encontrado" em vez de um HTTP 500 genérico).

## 1. Criando Erros Customizados (Structs)
Como vimos, a interface `error` exige apenas a implementação do método `Error() string`. Portanto, podemos transformar qualquer `struct` em um erro. 

**Quando usar?** Use erros customizados em *structs* quando você precisa **armazenar informações adicionais** sobre a falha (ex: um código de erro do banco de dados, o ID da transação que falhou, ou dados de rastreamento).

```go
// Definindo uma struct customizada para o erro
type SquareRootError struct {
    Message string
    Code    int // Informação extra que um erro genérico não teria
}

// Implementando a interface 'error' implicitamente
func (e SquareRootError) Error() string {
    return e.Message
}

func raizQuadrada(x float64) (float64, error) {
    if x < 0 {
        // Retornamos nosso erro customizado instanciado
        return 0, SquareRootError{Message: "número negativo", Code: 999}
    }
    return math.Sqrt(x), nil
}
```
## 2. Erros Sentinela e a Função `errors.Is`
"Erros Sentinela" (*Sentinel Values*) são variáveis de erro globais predefinidas no seu pacote (ex: `ErrNotFound`). Eles servem para sinalizar um estado específico.

**Quando usar `errors.Is`?** Ao invés de usar `==` para comparar se o erro recebido é o seu erro sentinela, use sempre `errors.Is(err, alvo)`. O `==` falha se o erro tiver sido encapsulado (wrapped) por outra função, enquanto o `errors.Is` consegue vasculhar a cadeia de erros para encontrar a correspondência.

```go
import "errors"

// Erro Sentinela declarado em escopo global
var ErrNotFound = errors.New("registro não encontrado")

func buscarUsuario() error {
    return ErrNotFound
}

func main() {
    err := buscarUsuario()
    
    if err != nil {
        // Forma correta e segura de verificar erros específicos
        if errors.Is(err, ErrNotFound) {
            fmt.Println("Erro tratado especificamente: Usuário não existe!")
            return
        }
        fmt.Println("Outro erro genérico:", err)
    }
}
```
## 3. Extraindo Erros Customizados com `errors.As`
Se você está esperando um erro customizado (uma *struct*) e precisa acessar os campos internos dele (como o `Code` do nosso exemplo anterior), `errors.Is` não resolve, pois você precisa extrair o dado. Para isso, usamos `errors.As`.

⚠️ **A Pegadinha do Double Pointer:** A função `errors.As` exige que você passe um **ponteiro para a sua variável de erro**. Como a própria variável alvo já pode ser um ponteiro para a struct, isso geralmente resulta na passagem do "endereço do ponteiro". Se a extração for bem-sucedida, o `errors.As` injeta os dados na sua variável alvo e retorna `true`.

```go
import "errors"

func main() {
    _, err := raizQuadrada(-10)
    
    if err != nil {
        // Cria uma variável do tipo alvo (vazia)
        var targetErr SquareRootError
        
        // Passamos o ponteiro de targetErr (&targetErr)
        if errors.As(err, &targetErr) {
            // Agora temos acesso seguro aos campos internos do erro customizado!
            fmt.Println("O código da falha foi:", targetErr.Code)
        }
    }
}
```
## 4. Error Wrapping (Encapsulamento de Erros)
Quando uma função falha porque uma função interna falhou, é uma péssima prática retornar `errors.New("novo erro" + err.Error())`. Fazer isso transforma o erro em uma string simples, destruindo a identidade original dele e quebrando os cheques de `errors.Is` ou `errors.As`.



**A Solução:** Use `fmt.Errorf` com o verbo especial de formatação `%w` (*wrap*). Isso cria uma "cebola" de erros, adicionando o seu contexto por fora, mas preservando o erro original por dentro.

```go
import "fmt"

func processar() error {
    err := buscarUsuario() // Retorna ErrNotFound
    
    if err != nil {
        // O verbo %w encapsula o erro original!
        // Mantém o contexto de que a falha aconteceu no 'processar'
        return fmt.Errorf("falha ao processar requisição: %w", err) 
    }
    return nil
}

func main() {
    err := processar()
    
    // Isso ainda retornará TRUE, mesmo o erro tendo sido encapsulado lá dentro!
    fmt.Println(errors.Is(err, ErrNotFound)) 
}
```
## 5. Agrupando Múltiplos Erros (`errors.Join`)
Em cenários onde você está validando vários campos (ex: nome vazio, idade inválida, email incorreto) e quer retornar **todos** os erros de uma vez para o usuário, ao invés de interromper a execução na primeira falha (Fail Fast), você pode uni-los.

A partir do Go 1.20, temos a função `errors.Join`. Ela junta múltiplos erros em um único objeto de erro, separando as mensagens por quebra de linha. Surpreendentemente, as validações de `errors.Is` ou `errors.As` ainda funcionarão individualmente para qualquer erro que esteja contido dentro desse "grupão".

```go
import "errors"

func validarFormulario() error {
    err1 := errors.New("nome é obrigatório")
    err2 := errors.New("email inválido")
    
    // Retorna um único erro que engloba as duas falhas
    return errors.Join(err1, err2)
}
```