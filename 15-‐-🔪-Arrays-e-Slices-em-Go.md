# 🔪 Arrays e Slices em Go

Em Go, Arrays e Slices são estruturas relacionadas, mas com propostas e comportamentos bem diferentes.

## 1. Arrays (Tamanho Fixo)
Um Array é uma lista de elementos do mesmo tipo com **tamanho fixo e constante**. O tamanho dele deve ser conhecido em tempo de compilação e não pode ser alterado durante a execução do programa.

```go
// Cria um array de 10 posições, todas inicializadas com 0
var meuArray [10]int
```
## 2. Slices (Tamanho Dinâmico)
No dia a dia, você usará **Slices** na grande maioria das vezes. Um Slice é um "array dinâmico" que pode crescer. 

A grande sacada é que **um Slice não armazena dados por si só**. Por debaixo dos panos, ele é apenas uma estrutura (*header*) que contém um ponteiro apontando para um Array real na memória.



### Half-Open Intervals (Fatiamento)
Você pode criar um Slice a partir de um Array usando a sintaxe `[inferior:superior]`.
* **Limite Inferior:** É inclusivo (o elemento entra no Slice).
* **Limite Superior:** É exclusivo (o elemento **não** entra no Slice). Para pegar até o índice 3, você usa 4.

### Memória Compartilhada
Como o Slice é apenas uma "lente" (visualização) sobre um Array, **alterar o Slice altera o Array original**, e vice-versa. Ambos apontam para o mesmo espaço de memória.

```go
meuArray := [5]int{1, 2, 3, 4, 5}

// Cria um slice pegando os índices 1, 2 e 3 (valores: 2, 3 e 4)
meuSlice := meuArray[1:4] 

// Alterar o slice afeta o array original!
meuSlice[1] = 15 // O número 3 no array original vira 15
```
## 3. Slice Literals e Limites Padrões

Você não precisa sempre criar um Array primeiro para ter um Slice. Você pode declarar um Slice diretamente omitindo o tamanho nos colchetes (Slice Literal). O Go criará o Array subjacente para você nos bastidores.

Além disso, ao fatiar, você pode omitir os limites:
* **Padrão Inferior:** `0` (início).
* **Padrão Superior:** `len(array)` (tamanho total).

```go
// Slice literal (sem número dentro do colchete)
sliceDireto := []int{1, 2, 3, 4, 5}

// Todas as formas abaixo produzem o mesmo resultado:
s1 := sliceDireto[0:5]
s2 := sliceDireto[:5]
s3 := sliceDireto[0:]
s4 := sliceDireto[:]
```
## 4. Length (Tamanho) vs Capacity (Capacidade)

Todo Slice possui duas propriedades fundamentais, que podem ser consultadas com as funções nativas `len()` e `cap()`:
* **Length (`len`):** Quantos elementos estão ativamente acessíveis no Slice agora.
* **Capacity (`cap`):** Quantos elementos o Array subjacente consegue armazenar antes que o Go precise alocar um novo Array maior na memória.

```go
arr := [5]int{1, 2, 3, 4, 5}

// Criando um slice sem pegar nenhum elemento (Length 0)
// Mas apontando para um array de tamanho 5 (Capacity 5)
s := arr[0:0]

fmt.Println(len(s)) // 0
fmt.Println(cap(s)) // 5
```
## 5. Nil Slices vs Slices Vazios

Como tudo em Go, um Slice tem um *Zero Value*, que é `nil` (nulo). 
Um Slice é `nil` quando ele foi apenas declarado, mas não alocado (ou seja, ele não aponta para nenhum Array subjacente).

Se você criar um Slice literal vazio, ele é alocado na memória e **não é nulo**, mesmo tendo tamanho zero.

```go
// Declaração nula (não aponta para nenhum array)
var sliceNulo []int
fmt.Println(sliceNulo == nil) // Imprime: true

// Slice literal alocado, mas vazio
sliceVazio := []int{}
fmt.Println(sliceVazio == nil) // Imprime: false
```