# 🧱 Sistema de Tipos e Constantes em Go

Go é uma linguagem estaticamente e fortemente tipada. Ela possui tipos básicos definidos na especificação da linguagem, garantindo consistência de memória (com exceção dos tipos dependentes de arquitetura).

## 1. Tipos Básicos

### Booleanos
* **`bool`**: Representa verdadeiro (`true`) ou falso (`false`).

### Inteiros
Existem dois grupos de inteiros: os dependentes da arquitetura e os de tamanho fixo.

**Dependentes da Arquitetura (CPU):**
* **`int`**: Inteiro com sinal (positivo/negativo).
* **`uint`**: Inteiro sem sinal (apenas positivo).
    * *32-bits (x86):* Ocupam 4 bytes.
    * *64-bits (x64):* Ocupam 8 bytes.

**Tamanho Fixo (Explicitamente definidos):**
* **Com sinal:** `int8`, `int16`, `int32`, `int64`.
* **Sem sinal:** `uint8`, `uint16`, `uint32`, `uint64`.
* **`uintptr`**: Inteiro sem sinal grande o suficiente para armazenar o padrão de bits de um ponteiro. Usado em programação de baixo nível/unsafe (ex: interagir com C).

### Pontos Flutuantes e Complexos
* **Floats:** `float32`, `float64`.
* **Complexos:** `complex64`, `complex128`.
* *Nota:* Go não possui tipos nativos de 128-bits para inteiros ou floats.

### Alias de Tipos (Type Alias)
São nomes alternativos para tipos existentes, usados para denotar intenção semântica.

* **`byte`**: Alias para **`uint8`**. Usado para dados brutos/binários.
* **`rune`**: Alias para **`int32`**. Usado para representar um *Code Point* do Unicode (um caractere).

---

## 2. Conversão de Tipos (Type Conversion)

Como Go é fortemente tipado, não existe conversão implícita entre tipos diferentes (ex: `int` para `float64`). É necessário converter explicitamente.

**Sintaxe:** `Tipo(valor)`

```go
var x int = 65
var f float64 = float64(x) // Conversão explícita
```

### ⚠️ A Pegadinha da Conversão de String
Ao converter um inteiro diretamente para string, o Go interpreta o número como uma Runa (código Unicode/ASCII), e não como o texto do número.

```go
x := 65
s := string(x) // Resultado: "A" (Caractere ASCII 65), NÃO "65"
```

**Forma Correta (Int para Texto):**
Use o pacote `strconv`.

```go
import "strconv"
s := strconv.FormatInt(int64(x), 10) // "65"
```

## 3. Constantes (`const`)

Constantes são valores imutáveis declarados com a palavra-chave `const`.

* **Tipos permitidos:** Apenas booleanos, strings e números (inteiros, floats, complexos, runes).
* **Restrição:** Não é possível usar a sintaxe curta `:=` para constantes.
* **Uso:** `const PI = 3.14`

### Constantes Tipadas vs. Não Tipadas (Untyped)
Uma das características mais poderosas do Go são as *Untyped Constants*.

**Constante Tipada:** O tipo é fixo.

```go
const x int = 10
// Só pode ser passada para funções que esperam 'int'. 
// Falha se a função esperar 'int32'.
```

**Constante Não Tipada (Untyped):** O tipo é inferido pelo contexto de uso.

```go
const x = 10 // 'x' não tem tipo definido até ser usado.

func recebeInt32(v int32) {}
func recebeInt64(v int64) {}

recebeInt32(x) // Funciona (10 cabe em int32)
recebeInt64(x) // Funciona (10 cabe em int64)
```

**Literais:** Números soltos no código (ex: `10`, `3.14`) ou strings (`"texto"`) funcionam exatamente como constantes não tipadas.