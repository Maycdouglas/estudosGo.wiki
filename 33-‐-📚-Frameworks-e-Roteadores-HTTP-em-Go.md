# 📚 Frameworks e Roteadores HTTP em Go

O ecossistema do Go possui inúmeras bibliotecas para lidar com HTTP. O grande debate na comunidade gira em torno da **compatibilidade com a Standard Library (biblioteca padrão)**. Algumas bibliotecas mantêm a assinatura original do Go (`http.ResponseWriter` e `*http.Request`), enquanto outras criam seus próprios "Contextos" para entregar mais funcionalidades prontas.

## 1. Os "Pesos Pesados": Gin e Echo
São os frameworks mais famosos (o Gin possui mais de 76k estrelas no GitHub). Eles entregam uma experiência "baterias inclusas", muito parecida com frameworks de outras linguagens: validação de JSON automática, agrupamento de rotas, renderização de HTML e gerenciamento de erros.

**O Trade-off:** Eles **quebram a compatibilidade** com a biblioteca padrão (`net/http`). Em vez de receber as interfaces nativas do Go, as funções (handlers) recebem um contexto próprio do framework (ex: `gin.Context` ou `echo.Context`).

```go
import "[github.com/gin-gonic/gin](https://github.com/gin-gonic/gin)"

// Exemplo de como a assinatura muda no Gin
// Ele não usa (w http.ResponseWriter, r *http.Request)
func meuHandlerGin(c *gin.Context) {
    c.JSON(200, gin.H{
        "mensagem": "Hello World",
    })
}
```
## 2. O Extremo da Performance: Fiber
O Fiber é um framework muito popular inspirado no Express do Node.js. A grande diferença é que ele **não utiliza o pacote nativo `net/http`** do Go por debaixo dos panos; ele é construído em cima do `fasthttp`.

**O Trade-off:** O `fasthttp` é focado em zero alocação de memória e performance extrema. Porém, o próprio criador avisa: ao usar o Fiber/fasthttp, você perde a compatibilidade com 99% do ecossistema de middlewares e bibliotecas HTTP do Go. É considerado uma "otimização prematura" para a esmagadora maioria das aplicações comerciais, devendo ser usado apenas em casos muito específicos de milhares de requisições por milissegundo.

## 3. A Nova Geração: Fuego (Generics)
O *Go Fuego* é um framework recente e muito promissor por ser um dos primeiros a aproveitar o poder dos **Generics** (introduzidos no Go 1.18). 

Sua maior vantagem é gerar a documentação da API (OpenAPI/Swagger) de forma 100% automática através da inferência de tipos das assinaturas genéricas, poupando um trabalho massivo. Como é muito novo, ainda requer cautela para uso em produção, mas é excelente para projetos de estudo.

```go
import "github.com/go-fuego/fuego"

// Exemplo conceitual do Fuego usando Generics
// O framework lê os tipos [MeuInput, MeuOutput] e gera o Swagger automaticamente
func meuHandlerFuego(c fuego.ContextNoBody) (MeuOutput, error) {
    return MeuOutput{Nome: "Pedro"}, nil
}
```
## 4. O Padrão Ouro da Comunidade: Chi (e Gorilla Mux)
Se você perguntar em fóruns de desenvolvedores Go experientes, o **Chi** (junto com o clássico Gorilla Mux) é a recomendação quase unânime. 

O Chi não é um framework completo, é apenas um **Roteador leve e idiomático**. Ele foi escolhido para este curso porque mantém o foco na simplicidade e te ensina como as coisas funcionam por debaixo dos panos.

**A Grande Vantagem:** Ele é **100% compatível com a Standard Lib**. Qualquer middleware ou código escrito para o `net/http` puro funciona nativamente no Chi, garantindo que seu código não fique preso às regras de um framework específico.

```go
import (
    "net/http"
    "[github.com/go-chi/chi/v5](https://github.com/go-chi/chi/v5)"
)

func main() {
    // Instancia o roteador do Chi
    r := chi.NewRouter()

    // A assinatura exigida continua sendo a nativa do Go!
    r.Get("/healthcheck", func(w http.ResponseWriter, req *http.Request) {
        w.Write([]byte("Tudo OK!"))
    })

    http.ListenAndServe(":8080", r)
}

