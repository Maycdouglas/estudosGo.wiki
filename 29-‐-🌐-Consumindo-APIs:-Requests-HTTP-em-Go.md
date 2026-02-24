# 🌐 Consumindo APIs: Requests HTTP em Go

A linguagem Go foi projetada nativamente para rodar na nuvem e lidar com redes (networking). Por isso, sua biblioteca padrão possui o pacote `net/http`, que é incrivelmente robusto e dispensa o uso de bibliotecas externas (como o *Axios* no JavaScript ou *Requests* no Python) para a maioria das tarefas.



## 1. Fazendo uma Requisição GET
Para buscar informações em um servidor, utilizamos a função `http.Get()`. Ela recebe a URL como parâmetro e retorna dois valores: a **Resposta** (`Response`) e um **Erro** (`error`).

Em testes locais ou scripts rápidos, a biblioteca nativa é tão prática que muitas vezes substitui o uso de ferramentas visuais como o Postman.

### O Fechamento do Corpo (`Body.Close()`)
A regra de ouro ao lidar com requisições HTTP em Go é **sempre liberar os recursos**. A resposta traz um campo chamado `Body` (um fluxo de bytes). Após tratar o erro, você deve agendar o fechamento desse corpo com a instrução `defer resp.Body.Close()`. Isso avisa ao Go que ele pode reaproveitar aquela conexão TCP, mantendo a eficiência da rede.

```go
import "net/http"

func fazerRequisicaoGet() {
    // Dispara a requisição GET
    resp, err := http.Get("[https://google.com](https://google.com)")
    
    // Tratamento de erro imediato
    if err != nil {
        panic(err)
    }
    
    // Libera a conexão para o sistema operacional ao fim da função
    defer resp.Body.Close()
}
```
## 2. Lendo a Resposta do Servidor
O corpo da resposta (`resp.Body`) não é uma *string* pronta, mas sim um `io.Reader` (um fluxo de dados, conforme vimos em aulas anteriores). Para extrair os dados e ler o HTML ou JSON retornado, precisamos ler esse fluxo.

A função `io.ReadAll` lê todo o corpo de uma vez e retorna um Slice de Bytes (`[]byte`). Para que seja legível para nós (humanos), precisamos converter esse *slice* para uma *string*.

> ⚠️ **Atenção à Memória:** O `io.ReadAll` tenta carregar o corpo inteiro da requisição na memória RAM do seu servidor. Se você fizer requisições para servidores não confiáveis ou que retornam arquivos muito pesados, isso pode esgotar a sua memória (*Run out of memory*). Em sistemas de produção, o ideal é ler em partes (chunks).

```go
import (
    "fmt"
    "io"
    "net/http"
)

func lerCorpoResposta() {
    resp, err := http.Get("https://google.com")
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()

    // Extrai todos os bytes do Body para a variável 'data'
    data, err := io.ReadAll(resp.Body)
    if err != nil {
        panic(err)
    }

    // O retorno puro é um []byte. Convertendo para string, conseguimos ler o HTML/JSON
    fmt.Println(string(data))
}
```
## 3. Fazendo uma Requisição POST
Para enviar dados e criar recursos em um servidor, utilizamos a função `http.Post()`. Diferente do GET, o POST exige três parâmetros:
1.  **URL:** O endereço de destino.
2.  **Content-Type:** O formato do dado que você está enviando (ex: `application/json` ou `text/xml`).
3.  **Body:** Os dados em si (um `io.Reader`).

```go
import "net/http"

func fazerRequisicaoPost() {
    // Parâmetros: URL, Formato do Conteúdo, e o Corpo (neste exemplo, nil/vazio)
    resp, err := http.Post("[https://minhaapi.com](https://minhaapi.com)", "application/json", nil)
    if err != nil {
        panic(err)
    }
    
    defer resp.Body.Close()
}
```
## 4. O Bug Silencioso do `defer` em Requisições
Em processos seletivos para vagas de engenharia backend em grandes empresas de tecnologia como o iFood, compreender falhas de gerenciamento de conexões é um diferencial técnico. 

Um bug muito comum em Go ocorre quando reaproveitamos a variável `resp` para fazer múltiplas requisições na mesma função. Como o `defer` avalia as variáveis no momento em que a função vai retornar, se você sobrescrever a variável `resp`, o `defer` agendado lá em cima tentará fechar a **nova** resposta, deixando a **primeira** aberta na memória, causando vazamento de memória (*Memory Leak*).



```go
import "net/http"

func bugDeMemoria() {
    // Primeira Requisição
    resp, _ := http.Get("https://google.com")
    
    // O programador acha que isso fechará a conexão do Google, mas...
    defer resp.Body.Close() 

    // Segunda Requisição (sobrescrevendo a mesma variável 'resp')
    resp, _ = http.Get("https://minhaapi.com")
    defer resp.Body.Close() 
    
    // ERRO CRÍTICO: Ao fim da função, ambos os 'defers' apontarão para a 
    // última requisição armazenada em 'resp' (minhaapi.com). 
    // A conexão do Google nunca será fechada.
}
```