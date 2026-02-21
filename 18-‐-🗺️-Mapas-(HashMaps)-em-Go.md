# 🗺️ Mapas (HashMaps) em Go

Os mapas em Go (semelhantes aos dicionários em Python ou objetos em JavaScript) são estruturas de dados integradas na linguagem do tipo *HashMap*, utilizados para mapear **Chaves (Keys)** para **Valores (Values)**.



## 1. O Perigo do Mapa Nulo (`nil`)
Assim como os Slices, o "valor zero" de um mapa recém-declarado é `nil` (nulo). 

⚠️ **Regra de Ouro:** Você não pode inserir dados em um mapa nulo. Se tentar fazer isso, o programa compilará sem erros, mas sofrerá um **Panic** (falha crítica) em tempo de execução.

```go
var m map[string]string // Mapa declarado, mas nulo (nil)

// O código abaixo compila, mas gera PANIC no runtime:
// panic: assignment to entry in nil map
// m["Pedro"] = "Pessoa"
```
## 2. Inicializando Mapas
Para evitar o pânico, os mapas devem ser inicializados antes do uso. Existem duas formas principais de fazer isso: a função `make` e o uso de *Map Literals*.

### Usando `make`
A função `make` permite inicializar o mapa e, opcionalmente, passar uma dica de capacidade (para otimizar a memória, semelhante ao que fazemos com Slices).

### Usando Map Literals
Permite instanciar e já preencher o mapa com dados. A vírgula no final do último elemento é obrigatória.

```go
// 1. Inicializando com make (capacidade opcional de 100 elementos)
m1 := make(map[string]string, 100)
m1["Chave"] = "Valor"

// 2. Inicializando com Map Literal
m2 := map[string]string{
    "Pedro": "Pessoa",
    "Joaquim": "Silva", // A vírgula aqui é obrigatória
}

// 3. Mapa com tipos compostos (ex: Mapeando String para um Slice de Inteiros)
m3 := map[string][]int{
    "Notas": {10, 9, 8}, // O compilador infere o tipo, não precisa repetir []int{...}
}
```
## 3. Lendo Valores e o Idioma "Comma OK"
Quando você busca uma chave que **não existe** no mapa, o Go não gera erro; ele simplesmente retorna o "Zero Value" do tipo do valor (ex: `""` para strings, `0` para inteiros). 

Para diferenciar se o valor é realmente zero ou se a chave simplesmente não existe, usamos o retorno duplo nativo dos mapas, conhecido como padrão `value, ok`.

```go
m := map[string]int{"Idade": 25}

// Lendo o valor e a confirmação de existência (ok)
valor, ok := m["Idade"] 
// valor = 25, ok = true

valorInexistente, ok := m["Altura"]
// valorInexistente = 0 (Zero Value), ok = false
```
## 4. Deletando, Limpando e o Problema do `NaN`

### Deletando uma chave específica
Para remover um único item, utiliza-se a função nativa `delete(mapa, chave)`.

### Limpando o Mapa Inteiro (`clear`)
Se você precisar esvaziar um mapa gigante, recriá-lo do zero gera lixo na memória. Para esvaziar o mapa mantendo a sua capacidade original alocada, use a função nativa `clear(mapa)` (introduzida recentemente no Go).

**Curiosidade (O problema do `NaN`):** A função `clear` foi introduzida em grande parte por causa de chaves do tipo Float. O valor `math.NaN()` (Not a Number) não é igual a ele mesmo (`NaN == NaN` é `false`). Se uma chave `NaN` entrava no mapa, era impossível deletá-la com o `delete()`. O `clear` resolve isso apagando tudo.

```go
m := map[string]string{"Pedro": "Pessoa", "Joaquim": "Silva"}

// Deleta apenas a chave "Pedro"
delete(m, "Pedro")

// Limpa todo o mapa, mas mantém a capacidade de memória alocada
clear(m)
```
## 5. Iteração em Mapas (Range)
Podemos usar o `for ... range` para iterar sobre um mapa. A iteração retorna primeiro a **Chave (`k`)** e depois o **Valor (`v`)**.

### Peculiaridades importantes:
1. **Desordenado:** HashMaps em Go não garantem ordem. Cada vez que você iterar sobre o mapa, a ordem dos elementos pode ser diferente.
2. **Seguro para deleção:** Em Go, é perfeitamente seguro chamar a função `delete()` em chaves do mapa de dentro do próprio loop que está iterando sobre ele (algo que quebra a execução em muitas outras linguagens).

```go
m := map[string]string{
    "Pedro": "Pessoa",
    "Joaquim": "Silva",
}

for k, v := range m {
    fmt.Println("Chave:", k, "Valor:", v)
    
    // É 100% seguro deletar elementos durante a iteração em Go!
    if k == "Pedro" {
        delete(m, k)
    }
}
```
