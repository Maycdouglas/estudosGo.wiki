# 🔢 Leitura de Dados do Terminal e Números Aleatórios

## 1. Leitura de Dados do Terminal (Input)
Para interagir com o usuário via console, utilizamos a entrada padrão do sistema operacional combinada com um "leitor" (*scanner*).

* **`os.Stdin`**: Representa a entrada padrão do sistema (o terminal).
* **Pacote `bufio`**: Fornece o `NewScanner`, que lê dados em buffer de forma eficiente. Ele abstrai as diferenças de quebra de linha entre sistemas operacionais (`\n` no Linux/Mac vs `\r\n` no Windows), lendo a string exata que o usuário digitou até apertar "Enter".

```go
import (
    "bufio"
    "os"
)

func main() {
    // Cria um scanner que lê da entrada padrão
    scanner := bufio.NewScanner(os.Stdin)
    
    // Pede para o scanner ler a próxima linha digitada pelo usuário
    scanner.Scan()
    
    // Retorna o texto lido como string
    texto := scanner.Text()
}
```
## 2. Limpeza e Conversão de Tipos

Como a entrada do terminal sempre vem como `string` (frequentemente com espaços acidentais), precisamos limpá-la e convertê-la para números antes de realizar operações matemáticas ou lógicas.

* **Pacote `strings` (`TrimSpace`)**: Remove espaços em branco e quebras de linha tanto do começo quanto do final da string ("sanitização").
* **Pacote `strconv` (`ParseInt`)**: Tenta converter uma string para um número inteiro. Você deve informar a string original, a base numérica (ex: `10` para sistema decimal) e o tamanho em bits (ex: `64` para `int64`).
* **Tratamento de Erro**: Se o usuário digitar letras (ex: "abc"), o `ParseInt` retornará um erro, que **deve** ser tratado para evitar pânicos na aplicação.

```go
import (
    "fmt"
    "strconv"
    "strings"
)

func tratarInput(input string) {
    // Limpa a string de quebras de linha e espaços
    limpo := strings.TrimSpace(input)
    
    // Converte para int64 (base 10, 64 bits)
    numero, err := strconv.ParseInt(limpo, 10, 64)
    
    if err != nil {
        fmt.Println("Erro: O valor deve ser um número inteiro.")
        return
    }
}
```
## 3. Geração de Números Aleatórios
Para gerar números aleatórios, utilizamos o pacote `math/rand/v2` (disponível a partir do Go 1.22). 

> **Atenção:** O seu editor pode sugerir o pacote `crypto/rand`. Eles possuem nomes parecidos, mas propósitos diferentes (o `crypto` é focado em chaves e segurança criptográfica e possui uma API mais complexa). Verifique sempre o import.

* **`rand.Int64N(max)`**: Gera um número inteiro pseudoaleatório de `0` até `max - 1`. O limite superior **não é inclusivo**. Para sortear um número de 0 a 100, passamos o valor `101`.

```go
import (
    "math/rand/v2"
)

func gerarNumeroSorteado() int64 {
    // Gera um número entre 0 e 100 (o 101 não é incluído)
    numeroAleatorio := rand.Int64N(101)
    return numeroAleatorio
}
```
## 4. Impressão Formatada e Strings de Múltiplas Linhas

Quando precisamos embutir o valor de variáveis no meio de uma frase, o `fmt.Println` comum torna-se trabalhoso. Nesses casos, usamos o `fmt.Printf` (*Print Format*).

* **Verbos de Formatação**: São "marcadores" de posição na string (`%`) que serão substituídos pelas variáveis fornecidas a seguir.
    * `%d`: Formata números inteiros na base decimal.
    * `%v`: Formata a variável usando a representação padrão do tipo dela. Extremamente útil para imprimir um array completo (ex: imprimirá `[1 2 3]`).
    * `\n`: Insere uma quebra de linha.
* **Concatenação em Tempo de Compilação**: Strings criadas com aspas duplas (`" "`) não podem conter quebras de linha físicas no meio do código. Para evitar linhas absurdamente longas que prejudiquem a leitura, dividimos a string e as concatenamos com o operador `+`. Como as partes são constantes/literais literais, o compilador otimiza isso e cria apenas uma única string final, **sem custo de performance** em *runtime*.

```go
import "fmt"

func imprimirResultados(numero int, tentativas [10]int64) {
    // String dividida para facilitar a leitura no código
    mensagem := "Parabéns! O número era: %d\n" +
                "Estas foram as suas tentativas: %v\n"
                
    // Substitui os verbos %d e %v pelas variáveis num e tentativas
    fmt.Printf(mensagem, numero, tentativas)
}
```
## 5. Fatiamento (Slicing) Básico em Arrays
Ao imprimir um array de 10 posições, se o usuário tiver preenchido apenas 2 chutes, os 8 espaços restantes aparecerão como zeros (`0`). Para exibir uma visualização limpa apenas com as tentativas reais, podemos "fatiar" (*slice*) o array.

* **Sintaxe `array[:i]`**: Retorna uma fatia contendo os elementos desde o início (índice `0`) até o índice limite `i` (**o índice `i` não é incluso** no resultado final).

```go
import "fmt"

func mostrarApenasUteis() {
    chutes := [5]int{10, 20, 30, 0, 0}
    
    // Pega do início até o índice 3 (trazendo os índices 0, 1 e 2)
    fatia := chutes[:3] 
    
    fmt.Printf("Valores úteis: %v\n", fatia) 
    // Saída: Valores úteis: [10 20 30]
}
```