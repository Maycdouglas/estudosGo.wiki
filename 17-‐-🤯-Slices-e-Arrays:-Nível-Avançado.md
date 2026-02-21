# 🤯 Slices e Arrays: Nível Avançado

## 1. Full Slice Expression (Controle de Capacidade)
Geralmente usamos dois índices para fatiar um array (`slice[low:high]`). No entanto, o Go permite o uso de um terceiro índice para criar uma **Full Slice Expression**: `slice[low:high:max]`.

O terceiro valor (`max`) determina a **capacidade máxima** do novo Slice. 
* **Regra:** O `max` não pode ser maior do que a capacidade original do Array/Slice base. Tentar burlar isso gera um erro de compilação.
* **Uso:** É uma funcionalidade rara no dia a dia, mas útil para restringir o crescimento de um Slice acidentalmente via `append`.

```go
arr := [5]int{1, 2, 3, 4, 5}

// Pega os índices 0 e 1. Limita a capacidade para 2.
// Sintaxe: [inferior : superior : capacidade_maxima]
meuSlice := arr[0:2:2] 

fmt.Println(len(meuSlice)) // 2
fmt.Println(cap(meuSlice)) // 2 (Ao invés de 5)
```
## 2. Bounds Checking e Panics (Segurança de Memória)
Tentar acessar um índice que está fora do tamanho (`len`) do Slice resulta em um **Panic** (erro de runtime) e encerra a aplicação. 

Esse comportamento evita o famoso e imprevisível *Undefined Behavior* do C. O Go é determinístico: ele insere verificações ocultas chamadas **Bounds Checks** antes de cada acesso a um índice para garantir que você não acesse memórias indevidas.

```go
slice := []int{10, 20, 30, 40} // Índices válidos: 0 a 3

// Compila normalmente, mas causa pânico em Runtime:
// panic: runtime error: index out of range [10] with length 4
fmt.Println(slice[10])
```
## 3. Compiler Hints (Dicas de Otimização para o Compilador)
Como o compilador injeta um `if` invisível (*Bound Check*) para cada acesso a um índice, acessar múltiplos índices sequenciais pode gerar um micro-custo de performance devido às ramificações lógicas (*branches*).

Para otimizar códigos de extrema performance (como na *Standard Library* do Go), desenvolvedores dão uma "dica" ao compilador. Ao acessar o maior índice desejado em uma variável descartável (`_`), o compilador entende que os índices menores também são seguros, consolidando tudo em **apenas uma verificação**.

```go
func processar(s []int) {
    // Compiler Hint: Faz apenas 1 Bound Check aqui para o índice 3
    _ = s[3] 

    // O compilador ignora a verificação para os acessos abaixo
    fmt.Println(s[0])
    fmt.Println(s[1])
    fmt.Println(s[2])
    fmt.Println(s[3])
}
```
## 4. Passagem de Arrays vs Slices em Funções

* **Arrays são passados por Valor:** Todos os elementos são copiados para a função. Alterar o array dentro da função **não** altera o original (a menos que você passe um ponteiro `*[]int`).
* **Slices são passados por Valor (mas com pegadinha):** A estrutura do Slice (*Header*) é copiada, mas o ponteiro interno dessa cópia continua apontando para o **mesmo Array base na memória**. Portanto, alterar os elementos do Slice dentro da função **altera os dados originais**. Go não possui modificadores de imutabilidade finos para Slices passados em funções.

```go
// Altera o original, pois Slices apontam para o mesmo Array na memória
func alteraSlice(s []int) {
    s[0] = 999 
}

// NÃO altera o original, pois o Array inteiro é copiado
func alteraArray(a [4]int) {
    a[0] = 999 
}

func main() {
    meuSlice := []int{1, 2, 3, 4}
    alteraSlice(meuSlice)
    fmt.Println(meuSlice[0]) // Imprime 999

    meuArray := [4]int{1, 2, 3, 4}
    alteraArray(meuArray)
    fmt.Println(meuArray[0]) // Imprime 1 (Intacto)
}
```