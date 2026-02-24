# 📥 Streams de Dados em Go: `io.Reader` e `io.Writer`

As interfaces `io.Reader` e `io.Writer` estão entre as mais importantes de toda a linguagem Go (lado a lado com a interface `error`). Elas padronizam a forma como os dados são lidos e escritos através de **Streams** (fluxos contínuos de dados).



A grande vantagem de usar Streams ao invés de carregar um arquivo inteiro na memória é a eficiência: você processa os dados em pequenos pedaços (chunks), evitando estourar a memória RAM da aplicação, seja lendo um arquivo de 20GB ou recebendo dados de uma conexão HTTP.

## 1. A Interface `io.Reader`
A interface possui apenas um método: `Read`. 
Ele recebe um *buffer* (um slice de bytes criado por você) e preenche esse buffer com os dados lidos do stream. O método retorna `n` (a quantidade de bytes efetivamente lidos) e um `err` (erro, se houver).

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```
## 2. Lendo Dados em Chunks (Pedaços)
Na prática, como não sabemos o tamanho total do dado, criamos um buffer de tamanho fixo e fazemos um loop para ler os dados até que o stream se esgote. 



* **O Erro `io.EOF`**: Significa *End of File* (Fim do Arquivo). É um erro especial retornado pelo `Reader` para avisar que não há mais dados para ler. É a nossa condição de parada do loop.
* **Fatiamento do Buffer (`buffer[:n]`)**: Quando imprimimos ou processamos os dados lidos, devemos fatiar o buffer até `n` (quantidade de bytes lidos na iteração atual). Se não fizermos isso, processaremos "lixo de memória" (zeros) que sobraram no buffer de iterações anteriores.

```go
import (
    "errors"
    "fmt"
    "io"
    "strings"
)

func main() {
    // Simulando um stream de dados a partir de uma string
    reader := strings.NewReader("Hello World\n")
    
    // Criando um buffer pequeno de 2 bytes
    buffer := make([]byte, 2)

    for {
        n, err := reader.Read(buffer)
        
        if err != nil {
            // Se chegou ao fim do stream, quebra o loop
            if errors.Is(err, io.EOF) {
                break
            }
            panic(err) // Trata outros erros inesperados
        }
        
        // Imprime apenas os bytes efetivamente lidos nesta iteração
        fmt.Printf("Lidos %d bytes: %s\n", n, string(buffer[:n]))
    }
}
```
## 3. A Interface `io.Writer` e Implementação Customizada
A interface `Writer` é o espelho do `Reader`. Ela recebe um slice de bytes e escreve (transmite) esses dados para algum destino (como o console, um arquivo ou uma conexão de rede).

Você pode criar suas próprias implementações dessa interface facilmente, bastando assinar o método `Write`.

```go
type Writer interface {
    Write(p []byte) (n int, err error)
}

// Criando um Writer customizado
type MyWriter struct{}

// Implementando a interface implicitamente
func (mw MyWriter) Write(p []byte) (n int, err error) {
    fmt.Print(string(p)) // Escreve no console sem quebra de linha
    return len(p), nil
}
```
## 4. Encapsulamento de Writers (Wrapping)
Um padrão extremamente poderoso e comum no Go é "embrulhar" (*wrap*) um Writer dentro de outro. 



Isso permite interceptar e modificar os bytes em tempo real antes de passá-los para o destino final. É assim que pacotes de compressão (como `gzip`) ou criptografia funcionam nativamente: você joga dados num `GzipWriter`, que comprime os bytes e os repassa para um `HttpWriter` ou `FileWriter`.

```go
import "os"

// Um Writer que intercepta os dados, modifica e repassa para outro Writer
type CriptoWriter struct {
    Target io.Writer // Writer destino
}

func (cw CriptoWriter) Write(p []byte) (n int, err error) {
    // Modificando os bytes antes de escrever (simulando uma criptografia simples)
    modificados := make([]byte, len(p))
    for i, b := range p {
        modificados[i] = b + 10 
    }
    
    // Repassa os bytes modificados para o Writer de destino
    return cw.Target.Write(modificados)
}

func main() {
    // Encapsula o console (os.Stdout) dentro do nosso CriptoWriter
    writer := CriptoWriter{Target: os.Stdout}
    
    // Ao escrever "Hello World", o console imprimirá algo como "Rovvy*ay|vn"
    writer.Write([]byte("Hello World")) 
}
```
## 5. Funções Utilitárias (`io.ReadAll` e `io.ReadFull`)
Implementar o loop de leitura manualmente é poderoso, mas o pacote `io` fornece funções utilitárias para simplificar o dia a dia.

* **`io.ReadAll(reader)`**: Lê todo o stream até receber o `io.EOF` e retorna os dados em um slice de bytes. **Cuidado:** Use apenas se você tiver certeza de que o arquivo/stream é pequeno e caberá na memória RAM. Ler arquivos gigantes com `ReadAll` derrubará seu sistema.
* **`io.ReadFull(reader, buffer)`**: Lê os dados do stream até preencher completamente o tamanho do buffer fornecido, lidando com as lógicas internas do loop por você.

```go
import (
    "fmt"
    "io"
    "strings"
)

func main() {
    reader := strings.NewReader("Lendo tudo de uma vez")
    
    // Lê todo o conteúdo para a memória de uma só vez
    dados, err := io.ReadAll(reader)
    if err == nil {
        fmt.Println(string(dados))
    }
}
```
