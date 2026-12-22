# Documentação de referência Java

> Material didático e de consulta sobre a linguagem Java, a plataforma e o ecossistema.
> Escrito para programadores iniciantes e intermediários, com tabelas, exemplos executáveis
> e notas de armadilhas comuns. Atualizado até **Java 25 (LTS)**, com recursos modernos
> (`var`, `record`, `sealed`, pattern matching, virtual threads) destacados ao longo do texto.

## Sumário

1. Visão geral da linguagem e da plataforma
2. Estrutura de um programa Java
3. Sintaxe, literais e operadores
4. Tipos de dados
5. Variáveis, escopo e inicialização
6. Controle de fluxo
7. Orientação a objetos
8. Exceções e tratamento de erros
9. Coleções e estruturas de dados
10. Programação funcional, lambdas e Streams
11. Datas e horas (java.time)
12. Entrada e saída (I/O e NIO)
13. Concorrência e threads
14. Anotações e reflexão
15. Módulos (JPMS)
16. JVM, memória e desempenho
17. Testes automatizados
18. Ferramentas, compilação e build
19. Boas práticas, padrões e armadilhas
20. Palavras-chave e termos da linguagem
21. Glossário
22. Erros comuns de compilação e execução
23. Cheat sheet

---

## 1. Visão geral da linguagem e da plataforma

### 1.1 O que é Java

Java é uma linguagem de programação **orientada a objetos**, de **tipagem estática** e
**fortemente tipada**, criada na Sun Microsystems (hoje mantida pela Oracle, com a
participação do ecossistema aberto via OpenJDK). Características centrais:

- **Portável**: o código compila para *bytecode*, executado por uma JVM em qualquer
  sistema operacional que tenha uma implementação da plataforma.
- **Gerenciada**: a memória de objetos é liberada automaticamente pelo *garbage
  collector*; não há `free` manual.
- **Orientada a objetos** (com suporte a programação funcional desde o Java 8).
- **Multi-thread** desde o início, com concorrência modernizada por virtual threads.
- **Verbosidade controlável**: recursos modernos (`var`, `record`, `sealed`, switch
  expressions) reduzem o código repetitivo sem abrir mão da segurança de tipos.

### 1.2 Plataforma e execução: JDK, JRE, JVM e bytecode

| Componente | O que é | Contém |
|---|---|---|
| **JVM** | Máquina virtual que executa bytecode | Interpretador, JIT, garbage collector |
| **JRE** | Ambiente de execução | JVM + bibliotecas padrão |
| **JDK** | Kit de desenvolvimento | JRE + `javac`, `jar`, `javadoc`, `jshell`, `jcmd`... |

Fluxo de execução:

```text
Fonte .java  --javac-->  Bytecode .class  --JVM-->  Execução
```

O bytecode é lido pela JVM, aquecido pelo **JIT** (compilação just-in-time) e executado
com otimizações. Isso explica por que benchmarks Java precisam de aquecimento e por que
o mesmo `.class` roda em Windows, Linux e macOS sem recompilar.

Onde encontrar:

- `javac --version` e `java --version` mostram a versão do JDK.
- Desde o Java 11, o JDK não exige um JRE separado para rodar ferramentas.

### 1.3 Ecossistema e ferramentas

| Área | Ferramentas comuns |
|---|---|
| Build | Maven, Gradle |
| Testes | JUnit 5, AssertJ, Mockito, Testcontainers |
| Web | Spring Boot, Quarkus, Micronaut, Jakarta EE |
| Banco | JDBC, JPA/Hibernate, Flyway/Liquibase |
| Log | SLF4J + Logback/Log4j2 |
| Qualidade | Checkstyle, SpotBugs, PMD, Error Prone, SonarQube |
| Profiling | JFR, JProfiler, YourKit, VisualVM, async-profiler |

### 1.4 Linha do tempo das versões

| Versão | Ano | Destaques |
|---|---|---|
| 1.0 | 1996 | Primeira versão pública |
| 1.2 | 1998 | Collections, Swing |
| 5 | 2004 | Generics, anotações, enum, autoboxing, varargs, for-each |
| 7 | 2011 | `try`-with-resources, `String` no `switch`, diamond, NIO.2 |
| 8 | 2014 | Lambdas, Streams, `Optional`, `java.time`, métodos `default` |
| 9 | 2017 | Módulos (JPMS), `jshell`, `List.of` |
| 11 | 2018 | LTS: `var` em lambdas, novo `HttpClient`, novos métodos de `String` |
| 14 | 2020 | Switch expressions estáveis, `record` (preview) |
| 15 | 2020 | Text blocks estáveis |
| 16 | 2021 | `record` estável, pattern matching para `instanceof` |
| 17 | 2021 | LTS: `sealed`, `permits`, records |
| 21 | 2023 | LTS: virtual threads, pattern matching em `switch`, record patterns, sequenced collections |
| 25 | 2025 | LTS: import de módulos, arquivos-fonte compactos, scoped values |

> Desde o Java 10 há releases a cada seis meses (março e setembro) e uma versão **LTS**
> a cada dois anos. Para produção, use a LTS mais recente compatível com suas bibliotecas.

### 1.5 Convenções e estilo

- **Pacotes**: minúsculas, domínio invertido (`com.noturno.docs.api`).
- **Classes, interfaces, records, enums**: `PascalCase` (`MinhaClasse`).
- **Métodos e variáveis**: `camelCase` (`calcularTotal`).
- **Constantes**: `UPPER_SNAKE_CASE` (`MAX_RETRIES`).
- **Parâmetros de tipo**: letra maiúscula (`T`, `E`, `K`, `V`).
- **Indentação**: 4 espaços (padrão); chaves na mesma linha.
- **Arquivos**: uma classe pública por arquivo, nome do arquivo igual ao da classe pública.

---

## 2. Estrutura de um programa Java

### 2.1 Hello World

```java
package com.exemplo;

public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Olá, mundo!");
    }
}
```

Desde o Java 25, arquivos-fonte compactos permitem algo como:

```java
void main() {
    System.out.println("Olá, mundo!");
}
```

### 2.2 Pacotes e imports

```java
package com.noturno.editor;          // declaração do pacote (primeira linha)

import java.util.List;               // import explícito
import java.util.*;                  // wildcard (evite em código de produção)
import static java.lang.Math.max;    // import estático
```

- `package` deve ser a primeira instrução (comentários são permitidos antes).
- Um pacote corresponde a uma pasta no classpath.
- `import` não carrega código em tempo de execução; é só apelido de nomes.
- `java.lang` é importado automaticamente (`String`, `System`, `Math`...).

### 2.3 Classes, arquivos e tipos públicos

Um arquivo `.java` pode conter várias classes, mas **no máximo uma classe pública**
(e o nome do arquivo deve ser igual ao dela). Classes não públicas podem ter qualquer
nome e servir como apoio do mesmo pacote.

### 2.4 O método main

```java
public static void main(String[] args) { }
```

- `public`: chamável de fora.
- `static`: executado sem instanciar a classe.
- `void`: não retorna valor.
- `String[] args`: argumentos da linha de comando.

A partir do Java 21 é possível iniciar programas com métodos `main` de instância em
classes simples (JEP 445/463/477/512, estabilizado no 25), mas o formato tradicional
continua válido.

### 2.5 Compilar e executar

```bash
javac -d out src/com/exemplo/HelloWorld.java
java -cp out com.exemplo.HelloWorld
```

- `-d out` define a pasta de saída (espelhando os pacotes).
- `-cp` (classpath) indica onde a JVM procura as classes.
- Com Maven: `mvn compile`, `mvn exec:java`. Com Gradle: `gradle run`.

---

## 3. Sintaxe, literais e operadores

### 3.1 Identificadores

Nomes de variáveis, métodos, classes e pacotes. Regras:

- Podem começar com letra, `_` ou `$`; depois aceitam também dígitos.
- Diferenciam maiúsculas de minúsculas (`total` ≠ `Total`).
- Não podem ser palavras-chave nem literais reservados (`true`, `false`, `null`).
- Suportam letras Unicode; evite acentos e `$` em nomes comuns.

```java
int contador = 0;
String nomeCompleto = "Ana";   // convenção camelCase
```

### 3.2 Comentários

```java
// comentário de linha

/*
 * comentário de bloco
 */

/**
 * Javadoc: documenta tipos e membros e aparece no HTML gerado por `javadoc`.
 * @param nome nome da pessoa
 * @return saudação
 */
public String saudar(String nome) { return "Olá, " + nome; }
```

### 3.3 Literais

| Tipo | Exemplos |
|---|---|
| `int` | `42`, `0x2A`, `0b101010`, `0_52` (octal: `052`) |
| `long` | `42L`, `9_000_000_000L` |
| `double` | `3.14`, `1e-9`, `2d` |
| `float` | `3.14f`, `1e3F` |
| `char` | `'a'`, `'\n'`, `'\u00e9'` |
| `boolean` | `true`, `false` |
| `String` | `"texto"`, `"linha 1\nlinha 2"` |
| `null` | `null` (ausência de referência) |

Sequências de escape: `\n` nova linha, `\t` tabulação, `\r` retorno, `\\` barra,
`\"` aspas duplas, `\'` aspas simples, `\uXXXX` caractere Unicode.

Text blocks (Java 15+):

```java
String sql = """
    SELECT id, nome
    FROM cliente
    WHERE ativo = true
    """;
```

### 3.4 Operadores

| Categoria | Operadores |
|---|---|
| Aritméticos | `+ - * / %` |
| Atribuição | `= += -= *= /= %= &= |= ^= <<= >>= >>>=` |
| Incremento/decremento | `++ --` (prefixo e sufixo) |
| Relacionais | `== != < > <= >= instanceof` |
| Lógicos | `&& \|\| !` |
| Bit a bit | `& \| ^ ~` |
| Deslocamento | `<< >> >>>` |
| Ternário | `condição ? a : b` |
| Referência/acesso | `.` `[]` `()` `::` |

Precedência (da maior para a menor):

```text
[] () . ::  ++ -- (pós-fixo)
++ -- + - ~ ! (unário)  (cast)
* / %
+ -
<< >> >>>
< > <= >= instanceof
== !=
&
^
|
&&
||
? :
= += -= *= /= %= &= ^= |= <<= >>= >>>=
```

Regras importantes:

- Divisão inteira trunca: `7 / 2 == 3`; `%` pode ser negativo: `-7 % 2 == -1`.
- `&&` e `||` fazem curto-circuito; `&`/`|` com booleanos avaliam os dois lados.
- `+` concatena quando um dos operandos é `String`.
- `==` compara **referências** para objetos; use `equals` para conteúdo.
- `>>>` desloca preenchendo com zero; `>>` preserva o sinal.
- `a += b` equivale a `a = (TipoA)(a + b)`, com cast implícito.

### 3.5 Conversões, promoção e casts

```java
int i = 'A';          // widening: char -> int (65)
long l = i;           // widening: int -> long
double d = l;         // widening: long -> double

double pi = 3.14;
int n = (int) pi;     // narrowing explícito: 3 (trunca)
```

- **Widening** (ampliação) é implícito: `byte → short → int → long → float → double`.
- **Narrowing** (redução) exige cast e pode perder dados.
- Em expressões aritméticas, `byte`, `short` e `char` são promovidos a `int`.
- Misturar `long` com `double` promove para `double` (possível perda de precisão em `long` grandes).

### 3.6 Statements e expressões

```java
int x = 10;          // declaração
x++;                 // expressão-statement
if (x > 10) {       // controle
    System.out.println("maior");
}
```

Toda instrução simples termina em `;`. Blocos `{ }` agrupam instruções e criam escopo.

---

## 4. Tipos de dados

Java tem **tipos primitivos** (valores) e **tipos de referência** (objetos e arrays).

### 4.1 Tipos primitivos

| Tipo | Tamanho | Faixa / valores | Padrão | Wrapper |
|---|---|---|---|---|
| `boolean` | não especificado | `true`, `false` | `false` | `Boolean` |
| `byte` | 8 bits | -128 a 127 | `0` | `Byte` |
| `short` | 16 bits | -32.768 a 32.767 | `0` | `Short` |
| `char` | 16 bits | `'\u0000'` a `'\uffff'` | `'\u0000'` | `Character` |
| `int` | 32 bits | -2.147.483.648 a 2.147.483.647 | `0` | `Integer` |
| `long` | 64 bits | aprox. ±9,22 × 10^18 | `0L` | `Long` |
| `float` | 32 bits IEEE 754 | aprox. ±3,4 × 10^38 | `0.0f` | `Float` |
| `double` | 64 bits IEEE 754 | aprox. ±1,8 × 10^308 | `0.0d` | `Double` |

> Os valores padrão valem para **campos**; variáveis locais precisam ser inicializadas
> antes do uso, senão o compilador reclama de "variable might not have been initialized".

A descrição detalhada de cada palavra (`boolean`, `int`, `char`...) está no
[capítulo 20](#20-palavras-chave-e-termos-da-linguagem).

### 4.2 Tipos de referência

Guardam a **referência** (endereço) de um objeto no heap: instâncias de classes,
interfaces, arrays, enums, records, `String` e `null`.

```java
String a = "java";
String b = new String("java");
System.out.println(a == b);      // false: referências diferentes
System.out.println(a.equals(b)); // true: mesmo conteúdo
```

### 4.3 Wrappers e autoboxing

Cada primitivo tem uma classe wrapper em `java.lang` (`Integer`, `Long`, `Double`,
`Boolean`, `Character`...). O compilador converte automaticamente (**autoboxing** e
**unboxing**):

```java
Integer boxed = 10;      // autoboxing
int value = boxed;       // unboxing
```

Armadilhas:

```java
Integer a = 127, b = 127;
System.out.println(a == b);   // true (cache -128..127)

Integer c = 128, d = 128;
System.out.println(c == d);   // false! compare com equals()

Integer nulo = null;
int x = nulo;                // NullPointerException no unboxing
```

Wrappers são úteis em generics (`List<Integer>`), `Optional` e APIs que recebem objetos.
Em laços numéricos, prefira primitivos.

### 4.4 String

`String` é **imutável**: métodos como `replace` e `substring` retornam novas strings.
Literais são reaproveitados do *string pool*.

| Método | Descrição |
|---|---|
| `length()` | tamanho em caracteres UTF-16 |
| `charAt(i)` | caractere na posição |
| `substring(a, b)` | trecho `[a, b)` |
| `indexOf(s)` / `lastIndexOf(s)` | posição da substring |
| `contains(s)`, `startsWith(s)`, `endsWith(s)` | busca |
| `equals(o)`, `equalsIgnoreCase(s)` | comparação de conteúdo |
| `compareTo(s)` | ordem lexicográfica |
| `replace(a, b)` | troca todas as ocorrências |
| `split(regex)` | divide por expressão regular |
| `strip()`, `trim()` | remove espaços nas pontas (`strip` entende Unicode) |
| `isBlank()` | vazio ou só espaços |
| `repeat(n)` | repete |
| `lines()` | stream de linhas |
| `join(delim, itens...)` | junta pedaços |
| `format(fmt, args)` | formata (`%s`, `%d`, `%.2f`) |
| `formatted(args)` | instância de `format` |
| `toCharArray()`, `chars()` | acesso a caracteres |
| `transform(f)` | aplica uma função |
| `indent(n)` | ajusta indentação |

```java
String nome = "  Ana Maria  ";
String limpo = nome.strip();
System.out.println(limpo.toUpperCase()); // ANA MARIA
System.out.println(String.join(", ", "a", "b", "c")); // a, b, c
```

Para concatenar em laços, use `StringBuilder`; `+` dentro de um `for` cria objetos demais.

### 4.5 StringBuilder e StringBuffer

Strings mutáveis. `StringBuilder` não é sincronizado (mais rápido); `StringBuffer` é
sincronizado (legado, raramente necessário).

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++) {
    sb.append(i).append(';');
}
String resultado = sb.toString(); // "0;1;2;3;4;"
```

Métodos comuns: `append`, `insert`, `delete`, `deleteCharAt`, `replace`, `reverse`,
`length`, `charAt`, `setCharAt`, `toString`.

### 4.6 Arrays

Coleções de tamanho fixo do mesmo tipo.

```java
int[] numeros = new int[5];            // [0,0,0,0,0]
int[] primos = {2, 3, 5, 7};           // inicialização literal
String[] nomes = new String[] {"Ana", "Bia"};

for (int n : primos) System.out.println(n);
System.out.println(primos.length);    // 4
```

- Índices vão de `0` a `length - 1`; fora disso: `ArrayIndexOutOfBoundsException`.
- Arrays multidimensionais são "arrays de arrays": `int[][] matriz = new int[3][4];`.
- `Arrays` (java.util) oferece `sort`, `toString`, `deepToString`, `equals`, `copyOf`,
  `fill`, `stream`, `asList`.

```java
import java.util.Arrays;
int[] a = {3, 1, 2};
Arrays.sort(a);
System.out.println(Arrays.toString(a)); // [1, 2, 3]
```

Covariância de arrays é uma armadilha: `Object[] o = new String[1]; o[0] = 1;` compila,
mas lança `ArrayStoreException` em execução.

### 4.7 Enums

Tipos com um conjunto fixo de constantes.

```java
public enum Status {
    ATIVO("Ativo"),
    INATIVO("Inativo");

    private final String rotulo;

    Status(String rotulo) { this.rotulo = rotulo; }

    public String getRotulo() { return rotulo; }
}

Status s = Status.ATIVO;
switch (s) {
    case ATIVO -> System.out.println("Em uso");
    default -> System.out.println("Parado");
}
```

- `values()`, `valueOf(String)`, `name()`, `ordinal()`.
- `ordinal()` depende da ordem de declaração: não persista nem use em regras de negócio.
- Enums podem ter campos, construtores (sempre privados), métodos e implementar interfaces.
- `EnumSet`/`EnumMap` são as coleções mais eficientes para enums.

### 4.8 Records

Classes imutáveis de dados. O compilador gera construtor, acessores, `equals`,
`hashCode` e `toString`.

```java
public record Ponto(int x, int y) {
    public Ponto {                    // construtor compacto
        if (x < 0 || y < 0) throw new IllegalArgumentException("coordenadas inválidas");
    }
    public double distancia() { return Math.hypot(x, y); }
}

Ponto p = new Ponto(3, 4);
System.out.println(p.x() + ", " + p.y() + " -> " + p.distancia());
```

Características:

- Componentes são `private final`; acessores usam o nome do componente (`p.x()`).
- Imutabilidade **superficial**: se um componente for uma lista, a lista ainda é mutável.
- Pode implementar interfaces, ter métodos, campos estáticos e construtores extras.
- Não pode estender outra classe (já estende `Record`).
- Ótimos para DTOs, resultados de funções, chaves compostas e pattern matching.

### 4.9 Generics

Permitem tipos parametrizados com segurança em tempo de compilação.

```java
public class Caixa<T> {
    private T valor;
    public Caixa(T valor) { this.valor = valor; }
    public T get() { return valor; }
}

Caixa<String> c = new Caixa<>("texto");
String s = c.get();          // sem cast
```

- **Erasure**: o tipo genérico é apagado em tempo de execução; não existe `new T()`
  nem `instanceof List<String>`.
- Não aceitam primitivos: use wrappers (`List<Integer>`).
- Genéricos são **invariantes**: `List<Integer>` não é `List<Number>`.

Wildcards:

```java
void somar(List<? extends Number> origem) { }  // lê (produtor)
void adicionar(List<? super Integer> destino) { destino.add(1); } // escreve (consumidor)
```

Regra **PECS**: *Producer Extends, Consumer Super*.

Métodos genéricos:

```java
static <T extends Comparable<T>> T maior(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

### 4.10 var (inferência local)

Desde o Java 10:

```java
var nomes = new ArrayList<String>();   // ArrayList<String>
var total = 10;                        // int
```

- Só para variáveis locais (inclusive em `for`/`try`-with-resources).
- Precisa de inicializador; não vale para campos, parâmetros ou retorno.
- Continua tipagem estática: `var x = 1; x = "a";` não compila.
- Use nomes descritivos: `var cliente = repo.buscar(id);` é melhor que `var c = ...`.

### 4.11 null e Optional

`null` significa "nenhuma referência". Qualquer acesso a objeto nulo lança
`NullPointerException`.

Defesas comuns:

```java
if (nome != null && !nome.isEmpty()) { ... }
Objects.requireNonNull(param, "param obrigatório");
```

`Optional<T>` (java.util) expressa "pode não haver valor" no **retorno**:

```java
Optional<Cliente> buscar(String id) {
    Cliente c = banco.procurar(id);
    return Optional.ofNullable(c);
}

String nome = buscar("42")
        .map(Cliente::getNome)
        .filter(n -> !n.isBlank())
        .orElse("desconhecido");

buscar("42").ifPresent(c -> System.out.println(c.getNome()));
String n = buscar("42").orElseThrow(() -> new IllegalStateException("não encontrado"));
```

- Prefira `orElseGet(supplier)` a `orElse(valor)` quando o valor é caro de criar.
- Não use `Optional` em campos, parâmetros ou coleções; use em retornos.
- `Optional.of(null)` lança NPE; use `ofNullable`.
- `isPresent()` + `get()` costuma indicar que `map`/`orElse` resolveria melhor.

---

## 5. Variáveis, escopo e inicialização

### 5.1 Declaração e inicialização

```java
int a;           // declaração
a = 10;          // atribuição (obrigatória antes do uso, se local)
int b = 20;      // declaração + inicialização
int x = 1, y = 2;
```

### 5.2 Escopo

- **Bloco**: variável declarada em `{ }` vale até o fim do bloco.
- **Método**: parâmetros valem no método inteiro.
- **Classe**: campos valem em toda a instância (ou classe, se `static`).
- **Pacote**: classes sem modificador de acesso são visíveis no pacote.

```java
for (int i = 0; i < 3; i++) { int dobro = i * 2; }
// i e dobro não existem aqui
```

### 5.3 Campos de instância e estáticos

```java
public class Contador {
    private static int total;   // um por classe
    private int id;             // um por objeto

    public Contador() { id = ++total; }
}
```

Campos estáticos pertencem à classe e são compartilhados entre instâncias; use com
cuidado em ambientes com múltiplas threads.

### 5.4 final e constantes

`final` impede reatribuição:

```java
final int MAX = 10;        // constante (convenção UPPER_CASE)
final List<String> nomes = new ArrayList<>();
nomes.add("Ana");          // permitido: a referência é final, o conteúdo não
// nomes = outroLista;    // erro: reatribuição
```

`static final` com valor literal é uma constante de compilação (pode ser inlined).
Objetos `final` não são imutáveis; use cópias defensivas/coleções imutáveis quando precisar.

### 5.5 Shadowing (sombreamento)

Uma variável interna pode esconder outra de escopo maior:

```java
public class Exemplo {
    private String nome = "campo";

    void metodo(String nome) {           // parâmetro esconde o campo
        System.out.println(nome);        // parâmetro
        System.out.println(this.nome);   // campo
    }
}
```

Evite sombrear: prejudica a leitura e causa bugs sutis.

### 5.6 Ordem de inicialização

1. Campos estáticos e blocos `static` (na ordem em que aparecem, ao carregar a classe).
2. Campos de instância e blocos de instância (na ordem, antes do construtor).
3. Corpo do construtor.

```java
class Ordem {
    static { System.out.println("1 static"); }
    { System.out.println("2 instância"); }
    Ordem() { System.out.println("3 construtor"); }
}
```

### 5.7 Passagem de parâmetros

Java passa **sempre por valor**:

- Primitivos: cópia do valor.
- Objetos: cópia da referência; o objeto apontado pode ser modificado, mas reatribuir
  o parâmetro não afeta o chamador.

```java
void alterar(int n, List<String> lista) {
    n = 99;              // não afeta quem chamou
    lista.add("x");      // afeta o mesmo objeto
    lista = new ArrayList<>(); // não afeta quem chamou
}
```

---

## 6. Controle de fluxo

### 6.1 if / else

```java
if (nota >= 7) {
    System.out.println("Aprovado");
} else if (nota >= 5) {
    System.out.println("Recuperação");
} else {
    System.out.println("Reprovado");
}
```

A condição precisa ser `boolean` (Java não trata números como verdadeiros). Evite
omitar chaves em blocos com mais de uma linha.

### 6.2 switch tradicional

```java
switch (dia) {
    case 1:
    case 7:
        System.out.println("Fim de semana");
        break;
    case 2:
        System.out.println("Segunda");
        break;
    default:
        System.out.println("Outro dia");
}
```

- Sem `break`, ocorre **fall-through** (executa os próximos casos).
- Funciona com `byte`, `short`, `char`, `int`, enums, `String` (Java 7+) e wrappers.
- Não aceita `long`, `float`, `double` ou `boolean`.

### 6.3 switch arrow e switch expression

```java
String tipo = switch (dia) {
    case 1, 7 -> "Fim de semana";
    case 2 -> "Segunda";
    default -> {
        String s = "Dia " + dia;    // bloco com múltiplas instruções
        yield s;                    // yield devolve o valor
    }
};
```

- `case X ->` não sofre fall-through e não precisa de `break`.
- `switch` como expressão precisa ser exaustivo (cobrir todos os valores ou ter `default`).
- Em enums, cobrir todas as constantes dispensa `default` e o compilador avisa se um
  novo valor for adicionado.

### 6.4 Pattern matching em switch (Java 21)

```java
static String descrever(Object o) {
    return switch (o) {
        case null -> "nulo";
        case Integer i when i > 100 -> "inteiro grande: " + i;
        case Integer i -> "inteiro: " + i;
        case String s when s.isBlank() -> "texto vazio";
        case String s -> "texto: " + s;
        case int[] a -> "array de int com " + a.length + " itens";
        case Ponto(int x, int y) -> "ponto (" + x + ", " + y + ")";
        default -> "outro: " + o.getClass().getSimpleName();
    };
}
```

- `when` adiciona uma guarda à condição.
- `case null` deve vir antes dos padrões (sem ele, `null` lança NPE).
- Record patterns permitem desestruturar records.
- A ordem importa: padrões mais específicos primeiro; o compilador acusa casos inalcançáveis.

### 6.5 while

```java
int i = 0;
while (i < 3) {
    System.out.println(i);
    i++;
}
```

Testa a condição **antes** de cada iteração; pode executar zero vezes.

### 6.6 do-while

```java
int n;
do {
    n = ler();
} while (n < 0);
```

Executa o corpo pelo menos uma vez e só então testa.

### 6.7 for

```java
for (int i = 0; i < 10; i++) { }
for (int i = 10, j = 0; i > j; i--, j++) { }
for (;;) { break; }   // laço infinito com saída explícita
```

Partes: inicialização; condição; atualização. Todas opcionais.

### 6.8 for-each

```java
for (String nome : nomes) System.out.println(nome);
```

- Mais legível, sem índice.
- Não permite remover elementos da coleção durante a iteração
  (`ConcurrentModificationException`); use `Iterator.remove()` ou `removeIf`.
- Em arrays e `Iterable`; a variável é uma cópia da referência/valor.

### 6.9 break e continue

```java
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue;   // salta pares
    if (i > 7) break;           // encerra o laço
}

externo:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) break externo;   // sai dos dois laços
    }
}
```

### 6.10 return

Encerra o método. Em métodos `void`, `return;`; em outros, `return valor;`.
Em blocos `finally`, um `return` pode engolir exceções: evite.

### 6.11 try, catch e finally

```java
try (BufferedReader r = Files.newBufferedReader(path)) {
    return r.readLine();
} catch (IOException e) {
    throw new UncheckedIOException(e);
} finally {
    System.out.println("sempre executa");
}
```

`finally` roda mesmo com `return` ou exceção (exceto `System.exit`). Detalhes no
capítulo 8.

---

## 7. Orientação a objetos

### 7.1 Classes e objetos

Classe é o molde; objeto é a instância.

```java
public class Pessoa {
    private String nome;
    private int idade;

    public Pessoa(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }

    public String getNome() { return nome; }
    public int getIdade() { return idade; }

    public void aniversario() { idade++; }
}

Pessoa p = new Pessoa("Ana", 30);
p.aniversario();
```

`new` aloca no heap, chama o construtor e devolve a referência.

### 7.2 Campos, métodos e construtores

- **Campo**: variável da classe (instância) ou `static` (classe).
- **Método**: comportamento; assinatura = nome + tipos dos parâmetros.
- **Construtor**: mesmo nome da classe, sem tipo de retorno, inicializa o objeto.

Construtores podem encadear:

```java
public Pessoa() { this("Sem nome", 0); }
public Pessoa(String nome) { this(nome, 0); }
```

Se nenhum construtor for declarado, o compilador gera o padrão (sem argumentos).
Se um construtor for declarado, o padrão deixa de existir.

### 7.3 this e super

- `this`: referência à instância atual; também chama outro construtor (`this(...)`).
- `super`: referência à superclasse; `super.metodo()` e `super(...)` (construtor).

`super(...)` deve ser a primeira instrução do construtor.

### 7.4 Modificadores de acesso

| Modificador | Classe | Pacote | Subclasse | Todos |
|---|---|---|---|---|
| `public` | sim | sim | sim | sim |
| `protected` | sim | sim | sim | não |
| (padrão/package) | sim | sim | não | não |
| `private` | sim | não | não | não |

Na prática: campos `private`, métodos da API `public`, detalhes internos `private` ou
package-private, membros pensados para extensão `protected`.

### 7.5 Herança

```java
public class Animal {
    protected final String nome;
    public Animal(String nome) { this.nome = nome; }
    public void emitirSom() { System.out.println("som genérico"); }
}

public class Cachorro extends Animal {
    public Cachorro(String nome) { super(nome); }
    @Override public void emitirSom() { System.out.println("latido"); }
}
```

Java tem herança **simples** de classe (uma superclasse), mas múltiplas interfaces.
Toda classe herda de `Object` implicitamente.

### 7.6 Polimorfismo

A referência decide o que é acessível; o objeto decide qual implementação executa.

```java
Animal a = new Cachorro("Rex");   // tipo declarado Animal, objeto Cachorro
a.emitirSom();                   // late (polimorfismo)
// a.latir();                    // não compila: não existe em Animal
```

### 7.7 Sobrescrita (override) e sobrecarga (overload)

| | Sobrescrita | Sobrecarga |
|---|---|---|
| Onde | Subclasse | Mesma classe (ou hierarquia) |
| Assinatura | Igual (nome + parâmetros) | Nome igual, parâmetros diferentes |
| Retorno | Covariante permitido | Pode variar |
| Ligação | Dinâmica (execução) | Estática (compilação) |

```java
class Calculadora {
    int soma(int a, int b) { return a + b; }
    double soma(double a, double b) { return a + b; }   // sobrecarga
}
```

Regras da sobrescrita: não pode reduzir visibilidade, não pode lançar exceções
checadas mais amplas, use `@Override` para o compilador validar.

### 7.8 Classes abstratas

Não podem ser instanciadas e podem ter métodos abstratos (sem corpo) e concretos.

```java
public abstract class Forma {
    public abstract double area();
    public String descricao() { return "Área: " + area(); }
}

public class Circulo extends Forma {
    private final double r;
    public Circulo(double r) { this.r = r; }
    @Override public double area() { return Math.PI * r * r; }
}
```

Use quando subclasses compartilham estado ou implementação; para contrato puro,
prefira interface.

### 7.9 Interfaces

Contrato que classes implementam. Desde o Java 8 aceitam métodos `default` e
`static`; desde o 9, métodos `private`.

```java
public interface Repositorio<T> {
    void salvar(T item);
    T buscar(long id);

    default boolean existe(long id) { return buscar(id) != null; }
    static int versao() { return 1; }
}

public class UsuarioRepo implements Repositorio<Usuario> {
    @Override public void salvar(Usuario u) { }
    @Override public Usuario buscar(long id) { return null; }
}
```

- Uma classe pode implementar várias interfaces.
- Interfaces podem estender várias interfaces.
- Campos em interfaces são implicitamente `public static final`.
- Resolva conflitos de `default` sobrescrevendo o método ou usando `Interface.super.metodo()`.

### 7.10 Classes seladas (sealed, permits, non-sealed)

Restringem quem pode estender ou implementar:

```java
public sealed interface Forma permits Circulo, Quadrado, Outra { }

public final class Circulo implements Forma { }
public non-sealed class Outra implements Forma { }   // aberta de novo
```

- Subclasses diretas devem ser `final`, `sealed` ou `non-sealed`.
- `permits` é opcional quando as subclasses estão no mesmo arquivo.
- Combina com pattern matching para hierarquias fechadas e exaustivas.

### 7.11 Classes internas, aninhadas e anônimas

```java
public class Externa {
    private int x = 10;

    class Interna { int ler() { return x; } }          // interna (precisa de instância)
    static class Aninhada { }                           // estática
    void metodo() {
        class Local { }                                 // local ao método
        Runnable r = new Runnable() {                   // anônima
            @Override public void run() { System.out.println(x); }
        };
    }
}
```

Internas não estáticas guardam referência implícita à externa (cuidado com vazamentos).
Lambdas substituem a maioria das classes anônimas funcionais.

### 7.12 Object: equals, hashCode e toString

```java
public final class Produto {
    private final String sku;
    private final int precoCentavos;

    // construtor...

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Produto p)) return false;   // pattern matching (Java 16+)
        return precoCentavos == p.precoCentavos && Objects.equals(sku, p.sku);
    }

    @Override public int hashCode() { return Objects.hash(sku, precoCentavos); }

    @Override public String toString() {
        return "Produto{sku='" + sku + "', precoCentavos=" + precoCentavos + "}";
    }
}
```

Contrato:

- `equals` reflexivo, simétrico, transitivo, consistente; `x.equals(null) == false`.
- Se `a.equals(b)`, então `a.hashCode() == b.hashCode()`.
- `hashCode` consistente enquanto o objeto não muda e compatível com `equals`.
- Quebrar o contrato corrompe `HashMap`, `HashSet` e afins.

### 7.13 Composição x herança

Prefira **composição** ("tem um") quando possível; use herança ("é um") apenas se a
relação for realmente de especialização e o supertipo for projetado para extensão.

```java
// composição
public class Pedido {
    private final List<Item> itens = new ArrayList<>();
}
```

### 7.14 Imutabilidade

Objeto imutável não muda após a construção: campos `private final`, sem setters,
cópias defensivas de coleções e datas, classe `final` (ou construtores controlados).

```java
public final class Intervalo {
    private final LocalDate inicio, fim;
    public Intervalo(LocalDate inicio, LocalDate fim) {
        this.inicio = Objects.requireNonNull(inicio);
        this.fim = Objects.requireNonNull(fim);
        if (fim.isBefore(inicio)) throw new IllegalArgumentException("intervalo invertido");
    }
    // apenas getters, sem setters
}
```

Vantagens: seguro para concorrência, mais fácil de testar, sem efeitos colaterais.

### 7.15 Padrões de projeto essenciais

| Padrão | Problema | Exemplo em Java |
|---|---|---|
| **Builder** | Construção complexa/opcional | `new PedidoBuilder().item(...).build()` |
| **Factory** | Esconder a escolha da implementação | `List.of()`, `Path.of()` |
| **Strategy** | Variar algoritmo em tempo de execução | `Comparator`, `interface Frete` |
| **Observer** | Notificar interessados | listeners, `PropertyChangeListener` |
| **Singleton** | Uma instância única | enum de um elemento |
| **Repository** | Isolar persistência | `UsuarioRepository` |
| **Decorator** | Adicionar comportamento sem herança | `BufferedReader(new FileReader(f))` |
| **Adapter** | Adaptar interfaces | `InputStreamReader` |

> Padrões são vocabulário, não receita: aplique quando o problema existir de fato
> (KISS/YAGNI antes).

---

## 8. Exceções e tratamento de erros

### 8.1 Hierarquia

```text
Throwable
├── Error                      (falhas graves da JVM; não trate na maioria dos casos)
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── AssertionError
└── Exception
    ├── RuntimeException       (unchecked)
    │   ├── NullPointerException
    │   ├── IllegalArgumentException
    │   ├── IllegalStateException
    │   ├── IndexOutOfBoundsException
    │   ├── ClassCastException
    │   └── ArithmeticException
    └── IOException ...        (checked)
```

### 8.2 Checked x unchecked

| | Checked | Unchecked |
|---|---|---|
| Herda de | `Exception` (menos `RuntimeException`) | `RuntimeException` / `Error` |
| O compilador exige? | Sim: `try`/`catch` ou `throws` | Não |
| Exemplos | `IOException`, `SQLException`, `ParseException` | `NullPointerException`, `IllegalArgumentException` |
| Uso típico | Falha recuperável/esperada de I/O e rede | Erro de programação ou contrato violado |

### 8.3 try, catch e finally

```java
try {
    int r = 10 / divisor;
    System.out.println(r);
} catch (ArithmeticException e) {
    System.err.println("Divisão por zero: " + e.getMessage());
} finally {
    System.out.println("fim");
}
```

- Vários `catch`, do mais específico para o mais genérico.
- `finally` executa mesmo com `return` (não use `return` dentro dele).
- Se o `try` lançou exceção, o `finally` ainda roda antes de propagar.

### 8.4 Multi-catch

```java
try { ... }
catch (IOException | SQLException e) {
    log.error("falha de recurso", e);
}
```

O tipo `e` é o ancestral comum; não é possível reatribuí-lo nem usá-lo como tipo concreto.

### 8.5 try-with-resources

Fecha automaticamente qualquer `AutoCloseable`, em ordem inversa da abertura:

```java
try (BufferedReader r = Files.newBufferedReader(path);
     BufferedWriter w = Files.newBufferedWriter(saida)) {
    String linha;
    while ((linha = r.readLine()) != null) w.write(linha);
} catch (IOException e) {
    throw new UncheckedIOException("falha ao processar arquivo", e);
}
```

A partir do Java 9, pode-se usar variáveis já declaradas e efetivamente finais:

```java
InputStream in = abrir();
try (in) { /* usa in */ }
```

### 8.6 throws

Declara que o método pode propagar uma exceção checada:

```java
public String lerArquivo(Path p) throws IOException {
    return Files.readString(p);
}
```

Quem chama precisa tratar ou propagar. Documente com Javadoc (`@throws`).

### 8.7 throw

```java
if (idade < 0) {
    throw new IllegalArgumentException("idade não pode ser negativa: " + idade);
}
throw new IllegalStateException("estado inválido");
```

Use `Objects.requireNonNull(x, "mensagem")` para validar parâmetros nulos.

### 8.8 Exceções personalizadas

```java
public class SaldoInsuficienteException extends RuntimeException {
    private final BigDecimal saldo;
    public SaldoInsuficienteException(BigDecimal saldo) {
        super("Saldo insuficiente: " + saldo);
        this.saldo = saldo;
    }
    public BigDecimal getSaldo() { return saldo; }
}
```

Escolha:

- **Checked** quando o chamador pode se recuperar (arquivo ausente, validação externa).
- **Unchecked** para violações de contrato e erros de programação.
- Preserve a causa: `throw new MinhaException("contexto", e)`.

### 8.9 Boas práticas e antipadrões

Faça:

- Trate onde há algo útil a fazer; caso contrário, propague com contexto.
- Sempre logue com a exceção completa (`log.error("msg", e)`), não só `e.getMessage()`.
- Feche recursos com try-with-resources.
- Valide argumentos cedo (fail fast).
- Mensagens explicam o quê e o valor problemático.

Evite:

- `catch (Exception e) { }` (engolir a exceção).
- Usar exceções para controle de fluxo normal.
- `e.printStackTrace()` em produção; use o logger.
- Capturar e relançar sem causa (`throw new RuntimeException(e.getMessage())`).
- `catch (Throwable)` sem motivo muito forte.
- Retornar `null` para "erro" quando uma exceção comunica melhor.

---

## 9. Coleções e estruturas de dados

### 9.1 Visão geral

```text
Iterable
└── Collection
    ├── List       (sequência, índice, duplicados)
    ├── Set        (sem duplicados)
    └── Queue/Deque (fila, pilha)
Map (não é Collection): pares chave → valor
```

Genéricas: `List<String>`, `Map<String, Integer>`. Use a **interface** no tipo da
variável e a implementação no `new`:

```java
List<String> nomes = new ArrayList<>();
Map<String, Integer> idades = new HashMap<>();
```

### 9.2 List

| Implementação | Estrutura | `get(i)` | Inserção no meio | Uso típico |
|---|---|---|---|---|
| `ArrayList` | array dinâmico | O(1) | O(n) | padrão para quase tudo |
| `LinkedList` | lista duplamente ligada | O(n) | O(1) com nó | fila/deque (prefira `ArrayDeque`) |
| `Vector` | array sincronizado | O(1) | O(n) | legado; evite |
| `CopyOnWriteArrayList` | copia a cada escrita | O(1) | O(n) | leitura concorrente intensa |

```java
List<String> lista = new ArrayList<>();
lista.add("Ana");
lista.add(1, "Bia");         // insere na posição 1
String s = lista.get(0);
lista.set(0, "Carla");       // substitui
lista.remove("Bia");        // remove por valor
lista.remove(0);            // remove por índice
int tam = lista.size();
boolean tem = lista.contains("Ana");
```

`Arrays.asList(...)` devolve lista de tamanho fixo (não aceita `add`/`remove`, mas
aceita `set`). `List.of(...)` (Java 9+) é imutável: nem `set` nem `null`.

### 9.3 Set

| Implementação | Ordem | Complexidade média | Notas |
|---|---|---|---|
| `HashSet` | nenhuma | O(1) | mais rápido; depende de `hashCode` |
| `LinkedHashSet` | inserção | O(1) | iteração previsível |
| `TreeSet` | ordenada (natural/comparator) | O(log n) | elementos comparáveis |
| `EnumSet` | declaração do enum | O(1) | bitmask eficiente para enums |
| `CopyOnWriteArraySet` | inserção | O(n) escrita | concorrente para leitura |

```java
Set<String> tags = new HashSet<>();
tags.add("java");
tags.add("java");          // ignorado
if (!tags.add("java")) System.out.println("já existia");
```

### 9.4 Map

| Implementação | Ordem | Complexidade média | Notas |
|---|---|---|---|
| `HashMap` | nenhuma | O(1) | padrão; chave pode ser `null` |
| `LinkedHashMap` | inserção (ou acesso) | O(1) | útil para LRU com `removeEldestEntry` |
| `TreeMap` | chave ordenada | O(log n) | `firstKey`, `headMap`, etc. |
| `EnumMap` | declaração do enum | O(1) | compacto para chaves enum |
| `ConcurrentHashMap` | nenhuma | O(1) | concorrente; **não aceita null** |
| `Hashtable` | nenhuma | O(1) | legado sincronizado; evite |

```java
Map<String, Integer> estoque = new HashMap<>();
estoque.put("caneta", 10);
estoque.merge("caneta", 5, Integer::sum);       // soma 5
estoque.computeIfAbsent("lápis", k -> 0);       // 0 se ausente
int qtd = estoque.getOrDefault("borracha", 0);
estoque.forEach((k, v) -> System.out.println(k + ": " + v));

for (Map.Entry<String, Integer> e : estoque.entrySet()) {
    System.out.println(e.getKey() + " = " + e.getValue());
}
```

> Chaves de `HashMap`/`HashSet` precisam de `equals` e `hashCode` corretos e **não devem
> mudar** enquanto estiverem na coleção.

### 9.5 Queue, Deque e PriorityQueue

```java
Queue<String> fila = new ArrayDeque<>();
fila.offer("a");      // enfileira
fila.offer("b");
String primeiro = fila.poll();  // "a" (null se vazia)
String topo = fila.peek();      // "b" (não remove)

Deque<String> pilha = new ArrayDeque<>();
pilha.push("x");
pilha.push("y");
System.out.println(pilha.pop()); // y (LIFO)

Queue<Integer> prioridade = new PriorityQueue<>();
prioridade.add(5); prioridade.add(1); prioridade.add(3);
System.out.println(prioridade.poll()); // 1 (menor primeiro)
```

| Método | Lança exceção | Retorna valor especial |
|---|---|---|
| Inserir | `add` | `offer` |
| Remover | `remove` | `poll` |
| Espiar | `element` | `peek` |

`ArrayDeque` é a escolha para fila/pilha (mais rápida que `LinkedList` e `Stack`).
`Stack` é legado e estende `Vector`.

### 9.6 Iterators

```java
Iterator<String> it = lista.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.isEmpty()) it.remove();   // único jeito seguro de remover durante a iteração
}
```

Remover direto da coleção durante `for-each` lança `ConcurrentModificationException`
(fail-fast). Alternativas: `removeIf`, `iterator.remove()`, streams com filtro.

### 9.7 Comparable e Comparator

```java
public record Produto(String nome, int preco) implements Comparable<Produto> {
    @Override public int compareTo(Produto o) { return Integer.compare(preco, o.preco); }
}

List<Produto> itens = new ArrayList<>(List.of(new Produto("b", 20), new Produto("a", 10)));
Collections.sort(itens);                                     // ordem natural
itens.sort(Comparator.comparing(Produto::nome));              // por nome
itens.sort(Comparator.comparingInt(Produto::preco).reversed()); // por preço desc
```

- `Comparable`: ordem natural, um critério por classe.
- `Comparator`: ordens externas, combinável com `thenComparing`.
- `compare` deve ser consistente com `equals` para não quebrar `TreeSet`/`TreeMap`.
- Cuidado com subtração (`a - b`) por overflow; use `Integer.compare`.

### 9.8 Coleções imutáveis e Sequenced Collections

```java
List<String> imutavel = List.of("a", "b");       // Java 9
Set<Integer> nums = Set.of(1, 2, 3);
Map<String, Integer> mapa = Map.of("a", 1, "b", 2);
List<String> copia = List.copyOf(outraLista);    // cópia imutável
List<String> somenteLeitura = Collections.unmodifiableList(lista); // visão, não cópia
```

`List.of`/`Set.of`/`Map.of` rejeitam `null` e duplicatas (no `Set`/`Map`). São ideais
para constantes e retornos defensivos.

Desde o Java 21, `SequencedCollection`/`SequencedMap` oferecem `getFirst()`,
`getLast()`, `reversed()` em `List`, `Deque`, `LinkedHashSet`, `LinkedHashMap` etc.

### 9.9 Coleções concorrentes

| Coleção | Uso |
|---|---|
| `ConcurrentHashMap` | mapa compartilhado entre threads |
| `CopyOnWriteArrayList` | muitas leituras, poucas escritas |
| `ConcurrentLinkedQueue` | fila sem bloqueio |
| `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`) | produtor/consumidor |
| `Collections.synchronizedMap(...)` | wrapper legado; iteração ainda exige bloco sincronizado |

Detalhes no capítulo 13.

### 9.10 Escolha rápida

| Necessidade | Escolha |
|---|---|
| Lista ordenada por índice | `ArrayList` |
| Sem duplicados, ordem irrelevante | `HashSet` |
| Sem duplicados, ordem de inserção | `LinkedHashSet` |
| Sem duplicados, ordenado | `TreeSet` |
| Chave → valor | `HashMap` |
| Chave → valor ordenado | `TreeMap` |
| Fila/pilha | `ArrayDeque` |
| Prioridade | `PriorityQueue` |
| Concorrência | `ConcurrentHashMap`, `BlockingQueue` |
| Imutável | `List.of`, `Map.copyOf` |

---

## 10. Programação funcional, lambdas e Streams

### 10.1 Lambdas

Uma função anônima que pode ser atribuída a uma interface funcional:

```java
Comparator<String> porTamanho = (a, b) -> Integer.compare(a.length(), b.length());
Runnable tarefa = () -> System.out.println("executando");
BiFunction<Integer, Integer, Integer> soma = (a, b) -> a + b;
```

Formas:

```java
(x) -> x * 2
x -> x * 2          // um parâmetro dispensa parênteses
(x, y) -> x + y
() -> 42           // sem parâmetros
x -> {             // bloco com return explícito
    int r = x * 2;
    return r;
}
```

Lambdas capturam variáveis locais **efetivamente finais** (`final` ou nunca
reatribuídas). Elas enxergam `this` da classe envolvente (diferente de classe anônima).

### 10.2 Interfaces funcionais

Uma interface com **exatamente um método abstrato** (podem existir `default`/`static`).
Anote com `@FunctionalInterface`.

| Interface | Método | Uso |
|---|---|---|
| `Function<T, R>` | `R apply(T)` | transformar |
| `BiFunction<T, U, R>` | `R apply(T, U)` | transformar com dois args |
| `UnaryOperator<T>` | `T apply(T)` | transformar mesmo tipo |
| `Predicate<T>` | `boolean test(T)` | filtrar |
| `BiPredicate<T, U>` | `boolean test(T, U)` | filtrar dois |
| `Consumer<T>` | `void accept(T)` | consumir |
| `Supplier<T>` | `T get()` | produzir sem args |
| `Runnable` | `void run()` | executar |
| `Callable<V>` | `V call()` | executar com retorno/exceção |
| `Comparator<T>` | `int compare(T, T)` | ordenar |
| `IntBinaryOperator` | `int applyAsInt(int, int)` | primitivos |

```java
Function<String, Integer> tamanho = String::length;
Predicate<String> vazio = String::isEmpty;
Consumer<String> imprimir = System.out::println;
Supplier<List<String>> listaVazia = ArrayList::new;
```

### 10.3 Referências de método

Atalhos para lambdas que apenas chamam um método:

| Forma | Exemplo |
|---|---|
| Método estático | `Integer::parseInt` |
| Método de instância (de um objeto) | `System.out::println` |
| Método de instância (do argumento) | `String::length` |
| Construtor | `ArrayList::new` |
| Construtor de array | `int[]::new` |

Equivalências:

```java
x -> System.out.println(x)   ≡   System.out::println
s -> s.length()              ≡   String::length
() -> new ArrayList<>()      ≡   ArrayList::new
```

### 10.4 Streams

Pipeline declarativo sobre uma fonte de dados. Streams **não armazenam dados**, são
lazy (nada executa antes de uma operação terminal), podem ser **consumidos uma única vez**.

```java
List<String> nomes = List.of("ana", "bia", "carla", "davi");

String resultado = nomes.stream()
        .filter(n -> n.length() > 3)       // intermediária (lazy)
        .map(String::toUpperCase)          // intermediária
        .sorted()                          // intermediária
        .collect(Collectors.joining(", ")); // terminal
// CARLA, DAVI
```

### 10.5 Operações intermediárias

| Operação | Efeito |
|---|---|
| `filter(pred)` | mantém quem satisfaz |
| `map(fn)` | transforma cada elemento |
| `flatMap(fn)` | transforma e "achata" streams |
| `distinct()` | remove duplicados (usa `equals`) |
| `sorted()` / `sorted(cmp)` | ordena |
| `limit(n)` / `skip(n)` | corta |
| `peek(action)` | observa (debug; não use para efeitos de negócio) |
| `takeWhile(pred)` / `dropWhile(pred)` | corta enquanto verdadeiro / descarta enquanto verdadeiro |
| `mapMulti` | alternativa eficiente ao `flatMap` |

### 10.6 Operações terminais

```java
long count = stream.count();
boolean tem = stream.anyMatch(s -> s.startsWith("a"));
boolean todos = stream.allMatch(s -> !s.isBlank());
Optional<String> primeiro = stream.findFirst();
int soma = Stream.of(1, 2, 3).reduce(0, Integer::sum);
List<String> lista = stream.toList();          // Java 16+: imutável
stream.forEach(System.out::println);
```

### 10.7 Collectors

```java
List<String> lista = stream.collect(Collectors.toList());
Set<String> conjunto = stream.collect(Collectors.toSet());

Map<Integer, List<String>> porTamanho =
        nomes.stream().collect(Collectors.groupingBy(String::length));

Map<Boolean, List<String>> particao =
        nomes.stream().collect(Collectors.partitioningBy(n -> n.length() > 3));

String csv = nomes.stream().collect(Collectors.joining("; ", "[", "]"));

long total = nomes.stream().collect(Collectors.counting());
int somaTamanhos = nomes.stream().collect(Collectors.summingInt(String::length));

Map<String, Long> frequencia = palavras.stream()
        .collect(Collectors.groupingBy(p -> p, Collectors.counting()));

// Java 12+: downstream + resultado composto
String resumo = nomes.stream().collect(
        Collectors.teeing(Collectors.counting(),
                          Collectors.joining(","),
                          (n, s) -> n + " itens: " + s));
```

### 10.8 Streams primitivos

Evitam boxing: `IntStream`, `LongStream`, `DoubleStream`.

```java
int soma = IntStream.rangeClosed(1, 100).sum();              // 5050
OptionalDouble media = IntStream.of(1, 2, 3).average();
IntStream.range(0, 10).filter(i -> i % 2 == 0).forEach(System.out::print);
List<Integer> boxed = IntStream.range(0, 5).boxed().collect(Collectors.toList());
```

### 10.9 Paralelismo

```java
long total = lista.parallelStream().mapToLong(this::processa).sum();
```

- Só compense com volume grande de trabalho e operações **sem estado**. 
- Usa o `ForkJoinPool.commonPool`; I/O bloqueante nele é prejudicial.
- Cuidado com operações não associativas e com efeitos colaterais.
- Virtual threads resolvem melhor concorrência de I/O; paralelismo de CPU é outro caso.

### 10.10 Cuidados com Streams

- Streams não são reutilizáveis (`IllegalStateException: stream has already been operated upon or closed`).
- Prefira `for` simples quando houver muita lógica, `break` ou índices.
- Não use `peek` para efeitos colaterais que o resultado depende.
- `Collectors.toMap` lança `IllegalStateException` em chaves duplicadas; passe função de merge.
- `findFirst` vs `findAny` (o segundo é mais rápido em paralelo).
- Ordem de operações importa para desempenho: filtre antes de ordenar.

```java
Map<String, Integer> mapa = nomes.stream()
        .collect(Collectors.toMap(n -> n, String::length, (a, b) -> a));
```

---

## 11. Datas e horas (java.time)

### 11.1 Tipos principais

| Tipo | Contém | Exemplo |
|---|---|---|
| `LocalDate` | data | `2026-12-21` |
| `LocalTime` | hora | `14:30:00` |
| `LocalDateTime` | data + hora | `2026-12-21T14:30` |
| `ZonedDateTime` | data + hora + fuso | `2026-12-21T14:30-03:00[America/Sao_Paulo]` |
| `OffsetDateTime` | data + hora + offset | `2026-12-21T14:30-03:00` |
| `Instant` | instante UTC (epoch) | `2026-12-21T17:30:00Z` |
| `Duration` | quantidade de tempo | `PT2H30M` |
| `Period` | anos/meses/dias | `P1Y2M3D` |
| `ZoneId` | fuso horário | `America/Sao_Paulo` |
| `DateTimeFormatter` | formatação/parsing | `dd/MM/yyyy` |

Todas as classes são **imutáveis**: métodos retornam novas instâncias.

### 11.2 Criação e parsing

```java
LocalDate hoje = LocalDate.now();
LocalDate data = LocalDate.of(2026, 12, 21);
LocalDate parseada = LocalDate.parse("2026-12-21");          // ISO por padrão
LocalDateTime agora = LocalDateTime.now();
Instant instante = Instant.now();
ZonedDateTime sp = ZonedDateTime.now(ZoneId.of("America/Sao_Paulo"));
```

### 11.3 Formatação

```java
DateTimeFormatter br = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm");
String texto = agora.format(br);
LocalDateTime lido = LocalDateTime.parse("21/12/2026 14:30", br);
```

`DateTimeFormatter` é imutável e **thread-safe** (ao contrário do antigo
`SimpleDateFormat`). Use `Locale` explícito quando o texto tiver meses por extenso.

### 11.4 Cálculos

```java
LocalDate daquiA10Dias = hoje.plusDays(10);
LocalDate mesPassado = hoje.minusMonths(1);
boolean antes = hoje.isBefore(daquiA10Dias);
long dias = ChronoUnit.DAYS.between(hoje, daquiA10Dias);   // 10
Duration duasHoras = Duration.ofHours(2);
LocalDate ajustado = hoje.withDayOfMonth(1);
```

### 11.5 Fusos e conversões

```java
ZonedDateTime emTokyo = sp.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));
LocalDate dataTokyo = emTokyo.toLocalDate();
Instant instante2 = sp.toInstant();
```

Regras:

- Persistência/banco: `Instant` (ou `OffsetDateTime`), em UTC.
- Apresentação: `ZonedDateTime` no fuso do usuário.
- `LocalDate` para "data do calendário" sem hora (aniversário, vencimento).
- Horário de verão: sempre converta com `ZoneId`, nunca some horas manualmente.

### 11.6 Legado

`java.util.Date`, `Calendar` e `SimpleDateFormat` são mutáveis e confusos. Converter:

```java
Date antigo = Date.from(instant);
Instant i = antigo.toInstant();
```

---

## 12. Entrada e saída (I/O e NIO)

### 12.1 java.io x java.nio

| | java.io | java.nio |
|---|---|---|
| Modelo | Streams (byte a byte) | Buffers, Channels, `Path`/`Files` |
| Bloqueante | Sim | Sim (mas mais flexível) |
| Uso moderno | classes antigas, Serializable | arquivos, redes, memória mapeada |

Desde o Java 7, prefira `java.nio.file.Files`/`Path` para arquivos.

### 12.2 Path e Files

```java
Path p = Path.of("dados", "clientes.csv");   // relativo
Path abs = p.toAbsolutePath().normalize();
boolean existe = Files.exists(p);
Files.createDirectories(p.getParent());
long tamanho = Files.size(p);
try (Stream<Path> lista = Files.list(p.getParent())) {
    lista.filter(x -> x.toString().endsWith(".csv")).forEach(System.out::println);
}
Files.copy(p, destino, StandardCopyOption.REPLACE_EXISTING);
Files.move(p, destino);
Files.deleteIfExists(p);
```

Cuidado com `normalize()` + validação ao juntar entrada do usuário em caminhos
(proteção contra `../`).

### 12.3 Ler e escrever texto

```java
Path arquivo = Path.of("notas.txt");

// Java 11+: utilitários diretos
String todo = Files.readString(arquivo);                       // UTF-8
List<String> linhas = Files.readAllLines(arquivo);
Files.writeString(arquivo, "Olá\n", StandardCharsets.UTF_8,
                  StandardOpenOption.CREATE, StandardOpenOption.APPEND);
Files.write(arquivo, linhas);

// leitura linha a linha (arquivos grandes)
try (BufferedReader r = Files.newBufferedReader(arquivo, StandardCharsets.UTF_8)) {
    String linha;
    while ((linha = r.readLine()) != null) processar(linha);
}

// escrita com buffer
try (BufferedWriter w = Files.newBufferedWriter(arquivo, StandardCharsets.UTF_8)) {
    w.write("linha 1");
    w.newLine();
}
```

Desde o Java 18, o charset padrão da JVM é **UTF-8** (JEP 400), mas seja explícito
ao ler/escrever arquivos que possam vir de outro ambiente.

### 12.4 Streams de bytes

```java
try (InputStream in = Files.newInputStream(origem);
     OutputStream out = Files.newOutputStream(destino)) {
    byte[] buffer = new byte[8192];
    int lidos;
    while ((lidos = in.read(buffer)) != -1) out.write(buffer, 0, lidos);
}
```

Para arquivos grandes, prefira `Files.copy(origem, destino)`. Para arquivos imensos
usar buffers; para números/objetos, `DataInputStream`/`ObjectInputStream`.

### 12.5 Serialização

`Serializable` converte objetos em bytes. É simples, mas frágil e insegura com dados
não confiáveis: prefira JSON, XML ou formatos explícitos em APIs novas.

```java
class Conta implements Serializable {
    private static final long serialVersionUID = 1L;
    private transient String senha;   // não serializa
}
```

Declare `serialVersionUID` para controlar compatibilidade entre versões da classe.

### 12.6 Boas práticas de I/O

- Sempre use try-with-resources.
- Defina o `Charset` explicitamente.
- Não carregue arquivos gigantes de uma vez (`readAllBytes`).
- Trate `IOException` com contexto e mensagem útil.
- Feche `Stream<Path>` retornados por `Files.list`/`walk` (eles abrem diretório).
- Em concorrência, I/O bloqueante pede virtual threads ou pools dedicados.

---

## 13. Concorrência e threads

### 13.1 Thread e Runnable

```java
Runnable tarefa = () -> System.out.println("rodando em " + Thread.currentThread().getName());
Thread t = new Thread(tarefa, "minha-thread");
t.start();          // inicia (nunca use run() diretamente)
t.join();           // espera terminar
```

Java 21+:

```java
Thread vt = Thread.ofVirtual().name("v-1").start(() -> { });
```

### 13.2 Ciclo de vida

`NEW → RUNNABLE ⇄ BLOCKED/WAITING/TIMED_WAITING → TERMINATED`

- `sleep(ms)`: pausa (lança `InterruptedException`).
- `join()`: espera outra thread terminar.
- `interrupt()`: sinaliza; código deve tratar/limpar o flag.
- `yield()`: dica ao escalonador.

### 13.3 Condição de corrida

```java
class Contador {
    private int valor;
    void incrementar() { valor++; }   // NÃO é atômico: leitura + soma + escrita
}
```

Duas threads podem perder incrementos. `int++` não é atômico.

### 13.4 synchronized

Garante exclusão mútua e visibilidade:

```java
class ContadorSeguro {
    private int valor;
    synchronized void incrementar() { valor++; }
    synchronized int get() { return valor; }
}

// bloco com lock explícito
Object lock = new Object();
void metodo() {
    synchronized (lock) {
        // seção crítica
    }
}
```

- O monitor é o objeto (`this` para métodos sincronizados de instância, `Classe.class` para estáticos).
- `synchronized` é reentrante na mesma thread.
- Mantenha a seção crítica curta; nunca faça I/O bloqueante com lock.

### 13.5 volatile

Garante **visibilidade** e impede reordenação, mas **não** garante atomicidade de
operações compostas:

```java
private volatile boolean rodando = true;   // uma thread lê o valor atualizado
private volatile int contador;             // contador++ continua inseguro
```

Use para flags simples e publicação segura de referências.

### 13.6 wait, notify e notifyAll

Só podem ser chamados dentro de `synchronized` no mesmo objeto:

```java
synchronized (fila) {
    while (fila.isEmpty()) {
        fila.wait();           // libera o lock e dorme
    }
    item = fila.remove(0);
    fila.notifyAll();
}
```

Sempre espere em `while` (não `if`) contra *spurious wakeups*. Prefira classes do
`java.util.concurrent` (`BlockingQueue`) a `wait`/`notify` manual.

### 13.7 Locks e tipos atômicos

```java
ReentrantLock lock = new ReentrantLock();
lock.lock();
try { /* seção crítica */ } finally { lock.unlock(); }

AtomicInteger contador = new AtomicInteger();
contador.incrementAndGet();
contador.updateAndGet(v -> v * 2);

LongAdder soma = new LongAdder();   // escalável sob alta contenção
soma.increment();
long total = soma.sum();
```

| Classe | Uso |
|---|---|
| `ReentrantLock` | lock com `tryLock`, timeout, condições |
| `ReentrantReadWriteLock` | muitas leituras, poucas escritas |
| `AtomicInteger`, `AtomicReference` | operações atômicas CAS |
| `LongAdder` | contadores de alta concorrência |
| `StampedLock` | leituras otimistas (cuidado) |
| `Semaphore` | limitar acessos simultâneos |
| `CountDownLatch` | esperar N eventos |
| `CyclicBarrier` | sincronizar fases entre threads |

### 13.8 Executors e pools

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> 21 * 2);
int r = f.get();                    // bloqueia até o resultado
pool.shutdown();                   // não aceita novas tarefas
pool.awaitTermination(10, TimeUnit.SECONDS);
```

| Fábrica | Comportamento |
|---|---|
| `newFixedThreadPool(n)` | n threads fixas, fila ilimitada |
| `newCachedThreadPool()` | cresce sob demanda, reusa ociosas |
| `newSingleThreadExecutor()` | execução sequencial |
| `newScheduledThreadPool(n)` | agendamentos periódicos |
| `newVirtualThreadPerTaskExecutor()` | uma virtual thread por tarefa (Java 21+) |
| `newThreadPerTaskExecutor(...)` | uma thread por tarefa |

Para produção, prefira `new ThreadPoolExecutor(...)` com limites explícitos de fila
para evitar `OutOfMemoryError` sob carga.

### 13.9 Future e CompletableFuture

```java
CompletableFuture<String> cf = CompletableFuture.supplyAsync(() -> buscarNome(id))
        .thenApply(String::toUpperCase)
        .exceptionally(e -> "ERRO");

cf.thenAccept(System.out::println);

CompletableFuture<String> a = CompletableFuture.supplyAsync(() -> "A");
CompletableFuture<String> b = CompletableFuture.supplyAsync(() -> "B");
String juntos = a.thenCombine(b, (x, y) -> x + y).join();   // "AB"
```

- `join()` não declara exceção checada; `get()` declara.
- `thenApply`/`thenCompose`/`thenCombine`/`allOf`/`anyOf`/`exceptionally`/`handle`.
- Passe um executor explícito quando não quiser o `ForkJoinPool.commonPool`.

### 13.10 Coleções concorrentes e BlockingQueue

```java
BlockingQueue<Tarefa> fila = new LinkedBlockingQueue<>(100);
fila.put(tarefa);        // espera se cheia
Tarefa t = fila.take();  // espera se vazia

Map<String, Integer> cache = new ConcurrentHashMap<>();
cache.computeIfAbsent("x", k -> caro(k));   // atômico
cache.merge("x", 1, Integer::sum);
```

`ConcurrentHashMap` não aceita chave/valor `null`. `Collections.synchronizedList`
sincroniza cada operação, mas iteração composta ainda precisa de bloco sincronizado.

### 13.11 Virtual threads (Java 21+)

Threads leves gerenciadas pela JVM, ideais para tarefas bloqueantes de I/O:

```java
try (ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        exec.submit(() -> {
            String dados = httpGet(url);   // bloqueante, mas barato de bloquear
            processar(dados);
            return null;
        });
    }
}
```

- Não são mais rápidas para CPU; são mais baratas para espera (I/O).
- Nunca use pool de virtual threads: crie uma por tarefa.
- Evite `synchronized` em trechos longos/bloqueantes dentro de virtual threads
  (pinning); `ReentrantLock` não fixa.
- `ThreadLocal` ainda funciona, mas `ScopedValue` (Java 25, final) é a alternativa
  estruturada para dados por tarefa.

### 13.12 Deadlock, starvation e livelock

- **Deadlock**: duas threads esperam locks uma da outra.
- **Starvation**: uma thread nunca consegue recurso.
- **Livelock**: threads ativas, mas sem progresso.

Prevenção: adquira locks (always ordem (e.g., por id), use `tryLock` com timeout,
reduza locks, prefira `java.util.concurrent`.

```java
// Diagnóstico
jcmd <pid> Thread.print
jstack <pid>
```

### 13.13 Boas práticas

- Compartilhe o mínimo; prefira imutáveis.
- Documente a política de concorrência (quem pode chamar).
- Não use `Thread.stop`, `suspend`, `resume` (obsoletos).
- Trate `InterruptedException` restaurando o flag (`Thread.currentThread().interrupt()`).
- Meça antes de otimizar; sincronização excessiva também custa.
- Teste com ferramentas (JUnit, jcstress) e revise estados compartilhados.

---

## 14. Anotações e reflexão

### 14.1 Anotações embutidas

```java
@Override
@Deprecated(since = "17", forRemoval = true)
@SuppressWarnings("unchecked")
@FunctionalInterface
@SafeVarargs
@Deprecated
```

- `@Override`: o compilador valida a sobrescrita.
- `@SuppressWarnings`: silencia categorias específicas; use o mínimo.
- `@FunctionalInterface`: valida que a interface tem exatamente um abstrato.
- `@SafeVarargs`: promete não modificar o array de varargs.

### 14.2 Meta-anotações

| Meta | Efeito |
|---|---|
| `@Retention(RetentionPolicy.RUNTIME)` | visível por reflexão |
| `@Target(ElementType.METHOD)` | onde pode ser aplicada |
| `@Documented` | aparece no Javadoc |
| `@Inherited` | herdada por subclasses |
| `@Repeatable` | repetível |

### 14.3 Criando anotações

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD, ElementType.TYPE})
public @interface Auditavel {
    String valor() default "";
    boolean obrigatorio() default false;
}

@Auditavel(valor = "salvar", obrigatorio = true)
public void salvar() { }
```

### 14.4 Reflexão

```java
Class<?> c = MinhaClasse.class;            // ou obj.getClass() / Class.forName("...")
for (Method m : c.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Auditavel.class)) {
        Auditavel a = m.getAnnotation(Auditavel.class);
        System.out.println(m.getName() + " -> " + a.valor());
    }
}
Object instancia = c.getDeclaredConstructor().newInstance();
Method m = c.getDeclaredMethod("salvar");
m.invoke(instancia);
```

- `getMethods` inclui herdados públicos; `getDeclaredMethods` só os da classe.
- Campos/métodos privados exigem `setAccessible(true)` (sujeito a módulos e restrições).
- `Field.set`/`Method.invoke` são mais lentos que chamadas diretas; frameworks
  modernos usam `MethodHandle`/`VarHandle`.

### 14.5 Cuidados

- Reflexão quebra encapsulamento, segurança e desempenho; use em frameworks, não em
  regra de negócio.
- Com módulos (JPMS), o pacote precisa estar `opens` para reflexão profunda.
- Prefira anotações de compilação (processadores) a reflexão em tempo de execução
  quando possível.

---

## 15. Módulos (JPMS)

Sistema de módulos introduzido no Java 9 para dependências explícitas e encapsulamento
fino.

### 15.1 module-info.java

```java
module com.noturno.editor {
    requires java.logging;
    requires transitive com.noturno.docs;   // quem usa o editor também vê docs
    exports com.noturno.editor.api;
    opens com.noturno.editor.modelo to com.fasterxml.jackson.databind;
    uses com.noturno.editor.plugin.Plugin;
    provides com.noturno.editor.plugin.Plugin
            with com.noturno.editor.plugin.PluginPadrao;
}
```

### 15.2 Diretivas

| Diretiva | Significado |
|---|---|
| `requires` | depende de outro módulo |
| `requires transitive` | repassa a dependência a quem depende de você |
| `requires static` | dependência opcional em compilação |
| `exports` | torna público o pacote para outros módulos |
| `exports ... to X` | exporta só para módulos específicos |
| `opens` | permite reflexão profunda |
| `uses` | consome um serviço (`ServiceLoader`) |
| `provides ... with` | implementa um serviço |

### 15.3 Classpath x module path

- **Classpath** (sem módulos): tudo visível, sem encapsulamento.
- **Module path**: módulos com dependências e exportações declaradas.
- Módulos automáticos: jars sem `module-info` viram módulos derivados do manifesto.
- O módulo "unnamed" agrupa o que está no classpath.

```bash
javac --module-path libs -d out $(find src -name "*.java")
java --module-path out:libs -m com.noturno.editor/com.noturno.editor.Main
```

### 15.4 Módulos do JDK

```bash
java --list-modules
java --describe-module java.sql
jlink --add-modules java.base,java.sql --output imagem-jre   # runtime enxuto
```

### 15.5 Migração

1. Mantenha tudo no classpath inicialmente.
2. Adicione `module-info.java` exigindo `java.base` e os módulos usados.
3. Rode `jdeps` para descobrir dependências.
4. Exporte apenas pacotes de API; abra pacotes só quando necessário para reflexão.
5. Um módulo de cada vez; testes costumam complicar (use classpath nos testes).

---

## 16. JVM, memória e desempenho

### 16.1 Arquitetura da JVM

```text
.java --javac--> .class (bytecode)
                    │
              Class Loader (bootstrap, platform, application)
                    │
              Runtime Data Areas
                    │
        ┌───────────┼───────────────┐
     Heap        Stack         Metaspace
   (objetos)   (frames/thread)  (classes)
                    │
            Execution Engine
        (interpretador, JIT, GC)
```

### 16.2 Memória

| Área | Guarda | Ciclo de vida |
|---|---|---|
| **Heap** | objetos e arrays | coletado pelo GC |
| **Stack** (por thread) | frames: parâmetros, locais, retorno | criada/destruída com a thread |
| **Metaspace** | metadados de classes, métodos | cresce conforme classes carregadas |
| **PC register / Native stack** | ponteiro de instrução, chamadas nativas | por thread |
| **Code cache** | código compilado pelo JIT | limitado |

- Objetos vivem no heap; variáveis locais de primitivos vivem na stack.
- A referência fica na stack; o objeto referenciado, no heap.
- `OutOfMemoryError: Java heap space` ≠ `StackOverflowError` (recursão profunda).

### 16.3 Garbage collection

O GC encontra objetos **inalcançáveis** (sem caminho de referência a partir de raízes:
stack, estáticos, JNI) e libera o espaço.

- **Generacional**: objetos jovens morrem cedo (minor GC, cópia rápida); objetos
  velhos promovidos para o old generation (major/full GC, mais caro).
- **Stop-the-world**: fases em que as threads da aplicação pausam.
- Referências fortes impedem coleta; `SoftReference` (cai sob pressão de memória),
  `WeakReference` (cai no próximo GC), `PhantomReference` (pós-finalização).
- Vazamentos em Java acontecem quando há **referências não intencionais** (listas
  estáticas que crescem, listeners não removidos, caches sem limite, ThreadLocal).

### 16.4 Coletores

| Coletor | Característica | Quando usar |
|---|---|---|
| **Serial** | single-thread, simples | containers pequenos, lotes |
| **Parallel** | multithread, throughput | lotes que priorizam vazão |
| **G1** (padrão desde 9) | regional, pausas previsíveis | padrão geral |
| **ZGC** | ultrabaixa pausa (<1ms), heap grande | serviços interativos e heaps enormes |
| **Shenandoah** | baixa pausa | alternativa em OpenJDK |

```bash
java -XX:+UseG1GC -Xms512m -Xmx2g App
java -XX:+UseZGC App
java -XX:MaxGCPauseMillis=100 App
java -Xlog:gc*:file=gc.log App     # log de GC (JDK 9+)
```

### 16.5 Class loading

- **Bootstrap** (java.base), **Platform** (outros módulos do JDK), **Application**
  (classpath/module path).
- Delegação para o pai: a classe é procurada no pai antes do filho.
- Uma classe é identificada por nome + loader: o mesmo nome em loaders diferentes
  gera duas classes distintas.
- `ClassNotFoundException` (não encontrada) ≠ `NoClassDefFoundError` (encontrada na
  compilação, faltou em execução ou falhou na inicialização).

### 16.6 JIT

- Interpretador → C1 (compilação rápida) → C2 (otimizada).
- **Tiered compilation** combina ambos.
- Otimizações: inlining, escape analysis, loop unrolling, desvirtualização.
- Aquecimento importa: JMH é a ferramenta correta para microbenchmarks.

### 16.7 Erros de memória

| Erro | Causa comum |
|---|---|
| `OutOfMemoryError: Java heap space` | heap cheio (vazamento ou carga alta) |
| `OutOfMemoryError: Metaspace` | muitas classes geradas (proxies, class loaders) |
| `OutOfMemoryError: unable to create native thread` | threads demais / limite do SO |
| `StackOverflowError` | recursão infinita/profunda |
| `GC overhead limit exceeded` | GC gastando quase todo o tempo |

### 16.8 Diagnóstico

```bash
jps -l                        # processos Java
jcmd <pid> VM.flags           # flags ativas
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print       # dump de threads
jcmd <pid> Heap.dump path=heap.hprof
jmap -histo <pid> | head      # histograma de objetos
jstat -gc <pid> 1000          # estatísticas de GC
```

- **JFR** (Java Flight Recorder): `java -XX:StartFlightRecording:filename=app.jfr ...`
  grave com jcmd e analise no JDK Mission Control.
- Heap dump: analise no Eclipse MAT / VisualVM para achar as maiores retenções.
- Thread dump: procure threads `BLOCKED`, deadlocks e pilhas repetidas.

### 16.9 Flags comuns

| Flag | Efeito |
|---|---|
| `-Xms` / `-Xmx` | tamanho inicial/máximo do heap |
| `-XX:MetaspaceSize` / `-XX:MaxMetaspaceSize` | metaspace |
| `-Xss` | tamanho da stack por thread |
| `-XX:+HeapDumpOnOutOfMemoryError` | dump automático em OOM |
| `-XX:HeapDumpPath=` | destino do dump |
| `-XX:ActiveProcessorCount=` | limita CPUs visíveis (containers) |
| `-Dnome=valor` | propriedade do sistema |

Containers modernos respeitam limites de CPU/memória (cgroup), mas defina `-Xmx`
explícito em produção para evitar surpresas.

---

## 17. Testes automatizados

### 17.1 JUnit 5 básico

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class CalculadoraTest {
    @Test
    void deveSomarDoisNumeros() {
        Calculadora c = new Calculadora();
        assertEquals(5, c.soma(2, 3));
    }
}
```

### 17.2 Asserções

```java
assertEquals(esperado, atual);
assertEquals(2.5, media, 0.001);        // delta para double
assertTrue(condicao);
assertFalse(condicao);
assertNull(objeto);
assertNotNull(objeto);
assertArrayEquals(new int[]{1,2}, valores);
assertSame(a, b);                        // mesma referência
assertAll(
    () -> assertEquals(4, p.x()),
    () -> assertEquals(5, p.y())
);
```

Bibliotecas fluentes (AssertJ) melhoram as mensagens:

```java
assertThat(lista).hasSize(3).contains("a").doesNotContain("z");
assertThat(excecao).hasMessageContaining("inválido");
```

### 17.3 Ciclo de vida

```java
@BeforeEach void preparar() { }   // antes de cada teste
@AfterEach void limpar() { }      // depois de cada teste
@BeforeAll static void antesDeTudo() { }
@AfterAll static void depoisDeTudo() { }

@Disabled("motivo")              // pula
@DisplayName("soma de positivos")
```

### 17.4 Testes parametrizados

```java
@ParameterizedTest
@ValueSource(ints = {1, 2, 3})
void deveSerPositivo(int n) { assertTrue(n > 0); }

@ParameterizedTest
@CsvSource({"2,3,5", "10,20,30"})
void soma(int a, int b, int esperado) { assertEquals(esperado, c.soma(a, b)); }
```

### 17.5 Exceções

```java
IllegalArgumentException ex = assertThrows(
        IllegalArgumentException.class,
        () -> service.sacar(new BigDecimal("-1")));
assertEquals("valor inválido", ex.getMessage());
```

### 17.6 Dublês de teste (Mockito)

```java
// dependencias de teste: org.mockito:mockito-core e junit-jupiter
Repositorio repo = mock(Repositorio.class);
when(repo.buscar(42L)).thenReturn(new Usuario("Ana"));
verify(repo, times(1)).buscar(42L);
```

Prefira dublês simples (fakes/stubs manuais) quando a interface é pequena; mocks
acoplam o teste à implementação.

### 17.7 Boas práticas

- Arrume (Arrange), execute (Act), verifique (Assert).
- Nome do teste descreve o comportamento (`deveRecusarSaldoNegativo`, não `test1`).
- Um comportamento por teste; testes independentes e rápidos.
- Evite lógica condicional dentro de testes.
- Teste bordas: zero, negativo, nulo, vazio, limite máximo, concorrência.
- Use TDD quando ajuda a projetar: ciclo vermelho → verde → refatorar.
- Cobertura é indicador, não meta: cobertura alta com asserções fracas engana.
- Testes de integração (banco, HTTP) separados dos unitários, com Testcontainers
  quando precisar de dependências reais.

---

## 18. Ferramentas, compilação e build

### 18.1 Ferramentas do JDK

| Comando | Função |
|---|---|
| `javac` | compila `.java` → `.class` |
| `java` | executa classes/jars e single-file source |
| `jar` | empacota arquivos em `.jar` |
| `javadoc` | gera documentação HTML a partir de comentários |
| `jshell` | REPL interativo |
| `jlink` | cria runtime modular customizado |
| `jpackage` | gera instaladores nativos (exe, msi, deb, rpm, dmg) |
| `jdeps` | analisa dependências |
| `jcmd`, `jstack`, `jmap`, `jstat`, `jps` | diagnóstico |
| `keytool` | chaves e certificados |
| `signjar`/`jarsigner` | assinatura de jars |

Executar um único arquivo sem compilar manualmente:

```bash
java HelloWorld.java
jshell
```

### 18.2 Maven

`pom.xml` mínimo:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.noturno</groupId>
  <artifactId>editor</artifactId>
  <version>1.0.0</version>
  <properties>
    <maven.compiler.release>21</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId>
      <artifactId>junit-jupiter</artifactId>
      <version>5.10.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

Ciclo de vida: `validate → compile → test → package → verify → install → deploy`.

```bash
mvn clean test
mvn package          # gera target/*.jar
mvn install          # instala no repositório local
mvn dependency:tree
```

### 18.3 Gradle

```kotlin
// build.gradle.kts
plugins { java; application }
java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
repositories { mavenCentral() }
dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.10.2")
}
application { mainClass = "com.noturno.Main" }
```

```bash
gradle test
gradle run
gradle build
./gradlew tasks      # wrapper fixa a versão
```

### 18.4 Dependências e escopos

| Escopo Maven | Uso |
|---|---|
| `compile` (padrão) | necessário em compilação e execução |
| `provided` | fornecido pelo ambiente (ex.: servlet API) |
| `runtime` | só em execução (driver JDBC) |
| `test` | só nos testes |
| `import` | importa BOM/gerenciamento de versões |

Evite guerras de versões: use BOMs (`dependencyManagement`) e o `mvn dependency:tree`.

### 18.5 IDEs

IntelliJ IDEA, Eclipse e VS Code (com Extension Pack for Java) são os mais comuns.
Recursos que valem aprender: refatoração automática, navegação de símbolo, debugger
com breakpoints condicionais, inspeções e integração com o build.

### 18.6 Empacotamento

```bash
jar --create --file app.jar --main-class com.noturno.Main -C out .
java -jar app.jar
jpackage --type exe --name Noturno --input . --main-jar app.jar
```

Para aplicações com dependências, Maven Shade/Gradle Shadow geram "fat jars";
alternativamente, distribua `lib/` + manifesto `Class-Path`.

---

## 19. Boas práticas, padrões e armadilhas

### 19.1 Nomenclatura e estilo

- Use nomes que expressem intenção (`calcularTotalComDesconto`, não `calc`).
- Métodos começam com verbo; booleanos com `is`/`has`/`pode`.
- Evite abreviações obscuras e variáveis de uma letra fora de escopos curtos.
- Métodos curtos, uma responsabilidade; classes coesas.
- Formate com automatizador (IDE/Spotless) para não discutir estilo em review.

### 19.2 Tratamento de null

- Valide parâmetros públicos com `Objects.requireNonNull`.
- Retorne `Optional` quando a ausência é normal; retorne coleções vazias em vez de null.
- Prefira tipos que não admitem null quando possível.
- `@Nullable`/`@NonNull` (anotações) documentam intenção e ajudam ferramentas.

### 19.3 equals, hashCode e imutabilidade

- Sobrescreva sempre os dois juntos.
- Use `Objects.equals`/`Objects.hash`.
- Não inclua campos mutáveis no `hashCode` de chaves de mapas.
- Prefira campos `final` e cópias defensivas.

### 19.4 Exceções

- Não engula exceções; trate ou propague.
- Preserve a causa original.
- Não use exceções no fluxo normal.
- Mensagens: o que falhou, com qual valor e o que fazer.

### 19.5 Recursos

- try-with-resources sempre.
- Feche `Stream` de diretórios, conexões, `ExecutorService`.
- Em servidores, cuidado com recursos por requisição.

### 19.6 Logging

```java
private static final Logger log = LoggerFactory.getLogger(MinhaClasse.class);
log.info("pedido {} processado em {} ms", pedidoId, ms);
log.error("falha ao salvar pedido {}", pedidoId, excecao);
```

- Use placeholders `{}` em vez de concatenação (só formata se o nível estiver ativo).
- Nunca logue senhas, tokens ou dados pessoais.
- Níveis: TRACE/DEBUG para desenvolvimento, INFO para eventos de negócio,
  WARN para recuperável, ERROR para falhas.
- Não logue e relance ao mesmo tempo sem necessidade (evita duplicação de erro).

### 19.7 Segurança básica

- Nunca guarde segredos no código ou no repositório; use variáveis de ambiente
  ou cofres.
- Valide e escape entrada do usuário (SQL injection: use `PreparedStatement`;
  XSS: escape na saída; paths: normalize e confine).
- Use bibliotecas mantidas e atualizadas (`mvn versions:display-dependency-updates`).
- Não desserialize dados não confiáveis (`ObjectInputStream` é perigoso).
- Habilite HTTPS e valide certificados; evite `TrustManager` permissivo.

### 19.8 Armadilhas clássicas

| Armadilha | Correção |
|---|---|
| `==` para `String` | use `equals` |
| `Integer` com `==` fora de -128..127 | use `equals` ou primitivo |
| `double`/`float` para dinheiro | `BigDecimal` |
| Concatenação de String em laço | `StringBuilder` |
| `subList`/`Arrays.asList` como cópia | são visões/tamanho fixo |
| Modificar coleção durante for-each | `removeIf` ou iterator |
| `SimpleDateFormat` compartilhado | `DateTimeFormatter` |
| `finalize()` | use try-with-resources (depreciado para remoção) |
| Capturar `Exception` e engolir | trate/propague |
| `Stack`/`Vector`/`Hashtable` | `ArrayDeque`/`ArrayList`/`ConcurrentHashMap` |
| Divisão inteira inesperada | converta para `double` |
| Overflow silencioso de `int` | `Math.addExact` ou `long` |
| `null` em `List.of`/`Map.of` | remova ou use `Collections` |
| Chamar `run()` em vez de `start()` | `Thread.start()` |
| Deadlock com locks em ordens diferentes | ordem global de aquisição |
| Regex catastrófico | limites de entrada, revisar padrão |
| `File.delete()` ignorado | checar retorno ou usar `Files.delete` |
| Race conditions em campos compartilhados | sincronização/atômicos |

### 19.9 SOLID

- **S**ingle Responsibility: uma razão para mudar.
- **O**pen/Closed: aberto para extensão, fechado para modificação.
- **L**iskov: subtipos substituem o supertipo sem quebrar contratos.
- **I**nterface Segregation: interfaces pequenas e específicas.
- **D**ependency Inversion: dependa de abstrações, não de implementações.

```java
// dependência de abstração
public class PedidoService {
    private final PedidoRepository repo;    // interface
    public PedidoService(PedidoRepository repo) { this.repo = repo; }
}
```

### 19.10 Legibilidade e complexidade

- Prefira clareza a esperteza; código é lido mais vezes do que escrito.
- Evite métodos com muitos parâmetros booleanos (`criar(true, false, 10)`).
- Reduza aninhamento com retornos antecipados (guard clauses).
- Comente o *porquê*, não o *o quê* (o código mostra o quê).
- Medir: `cyclomatic complexity` alta é sinal de refatoração.
- Otimize só com evidência (profile, benchmark, métrica).

---

## 20. Palavras-chave e termos da linguagem

Esta seção descreve cada palavra reservada, literal e palavra contextual de Java.
Cada título é a própria palavra, para consulta rápida.

### 20.1 Classificação

| Grupo | Palavras |
|---|---|
| Tipos primitivos | `boolean` `byte` `char` `double` `float` `int` `long` `short` |
| Literais reservados | `true` `false` `null` |
| Controle de fluxo | `break` `case` `catch` `continue` `default` `do` `else` `finally` `for` `if` `return` `switch` `throw` `throws` `try` `while` |
| Modificadores | `abstract` `final` `native` `private` `protected` `public` `static` `strictfp` `synchronized` `transient` `volatile` |
| Declaração | `class` `enum` `extends` `implements` `import` `interface` `package` |
| Objetos e tipos | `instanceof` `new` `super` `this` |
| Reservadas sem uso | `const` `goto` |
| Especial | `assert` |
| Contextuais | `var` `record` `sealed` `permits` `non-sealed` `yield` `module` `requires` `transitive` `exports` `opens` `to` `uses` `provides` `with` `open` `when` |

> `_` (underscore sozinho) também é reservada desde o Java 9; no Java 22+ é usada
> como padrão sem nome em variáveis e record patterns.

### abstract

**Categoria:** modificador.

Declara uma classe que não pode ser instanciada ou um método sem implementação
(terminado em `;`) que as subclasses concretas devem sobrescrever.

```java
public abstract class Forma {
    public abstract double area();
    public String nome() { return "Forma"; }
}

public class Circulo extends Forma {
    private final double r;
    public Circulo(double r) { this.r = r; }
    @Override public double area() { return Math.PI * r * r; }
}
```

Notas:

- Classe com método abstrato precisa ser abstrata.
- Classe abstrata pode ter métodos concretos, campos e construtores.
- Não combine `abstract` com `final`, `private`, `static` ou `native` no mesmo método.
- Use `abstract` quando há estado/implementação compartilhada; para contrato puro,
  prefira `interface`.

### assert

**Categoria:** especial.

Verifica uma condição apenas quando as asserções estão habilitadas; falha com
`AssertionError`.

```java
assert idade >= 0;
assert lista != null : "lista não deveria ser nula";
```

Notas:

- Desabilitado por padrão; habilite com `java -ea` (ou `-enableassertions`).
- Use para invariantes internas durante o desenvolvimento, não para validar
  entrada de usuário (use `IllegalArgumentException`).
- Nunca coloque efeitos colaterais na expressão: ela não executa com as asserções
  desligadas.

### boolean

**Categoria:** tipo primitivo.

Tipo lógico com apenas `true` e `false`. É o tipo das condições de `if`, `while`,
`for` e do operador ternário.

```java
boolean ativo = true;
boolean maior = idade >= 18;
if (maior && ativo) { }

Boolean caixa = Boolean.valueOf("true");   // wrapper
boolean lido = Boolean.parseBoolean("false");
```

Notas:

- Não há conversão entre `boolean` e números (diferente de C/C++).
- O tamanho não é especificado pela linguagem (a JVM normalmente usa 1 byte em
  arrays e 4 bytes em variáveis).
- Valor padrão de campo: `false`; variável local precisa ser inicializada.
- `Boolean` é o wrapper e pode ser `null` (cuidado no unboxing).

### break

**Categoria:** controle de fluxo.

Encerra o laço (`for`, `while`, `do`) ou o `switch` mais interno.

```java
for (int i = 0; i < 10; i++) {
    if (i == 5) break;
}

externo:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i * j == 2) break externo;   // sai dos dois laços
    }
}
```

Notas:

- Em `switch` tradicional, sem `break` ocorre fall-through.
- Em `switch` com seta (`case X ->`), o `break` é implícito.
- Rótulos (`externo:`) só valem para laços e switches.

### byte

**Categoria:** tipo primitivo.

Inteiro com sinal de 8 bits: -128 a 127. Wrapper: `Byte`.

```java
byte b = 100;
byte negativo = -128;
byte doTexto = Byte.parseByte("42");
```

Notas:

- Útil em I/O e economia de memória em arrays grandes.
- Aritmética promove para `int`: `byte x = 1; x = (byte)(x + 1);` exige cast.
- `Byte.MIN_VALUE` / `Byte.MAX_VALUE` dão os limites.

### case

**Categoria:** controle de fluxo.

Rótulo de alternativa dentro de `switch`.

```java
switch (dia) {
    case 1, 7: System.out.println("fim de semana"); break;
    case 2: System.out.println("segunda"); break;
    default: System.out.println("outro");
}

String tipo = switch (dia) {
    case 1, 7 -> "fim de semana";
    default -> "dia útil";
};
```

Notas:

- Os valores devem ser constantes (literais, `final` constantes, enum, `String`).
- Um `case` não pode repetir o mesmo valor.
- Com setas, não há fall-through.
- No Java 21, `case` também aceita tipos e padrões (`case Integer i ->`).

### catch

**Categoria:** tratamento de exceções.

Captura uma exceção lançada pelo bloco `try`.

```java
try {
    ler();
} catch (IOException | SQLException e) {
    log.error("falha ao ler", e);
}
```

Notas:

- Ordene do específico para o genérico: `catch (Exception e)` antes de
  `catch (IOException e)` não compila (inalcançável).
- `catch (Exception e)` captura checked e unchecked (exceto `Error`).
- Nunca deixe o bloco vazio: trate, logue ou relance com contexto.
- Multi-catch não permite reatribuir a variável.

### char

**Categoria:** tipo primitivo.

Caractere Unicode de 16 bits sem sinal (unidade de código UTF-16), `'\u0000'` a
`'\uffff'`. Wrapper: `Character`.

```java
char letra = 'A';
char nova = '\n';
char acentuada = '\u00e9';         // é
System.out.println(Character.isDigit('7'));   // true
System.out.println(Character.toUpperCase('a')); // A
```

Notas:

- Literais usam aspas simples: `'a'` é `char`; `"a"` é `String`.
- Emojis e alguns símbolos exigem dois `char` (par substituto); para percorrer
  code points use `String.codePoints()`.
- `char + int` resulta em `int`; cast necessário para voltar a `char`.
- `Character` tem utilitários: `isLetter`, `isWhitespace`, `getNumericValue` etc.

### class

**Categoria:** declaração.

Palavra usada para declarar uma classe.

```java
public class Pessoa {
    private String nome;

    public Pessoa(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
}
```

Notas:

- Arquivo `.java` com classe `public` deve ter o mesmo nome da classe.
- Classes podem ser `abstract`, `final` ou `sealed` (mutuamente exclusivos em parte).
- Toda classe estende implicitamente `Object` (direta ou indiretamente).
- `Pessoa.class` é o objeto `Class<Pessoa>` usado em reflexão.
- Classes aninhadas: `static class` (aninhada), `class` (interna), local e anônima.

### const

**Categoria:** reservada sem uso.

É palavra reservada, mas Java não a utiliza. Para constantes, use `final` (e
convenção `UPPER_CASE`).

```java
public static final int MAX_TENTATIVAS = 3;
```

Notas:

- `const` não pode ser usada como identificador nem compila como modificador.
- `static final` com literal é constante de compilação e pode ser inlined.

### continue

**Categoria:** controle de fluxo.

Salta para a próxima iteração do laço, ignorando o restante do corpo.

```java
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue;   // pula pares
    System.out.println(i);
}
```

Notas:

- Com rótulo, continua o laço indicado: `continue externo;`.
- Não existe `continue` para `switch`.

### default

**Categoria:** controle de fluxo / modificador de interface.

Três usos:

1. Alternativa padrão em `switch`.
2. Método com implementação padrão em interface (Java 8+).
3. Valor padrão de elemento de anotação.

```java
switch (status) {
    case ATIVO -> ...
    default -> ...
}

public interface Forma {
    double area();
    default String descricao() { return "Área " + area(); }
}

public @interface Config { String valor() default "padrão"; }
```

Notas:

- No `switch` tradicional, `default` pode ficar em qualquer posição.
- Interfaces podem ter vários `default`, mas conflitos exigem sobrescrita.
- Em anotações, `default` define o valor quando o elemento é omitido.

### do

**Categoria:** controle de fluxo.

Inicia o laço `do { ... } while (condição);`, que executa o corpo ao menos uma vez.

```java
int n;
do {
    n = lerNumero();
} while (n < 0);
```

Notas:

- Termina obrigatoriamente com `;` após o `while`.
- Use quando precisar executar antes de testar (menus, validação interativa).

### double

**Categoria:** tipo primitivo.

Ponto flutuante IEEE 754 de 64 bits. É o tipo padrão para literais decimais.
Wrapper: `Double`.

```java
double pi = 3.14159;
double cientifico = 1.5e-3;
double div = 7 / 2.0;         // 3.5
double nan = Double.NaN;
```

Notas:

- Não é exato para frações decimais: `0.1 + 0.2 != 0.3`. Para dinheiro use
  `BigDecimal`.
- Compare com tolerância: `Math.abs(a - b) < 1e-9`, ou `Double.compare`.
- `NaN != NaN` é verdadeiro; use `Double.isNaN(x)`.
- Divisão por zero em ponto flutuante gera `Infinity`, não exceção.
- Prefira `double` a `float` salvo quando memória for crítica.

### else

**Categoria:** controle de fluxo.

Alternativa do `if`.

```java
if (nota >= 7) {
    aprovado();
} else if (nota >= 5) {
    recuperacao();
} else {
    reprovado();
}
```

Notas:

- Use sempre chaves; o "else pendurado" se associa ao `if` mais próximo.
- Para escolha entre valores, o ternário `cond ? a : b` é mais curto.
- Encadeamentos longos de `if/else` podem ser `switch` ou polimorfismo.

### enum

**Categoria:** declaração.

Define um tipo enumerado: conjunto fixo de constantes nomeadas.

```java
public enum Status {
    ATIVO, INATIVO, BLOQUEADO;

    public boolean podeEntrar() { return this == ATIVO; }
}
```

Notas:

- Enums estendem implicitamente `java.lang.Enum`; não podem estender outra classe.
- Podem implementar interfaces, ter campos, construtores privados e métodos.
- `values()` devolve um array (copie com cautela), `valueOf("ATIVO")` converte.
- `switch` sobre enum é exaustivo quando cobre todas as constantes.
- `EnumSet`/`EnumMap` são as coleções mais eficientes para eles.
- `ordinal()` depende da ordem de declaração: não persista.

### extends

**Categoria:** declaração / herança.

Herda uma classe ou estende uma interface. Também delimita tipos genéricos.

```java
public class Cachorro extends Animal { }

public interface Repositorio<T> { }
public interface UsuarioRepo extends Repositorio<Usuario> { }

static <T extends Number> double soma(T a, T b) { return a.doubleValue() + b.doubleValue(); }
```

Notas:

- Java só permite uma superclasse, mas várias interfaces (`implements`).
- Interface pode estender várias interfaces.
- Em generics: `T extends Classe & Interface1 & Interface2` (classe primeiro).
- `extends` em wildcard limita o máximo (`? extends Number`): leitura.

### final

**Categoria:** modificador.

Impede reatribuição (variável), sobrescrita (método) ou herança (classe).

```java
final int MAX = 10;
final List<String> nomes = new ArrayList<>();   // referência final; conteúdo mutável
nomes.add("Ana");

public final class Imutavel { }
public final void metodo() { }
```

Notas:

- Campo `final` precisa ser atribuído na declaração, no bloco de inicialização ou
  no construtor.
- Variável local "efetivamente final" (nunca reatribuída) é aceita por lambdas.
- `final` em parâmetros documenta que não serão reatribuídos.
- Não garante imutabilidade do objeto referenciado.

### finally

**Categoria:** tratamento de exceções.

Bloco que sempre executa depois do `try`/`catch`, ocorra ou não exceção.

```java
try {
    processar();
} catch (IOException e) {
    log.error("falha", e);
} finally {
    fecharConexao();
}
```

Notas:

- Executa mesmo com `return` no `try` (antes de retornar de fato).
- Um `return` ou `throw` dentro de `finally` descarta a exceção original: evite.
- Não executa se a JVM for encerrada (`System.exit`) ou em crash.
- Para fechar recursos, prefira try-with-resources (mais seguro e menos verboso).

### float

**Categoria:** tipo primitivo.

Ponto flutuante IEEE 754 de 32 bits. Literal exige sufixo `f`/`F`.
Wrapper: `Float`.

```java
float preco = 19.99f;
float grande = Float.MAX_VALUE;
```

Notas:

- Menos preciso que `double`; use quando memória importa (arrays enormes, gráficos).
- Operações costumam promover para `double` se misturado.
- Mesmos cuidados do `double`: comparação com tolerância, `NaN`, `Infinity`.

### for

**Categoria:** controle de fluxo.

Laço com inicialização, condição e atualização, ou laço "para cada" sobre
arrays/elementos iteráveis.

```java
for (int i = 0; i < 10; i++) { }

for (String nome : nomes) { }

for (;;) { break; }   // infinito
```

Notas:

- A variável declarada no `for` clássico existe só no laço.
- No for-each, a variável é uma cópia: alterá-la não altera o array/coleção
  (mas métodos no objeto referenciado funcionam).
- Não modifique a coleção durante o for-each (ConcurrentModificationException).
- Para remover, use `removeIf` ou iterador.

### goto

**Categoria:** reservada sem uso.

Reservada, mas Java não possui `goto`. Para desvio, use `break`/`continue`
rotulados, exceções ou métodos bem estruturados.

```java
externo:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (i == 1 && j == 1) break externo;
    }
}
```

Notas:

- `goto` não pode ser usada como identificador.

### if

**Categoria:** controle de fluxo.

Executa um bloco quando a condição booleana é verdadeira.

```java
if (idade >= 18) {
    permitir();
} else if (autorizado) {
    permitirComAviso();
} else {
    negar();
}
```

Notas:

- A condição precisa ser `boolean`: `if (1)` não compila.
- Prefira chaves mesmo para uma linha.
- Retornos antecipados reduzem aninhamento:

```java
void salvar(Usuario u) {
    if (u == null) return;
    if (!u.isAtivo()) return;
    repo.salvar(u);
}
```

### implements

**Categoria:** declaração / herança.

Declara que uma classe implementa uma ou mais interfaces (separadas por vírgula).

```java
public class UsuarioRepo implements Repositorio<Usuario>, Auditable {
    @Override public void salvar(Usuario u) { }
    @Override public Usuario buscar(long id) { return null; }
}
```

Notas:

- A classe precisa implementar todos os métodos abstratos ou ser `abstract`.
- Métodos `default` podem ser herdados ou sobrescritos.
- Interfaces também podem ser implementadas por enums e records.
- Conflito de `default` de duas interfaces exige sobrescrita (ou `Interface.super.metodo()`).

### import

**Categoria:** declaração.

Traz nomes de outros pacotes para o arquivo.

```java
import java.util.List;
import java.util.*;
import static java.lang.Math.PI;
import static java.util.Comparator.comparing;
```

Notas:

- Não carrega código em execução; é resolução de nomes em compilação.
- `java.lang` e o pacote do próprio arquivo são implícitos.
- Wildcard `*` não importa subpacotes.
- Nomes em conflito exigem nome totalmente qualificado (`java.util.Date`).
- Imports estáticos trazem membros `static`.

### instanceof

**Categoria:** operador de tipo.

Testa se uma referência aponta para uma instância de um tipo. Retorna `false`
para `null`.

```java
if (obj instanceof String) {
    String s = (String) obj;
}

// pattern matching (Java 16+)
if (obj instanceof String s && !s.isBlank()) {
    System.out.println(s.length());
}
```

Notas:

- Com generics, o teste é sobre o tipo bruto (`list instanceof List`, não
  `List<String>`).
- O padrão `instanceof Tipo nome` já declara a variável convertida.
- Em `switch` com padrões (Java 21), substitui cadeias de `if`.

### int

**Categoria:** tipo primitivo.

Inteiro com sinal de 32 bits: -2.147.483.648 a 2.147.483.647. É o tipo padrão de
literais inteiros e de índices. Wrapper: `Integer`.

```java
int x = 42;
int hex = 0x2A;
int bin = 0b101010;
int milhao = 1_000_000;
int max = Integer.MAX_VALUE;          // 2147483647
int convertido = Integer.parseInt("42");
```

Notas:

- Overflow é silencioso: `Integer.MAX_VALUE + 1 == Integer.MIN_VALUE`.
  Use `Math.addExact` para lançar, ou `long`/`BigInteger`.
- Divisão inteira trunca: `7 / 2 == 3`; divisão por zero lança `ArithmeticException`.
- `Integer` é o wrapper e pode ser `null`.
- Fluxos de caixa (dinheiro) não devem usar `int` nem `double`; use `long` em
  centavos ou `BigDecimal`.

### interface

**Categoria:** declaração.

Define um contrato (tipo abstrato) que classes implementam.

```java
public interface Pagamento {
    void pagar(BigDecimal valor);            // abstrato
    default boolean disponivel() { return true; }
    static Pagamento pix() { return v -> { }; }
}
```

Notas:

- Métodos abstratos são implicitamente `public`.
- Campos são implicitamente `public static final`.
- Desde Java 8: métodos `default` e `static`; desde 9: métodos `private`.
- Interfaces podem estender várias outras e ser `sealed`.
- Não podem ser instanciadas nem ter construtores.
- Com um único método abstrato, são funcionais (lambdas).

### long

**Categoria:** tipo primitivo.

Inteiro com sinal de 64 bits. Literais precisam do sufixo `L`. Wrapper: `Long`.

```java
long populacao = 8_100_000_000L;
long agora = System.currentTimeMillis();
long ns = System.nanoTime();
long max = Long.MAX_VALUE;
```

Notas:

- Use para timestamps (epoch), contadores grandes e valores em centavos.
- Misturar com `int` promove para `long`; cuidado ao atribuir de volta.
- `Long` é wrapper (`null` possível); compare com `equals`.
- `long` para dinheiro em centavos ou `BigDecimal` para valores decimais exatos.


### native

**Categoria:** modificador.

Indica que o método é implementado fora de Java (em C/C++ via JNI, ou FFM API).

```java
public class Ponte {
    public native int soma(int a, int b);
    static { System.loadLibrary("ponte"); }
}
```

Notas:

- Tem corpo em outra linguagem; em Java termina com `;`.
- Use com parcimônia: quebra portabilidade e segurança de memória.
- Alternativas modernas: `java.lang.foreign` (FFM, Java 22+) para chamar C sem JNI.

### new

**Categoria:** operador.

Cria um objeto chamando o construtor, ou um array.

```java
Pessoa p = new Pessoa("Ana", 30);
int[] v = new int[10];
List<String> l = new ArrayList<>();
Runnable r = new Runnable() { public void run() { } };   // classe anônima
```

Notas:

- Aloca no heap e devolve referência.
- Com `record`: `new Ponto(1, 2)`.
- Arrays com `new` são inicializados com valores padrão.
- Prefira fábricas (`List.of`, `Optional.of`) quando escondem implementação.

### package

**Categoria:** declaração.

Declara o pacote lógico (e a pasta física) do arquivo.

```java
package com.noturno.editor.ui;

public class Barra { }
```

Notas:

- Primeira instrução do arquivo (comentários podem vir antes).
- Um arquivo pertence a no máximo um pacote.
- Convenção: domínio invertido em minúsculas, sem hífen.
- `java.lang` é importado implicitamente; pacotes sem declaração ficam no
  "pacote padrão" (evite).

### private

**Categoria:** modificador de acesso.

Restringe o acesso à própria classe (ou, em classes aninhadas, ao escopo do topo).

```java
public class Conta {
    private BigDecimal saldo;               // só Conta acessa
    private void validar() { }
}
```

Notas:
- Em `private` de membros de classe aninhada, o acesso é permitido dentro do
  arquivo compilado (a JVM gera bridges).
- É o padrão recomendado para campos.
- Construtores `private` controlam instanciação (`MathUtil`, singletons, builders).

### protected

**Categoria:** modificador de acesso.

Visível no mesmo pacote e em subclasses (mesmo de outros pacotes).

```java
public class Animal {
    protected String nome;
    protected void respirar() { }
}
```

Notas:

- Subclasse em outro pacote acessa `protected` via `this`/`super`, não via outra
  instância qualquer do supertipo.
- Use para pontos de extensão legítimos; expõe detalhes a subclasses.

### public

**Categoria:** modificador de acesso.

Visível de qualquer lugar.

```java
public class Usuario { public String nome; public void salvar() { } }
```

Notas:

- Classes públicas exigem arquivo com mesmo nome.
- Em interfaces, membros são implicitamente públicos.
- Evite campos públicos mutáveis; prefira `private` + acessores.

### return

**Categoria:** controle de fluxo.

Encerra o método e devolve um valor (ou nada, em `void`).

```java
int soma(int a, int b) { return a + b; }
void avisar() { System.out.println("ok"); return; }
Optional<String> nome() { return Optional.empty(); }
```

Notas:

- Toda rota de um método não `void` precisa retornar ou lançar.
- `return` dentro de `finally` descarta exceções: evite.
- Em lambdas, `return` retorna da lambda; em blocos, precisa de `yield` no switch.

### short

**Categoria:** tipo primitivo.

Inteiro com sinal de 16 bits: -32.768 a 32.767. Wrapper: `Short`.

```java
short s = 30000;
short lido = Short.parseShort("123");
```

Notas:

- Raramente usado fora de I/O binário e arrays compactos.
- Promovido a `int` em aritmética: exige cast para voltar.
- `Short.MIN_VALUE` / `Short.MAX_VALUE` dão os limites.

### static

**Categoria:** modificador.

Membro pertence à classe, não à instância: campos, métodos, blocos de
inicialização, classes aninhadas e imports.

```java
public class Util {
    public static final int MAX = 10;
    private static int contador;

    static { contador = 0; }                 // bloco estático

    public static int proximo() { return ++contador; }

    public static class Aninhada { }
}
```

Notas:

- Método `static` não tem `this` e não acessa membros de instância diretamente.
- Pode ser chamado como `Util.proximo()`.
- Campos estáticos são compartilhados entre todas as instâncias (cuidado em
  concorrência e testes).
- Classes aninhadas `static` não guardam referência à externa.
- Não é possível declarar método `static` abstrato.
- Import estático: `import static java.lang.Math.max;`.

### strictfp

**Categoria:** modificador.

Exige que operações de ponto flutuante sigam estritamente a IEEE 754 (sem
excesso de precisão intermediária).

```java
public strictfp class Calculo {
    public strictfp double media(double a, double b) { return (a + b) / 2; }
}
```

Notas:

- Desde o Java 17, todas as operações são estritas por padrão (JEP 306), então
  `strictfp` é aceito mas redundante.

### super

**Categoria:** referência.

Refere-se à superclasse: chama o construtor dela ou acessa membros sobrescritos.

```java
public class Cachorro extends Animal {
    public Cachorro(String nome) {
        super(nome);              // construtor da superclasse
    }
    @Override public void emitirSom() {
        super.emitirSom();        // comportamento do pai
        System.out.println("latido");
    }
}
```

Notas:

- `super(...)` deve ser a primeira instrução do construtor (se usado).
- Todo construtor chama `super()` implicitamente quando nenhum é indicado.
- `super.metodo()` não é polimórfico: chama a versão da superclasse.

### switch

**Categoria:** controle de fluxo.

Seleciona uma alternativa com base em um valor (statement ou expressão).

```java
switch (status) {
    case ATIVO:
        usar();
        break;
    default:
        ignorar();
}

String texto = switch (status) {
    case ATIVO -> "ativo";
    case INATIVO -> "inativo";
};
```

Notas:

- Aceita `int`/`char`/`byte`/`short`, enum, `String` (7+) e wrappers.
- Não aceita `long`, `float`, `double` nem `boolean`.
- Sem `break`, há fall-through no formato clássico.
- Com setas (`->`), não há fall-through e não se usa `break`.
- Como expressão, precisa ser exaustivo ou ter `default`.
- Java 21: `case null`, padrões de tipo, guardas `when` e record patterns.

### synchronized

**Categoria:** modificador.

Garante exclusão mútua e visibilidade de memória usando o monitor do objeto.

```java
public class Contador {
    private int total;
    public synchronized void incrementar() { total++; }
    public synchronized int valor() { return total; }
}

void metodo() {
    synchronized (this) { total++; }
}
```

Notas:

- Método de instância usa `this`; método estático usa `Classe.class`.
- É reentrante na mesma thread.
- Seções longas bloqueiam todas as threads: mantenha curto e sem I/O.
- Prefira `ReentrantLock`, `AtomicInteger` ou coleções concorrentes quando fizer sentido.
- Em virtual threads, `synchronized` em trecho bloqueante pode causar pinning.

### this

**Categoria:** referência.

Refere-se ao objeto atual (instância) ou chama outro construtor da mesma classe.

```java
public class Pessoa {
    private String nome;
    public Pessoa() { this("sem nome"); }
    public Pessoa(String nome) { this.nome = nome; }
    public Pessoa renomear(String nome) {
        this.nome = nome;
        return this;
    }
}
```

Notas:

- Em lambda, `this` aponta para a classe envolvente (diferente de classe anônima).
- `this(...)` deve ser a primeira instrução do construtor.
- Não existe em métodos `static`.
- Em métodos encadeados, `return this;` habilita fluência.

### throw

**Categoria:** tratamento de exceções.

Lança explicitamente uma exceção.

```java
if (saldo < 0) {
    throw new IllegalStateException("saldo negativo: " + saldo);
}
throw new IllegalArgumentException("id obrigatório");
```

Notas:

- O operando precisa ser `Throwable`.
- Checked exceptions exigem `throws` na assinatura ou tratamento.
- Use mensagens claras e preserve a causa: `throw new MinhaException("ctx", e)`.
- Não use exceções para fluxo normal.

### throws

**Categoria:** tratamento de exceções.

Declara na assinatura do método as exceções checadas que ele pode propagar.

```java
public String ler(Path p) throws IOException {
    return Files.readString(p);
}

public void compat() throws IOException, SQLException { }
```

Notas:

- O chamador deve tratar (`try/catch`) ou propagar (`throws`).
- Não lista unchecked exceptions (embora seja possível declarar).
- Documente com Javadoc `@throws`.
- Sobrescrita não pode lançar exceções checadas mais amplas que a superclasse.

### transient

**Categoria:** modificador.

Exclui um campo da serialização padrão (`Serializable`).

```java
class Sessao implements Serializable {
    private String usuario;
    private transient String senha;   // não é serializada
}
```

Notas:

- Ao desserializar, o campo volta com o valor padrão (`null`, `0`, `false`).
- Só faz sentido com `Serializable`; prefira formatos explícitos (JSON) em APIs.
- Não protege contra acesso: é só exclusão do fluxo serializado.

### try

**Categoria:** tratamento de exceções.

Inicia um bloco protegido; combina com `catch`, `finally` e recursos.

```java
try {
    int x = 10 / divisor;
} catch (ArithmeticException e) {
    log.warn("divisão por zero", e);
} finally {
    limpar();
}

try (var in = Files.newInputStream(p)) {   // try-with-resources
    in.read();
}
```

Notas:

- `try` precisa de pelo menos um `catch` ou `finally` (ou recursos).
- Recursos são fechados automaticamente, em ordem inversa, mesmo com exceção.
- Exceção do corpo é preservada; exceções do fechamento viram suprimidas.

### void

**Categoria:** tipo de retorno.

Indica que o método não retorna valor.

```java
public void imprimir(String s) { System.out.println(s); return; }
```

Notas:

- Não existe variável do tipo `void`; `Void` (wrapper) só aparece em generics
  (`CompletableFuture<Void>`).
- Não confunda `void` com retornar `null`.

### volatile

**Categoria:** modificador.

Garante visibilidade entre threads e impede reordenações no acesso ao campo, mas
não garante atomicidade de operações compostas.

```java
private volatile boolean rodando = true;

void parar() { rodando = false; }

void loop() {
    while (rodando) { /* ... */ }
}
```

Notas:

- Uma escrita `volatile` acontece-antes de uma leitura posterior do mesmo campo.
- `contador++` em campo `volatile` continua em condição de corrida (leitura,
  soma e escrita separadas): use `AtomicInteger` ou `synchronized`.
- Não substitui lock para invariantes de múltiplos campos.
- Referências `volatile` publicam com segurança objetos imutáveis.

### while

**Categoria:** controle de fluxo.

Repete um bloco enquanto a condição for verdadeira.

```java
int i = 0;
while (i < 5) {
    System.out.println(i);
    i++;
}

while (true) { if (sair()) break; }
```

Notas:

- Testa antes de executar: pode executar zero vezes.
- Para "execute ao menos uma vez", use `do/while`.
- Evite laços infinitos sem ponto de saída claro.

### true

**Categoria:** literal booleano.

Uma das duas constantes de `boolean`.

```java
boolean ativo = true;
if (ativo) { }
```

Notas:

- É literal, não palavra-chave.
- Não converta para número: `(int) true` não compila.
- `Boolean.TRUE` é o objeto wrapper correspondente.

### false

**Categoria:** literal booleano.

A outra constante de `boolean`.

```java
boolean pago = false;
while (false) { }   // nunca executa
```

Notas:

- Valor padrão de campos `boolean`.
- `Boolean.FALSE` é o wrapper.

### null

**Categoria:** literal de referência.

Indica que uma variável de referência não aponta para objeto algum.

```java
String s = null;
if (s == null) System.out.println("sem valor");
Objects.requireNonNull(s, "s obrigatório");   // lança NullPointerException
```

Notas:

- É o valor padrão de campos e elementos de arrays de referência.
- Acessar método/campo de `null` lança `NullPointerException`.
- `null == null` é `true`; `null.equals(x)` lança NPE (use `x == null` ou `Objects.equals`).
- `Optional` e coleções vazias evitam parte dos `null`s.
- `List.of(null)` lança NPE; `HashMap` aceita chave/valor nulos
  (`ConcurrentHashMap` não).
- Não é palavra-chave, mas é reservado.

### var

**Categoria:** contextual (Java 10+).

Inferência de tipo para variáveis locais.

```java
var lista = new ArrayList<String>();   // ArrayList<String>
var mapa = new HashMap<String, Integer>();
for (var item : itens) { }
try (var in = Files.newInputStream(p)) { }
```

Notas:

- Só para variáveis locais (incluindo for e try-with-resources).
- Precisa de inicializador; não vale para campos, parâmetros nem retorno.
- Não é tipagem dinâmica: o tipo é fixado em compilação.
- É contextual, não palavra-chave: `int var = 1;` continua válido, mas `var` não pode
  mais ser nome de classe desde o Java 10.
- Não use com `null` (`var x = null` não compila).
- Prefira quando o lado direito deixa o tipo óbvio.

### record

**Categoria:** contextual (estável desde Java 16).

Declara um record: classe de dados imutáveis com acessores, `equals`, `hashCode`
e `toString` gerados.

```java
public record Cliente(long id, String nome) {
    public Cliente {
        Objects.requireNonNull(nome);
        if (id <= 0) throw new IllegalArgumentException("id inválido");
    }
    public String nomeMaiusculo() { return nome.toUpperCase(); }
}
```

Notas:

- É uma classe `final` que estende `Record` implicitamente.
- Componentes geram campos `private final` e acessores com o mesmo nome.
- Construtor compacto valida sem repetir atribuições.
- Imutabilidade superficial (coleções internas ainda podem mudar).
- Pode implementar interfaces, ser genérico, ter métodos e campos estáticos.
- Ótimo para DTOs, chaves e desestruturação com record patterns.

### sealed

**Categoria:** contextual (Java 17+).

Restringe quais tipos podem estender/implementar um tipo.

```java
public sealed interface Forma permits Circulo, Quadrado { }
public final class Circulo implements Forma { }
public final class Quadrado implements Forma { }
```

Notas:

- Requer `permits` (opcional se as subclasses estão no mesmo arquivo).
- Subclasses diretas precisam ser `final`, `sealed` ou `non-sealed`.
- Pode ser aplicado a classes, interfaces e abstract classes.
- Combina com pattern matching exaustivo em `switch`.

### permits

**Categoria:** contextual.

Lista os tipos autorizados a estender/implementar um tipo `sealed`.

```java
public sealed abstract class Animal permits Cachorro, Gato { }
```

Notas:

- Nomes podem ser qualificados (`com.exemplo.Cachorro`).
- Cada tipo listado precisa estar no mesmo módulo (ou pacote, no classpath).
- Se omitido, o compilador infere as subclasses do mesmo arquivo.

### non-sealed

**Categoria:** contextual (Java 17+).

Reabre a herança de um subtipo direto de um tipo `sealed`. É uma palavra com
hífen, não um identificador.

```java
public sealed interface Forma permits Circulo, Outra { }
public final class Circulo implements Forma { }
public non-sealed class Outra implements Forma { }   // qualquer um pode estender
```

Notas:

- Só pode ser usada em subtipo direto de `sealed`.
- Não combine com `final` nem `sealed`.

### yield

**Categoria:** contextual (Java 14+).

Devolve um valor de um bloco dentro de um `switch` expression.

```java
int tamanho = switch (texto) {
    case null -> 0;
    case "" -> 0;
    default -> {
        int n = texto.length();
        yield n;
    }
};
```

Notas:

- Só é necessário em `case X -> { ... }` com bloco que precisa produzir valor.
- Não confunda com `Thread.yield()` (método).
- Em `case X -> expressão`, o valor é implícito.

### module

**Categoria:** contextual (JPMS, Java 9+).

Declara um módulo em `module-info.java`.

```java
module com.noturno.editor {
    requires java.logging;
    exports com.noturno.editor.api;
}
```

Notas:

- Só aparece em `module-info.java`.
- `module` pode ser `open module` para abrir todos os pacotes à reflexão.
- Módulos do JDK: `java.base`, `java.sql`, `java.desktop` etc.

### requires

**Categoria:** contextual (JPMS).

Declara dependência de outro módulo.

```java
module app {
    requires java.sql;
    requires transitive com.noturno.docs;   // repassa a quem depende de app
    requires static org.anotacoes;          // opcional em compilação
}
```

Notas:

- `transitive` expõe a dependência aos consumidores do seu módulo.
- `static` é útil para dependências opcionais (anotações, drivers).
- Sem `requires`, o pacote não é visível mesmo estando no module path.

### transitive

**Categoria:** contextual (JPMS).

Modificador de `requires`: a dependência é repassada a quem depende do módulo atual.

```java
module editor {
    requires transitive com.noturno.docs;   // quem usa editor também enxerga docs
}
```

Notas:

- Use quando o tipo de uma dependência aparece na API pública do módulo.
- Sem `transitive`, consumidores precisam requerer o outro módulo diretamente.

### exports

**Categoria:** contextual (JPMS).

Torna um pacote do módulo visível a outros módulos.

```java
module editor {
    exports com.noturno.editor.api;
    exports com.noturno.editor.spi to com.noturno.plugins;
}
```

Notas:

- Apenas pacotes exportados são acessíveis fora do módulo.
- `exports ... to` limita a módulos específicos.
- Não confunda com `opens`, que permite reflexão profunda.
- Pacotes não exportados continuam acessíveis internamente.

### opens

**Categoria:** contextual (JPMS).

Permite reflexão profunda (inclusive em membros privados) em um pacote.

```java
module app {
    opens com.noturno.app.modelo;
    opens com.noturno.app.dto to com.fasterxml.jackson.databind;
}
```

Notas:

- Necessário para frameworks que usam reflexão (Jackson, Hibernate, JUnit).
- `open module app { }` abre todos os pacotes.
- `exports` não implica `opens`.

### to

**Categoria:** contextual (JPMS).

Restringe `exports`/`opens` a módulos específicos.

```java
exports com.noturno.api to com.noturno.cliente;
opens com.noturno.modelo to hibernate.core;
```

Notas:

- Lista separada por vírgula de nomes de módulos.
- Sem `to`, o pacote é exportado/aberto para todos.

### uses

**Categoria:** contextual (JPMS).

Declara que o módulo consome um serviço via `ServiceLoader`.

```java
module app {
    uses com.noturno.plugin.Plugin;
}

ServiceLoader<Plugin> loader = ServiceLoader.load(Plugin.class);
```

Notas:

- Par do `provides ... with`.
- O serviço precisa estar acessível (módulo requerido/exportado).
- Sem `uses`, o `ServiceLoader` pode não encontrar provedores do módulo.

### provides

**Categoria:** contextual (JPMS).

Declara que o módulo oferece uma implementação de serviço.

```java
module plugins {
    provides com.noturno.plugin.Plugin
            with com.noturno.plugin.PluginJson, com.noturno.plugin.PluginXml;
}
```

Notas:

- A implementação precisa ter construtor público sem argumentos.
- Lista uma ou mais implementações separadas por vírgula.
- Consumidores devem declarar `uses` do serviço.

### with

**Categoria:** contextual (JPMS).

Liga `provides` às implementações concretas do serviço.

```java
provides com.noturno.plugin.Plugin with com.noturno.plugin.PluginJson;
```

Notas:

- Faz parte da sintaxe de `provides ... with`.
- A guarda de padrões em `switch` usa `when`, não `with`.

### open

**Categoria:** contextual (JPMS).

Modificador de módulo: abre todos os pacotes para reflexão.

```java
open module app {
    requires java.sql;
}
```

Notas:

- Equivale a `opens pacote;` para cada pacote.
- Continue exportando explicitamente os pacotes de API.
- É comum em aplicações que usam muitos frameworks de reflexão.

### when

**Categoria:** contextual (Java 21+).

Guarda (condição extra) em um `case` com padrão.

```java
String desc = switch (obj) {
    case Integer i when i > 100 -> "grande";
    case Integer i -> "inteiro";
    case String s when s.isBlank() -> "texto vazio";
    default -> "outro";
};
```

Notas:

- A guarda avalia depois que o padrão casa.
- A ordem dos cases importa: o primeiro que casar vence.
- Não confunda com `while`.

### _

**Categoria:** palavra reservada (Java 9+).

Underscore sozinho é palavra-chave reservada: não pode ser usado como identificador.
Desde o Java 21, nem declarações como `int _ = 1;` compilam (erro de palavra-chave
reservada), e no Java 22+ ele aparece como padrão sem nome (`case Point(_, int y)`,
variável sem uso).

```java
// inválido:
// int _ = 10;

// válido em pattern matching (Java 22+): ignora o componente
// case Ponto(int x, _) -> ...
```

Notas:

- Use nomes significativos; `_` só para valores descartados.
- Em versões intermediárias (9-20), declarar `_` era erro ou aviso.

---

## 21. Glossário

| Termo | Definição |
|---|---|
| **API** | Interface pública de uma biblioteca/serviço (classes, métodos, contratos). |
| **Autoboxing** | Conversão automática entre primitivo e wrapper (`int` ↔ `Integer`). |
| **Bean** | Objeto com campos, construtor sem args e getters/setters (convenção de frameworks). |
| **Bytecode** | Instruções intermediárias produzidas pelo `javac` e executadas pela JVM. |
| **Checked exception** | Exceção que o compilador exige tratar ou declarar. |
| **Classpath** | Lista de diretórios/jars onde a JVM procura classes. |
| **Classe** | Molde que define estado (campos) e comportamento (métodos) de objetos. |
| **Concorrência** | Execução intercalada de tarefas que compartilham recursos. |
| **DAO / Repository** | Padrões que isolam acesso a dados. |
| **Deadlock** | Impasse em que threads esperam recursos umas das outras eternamente. |
| **DTO** | Objeto simples de transporte de dados entre camadas. |
| **Efeito colateral** | Alteração de estado observável causada por uma operação. |
| **Encapsulamento** | Esconder detalhes internos atrás de uma interface. |
| **Erasure** | Apagamento dos tipos genéricos em tempo de execução. |
| **Escopo** | Região do código onde um nome é visível. |
| **Exceção** | Evento anormal que interrompe o fluxo normal, representado por um objeto `Throwable`. |
| **Expressão** | Combinação de valores/operadores que produz um resultado. |
| **Garbage collector** | Componente da JVM que libera objetos inalcançáveis. |
| **Heap** | Área de memória onde vivem os objetos. |
| **Herança** | Relação "é um" entre tipos. |
| **Imutável** | Objeto cujo estado não muda após a construção. |
| **Interface funcional** | Interface com exatamente um método abstrato. |
| **JIT** | Compilação just-in-time de bytecode para código de máquina. |
| **JDK / JRE / JVM** | Kit de desenvolvimento / ambiente de execução / máquina virtual. |
| **JPMS** | Java Platform Module System (módulos). |
| **LTS** | Long-Term Support: versão com suporte estendido. |
| **Lambda** | Função anônima que implementa uma interface funcional. |
| **Método** | Comportamento definido em uma classe/interface. |
| **Null** | Referência ausente; acesso a ela causa `NullPointerException`. |
| **Objeto** | Instância de uma classe. |
| **Overload / Override** | Sobrecarga (assinatura diferente) / sobrescrita (reescreve herança). |
| **POJO** | Plain Old Java Object: classe simples sem dependências de framework. |
| **Polimorfismo** | Mesma operação com implementações diferentes por tipo. |
| **Preview** | Recurso que pode mudar ou sumir antes de ser estável; exige `--enable-preview` no JDK da versão. |
| **Record** | Classe de dados com componentes imutáveis e métodos gerados. |
| **Refatoração** | Mudança estrutural sem alterar comportamento observável. |
| **Serialização** | Converter objeto em bytes (ou formato textual) e vice-versa. |
| **Stream** | Pipeline declarativo e lazy de elementos. |
| **Thread** | Unidade de execução concorrente. |
| **Thread-safe** | Código que funciona corretamente com múltiplas threads. |
| **Unchecked exception** | `RuntimeException`/`Error`: não exigida pelo compilador. |
| **Varargs** | Parâmetro variádico (`String... args`), recebido como array. |
| **Virtual machine** | Software que executa bytecode (JVM). |
| **Wrapper** | Classe que envolve um primitivo (`Integer`, `Double`). |

---

## 22. Erros comuns de compilação e execução

### cannot find symbol

O compilador não conhece o nome usado.

Causas: import ausente, erro de digitação, variável fora de escopo, método
inexistente, dependência não adicionada ao classpath.

```java
// erro: List não importado
List<String> l;
// correção:
import java.util.List;
```

### incompatible types

Atribuição entre tipos incompatíveis, por exemplo `String s = 10;`.

```java
// int x = "10";           // erro
int x = Integer.parseInt("10");

// double d = 3;           // ok (widening)
// int i = 3.5;            // erro: narrowing exige cast
int i = (int) 3.5;
```

### missing return statement

Um método com tipo de retorno não `void` tem caminho que termina sem `return` ou
`throw`.

```java
int dobro(int n) {
    if (n > 0) return n * 2;
    return 0;              // garante todos os caminhos
}
```

### unreachable statement

Código após `return`/`throw`/`break`/`continue` incondicional no mesmo bloco.

```java
int x() {
    return 1;
    // System.out.println("nunca");   // erro
}
```

Também ocorre com `catch` de exceção que não pode ser lançada no `try`.

### variable might not have been initialized

Variável local usada antes de receber valor.

```java
int x;
// System.out.println(x);   // erro
x = 0;
System.out.println(x);
```

Campos têm valor padrão; locais não.

### non-static variable X cannot be referenced from a static context

Método/campo de instância usado dentro de `main` ou método `static`.

```java
int valor = 10;                       // campo de instância
static void m() {
    // System.out.println(valor);     // erro
}
// correções: criar instância, ou declarar valor como static
```

### class X is public, should be declared in a file named X.java

O arquivo precisa ter o mesmo nome da classe pública.

```text
src/Usuario.java   ->  public class Usuario { }
```

### package X does not exist

Import errado, dependência ausente ou estrutura de pastas inconsistente com o
`package`. Verifique o `pom.xml`/`build.gradle` e o classpath.

### NullPointerException (NPE)

Acessou método/campo de referência nula.

```java
String s = null;
// s.length();                        // NPE
if (s != null) s.length();

// Java 14+ ajuda na mensagem com detalhes:
// "Cannot invoke String.length() because s is null"
```

Estratégias: validar cedo (`Objects.requireNonNull`), usar `Optional`, retornar
coleções vazias, evitar retornar `null` de APIs novas.

### ClassCastException

Cast para tipo incompatível.

```java
Object o = "texto";
// Integer i = (Integer) o;            // CCE
if (o instanceof Integer i) { }        // teste antes
```

### ConcurrentModificationException

Coleção modificada durante iteração (não concorrente).

```java
// for (String s : lista) if (s.isEmpty()) lista.remove(s);   // CME
lista.removeIf(String::isEmpty);      // correto
```

### UnsupportedOperationException

Operação não suportada pela implementação: `List.of(...).add(...)`,
`Arrays.asList(...).remove(...)`, `Collections.unmodifiableList(...).add(...)`.

Solução: copie para uma coleção mutável: `new ArrayList<>(lista)`.

### ArrayIndexOutOfBoundsException

Índice fora de `0..length-1`.

```java
int[] v = {1, 2, 3};
// v[3] = 4;                          // erro
for (int i = 0; i < v.length; i++) { }
```

### NumberFormatException

Texto inválido para conversão numérica (`Integer.parseInt("abc")`). Valide ou
trate, e lembre que espaços/decimais com vírgula falham.

### ArithmeticException: / by zero

Divisão inteira (ou resto) por zero. Em `double`, o resultado é `Infinity`/`NaN`.
Verifique o divisor antes.

### StringIndexOutOfBoundsException

`substring`/`charAt` com posição inválida. Confira `length()` e os limites
`substring(inicio, fim)` com `fim` exclusivo.

### StackOverflowError

Recursão profunda demais ou ciclo infinito de chamadas. Reveja o caso-base ou
aumente `-Xss` (com cautela).

### OutOfMemoryError: Java heap space

Heap cheio. Investigar vazamento (heap dump), aumentar `-Xmx` ou reduzir dados
em memória (streaming, paginação).

### IllegalStateException

Método chamado em estado inválido: stream reutilizado,
`Iterator.next()` sem `hasNext()`, builder incompleto, `CompletableFuture` já concluído.

### AssertionError

`assert` falhou com `-ea` habilitado. Corrija a invariante ou o teste.

---

## 23. Cheat sheet

### Tipos

```text
byte(8) short(16) int(32) long(64) float(32) double(64) char(16) boolean
```

### Operadores por precedência (resumo)

```text
. [] () ::  ++ --  ! ~ cast  * / %  + -  << >> >>>  < <= > >= instanceof
== !=  &  ^  |  &&  ||  ?:  = += ...
```

### Comandos essenciais

```bash
javac MinhaClasse.java
java MinhaClasse
java MinhaClasse.java          # executa fonte direto
jar --create --file app.jar --main-class MinhaClasse -C out .
java -jar app.jar
jshell
mvn clean test
gradle test
```

### Estruturas de controle

```java
if (c) { } else if (d) { } else { }
switch (x) { case A -> ...; default -> ...; }
while (c) { }
do { } while (c);
for (int i = 0; i < n; i++) { }
for (T item : colecao) { }
break; continue; return valor;
```

### Declarações

```java
package p;
import java.util.*;
public class Nome {
    private static final int X = 1;
    public static void main(String[] args) { }
    public Nome() { }
    public int metodo(int a) { return a; }
}
```

### Coleções frequentes

```java
List<String> l = new ArrayList<>();       // ordenada, duplicados
Set<String> s = new HashSet<>();          // sem duplicados
Map<String, Integer> m = new HashMap<>(); // chave -> valor
Deque<String> d = new ArrayDeque<>();     // fila/pilha
List<String> imutavel = List.of("a", "b");
```

### Streams

```java
lista.stream()
     .filter(x -> x != null)
     .map(String::trim)
     .sorted()
     .collect(Collectors.toList());

lista.stream().mapToInt(Integer::intValue).sum();
mapa.forEach((k, v) -> System.out.println(k + v));
```

### Datas

```java
LocalDate hoje = LocalDate.now();
LocalDateTime agora = LocalDateTime.now();
Instant instante = Instant.now();
Duration d = Duration.between(inicio, fim);
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd/MM/yyyy");
```

### Arquivos

```java
Path p = Path.of("arquivo.txt");
String todo = Files.readString(p);
List<String> linhas = Files.readAllLines(p);
Files.writeString(p, "texto");
try (var r = Files.newBufferedReader(p)) { }
try (Stream<Path> s = Files.list(p.getParent())) { }
```

### Threads

```java
Thread t = new Thread(() -> { }); t.start(); t.join();
ExecutorService pool = Executors.newFixedThreadPool(4);
Future<Integer> f = pool.submit(() -> 42);
pool.shutdown();

try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    exec.submit(() -> { });
}
CompletableFuture<String> cf = CompletableFuture.supplyAsync(() -> "x");
```

### Exceções

```java
try (var recurso = abrir()) {
    usar(recurso);
} catch (IOException | SQLException e) {
    throw new RuntimeException("contexto", e);
} finally {
    limpar();
}
```

### Genéricos

```java
class Caixa<T extends Number> { T valor; }
void ler(List<? extends Number> origem) { }
void escrever(List<? super Integer> destino) { }
static <K, V> Map<K, V> mapa() { return new HashMap<>(); }
```

### Concorrência rápida

```text
imutável > thread confinada > sincronizado > lock > lock pessimista
AtomicInteger, synchronized, ReentrantLock, BlockingQueue, ConcurrentHashMap
virtual threads: para I/O bloqueante em massa
```

### Record e sealed

```java
public record Ponto(int x, int y) { }
public sealed interface Forma permits Circulo, Quadrado { }
public final class Circulo implements Forma { }
public non-sealed class Outra implements Forma { }
```

### Checklist antes de abrir PR

- [ ] Compila sem warnings relevantes e testes passam.
- [ ] Nomes claros; métodos curtos; sem código comentado esquecido.
- [ ] Recursos fechados (try-with-resources).
- [ ] Exceções com contexto e causa preservada.
- [ ] Sem `null` desnecessário; `equals`/`hashCode` coerentes.
- [ ] Concorrência revisada (campos compartilhados, coleções corretas).
- [ ] Entradas validadas; logs sem dados sensíveis.
- [ ] Dependências novas justificadas e atualizadas.

---

> **Fim da documentação.** Sugestões de melhoria são bem-vindas: mantenha o conteúdo
> em Markdown puro para que o Noturno consiga indexar e exibir os trechos no tooltip.

