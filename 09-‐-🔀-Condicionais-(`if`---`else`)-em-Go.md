# 🔀 Condicionais (`if` / `else`) em Go

As estruturas condicionais em Go são semelhantes às de outras linguagens baseadas em C, mas possuem uma sintaxe mais limpa e um escopo bem definido.

## 1. Sintaxe Básica
* **Sem parênteses:** Não se utiliza parênteses `()` ao redor da condição lógica.
* **Chaves obrigatórias:** O uso das chaves `{}` é estritamente obrigatório em Go, mesmo que o bloco contenha apenas uma linha de código.

```go
if 1 < 2 {
    fmt.Println("Sim, 1 é menor que 2")
}
```
## 2. If com Short Statement (Declaração Curta)
Uma funcionalidade muito poderosa do Go é a capacidade de declarar e inicializar variáveis diretamente na declaração do `if`.

* **Sintaxe:** `if declaracao; condicao { ... }`
* **Escopo Restrito:** A variável declarada no *short statement* só existe dentro do bloco `if` (e em seus respectivos blocos `else if`/`else`). Tentar acessá-la fora dessa estrutura causará um erro de compilação.
* **Condição Obrigatória:** A condição após o ponto e vírgula (`;`) é obrigatória. Não é possível omiti-la.

```go
// Inicializa 'x' com a raiz de 4, e em seguida verifica se é menor que 10
if x := math.Sqrt(4); x < 10 {
    fmt.Println(x) // Funciona normalmente
}

// fmt.Println(x) -> ERRO: x não está definido neste escopo
```
## 3. Else If e Else
O encadeamento de condições funciona do jeito tradicional. A única exigência de estilo e sintaxe do Go é que as palavras-chave `else if` e `else` devem começar na mesma linha onde a chave de fechamento `}` do bloco anterior termina.

```go
x := 0

if x > 0 {
    fmt.Println("Maior que zero")
} else if x < 0 {
    fmt.Println("Menor que zero")
} else {
    fmt.Println("Caiu no else (é zero)")
}
```
## 4. O Padrão Clássico: Tratamento de Erros
O uso do *short statement* no `if` brilha de verdade no tratamento de erros, sendo um dos padrões mais comuns da linguagem. Isso evita que a variável `err` fique "vazando" para o resto da sua função quando ela só é necessária para aquela validação específica.
```go
// Chama a função, salva o erro na variável 'err' e já verifica se é diferente de 'nil'
if err := funcaoQuePodeDarErro(); err != nil {
    // Escopo de tratamento de erro
    fmt.Println("Deu ruim:", err)
}
```
## 5. If Simples com Variáveis Booleanas
Você também pode verificar variáveis booleanas comuns que já foram declaradas anteriormente no escopo atual.

```go
meuBool := true

// Verificando a variável booleana diretamente
if meuBool {
    fmt.Println("Entrou na condição!")
}
```
