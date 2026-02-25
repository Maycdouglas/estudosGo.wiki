# ⚡ Cache e Mensageria: Integrando Go com Redis

O Redis é um banco de dados em memória, estruturado em chave-valor, extremamente rápido e amplamente utilizado para sistemas de cache, controle de sessão e mensageria. 



## 1. Subindo o Redis com Docker Compose
Assim como fizemos com os bancos relacionais, a forma mais fácil de rodar o Redis localmente é através do Docker. O Redis utiliza a porta padrão `6379` e salva seus dados persistentes no diretório `/data`.

```yaml
version: '3'
services:
  redis:
    image: redis:latest
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
    driver: local
```
## 2. Conectando e Executando Comandos Básicos
A biblioteca oficial e mais recomendada pela comunidade é a `github.com/redis/go-redis/v9`. Ela mapeia praticamente todos os comandos nativos do Redis para métodos em Go (como `.Set()`, `.Get()`, `.SAdd()`, etc.).

### Tratamento de Erro Específico (`redis.Nil`)
Ao buscar uma chave com `.Get()`, se a chave não existir, o Redis não retorna um erro de conexão, mas sim um erro semântico específico chamado `redis.Nil`. É crucial tratar esse erro separadamente para diferenciar uma "chave não encontrada" de uma "falha no servidor".

```go
import (
    "context"
    "fmt"
    "github.com/redis/go-redis/v9"
)

func operacoesRedis() {
    ctx := context.Background()

    // Inicializa o cliente conectando na porta padrão local
    client := redis.NewClient(&redis.Options{
        Addr:     "localhost:6379",
        Password: "", // Sem senha por padrão
        DB:       0,  // Usa o banco de dados default (0)
    })

    // 1. SET: Criando uma chave (Chave, Valor, Tempo de Expiração)
    // O valor 0 significa que a chave não expira automaticamente
    err := client.Set(ctx, "minha_chave", "meu_valor", 0).Err()
    if err != nil {
        panic(err)
    }

    // 2. GET: Lendo uma chave existente
    val, err := client.Get(ctx, "minha_chave").Result()
    if err != nil {
        panic(err)
    }
    fmt.Println("Valor da chave:", val)

    // 3. Tratando chaves inexistentes (redis.Nil)
    val2, err := client.Get(ctx, "chave_falsa").Result()
    if err == redis.Nil {
        fmt.Println("Aviso: A chave solicitada não existe no Redis.")
    } else if err != nil {
        panic(err) // Aqui seria um erro real de conexão/servidor
    } else {
        fmt.Println("Valor:", val2)
    }
}
```
## 3. Executando Comandos "Crus" (Raw Commands)
Se o Redis lançar uma funcionalidade ou comando muito novo que ainda não foi mapeado como um método na biblioteca `go-redis`, você não fica travado. 

A biblioteca oferece o método `.Do()`, que permite passar o comando bruto (Raw) diretamente para o servidor. 

⚠️ **Atenção:** Ao usar o `.Do()`, você perde as abstrações de ajuda da biblioteca. Por exemplo, para definir uma expiração, você precisa conhecer a sintaxe exata do Redis e passar os argumentos literais (`"EX"` seguido do tempo em segundos).

```go
func comandoRaw(client *redis.Client, ctx context.Context) {
    // Equivalente a executar no terminal do Redis: SET chave_bruta valor_bruto EX 10
    resultado, err := client.Do(ctx, "set", "chave_bruta", "valor_bruto", "EX", 10).Result()
    
    if err != nil {
        panic(err)
    }
    
    fmt.Println("Comando bruto executado:", resultado) // Retorna "OK"
}
```
