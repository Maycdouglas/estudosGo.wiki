# 🏗️ Estruturas (Structs) e Métodos em Go

Go não é uma linguagem orientada a objetos no sentido tradicional (não possui o conceito de `class` ou herança), mas oferece **Estruturas (Structs)** e **Métodos** para agrupar dados e comportamentos.

## 1. Declaração e Inicialização de Structs
Uma Struct é uma coleção tipada de campos. Criamos novos tipos no Go usando a palavra-chave `type`. 
Na declaração dos campos, não se usa vírgula ou ponto e vírgula no final das linhas.

Existem duas formas de inicializar uma Struct com valores:
* **Posicional:** Você passa os valores na exata ordem em que os campos foram declarados. Não recomendado para structs grandes.
* **Nomeada:** Você especifica o nome do campo. Permite omitir campos (que receberão o *Zero Value* padrão) e ignorar a ordem. Não é possível misturar a forma nomeada com a posicional.

```go
// Declarando o tipo User
type User struct {
    Name string
    ID   int64
}

func main() {
    // Inicialização zerada (Name = "", ID = 0)
    userVazio := User{}

    // Inicialização Posicional (Obrigatório seguir a ordem: Name, ID)
    user1 := User{"Pedro", 10}

    // Inicialização Nomeada (Recomendada, ordem não importa, campos podem ser omitidos)
    user2 := User{Name: "Joaquim"} 
}
```
## 2. Acessando Campos
O acesso aos dados guardados em uma estrutura é feito através da notação de ponto (`.`).

```go
func main() {
    user := User{Name: "Pedro", ID: 10}
    
    // Acessando e imprimindo apenas o nome
    fmt.Println(user.Name) 
}
```
## 3. Métodos e o Parâmetro Recebedor (Receiver)
Métodos são basicamente funções atreladas a um tipo específico. A diferença sintática de uma função comum é a presença do **Parâmetro Recebedor (Receiver)**, que fica entre a palavra `func` e o nome do método.

**Convenção de Nomenclatura:** Em Go, **NÃO** se usa `this` ou `self` para o recebedor. A convenção dita que se deve usar a **primeira letra do tipo** (ex: `u` para `User`).

### Value Receiver vs Pointer Receiver
* **Value Receiver (`u User`):** O método recebe uma **cópia** da estrutura. Alterar os dados aqui dentro não afeta a variável original.
* **Pointer Receiver (`u *User`):** O método recebe um **ponteiro** para a estrutura original. É usado quando você precisa **alterar (mutar)** os dados originais ou quando a struct é muito pesada para ser copiada.
* **Regra de Ouro:** Se um método da sua struct precisa ser um *Pointer Receiver*, a convenção do Go dita que **todos** os outros métodos daquela struct também deveriam ser *Pointer Receivers* para manter a consistência.

```go
type User struct {
    Name string
}

// Value Receiver (Apenas lê, não consegue alterar o original)
func (u User) printName() {
    fmt.Println(u.Name)
}

// Pointer Receiver (Muta o valor original)
func (u *User) updateName(newName string) {
    u.Name = newName
}
```
## 4. Pointer Indirection (A Mágica dos Métodos em Go)
Go facilita muito a vida ao lidar com métodos e ponteiros. Quando você chama um método usando a notação de ponto (`user.updateName()`), o compilador do Go faz a conversão de valores e ponteiros automaticamente por debaixo dos panos. 

Você não precisa fazer de-referência manual (`(*user).updateName()`) nem pegar o endereço manualmente (`(&user).updateName()`) ao chamar métodos. Isso **não** se aplica a funções comuns, apenas a métodos.

```go
func main() {
    user := User{Name: "Pedro"}
    
    // user NÃO é um ponteiro, mas o Go pega o endereço automaticamente 
    // porque updateName exige um Pointer Receiver. Funciona perfeitamente.
    user.updateName("Joaquim")
}
```
## 5. Regras de Declaração e "Embedding" (Composição)

### Regra do Pacote Local
Você só pode declarar um método para um tipo se o método e o tipo estiverem no **mesmo pacote**. Você não pode adicionar métodos a tipos nativos do Go (como `string`) ou a structs importadas de bibliotecas de terceiros.

### Embedding (Alternativa à Herança)
Como Go não tem herança, ele usa **Composição**. Você pode "embutir" (*embed*) um tipo dentro de outro declarando-o sem nome de campo. Quando você faz isso, a struct "pai" ganha acesso direto a todos os métodos da struct "filha".

```go
// Um pacote hipotético 'foo' com um tipo 'Foo' e um método 'Bar()'
import "meuprojeto/foo"

type User struct {
    Name string
    foo.Foo // Embedding: Tipo embutido sem nome de campo
}

func main() {
    user := User{}
    
    // Podemos chamar o método do tipo embutido diretamente a partir do User
    user.Bar() 
}
```
## 6. Struct Tags (Metadados)
Struct Tags são metadados definidos através de *backticks* (`` ` ``) logo após a declaração do tipo do campo. Elas são usadas por pacotes (como o `encoding/json` ou bibliotecas de banco de dados) para saber como ler, converter ou validar aqueles campos.

```go
import "encoding/json"

type User struct {
    // Tags dizendo para o pacote JSON converter esses campos para minúsculo
    Name string `json:"name"`
    ID   int64  `json:"id"`
}

func main() {
    user := User{Name: "Pedro", ID: 10}
    
    // Serializa a struct em formato JSON
    resultado, _ := json.Marshal(user)
    
    // Saída: {"name":"Pedro","id":10}
    fmt.Println(string(resultado)) 
}
```