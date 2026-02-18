# 🗃️ Arrays em Go

Um **Array** em Go é uma estrutura de dados que representa um espaço
contínuo de memória, armazenando uma sequência fixa de elementos do
mesmo tipo.

------------------------------------------------------------------------

## 1. Características Principais

-   **Tamanho Fixo:** O tamanho do array é imutável. Uma vez declarado,
    ele não pode crescer nem diminuir.\
-   **Tipagem:** Todos os elementos devem ser do mesmo tipo.
-   **Tempo de Compilação:** O tamanho do array deve ser conhecido e
    constante no momento da compilação.

------------------------------------------------------------------------

## 2. Declaração e Inicialização

### 📌 Declaração Básica

Ao declarar um array sem atribuir valores, todos os índices são
preenchidos automaticamente com o **Zero Value** do tipo (ex: `0` para
inteiros, `""` para strings).

``` go
// Array de 3 inteiros, inicializado como [0, 0, 0]
var arr [3]int 

// Short syntax
arr2 := [3]int{}
```

------------------------------------------------------------------------

### 📌 Inicialização com Valores

Você pode inicializar todos ou apenas alguns valores. Os não informados
assumem o valor zero.

``` go
// Totalmente preenchido: [1, 2, 3]
arr := [3]int{1, 2, 3}

// Parcialmente preenchido: [1, 0, 0]
// O primeiro elemento é 1, o restante assume 0
arrParcial := [3]int{1}
```

------------------------------------------------------------------------

### 📌 Inicialização em Índices Específicos

É possível definir valores para índices específicos, deixando o Go
preencher os "buracos" com zero.

``` go
// Array de 10 posições.
// O índice 5 recebe 400. O índice 7 recebe 300.
// Os demais são 0.
arr := [10]int{
    5: 400,
    7: 300,
}
```

------------------------------------------------------------------------

## 3. Regras de Tamanho e Constantes

O tamanho do array deve ser constante. Não é possível usar variáveis
dinâmicas para definir o tamanho.

### ❌ Forma Incorreta (Erro de Compilação):

``` go
x := 10       // x é uma variável
arr := [x]int{} // ERRO: non-constant array bound x
```

### ✅ Forma Correta:

``` go
const x = 10  // x é uma constante
arr := [x]int{} // OK
```

------------------------------------------------------------------------

## 4. Limites (Bounds)

Tentar acessar ou inicializar um índice fora do tamanho declarado
resulta em **Erro de Compilação**.

``` go
arr := [3]int{1, 2, 3, 4} // ERRO: index out of bounds
```

------------------------------------------------------------------------

## 🔎 Nota

Para arrays dinâmicos que podem crescer ou diminuir, Go utiliza uma
estrutura chamada **Slice**, que é baseada em arrays mas oferece
flexibilidade.
