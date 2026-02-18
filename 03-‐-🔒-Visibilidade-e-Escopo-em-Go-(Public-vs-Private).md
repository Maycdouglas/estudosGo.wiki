# 🔒 Visibilidade e Escopo em Go (Public vs Private)

Em Go, a visibilidade de variáveis, funções, constantes e tipos **não** é definida por palavras-chave como `public` ou `private`. A visibilidade é determinada exclusivamente pela **caixa da primeira letra** do identificador.

## 1. A Regra de Ouro (Casing)

Para controlar se um nome é exportado (público) ou não exportado (privado), alteramos a primeira letra do nome:

* **Maiúscula (Exportado/Público):** O identificador é visível e acessível por **outros pacotes**.
* **Minúscula (Não-Exportado/Privado):** O identificador é visível **apenas dentro do próprio pacote** onde foi declarado.

### Exemplos

```go
package meupacote

// PÚBLICO: Pode ser acessada por qualquer outro pacote que importe "meupacote"
var Publica string = "Visível para todos"

// PRIVADO: Só pode ser acessada por arquivos DENTRO de "meupacote"
var privada string = "Visível apenas aqui"

// PÚBLICA
func MinhaFuncao() { ... }

// PRIVADA
func minhaFuncao() { ... }
```

## 2. Estrutura de Pacotes

* **Arquivos e Pastas:** Em Go, todos os arquivos dentro de uma mesma pasta devem pertencer ao mesmo pacote (ter a mesma declaração `package nome` na primeira linha).
* **Escopo de Pacote:** Um identificador privado (letra minúscula) declarado em `a.go` é visível em `b.go`, desde que ambos estejam na mesma pasta (mesmo pacote). O "privado" em Go é "privado ao pacote", não ao arquivo.

## 3. Exceções e Regras Especiais

Existem dois cenários específicos que fogem à regra simples de importação e visibilidade:

### A. O Pacote `main`

O pacote `main` é utilizado exclusivamente para gerar executáveis.

* **Regra:** O pacote `main` não pode ser importado por outros pacotes.
* Portanto, a distinção entre nomes públicos e privados dentro do `main` serve apenas para organização interna, já que nada poderá ser acessado externamente.

### B. O Diretório `internal`

O Go possui uma regra semântica especial para pastas nomeadas como `internal`.

* **Regra:** Códigos dentro de uma pasta `internal` só podem ser importados pelo pacote pai direto (a pasta imediatamente acima) e seus subpacotes.
* **Restrição:** Se um pacote externo (fora da árvore do pai) tentar importar algo de `internal`, o compilador gera um erro: `use of internal package not allowed`.

**Exemplo de Estrutura:**

```text
meu-projeto/
├── main.go            (NÃO consegue importar 'internal/foo')
├── pacote/
│   ├── arquivo.go     (CONSEGUE importar 'internal/foo')
│   └── internal/      (Barreira de proteção)
│       └── foo/
│           └── foo.go
```

**Resumo:** A pasta `internal` serve para definir códigos que são públicos para o seu projeto/biblioteca, mas que você não quer que usuários externos da sua biblioteca utilizem.