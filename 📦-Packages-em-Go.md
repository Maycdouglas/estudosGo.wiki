# 📦 Packages em Go

Em Go, pacotes (`packages`) são a peça fundamental para estruturar projetos. Todo arquivo Go pertence a um pacote.

## 1. Declaração de Pacote

* **Regra Obrigatória:** Todo arquivo `.go` deve iniciar com a declaração do pacote.
* **A única exceção:** Apenas **comentários** podem vir antes da declaração do pacote.
* Se houver qualquer outra coisa (linhas em branco desnecessárias ou código) antes do `package <nome>`, o compilador retornará erro.

```go
// Comentários são permitidos aqui
package main

// Nada pode vir antes da linha acima (exceto comentários)
```

## 2. Importação de Pacotes (`import`)

Para utilizar códigos de outros pacotes (como a biblioteca padrão *standard lib*), utilizamos a palavra-chave `import`.

### Convenção de Acesso
Ao importar um pacote, o nome dele se torna o prefixo para acessar suas funções e variáveis exportadas.

* **Padrão:** O nome do pacote é o último elemento do caminho de importação.
    * Ex: `import "encoding/json"` → O nome do pacote no código será `json`.
* **Sintaxe:** `pacote.Simbolo` (Ex: `fmt.Println()`).

### Formatação de Imports
Embora seja possível fazer múltiplos imports em linhas separadas, o padrão (e o formatador automático `go fmt`) exige o uso de parênteses para agrupar imports (**"factored import statement"**).

**Forma Recomendada (Idiomática):**

```go
import (
    "fmt"
    "encoding/json"
)
```

**Forma Possível** (mas será reformatada automaticamente):

```go
import "fmt"
import "encoding/json"
```

## 3. Modificadores de Importação

Existem formas especiais de importar pacotes para resolver conflitos ou obter comportamentos específicos.

### A. Renomeando Imports (Alias)
Utilizado quando o nome do pacote é muito longo, confuso, ou quando há conflito de nomes (dois pacotes com o mesmo nome).

```go
import (
    "fmt"
    meuJson "encoding/json" // Renomeando 'json' para 'meuJson'
)

func main() {
    meuJson.Marshal(...) // Uso com o novo nome
}
```

### B. Importação com Ponto (`.`)
Importa todos os símbolos exportados do pacote diretamente para o escopo do arquivo atual.

* **Comportamento:** Permite chamar `Println()` diretamente, sem o prefixo `fmt.`.
* **Status:** ⚠️ **Desencorajado/Não recomendado.**
* **Motivo:** Pode causar confusão de legibilidade e conflitos de nomes. Ferramentas de *lint* geralmente alertam sobre isso.

```go
import . "fmt"

func main() {
    Println("Olá") // Funciona sem 'fmt.', mas evite usar.
}
```

### C. Importação com Underline (`_`) - Blank Identifier
Importa o pacote apenas para seus efeitos colaterais (inicialização), sem trazê-lo para o escopo do arquivo.

* **Comportamento:** O Go inicializa o pacote (executa funções internas de `init`), mas você não consegue chamar funções dele no seu código.
* **Uso Comum:** Drivers de banco de dados (ex: registrar um driver SQL sem usar funções dele diretamente no main).

```go
import (
    "database/sql"
    _ "[github.com/lib/pq](https://github.com/lib/pq)" // Driver importado apenas para inicialização
)
```

## 4. Compatibilidade do Go (Go 1 Promise)

* **Garantia de Compatibilidade:** O time do Go tem uma promessa forte de compatibilidade retroativa.
* Mudanças que quebram programas existentes (*breaking changes*) não são aceitas na versão 1.x.
* Funcionalidades legadas ou "estranhas" (como o *dot import*) não são removidas para garantir que softwares antigos continuem compilando em novas versões do compilador.
* Não haverá Go 2 no sentido de uma quebra total (como houve de Python 2 para 3).