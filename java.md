# Documentação de referência Java

> Material didático e de consulta sobre a linguagem Java, a plataforma e o ecossistema.
> Escrito para programadores iniciantes e intermediários, com tabelas, exemplos executáveis
> e notas de armadilhas comuns. Referência principal: **Java 25 (LTS)**, com recursos
> modernos (`var`, `record`, `sealed`, pattern matching, virtual threads) destacados ao
> longo do texto e menções às versões seguintes (Java 26 e 27) na linha do tempo.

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
| 22 | 2024 | FFM API final (`java.lang.foreign`), variáveis e padrões sem nome (`_`), constructors flexíveis (preview) |
| 24 | 2025 | Security Manager permanentemente desabilitado (JEP 486), melhorias em JFR e FFM |
| 25 | 2025 | LTS: `import module`, arquivos-fonte compactos, `ScopedValue` final, corpos flexíveis de construtores, compact object headers |

> Desde o Java 10 há releases a cada seis meses (março e setembro) e uma versão **LTS**
> a cada dois anos (8, 11, 17, 21, 25). Para produção, use a LTS mais recente compatível
> com suas bibliotecas.

### 1.5 Convenções e estilo

- **Pacotes**: minúsculas, domínio invertido (`com.noturno.docs.api`).
- **Classes, interfaces, records, enums**: `PascalCase` (`MinhaClasse`).
- **Métodos e variáveis**: `camelCase` (`calcularTotal`).
- **Constantes**: `UPPER_SNAKE_CASE` (`MAX_RETRIES`).
- **Parâmetros de tipo**: letra maiúscula (`T`, `E`, `K`, `V`).
- **Indentação**: 4 espaços (padrão); chaves na mesma linha.
- **Arquivos**: uma classe pública por arquivo, nome do arquivo igual ao da classe pública.

### 1.6 Distribuições, JEPs e versionamento

O **OpenJDK** é a implementação de referência (código aberto); distribuições como
**Eclipse Temurin**, **Amazon Corretto**, **Azul Zulu**, **Microsoft Build of OpenJDK**
e **Oracle JDK** fornecem builds testados e atualizações de segurança. Para a maioria dos
projetos, qualquer distribuição OpenJDK compatível com a versão alvo é suficiente.

Cada recurso passa por um **JEP** (*JDK Enhancement Proposal*): pode começar como
*incubator* ou *preview* (`--enable-preview`, sujeito a mudanças) até ser finalizado.
Antes de usar um recurso preview em produção, confirme o suporte da sua distribuição e
o impacto de recompilar ao atualizar o JDK.

```bash
java --version
javac --version
java --list-modules                       # módulos disponíveis
javac --release 21 -Xlint:all -Werror App.java
```

- `--release N` compila contra a API pública do JDK N (mesmo rodando em JDK mais novo),
  evitando usar acidentalmente APIs de versões posteriores.
- `-Xlint:all` ativa avisos úteis; `-Werror` transforma avisos em erro.
- `--enable-preview` habilita recursos em preview; o bytecode gerado só roda no mesmo
  JDK (ou posterior com o mesmo estágio de preview).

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

Desde o Java 25, arquivos-fonte compactos (JEP 512) permitem algo como em `Hello.java`:

```java
import module java.base;

void main() {
    System.out.println("Olá, mundo!");
}
```

Não há declaração de classe nem `public static`: o compilador gera uma classe implícita
e o arquivo pode ser executado diretamente com `java Hello.java`. O formato tradicional
continua sendo a base de projetos maiores.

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
- `-encoding UTF-8` fixa a codificação do código-fonte (não dependa do padrão do SO).
- Com Maven: `mvn compile`, `mvn exec:java`. Com Gradle: `gradle run`.

### 2.6 Argumentos, propriedades e variáveis de ambiente

```java
public static void main(String[] args) {
    for (String arg : args) System.out.println(arg);

    String usuario = System.getProperty("user.name");   // -Duser.name=Ana
    String token = System.getenv("API_TOKEN");          // variável de ambiente
}
```

- `args` contém os argumentos **após** o nome da classe: `java App "Ana Maria" 42`.
- `-Dnome=valor` define propriedades do sistema (`System.getProperty`); use para
  configuração simples, nunca para segredos (visíveis na linha de comando).
- `System.getenv` lê variáveis de ambiente; é o lugar adequado para segredos em produção.
- `args` nunca é `null`, mas pode estar vazio; valide `args.length` antes de indexar.

### 2.7 import de módulos (Java 25)

Além de `import` por classe ou wildcard, o Java 25 permite importar os pacotes
exportados de um módulo inteiro (JEP 511):

```java
import module java.base;    // List, Map, String, Files...
import module java.sql;     // Connection, DriverManager (e transitivos)
```

Ele substitui listas longas de imports e funciona tanto em arquivos com classes
quanto em arquivos-fonte compactos. Use com moderação: `import module java.base;`
traz centenas de nomes e pode mascarar conflitos de nomes simples.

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

### 3.7 Armadilhas de literais e expressões

| Expressão | Resultado | Por quê |
|---|---|---|
| `'a' + 'b'` | `195` (`int`) | `char` é promovido a `int` antes da soma |
| `"a" + 'b'` | `"ab"` | presença de `String` ativa concatenação |
| `0x80000000` | `-2147483648` | literal hexadecimal de 32 bits com sinal |
| `3000000000` | erro de compilação | excede `int`; use `3000000000L` |
| `1_000_000_000 * 3` | overflow silencioso | operação feita em `int`; use `long` ou `Math.multiplyExact` |
| `7 / 2` | `3` | divisão inteira trunca; `7 / 2.0` dá `3.5` |
| `-7 % 2` | `-1` | o sinal do resto segue o dividendo |
| `0.1 + 0.2 == 0.3` | `false` | ponto flutuante binário não é exato |

Outras notas:

- `NaN` propaga-se por operações aritméticas e `NaN != NaN`; teste com `Double.isNaN`.
- `1.0 / 0.0` resulta em `Infinity`; `1 / 0` lança `ArithmeticException`.
- `i += 1L` compila mesmo com `int i`: a atribuição composta insere um cast implícito
  (`i = (int)(i + 1L)`), podendo perder dados sem aviso.
- Em text blocks, a indentação comum é removida; `\s` preserva um espaço no fim da
  linha e `\` no fim da linha suprime a quebra de linha.
- Sequências `\uXXXX` são processadas **antes** da análise léxica: `"\u000A"` vira uma
  quebra de linha literal dentro da string e não compila.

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

- `List<?>` é "uma lista de algum tipo desconhecido": pode ler como `Object`, mas só
  pode adicionar `null`. Não confunda com `List<Object>`, que aceita qualquer objeto.
- Limites múltiplos: `<T extends Number & Comparable<T>>` (a classe vem sempre primeiro).
- **Heap pollution**: `List<String>[]` não pode ser criado; varargs genéricos geram
  aviso e por isso métodos como `List.of` e `Arrays.asList` usam `@SafeVarargs`.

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

Métodos úteis (Java 9/11+):

```java
Optional<String> nome = buscar("42").filter(n -> !n.isBlank());
nome.isEmpty();                              // Java 11: !isPresent()
nome.or(() -> Optional.of("anônimo"));       // alternativa lazy
nome.ifPresentOrElse(System.out::println, () -> System.out.println("sem nome"));
Stream<String> rs = buscar("42").stream();   // integra com Streams
```

### 4.12 BigDecimal, BigInteger e Math

Para valores decimais exatos (dinheiro, juros, impostos), use `BigDecimal`; para
inteiros arbitrariamente grandes, `BigInteger`. Ambos são **imutáveis**.

```java
BigDecimal preco = new BigDecimal("19.90");   // correto: a partir de String
BigDecimal errado = new BigDecimal(19.90);    // evite: carrega a imprecisão do double
BigDecimal total = preco.multiply(new BigDecimal("3")).setScale(2, RoundingMode.HALF_UP);

BigDecimal a = new BigDecimal("1.0"), b = new BigDecimal("1.00");
a.equals(b);        // false: escalas diferentes
a.compareTo(b);     // 0: mesmo valor numérico (use para comparar)

BigInteger fatorial = BigInteger.ONE;
for (int i = 2; i <= 20; i++) fatorial = fatorial.multiply(BigInteger.valueOf(i));
```

- Prefira `BigDecimal.valueOf(double)` a `new BigDecimal(double)` quando o valor
  vier de um `double`: ele usa a representação decimal canônica (`"19.9"`).
- Sempre defina `scale` e `RoundingMode` em divisões e arredondamentos; `divide` sem
  escala pode lançar `ArithmeticException` (dízima periódica).
- `Math` oferece utilitários primitivos: `max`, `min`, `abs`, `clamp` (Java 21),
  `Math.addExact`/`multiplyExact` (lançam em overflow) e `Math.hypot`.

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

Ao carregar/instanciar uma hierarquia, a superclasse é sempre inicializada antes da
subclasse:

1. Campos estáticos e blocos `static` da superclasse, depois os da subclasse (na ordem
   em que aparecem no arquivo).
2. Campos de instância e blocos de instância da superclasse, depois `super(...)`.
3. Campos de instância e blocos de instância da subclasse, depois o corpo do construtor.

```java
class Ordem {
    static { System.out.println("1 static"); }
    { System.out.println("2 instância"); }
    Ordem() { System.out.println("3 construtor"); }
}
```

Armadilha de inicialização estática circular (o campo lido ainda está com o valor
padrão):

```java
class Circular {
    static int a = b + 1;   // b ainda é 0 -> a = 1
    static int b = 5;
}
```

Desde o Java 25 (JEP 513, corpos flexíveis de construtores), é possível executar
instruções **antes** de `super(...)` ou `this(...)`, desde que não acessem `this`,
`super` nem membros de instância do objeto em construção:

```java
class Pessoa {
    Pessoa(String nome) {
        if (nome == null) throw new IllegalArgumentException("nome obrigatório");
        super();   // válido no Java 25: validação antes da chamada ao super
    }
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

### 6.12 Pattern matching em instanceof e record patterns

Desde o Java 16, `instanceof` pode declarar a variável já convertida, inclusive em
expressões compostas (o padrão só entra em escopo quando a condição é verdadeira):

```java
if (obj instanceof String s && !s.isBlank()) {
    System.out.println(s.length());          // s já é String
}
if (!(obj instanceof String s)) return;
System.out.println(s.toUpperCase());         // s continua em escopo após o return
```

Com Java 21+, record patterns desestruturam componentes (aninhados ou não) e `_`
descarta componentes sem uso (Java 22+):

```java
record Pessoa(String nome, Endereco endereco) { }
record Endereco(String cidade, String cep) { }

if (obj instanceof Pessoa(String nome, Endereco("São Paulo", _))) {
    System.out.println(nome + " mora em São Paulo");
}
```

- Padrões em `switch` aceitam tipos, records, guardas `when` e `case null` (ver 6.4).
- A hierarquia `sealed` + pattern matching permite `switch` exaustivo sem `default`:
  o compilador avisa se uma nova subclasse for adicionada.
- Padrões primitivos em `instanceof`/`switch` seguem em preview no Java 25.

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

Tradicionalmente `super(...)` (ou `this(...)`) era a primeira instrução do construtor.
Desde o Java 25 (JEP 513), instruções que não acessam `this`/`super` nem membros de
instância podem vir antes da chamada explícita — útil para validar argumentos antes de
invocar a superclasse (ver 5.6).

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
- Desde o Java 9, interfaces podem ter métodos `private` e `private static` para
  compartilhar código entre métodos `default` sem expor a API.
- Resolva conflitos de `default` sobrescrevendo o método ou usando `Interface.super.metodo()`:

```java
interface A { default String tag() { return "A"; } }
interface B { default String tag() { return "B"; } }
class C implements A, B {
    @Override public String tag() { return A.super.tag() + B.super.tag(); }
}
```

- Se uma interface `default` conflita com um método concreto da superclasse, a
  superclasse vence (*class wins*); para forçar a interface, sobrescreva na classe.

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
- Em classes não `final`, `instanceof` (como no exemplo) costuma ser preferível a
  `getClass() != o.getClass()` porque preserva a substituibilidade entre subtipos —
  mas exige cuidado com simetria se subclasses adicionarem campos ao `equals`.
- `Object.clone()` é problemático (superficial, depende de `Cloneable`, lança
  `CloneNotSupportedException`): prefira construtor de cópia, `record` ou `List.copyOf`.
- `Object.finalize()` está depreciado para remoção desde o Java 18 (JEP 421):
  use try-with-resources e `Cleaner` para liberação de recursos não gerenciados.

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
| **Chain of Responsibility** | Passar requisição por uma cadeia de handlers | filtros Servlet/Middleware |
| **Template Method** | Esqueleto de algoritmo com passos variáveis | `AbstractList`, callbacks de ciclo de vida |
| **State** | Comportamento muda conforme o estado | máquina de estados de pedido |
| **Proxy** | Controlar acesso a outro objeto | `Proxy` dinâmico, proxies de transação |
| **Command** | Encapsular uma ação como objeto | `Runnable`, `Callable`, filas de tarefas |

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

### 8.10 Suppressed exceptions e rethrow preciso

Quando `try-with-resources` fecha vários recursos e tanto o corpo quanto o fechamento
falham, a exceção do corpo é a principal e as do fechamento ficam anexadas como
**suprimidas**:

```java
try (Recurso r = abrir()) {
    throw new IllegalStateException("falha no processamento");
} catch (IllegalStateException e) {
    for (Throwable t : e.getSuppressed()) {
        log.warn("falha ao fechar recurso", t);
    }
    throw e;
}
```

Desde o Java 7, `catch (IOException e) { throw e; }` mantém o tipo preciso da
exceção checada se o método declarar `throws IOException` (ou subtipos):

```java
public String ler(Path p) throws IOException {
    try {
        return Files.readString(p);
    } catch (IOException e) {
        log.error("falha ao ler {}", p, e);
        throw e;                 // não precisa declarar Exception
    }
}
```

Use `addSuppressed` / `getSuppressed` em código de biblioteca que precisa preservar
múltiplas falhas sem perder a causa raiz.

### 8.11 Erros de vinculação e inicialização

Nem toda falha é uma exceção comum:

| Erro | Quando ocorre |
|---|---|
| `ExceptionInInitializerError` | falha ao executar um inicializador estático (`static { ... }`) |
| `NoClassDefFoundError` | classe existia na compilação mas faltou (ou falhou ao inicializar) em execução |
| `NoSuchMethodError` / `NoSuchFieldError` | incompatibilidade binária entre versões de dependências |
| `LinkageError` | classe carregada com incompatibilidade de definição (ex.: loaders diferentes) |

São `Error`, não `Exception`: em geral indicam problema de build/classpath ou de
inicialização, não algo para "capturar e seguir".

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

Outros métodos atômicos/úteis de `Map` (Java 8+): `putIfAbsent(k, v)`,
`computeIfPresent(k, fn)`, `compute(k, fn)`, `replace(k, v)`, `replaceAll(fn)`,
`Map.ofEntries(Map.entry("a", 1), ...)`, `Map.copyOf(origem)` e `Map.of()` (vazio).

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

### 9.11 Utilitários Collections e ListIterator

A classe `java.util.Collections` reúne operações sobre coleções existentes:

```java
Collections.sort(lista);                       // ou lista.sort(null)
Collections.reverse(lista);
Collections.shuffle(lista);                    // ou shuffle(lista, ThreadLocalRandom.current())
Collections.rotate(lista, 2);
Collections.swap(lista, 0, 1);
Collections.fill(lista, "x");
int pos = Collections.binarySearch(listaOrdenada, "ana");  // requer ordem
List<String> vazio = Collections.emptyList();
List<String> um = Collections.singletonList("único");
List<String> vista = Collections.unmodifiableList(lista);  // visão, não cópia
```

- `subList(a, b)` retorna uma **visão** do intervalo `[a, b)`: alterações refletem na
  lista original; para cópia independente, use `new ArrayList<>(lista.subList(a, b))`.
- `ListIterator` permite navegar nos dois sentidos e alterar elementos durante a
  iteração (`add`, `set`, `remove`, `hasPrevious`, `previous`):

```java
ListIterator<String> it = lista.listIterator();
while (it.hasNext()) {
    if (it.next().isBlank()) it.remove();
}
```

- Para buscas rápidas em listas grandes e ordenadas, `binarySearch` é O(log n), mas
  inserções em `ArrayList` continuam O(n).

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

### 10.11 Criando streams e operações avançadas

```java
Stream<String> vazio = Stream.empty();
Stream<String> um = Stream.of("a", "b");
Stream<String> talvez = Stream.ofNullable(podeSerNulo);     // Java 9
Stream<String> juntos = Stream.concat(a.stream(), b.stream());

Stream.iterate(1, n -> n + 2).limit(5).forEach(System.out::println); // 1 3 5 7 9
Stream.iterate(1, n -> n <= 8, n -> n * 2).forEach(System.out::println); // Java 9
Stream.generate(() -> ThreadLocalRandom.current().nextInt()).limit(3);

// achatar Optional sem ifPresent
List<String> nomes = pessoas.stream().flatMap(p -> p.apelido().stream()).toList();

IntSummaryStatistics stats = IntStream.of(3, 7, 10).summaryStatistics();
System.out.println(stats.getCount() + " " + stats.getAverage() + " " + stats.getMax());

List<String> imutavel = nomes.stream().collect(Collectors.toUnmodifiableList());
Map<Integer, List<String>> agrupado = nomes.stream()
        .collect(Collectors.groupingByConcurrent(String::length));
```

- `Stream.iterate`/`generate` criam streams **infinitos**: sempre aplique `limit`,
  `takeWhile` ou uma operação de curto-circuito (`findFirst`, `anyMatch`).
- `peek` e `map` só executam quando uma operação terminal é chamada; pipelines são lazy.
- `Stream` (diferente de `List`) não é `Iterable` reutilizável, mas `stream.iterator()`
  permite integração pontual com código legado.

### 10.12 Lambdas e exceções checadas

Interfaces funcionais do JDK (`Function`, `Predicate`, `Consumer`...) **não declaram
exceções checadas**. Ao chamar código que lança `IOException`, envolva ou declare uma
interface funcional própria:

```java
// envelope com unchecked
Function<Path, String> ler = p -> {
    try { return Files.readString(p); }
    catch (IOException e) { throw new UncheckedIOException(e); }
};

// interface funcional própria quando o chamador pode tratar
@FunctionalInterface
interface Leitor {
    String ler(Path p) throws IOException;
}
```

Evite "sneaky throw" (relançar checked sem declarar via genéricos): quebra a
expectativa de quem chama a lambda e torna o tratamento de erros imprevisível.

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

### 11.7 Clock, testabilidade e ajustes

Em vez de `LocalDate.now()` espalhado pelo código, injete um `Clock`: isso torna
testes determinísticos e permite fixar fuso/instante em um ponto só.

```java
Clock relogio = Clock.fixed(Instant.parse("2026-12-21T12:00:00Z"), ZoneOffset.UTC);
LocalDate hoje = LocalDate.now(relogio);          // sempre 2026-12-21
LocalDate fimDoMes = hoje.with(TemporalAdjusters.lastDayOfMonth());
LocalDate proximaSegunda = hoje.with(TemporalAdjusters.next(DayOfWeek.MONDAY));

Instant inicio = Instant.now();
// ... operação ...
Duration decorrido = Duration.between(inicio, Instant.now());   // use para medir tempo
```

> Para medir duração com precisão de chamadas rápidas, prefira `System.nanoTime()`
> a `Instant.now()` (o relógio de parede pode sofrer ajustes NTP).

### 11.8 Formatação estrita, DST e armadilhas

```java
DateTimeFormatter estrito = DateTimeFormatter.ofPattern("dd/MM/yyyy")
        .withResolverStyle(ResolverStyle.STRICT);
// com STRICT, use "uuuu" (ano proléptico) em vez de "yyyy" (ano de era):
DateTimeFormatter isoEstrito = DateTimeFormatter.ofPattern("uuuu-MM-dd")
        .withResolverStyle(ResolverStyle.STRICT);
```

- `yyyy` é *year-of-era* e com `ResolverStyle.STRICT` exige era (`GG`); `uuuu`
  é o ano astronômico e funciona sem era.
- Horário de verão cria **lacunas** (horas que não existem) e **sobreposições**
  (hora que acontece duas vezes). `ZonedDateTime` resolve automaticamente; quando
  precisar escolher, use `withEarlierOffsetAtOverlap()` / `withLaterOffsetAtOverlap()`.
- `Duration` mede tempo exato (segundos/nanos); `Period` mede anos/meses/dias no
  calendário (um "mês" depende do mês de partida). Não misture os dois sem conversão.
- `YearMonth` e `MonthDay` modelam bem vencimento de cartão e aniversário sem ano.
- `Instant` não tem fuso: para formatar em fuso local, converta com
  `atZone(ZoneId)` antes de aplicar o padrão.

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

### 12.7 Percorrer diretórios: Files.walk e FileVisitor

```java
try (Stream<Path> arvore = Files.walk(Path.of("src"), 3)) {   // profundidade máxima 3
    arvore.filter(Files::isRegularFile)
          .filter(p -> p.toString().endsWith(".java"))
          .forEach(System.out::println);
}

try (Stream<Path> encontrados = Files.find(Path.of("src"), 10,
        (p, attrs) -> attrs.isRegularFile() && attrs.size() > 1024)) {
    encontrados.forEach(System.out::println);
}
```

Para controle fino (entrar ou não em uma pasta, tratar falhas de permissão), use
`SimpleFileVisitor`:

```java
Files.walkFileTree(raiz, new SimpleFileVisitor<>() {
    @Override public FileVisitResult visitFile(Path f, BasicFileAttributes a) {
        System.out.println(f + " (" + a.size() + " bytes)");
        return FileVisitResult.CONTINUE;
    }
    @Override public FileVisitResult visitFileFailed(Path f, IOException e) {
        log.warn("não foi possível ler {}", f, e);
        return FileVisitResult.CONTINUE;   // não interrompe a varredura
    }
});
```

> `Files.list`, `Files.walk` e `Files.find` abrem diretórios do SO: **sempre feche o
> `Stream` com try-with-resources**, senão há vazamento de file descriptors.

### 12.8 Canais e ByteBuffer (NIO)

Para I/O de baixo nível, `Channel` trabalha com `ByteBuffer`:

```java
try (FileChannel canal = FileChannel.open(Path.of("dados.bin"), StandardOpenOption.READ)) {
    ByteBuffer buf = ByteBuffer.allocate(8192);
    while (canal.read(buf) != -1) {
        buf.flip();                     // modo leitura: limit = posição, pos = 0
        while (buf.hasRemaining()) processar(buf.get());
        buf.clear();                    // modo escrita no buffer
    }
}
```

- Ciclo de um `ByteBuffer`: `put` (escrita) → `flip` → `get` (leitura) → `clear`
  (ou `compact` para preservar bytes não lidos).
- `FileChannel.position(...)` permite leitura/escrita aleatória; `size()` e `truncate()`
  também estão disponíveis.
- `FileChannel.map(MapMode.READ_ONLY, 0, tamanho)` cria um `MappedByteBuffer`
  (memory-mapped file): rápido para arquivos grandes, mas o desmapeamento depende do GC.

### 12.9 HTTP client (java.net.http, Java 11+)

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .followRedirects(HttpClient.Redirect.NORMAL)
        .build();

HttpRequest req = HttpRequest.newBuilder(URI.create("https://api.exemplo.com/pedidos/42"))
        .timeout(Duration.ofSeconds(10))
        .header("Accept", "application/json")
        .GET()
        .build();

HttpResponse<String> resp = client.send(req, HttpResponse.BodyHandlers.ofString());
System.out.println(resp.statusCode() + " " + resp.body());

// requisição POST assíncrona
HttpRequest post = HttpRequest.newBuilder(uri)
        .header("Content-Type", "application/json")
        .POST(HttpRequest.BodyPublishers.ofString("{\"id\":42}"))
        .build();
CompletableFuture<HttpResponse<String>> futuro =
        client.sendAsync(post, HttpResponse.BodyHandlers.ofString());
```

- `BodyHandlers`: `ofString`, `ofFile(Path)`, `ofInputStream`, `ofByteArray`, `discarding`.
- `BodyPublishers`: `ofString`, `ofFile`, `ofInputStream`, `noBody`.
- `sendAsync` devolve `CompletableFuture`; combine com `orTimeout` (Java 9+) e tratamento
  de `IOException`/`InterruptedException` em `send`.
- Suporta HTTP/2 por padrão e usa um pool de conexões interno; configure timeouts sempre.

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
- `thenApply` transforma o valor; `thenCompose` encadeia outra `CompletableFuture`
  (evita `CompletableFuture<CompletableFuture<T>>`); `thenCombine` junta duas;
  `handle` trata sucesso e falha; `exceptionally` só trata falha.
- `allOf(cf1, cf2).join()` espera todas; `anyOf(...).join()` espera a primeira.
- `orTimeout(d, unit)` e `completeOnTimeout(valor, d, unit)` (Java 9+) limitam esperas.
- Passe um executor explícito quando não quiser o `ForkJoinPool.commonPool`.

```java
CompletableFuture<String> perfil = CompletableFuture
        .supplyAsync(() -> buscarPerfil(id), executor)
        .thenCompose(p -> buscarEndereco(p).thenApply(e -> p + " - " + e))
        .orTimeout(3, TimeUnit.SECONDS)
        .exceptionally(e -> "indisponível");
```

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

Prevenção: adquira locks **sempre na mesma ordem** (por exemplo, por id), use
`tryLock` com timeout, reduza o número de locks e prefira `java.util.concurrent`.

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

### 13.14 ScopedValue (Java 25+)

Substitui `ThreadLocal` para dados imutáveis válidos durante uma chamada (*dynamic
scope*). O valor é definido para um trecho e propagado automaticamente a tarefas
filhas — sem risco de esquecer o `remove()`:

```java
private static final ScopedValue<String> USUARIO = ScopedValue.newInstance();

void atender(String id) {
    ScopedValue.where(USUARIO, id).run(() -> processarPedido());
    // ou, se o corpo retorna valor:
    String nome = ScopedValue.where(USUARIO, id).call(() -> carregarNome());
}

void processarPedido() {
    log.info("pedido de {}", USUARIO.get());   // lê o valor do escopo atual
}
```

- `ScopedValue` é imutável (não tem `set`) e não vaza entre requisições.
- Combina com virtual threads e concorrência estruturada; fora do escopo, `get()`
  lança `NoSuchElementException` (use `isBound()` para checar).
- Finalizado no Java 25 (JEP 506); em versões 21–24 esteve em preview.

### 13.15 ThreadLocal: cuidados

```java
private static final ThreadLocal<SimpleDateFormat> FMT =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("dd/MM/yyyy"));
```

- Útil para objetos **não thread-safe** por thread ou contexto legado (ex.: transação).
- Em pools de threads (servidores), a thread não morre: **sempre chame `remove()`**
  em um `finally`, senão dados de uma requisição vazam para a próxima e objetos
  retidos causam vazamento de memória.
- `InheritableThreadLocal` copia o valor para threads filhas criadas com `new Thread`,
  mas **não** funciona de forma confiável com pools/virtual threads; prefira
  `ScopedValue` em código novo.

### 13.16 Concorrência estruturada (preview no Java 25)

`StructuredTaskScope` (JEP 505, preview) agrupa tarefas filhas cujo ciclo de vida
fica ligado ao escopo que as criou: a execução não passa do `close` enquanto todas
as filhas terminarem, e uma falha cancela as demais e é propagada sem se perder.

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

try (var scope = StructuredTaskScope.open()) {   // joiner padrão: todas devem suceder
    Subtask<String> perfil = scope.fork(() -> buscarPerfil(id));
    Subtask<List<Item>> itens = scope.fork(() -> buscarItens(id));
    scope.join();                                 // lança FailedException se alguma falhar
    return new Resumo(perfil.get(), itens.get());
} catch (StructuredTaskScope.FailedException e) {
    throw new RuntimeException("falha ao carregar resumo", e.getCause());
}
```

- O Java 25 remodelou a API como uma *sealed interface* com `open(...)` e `Joiner`
  (`StructuredTaskScope.Joiner.anySuccessfulResultOrThrow()` para "primeira que
  suceder", `allSuccessfulOrThrow()` etc.); as subclasses `ShutdownOnFailure` /
  `ShutdownOnSuccess` do Java 21–24 não existem mais.
- Configuração opcional via `open(joiner, cfg -> cfg.withTimeout(Duration.ofSeconds(5)))`
  ou `withThreadFactory(...)`; os limites aparecem como `TimeoutException` no `join()`.
- Escopo e `ScopedValue` combinam-se: as ligações de escopo são herdadas pelas filhas.
- Como está em preview, exige `--enable-preview`; use `CompletableFuture` ou
  `ExecutorService` para código que precisa de estabilidade.

---

## 14. Anotações e reflexão

Anotações são metadados associados a declarações e tipos; reflexão permite inspecionar
e manipular classes em tempo de execução. Juntas, são a base de JUnit, Jackson, Hibernate,
Spring e muitos outros frameworks.

### 14.1 Anotações embutidas (`java.lang`)

| Anotação | Aplicação | Efeito |
|---|---|---|
| `@Override` | método | compilador valida a sobrescrita (também de método de interface) |
| `@Deprecated` | tipo, membro, módulo | marca API obsoleta; `since` documenta desde quando, `forRemoval` sinaliza remoção futura |
| `@SuppressWarnings` | qualquer declaração | silencia categorias de aviso do compilador no escopo anotado |
| `@FunctionalInterface` | interface | valida que há exatamente um método abstrato |
| `@SafeVarargs` | construtor ou método `static`/`final`/`private` | promete não modificar (nem expor) o array de varargs, suprimindo o aviso de heap pollution |
| `@Native` | campo `static final` | gera constante nativa no cabeçalho JNI (pouco comum) |

```java
@Deprecated(since = "17", forRemoval = true)
public void metodoAntigo() { }

@SuppressWarnings({"unchecked", "rawtypes"})
void converter(List origem) { /* ... */ }
```

- Use `-Xlint:deprecation` e `-Xlint:removal` no `javac` para localizar usos;
  `-Xlint:all` ativa todas as categorias (`unchecked`, `fallthrough`, `serial`, ...).
- `@SuppressWarnings` deve cobrir o **menor escopo possível** (o método, não a classe toda).
- `@SafeVarargs` não é permitido em método de instância não `final` (antes do Java 9
  também não era permitido em `private`).

### 14.2 Meta-anotações e políticas

| Meta-anotação | Efeito |
|---|---|
| `@Retention` | define até que fase a anotação sobrevive |
| `@Target` | restringe onde pode ser aplicada |
| `@Documented` | inclui a anotação no Javadoc gerado |
| `@Inherited` | `getAnnotation` procura na superclasse (só em declarações de classe) |
| `@Repeatable` | permite aplicar a mesma anotação várias vezes no mesmo elemento |

**`RetentionPolicy`**:

| Política | Onde fica | Visível por reflexão? |
|---|---|---|
| `SOURCE` | só no código-fonte (`@Override`, `@SuppressWarnings`) | não |
| `CLASS` (**padrão**) | gravada no `.class`, descartada pela JVM | não |
| `RUNTIME` | gravada no `.class` e mantida pela JVM | **sim** |

**`ElementType`** (principais): `TYPE` (classe/interface/enum/record), `FIELD`,
`METHOD`, `PARAMETER`, `CONSTRUCTOR`, `LOCAL_VARIABLE`, `ANNOTATION_TYPE`, `PACKAGE`,
`TYPE_PARAMETER` (Java 8), `TYPE_USE` (Java 8), `MODULE` (Java 9),
`RECORD_COMPONENT` (Java 16). Sem `@Target`, a anotação vale para todo contexto de
declaração **exceto** parâmetros de tipo e usos de tipo.

Ressalvas importantes:

- `@Inherited` **não** funciona em interfaces, métodos, campos ou construtores, e
  `getDeclaredAnnotation` ignora a herança mesmo em classes.
- `@Repeatable(Container.class)` exige que `Container` tenha um elemento `value()` do
  tipo array da anotação repetível, com `@Retention`/`@Target` pelo menos tão amplos.

### 14.3 Declarando anotações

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

Regras de `@interface`:

- Compila para uma interface que estende implicitamente `java.lang.annotation.Annotation`
  (não pode usar `extends`).
- Cada elemento é um método **sem parâmetros e sem `throws`**; o tipo de retorno só
  pode ser primitivo, `String`, `Class`, enum, outra anotação ou array desses tipos
  (sem generics).
- `default` define o valor quando o elemento é omitido; **não pode ser `null`**.
- Anotação sem elementos é chamada *marker* (`@FunctionalInterface`, por exemplo).
- Podem declarar constantes `public static final`.

Exemplo de anotação repetível:

```java
@Repeatable(Valores.class)
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Valor { String value(); }

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Valores { Valor[] value(); }

@Valor("a") @Valor("b")
void executar() { }

// na reflexão:
for (Valor v : metodo.getAnnotationsByType(Valor.class)) {
    System.out.println(v.value());
}
```

### 14.4 Anotações de tipo e nulidade (JSR 308)

Desde o Java 8, `@Target(ElementType.TYPE_USE)` permite anotar **usos de tipo**, e
`TYPE_PARAMETER`, declarações de parâmetros de tipo:

```java
List<@NonNull String> nomes = new ArrayList<>();
String texto = (@NonNull String) objeto;
String s = new @NonNull String("ok");

// parâmetro de receptor (self type)
public class Caixa {
    public void abrir(Caixa this) { }
}
```

- `TYPE_USE` cobre tipos em declarações, generics, casts, `new`, `extends`,
  `implements`, `throws`, arrays e receptores; `TYPE_PARAMETER` cobre `<@Anotado T>`.
- O JDK **não** fornece `@NonNull`/`@Nullable` padrão. Para análise estática de null,
  use **JSpecify** (`@NullMarked`, `@Nullable`), Checker Framework, JetBrains
  Annotations ou SpotBugs com NullAway/Error Prone.
- Anotações `TYPE_USE` podem ser lidas com `getAnnotatedType()`/`getAnnotatedReturnType()`.

### 14.5 Reflexão: `Class<?>` e inspeção

```java
Class<?> c1 = Pessoa.class;                       // literal (carrega a classe, se necessário)
Class<?> c2 = pessoa.getClass();                  // objeto
Class<?> c3 = Class.forName("com.exemplo.Pessoa"); // por nome, com class loader
Class<?> c4 = Class.forName("com.exemplo.Pessoa", false, loader); // sem inicializar

Class<?> prim = int.class;                        // ou Integer.TYPE
Class<?> arr = String[].class;
```

Métodos de inspeção (família `get*` vs `getDeclared*`):

| Método | O que retorna |
|---|---|
| `getMethods()` / `getDeclaredMethods()` | públicos (inclui herdados) / **todos** os da classe (inclui privados) |
| `getFields()` / `getDeclaredFields()` | campos públicos herdados / todos os campos da classe |
| `getConstructors()` / `getDeclaredConstructors()` | construtores públicos / todos |
| `getMethod(nome, tipos...)` | um método público (herdado), por assinatura |
| `getAnnotation(Tipo.class)` / `getAnnotationsByType(Tipo.class)` | anotação presente (ou herdada) / repetíveis |
| `getDeclaredAnnotation(...)` / `getDeclaredAnnotations()` | apenas anotações diretamente declaradas |
| `getParameterAnnotations()` / `getAnnotatedType()` | anotações em parâmetros / em usos de tipo |
| `getGenericReturnType()` / `getGenericParameterTypes()` | assinatura genérica (antes do erasure) |
| `getModifiers()`, `getSuperclass()`, `getInterfaces()`, `getModule()` | metadados estruturais |

```java
for (Method m : c.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Auditavel.class)) {
        Auditavel a = m.getAnnotation(Auditavel.class);
        System.out.println(m.getName() + " -> " + a.valor());
    }
}

if (c.isRecord()) { for (RecordComponent rc : c.getRecordComponents()) { /* ... */ } }
if (c.isSealed()) { for (Class<?> sub : c.getPermittedSubclasses()) { /* ... */ } }
```

### 14.6 Invocação, campos e acesso controlado

```java
Object instancia = c.getDeclaredConstructor().newInstance();
Method m = c.getDeclaredMethod("salvar");
try {
    m.invoke(instancia);
} catch (InvocationTargetException e) {
    throw new RuntimeException("falha em salvar", e.getCause()); // causa real da exceção
}

Field f = c.getDeclaredField("nome");
f.setAccessible(true);            // ou f.canAccess(instancia) antes
f.set(instancia, "Ana");
Object valor = f.get(instancia);
```

- `Method.invoke` e `Constructor.newInstance` empacotam qualquer exceção do código
  chamado em `InvocationTargetException`: **sempre examine `getCause()`**.
- `setAccessible(true)` permite acesso a membros privados, mas está sujeito ao
  encapsulamento do JPMS: sem `opens` no módulo, lança `InaccessibleObjectException`
  (ou `IllegalAccessException`). Use `canAccess(obj)` / `trySetAccessible()` para checar.
- `Array.newInstance(tipo, tamanho)` cria arrays dinamicamente.
- `Proxy.newProxyInstance` + `InvocationHandler` criam implementações dinâmicas de
  interfaces (é assim que instâncias de anotações são materializadas pela JVM):

```java
Repositorio repo = (Repositorio) Proxy.newProxyInstance(
        Repositorio.class.getClassLoader(),
        new Class<?>[]{Repositorio.class},
        (proxy, metodo, args) -> {
            System.out.println("chamando " + metodo.getName());
            return null;
        });
```

### 14.7 Reflexão moderna: MethodHandle, VarHandle e StackWalker

`MethodHandle` e `VarHandle` (java.lang.invoke) oferecem acesso de baixo nível que o
JIT pode otimizar e inlinear melhor que `Method.invoke`/`Field.set`:

```java
Method metodo = Pessoa.class.getDeclaredMethod("saudar", String.class);
MethodHandle mh = MethodHandles.lookup().unreflect(metodo);
String saida = (String) mh.invokeExact(pessoa, "Ana");   // tipos exatos no call site

VarHandle nomeHandle = MethodHandles.privateLookupIn(Pessoa.class, MethodHandles.lookup())
        .findVarHandle(Pessoa.class, "nome", String.class);
nomeHandle.set(pessoa, "Ana");
```

> `invokeExact` exige que os tipos estáticos do call site coincidam exatamente com o
> `MethodType`; para conversão automática use `invoke` ou `asType`.
> `privateLookupIn` em módulo nomeado exige que o pacote esteja `opens` ao módulo chamador.

`StackWalker` (Java 9+) inspeciona a pilha sem criar uma exceção e com controle de
quais frames expor (útil para logging e frameworks):

```java
List<StackWalker.StackFrame> frames = StackWalker.getInstance()
        .walk(stream -> stream.limit(5).toList());
```

### 14.8 Processamento de anotações em tempo de compilação

O *annotation processing* (JSR 269, módulo `java.compiler`) roda durante o `javac`,
lê anotações com o modelo `javax.lang.model` e pode **gerar código-fonte ou arquivos**
via `Filer` — sem custo de reflexão em tempo de execução:

```java
@SupportedAnnotationTypes("com.exemplo.Auditavel")
public class AuditavelProcessor extends AbstractProcessor {
    @Override public SourceVersion getSupportedSourceVersion() {
        return SourceVersion.latestSupported();
    }

    @Override public boolean process(Set<? extends TypeElement> anotacoes,
                                     RoundEnvironment round) {
        for (Element e : round.getElementsAnnotatedWith(Auditavel.class)) {
            processingEnv.getMessager().printMessage(
                    Diagnostic.Kind.NOTE, "elemento auditável: " + e, e);
            // use processingEnv.getFiler() para gerar classes/arquivos
        }
        return true;   // reivindica as anotações processadas
    }
}
```

Registro e execução:

```text
src/main/resources/META-INF/services/javax.annotation.processing.Processor
  com.exemplo.AuditavelProcessor
```

```bash
javac -processorpath libs -s generated/src -d out src/main/java/**/*.java
javac -proc:none App.java          # desliga processamento (diagnóstico/segurança)
```

- Ferramentas como **Lombok**, **MapStruct**, **Dagger/Hilt**, **Immutables** e o
  gerador de metamodelo JPA usam esse mecanismo.
- Vantagens: erros apontados no código-fonte durante a compilação, sem abertura de
  pacotes (`opens`) e sem overhead de reflexão em produção.
- Desde o Java 21/23, o `javac` alerta quando há processadores no classpath sem
  declaração explícita; configure `-processorpath` ou `-processor` no build.

### 14.9 Cuidados, desempenho e escolha da abordagem

- **Encapsulamento**: desde o Java 16/17 (JEP 396/403), o acesso reflexivo a internals
  do JDK é fortemente encapsulado; `--illegal-access` foi removido. Em módulos nomeados,
  abra apenas o pacote necessário com `opens pacote to modulo` ou `--add-opens` como
  último recurso. O Security Manager foi permanentemente desabilitado no Java 24 (JEP 486).
- **Desempenho**: `Method.invoke`/`Field.get` fazem boxing e checagens de acesso e
  inibem inlining; cacheie objetos `Method`/`Field` (não os busque a cada chamada) ou
  prefira `MethodHandle`/`VarHandle` em código sensível.
- **Quando usar cada uma**:
  - *Processador de anotações*: gere código ou valide contratos conhecidos em compilação
    (mapeamentos, builders, DI estático).
  - *Reflexão com `@Retention(RUNTIME)`*: descubra comportamentos em tempo de execução
    em frameworks extensíveis (JUnit, Jackson, validação Bean Validation).
  - *Regra de negócio*: evite as duas; chame métodos e construtores normalmente.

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

### 15.6 Flags de diagnóstico e escape

```bash
java --module-path out:libs -m app/com.exemplo.Main
java --show-module-resolution -m app/com.exemplo.Main   # por que cada módulo foi resolvido
jdeps --print-module-deps app.jar                        # módulos necessários ao jlink
java --add-modules java.sql -m app/com.exemplo.Main      # inclui módulo não requires
java --add-exports java.base/jdk.internal.ref=app ...    # escape para exports
java --add-opens app/com.exemplo.modelo=jackson.databind ... # escape para reflexão
```

- `--add-exports` e `--add-opens` são **medidas temporárias** para migrar bibliotecas
  legadas; prefira corrigir o `module-info.java` ou atualizar a dependência.
- Módulos automáticos (jar sem `module-info.java` no module path) recebem nome a partir
  do manifesto `Automatic-Module-Name` ou do nome do arquivo; **todos os seus pacotes
  são exportados e abertos**.
- Erros típicos: `module X not found`, `package Y is not visible`, `module X does not
  export Y to Z`, `module X does not open Y to Z`.

### 15.7 ServiceLoader na prática

`uses`/`provides` substituem cadastros manuais de plugins e funcionam tanto no module
path quanto no classpath (via `META-INF/services/`):

```java
// API (módulo api)
public interface Plugin { String nome(); }

// consumidor (module-info.java)
module app {
    requires api;
    uses api.Plugin;
}

// provedor (module-info.java)
module plugin.json {
    requires api;
    provides api.Plugin with plugin.json.PluginJson;
}

// consumo
for (Plugin p : ServiceLoader.load(Plugin.class)) {
    System.out.println(p.nome());
}
```

Sem `module-info.java`, crie `META-INF/services/api.Plugin` contendo o nome totalmente
qualificado da implementação. A implementação precisa ter construtor público sem
argumentos; com `ServiceLoader`, o carregamento é **lazy** (instanciado ao iterar).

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
| **ZGC** | ultrabaixa pausa (<1ms), heap grande; generacional desde Java 21 | serviços interativos e heaps enormes |
| **Shenandoah** | baixa pausa; generacional desde Java 25 (JEP 521) | alternativa em OpenJDK |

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
| `-XX:MaxRAMPercentage=75.0` | limita heap a uma fração da memória do container |
| `-Dnome=valor` | propriedade do sistema |

Containers modernos respeitam limites de CPU/memória (cgroup), mas defina `-Xmx`
ou `-XX:MaxRAMPercentage` explicitamente em produção para evitar surpresas.

### 16.10 Referências especiais, Cleaner e finalização

Além da referência forte normal, `java.lang.ref` oferece graus mais fracos:

| Tipo | Quando é coletado | Uso típico |
|---|---|---|
| `SoftReference<T>` | sob pressão de memória | cache tolerante a limpeza |
| `WeakReference<T>` | no próximo GC, se só ela aponta | `WeakHashMap`, listeners sem reter o emitente |
| `PhantomReference<T>` | após o objeto ser coletado | notificação de limpeza (com `ReferenceQueue`) |

`Cleaner` (Java 9+) é a forma recomendada de limpar recursos não gerenciados quando
um objeto se torna inalcançável, substituindo `finalize()` (depreciado para remoção
desde o Java 18):

```java
class RecursoNativo implements AutoCloseable {
    private static final Cleaner CLEANER = Cleaner.create();
    private final Cleaner.Cleanable cleanable;

    RecursoNativo(long ptr) {
        // A ação de limpeza NÃO pode capturar `this`, senão o objeto nunca é coletado.
        cleanable = CLEANER.register(this, () -> liberarMemoriaNativa(ptr));
    }

    @Override public void close() { cleanable.clean(); }  // limpeza determinística
}
```

> `Cleaner` é **rede de segurança**, não mecanismo principal: a ação registrada não
> deve referenciar o objeto registrado. Sempre prefira try-with-resources para
> determinar exatamente quando o recurso é liberado.

### 16.11 JFR na prática

```bash
java -XX:StartFlightRecording=filename=app.jfr,settings=profile,duration=60s -jar app.jar
jcmd <pid> JFR.start name=diag settings=profile
jcmd <pid> JFR.dump name=diag filename=diag.jfr
jcmd <pid> JFR.stop name=diag
jfr print --events GC,ThreadStart app.jfr
```

- **JFR** (Java Flight Recorder) tem overhead baixo e é habilitável em produção;
  analise os gravadores no **JDK Mission Control** (perfil de CPU, alocações, GC,
  locks, I/O).
- Para benchmarks de micro-operações, use **JMH** (não meça com `System.currentTimeMillis`
  em poucas iterações): ele controla aquecimento, fork e eliminação de código morto.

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

### 17.8 Recursos avançados do JUnit 5

```java
@Tag("rapido")
class CalculadoraTest {

    @Nested
    class Divisao {
        @Test
        @Timeout(1)
        void deveLancarParaDivisorZero() {
            assertThrows(ArithmeticException.class, () -> calcular(10, 0));
        }

        @Test
        void naoDeveLancarParaDivisorValido() {
            assertDoesNotThrow(() -> assertEquals(5, calcular(10, 2)));
        }
    }
}

@ParameterizedTest
@EnumSource(Status.class)                         // todos os valores do enum
void todoStatusTemDescricao(Status s) { assertFalse(s.descricao().isBlank()); }

@ParameterizedTest
@NullAndEmptySource
@ValueSource(strings = {"  ", "\t"})
void deveRejeitarTextoVazio(String texto) { assertTrue(texto == null || texto.isBlank()); }

@ParameterizedTest
@MethodSource("casos")
void somaComMetodo(int a, int b, int esperado) { assertEquals(esperado, a + b); }

static Stream<Arguments> casos() {
    return Stream.of(Arguments.of(2, 3, 5), Arguments.of(-1, 1, 0));
}
```

- `Assumptions.assumeTrue(condicao)` aborta o teste (não falha) quando o pré-requisito
  não se aplica ao ambiente.
- `assertTimeoutPreemptively` interrompe o teste que excede o limite; use com cuidado
  em código com estado compartilhado.
- Com Mockito, `@ExtendWith(MockitoExtension.class)` + `@Mock`/`@InjectMocks` e
  `ArgumentCaptor` capturam argumentos passados a dependências:

```java
@ExtendWith(MockitoExtension.class)
class PedidoServiceTest {
    @Mock Repositorio repo;
    @InjectMocks PedidoService service;

    @Test void deveSalvarComStatusPendente() {
        service.criar("item");
        ArgumentCaptor<Pedido> captor = ArgumentCaptor.forClass(Pedido.class);
        verify(repo).salvar(captor.capture());
        assertEquals(Status.PENDENTE, captor.getValue().status());
    }
}
```

### 17.9 Qualidade, determinismo e paralelismo

- **Testes concorrentes**: use `CountDownLatch`/`CyclicBarrier` para forçar a
  interleaving desejada; `jcstress` testa garantias de memória e condições de corrida.
- **Mutation testing** (PIT): altera o código de produção e verifica se algum teste
  morre — mede a força das asserções melhor que cobertura de linhas.
- **Paralelismo no JUnit 5** (`junit-platform.properties`):
  `junit.jupiter.execution.parallel.enabled=true` reduz tempo de suite, mas exige
  testes sem estado global (`@ResourceLock` para recursos compartilhados).
- **Determinismo**: injete `Clock`, gere dados com `Random` de semente fixa e evite
  depender de rede, fuso do SO ou ordem de arquivos do sistema.
- **Contratos**: JUnit 5 + Mockito verificam unidades; testes de contrato (ex.:
  Spring Cloud Contract, Pact) e Testcontainers protegem integrações entre serviços.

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

### 18.7 javac e javadoc na prática

```bash
javac --release 21 -encoding UTF-8 -Xlint:all -Werror -d out \
      -cp "libs/*" $(find src/main/java -name "*.java")
java -cp "out:libs/*" com.exemplo.Main

javadoc -d docs -encoding UTF-8 -Xdoclint:all \
        -sourcepath src/main/java -subpackages com.exemplo
```

| Opção | Por que usar |
|---|---|
| `--release N` | compila contra a API de uma versão específica do JDK |
| `-encoding UTF-8` | evita depender do charset do sistema |
| `-Xlint:all` / `-Werror` | expõe avisos e falha o build se houver algum |
| `-cp` / `--class-path` | lista diretórios e jars de dependências |
| `-s dir` | diretório onde processadores geram código-fonte |
| `-proc:none` | desliga annotation processing |
| `-g` / `-g:none` | inclui (ou remove) informações de debug (`-g:vars,lines,source`) |

Tags de Javadoc mais usadas: `@param`, `@return`, `@throws`, `@since`, `@deprecated`,
`@see`, `{@link Tipo#membro}`, `{@code expressao}`, `{@literal <texto>}`.

### 18.8 CI, qualidade e dependências

- **CI** (GitHub Actions, GitLab CI, Jenkins): rode `mvn clean verify` ou
  `./gradlew check` em cada PR, fixando a versão do JDK com toolchain.
- **Análise estática**: Checkstyle/Spotless (estilo), SpotBugs/PMD/Error Prone
  (bugs prováveis), SonarQube (dívida técnica), OWASP Dependency-Check (CVEs).
- **Atualizações**: Renovate ou Dependabot abrem PRs de dependências; use BOMs para
  manter famílias de bibliotecas (Spring, Jackson, JUnit) alinhadas.
- **Reproduzibilidade**: Gradle wrapper (`gradlew`), `mvn -W` (fail on missing
  checksum) e imagens de build fixes reduzem o clássico "funciona na minha máquina".
- **Segurança de supply chain**: verifique assinaturas/checksums, evite repositórios
  arbitrários e revise plugins de build com o mesmo rigor que dependências.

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
- Anotações de nulidade documentam intenção e alimentam analisadores estáticos: o
  JDK não tem `@Nullable`/`@NonNull` padrão; use **JSpecify** (`@NullMarked`,
  `@Nullable`), Checker Framework ou JetBrains (ver 14.4).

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

### 19.11 Design de API

- Prefira parâmetros e retornos **não nulos**; documente nulidade com `@Nullable`
  quando realmente fizer parte do contrato.
- Evite sobrecargas ambíguas com `null` (`f(String)` e `f(Object)`) e muitas
  sobrecargas com booleanos (`criar(true, false)`): use tipos ou builders expressivos.
- Use tipos de domínio (`Cpf`, `Email`, `Dinheiro`) em vez de `String`/`BigDecimal`
  soltos quando isso evitar erros de validação repetidos.
- Exponha o mínimo (`private` → package → `public`); uma API pública é um compromisso
  de longo prazo, difícil de mudar sem quebrar consumidores.
- Marque APIs a remover com `@Deprecated(since = "...", forRemoval = true)` e forneça
  alternativa migratória; documente com `@since`, `@throws` e exemplos em Javadoc.
- Retorne coleções imutáveis ou vazias em vez de `null`; faça cópias defensivas de
  entradas mutáveis (ver 7.14).

### 19.12 Segurança adicional

- **Senhas**: nunca armazene em texto puro nem use `MessageDigest` direto; use
  **Argon2id**, **bcrypt** ou **PBKDF2** com salt e custo configurável (ex.: BCrypt,
  ou `SecretKeyFactory` com `PBKDF2WithHmacSHA256` e many iterations).
- **Aleatoriedade**: use `SecureRandom` (ou `ThreadLocalRandom` apenas para valores
  não criptográficos); nunca `Random`/`Math.random` para tokens, chaves ou salts.
- **Comparação de segredos**: `MessageDigest.isEqual(a, b)` faz comparação em tempo
  constante, reduzindo vazamento por timing.
- **Criptografia**: prefira AES-GCM (autenticada) a AES-CBC sem MAC; nunca reutilize
  nonce/IV com a mesma chave; gerencie chaves em cofre/HSM, não no código.
- **OWASP Top 10**: controle de acesso, injection, SSRF, configuração insegura e
  dependências vulneráveis são as causas mais comuns de incidentes em aplicações Java.
- **Deserialização e XML**: configure `ObjectInputFilter` se não puder eliminar
  `ObjectInputStream`; desabilite DTD/external entities em parsers XML
  (`XMLConstants.FEATURE_SECURE_PROCESSING`) para evitar XXE.
- **Segredos em memória**: minimize o tempo de vida de `char[]` de senha e limpe-o
  após uso; `String` imutável permanece no heap até o GC.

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
| Tipo de retorno | `void` |
| Anotações | `@interface` (declaração de tipo de anotação) |
| Contextuais | `var` `record` `sealed` `permits` `non-sealed` `yield` `module` `requires` `transitive` `exports` `opens` `to` `uses` `provides` `with` `open` `when` `import module` |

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
- Desde o Java 25, `import module java.base;` importa todos os pacotes exportados
  por um módulo (e transitivos); veja 2.7 e JEP 511.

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

- Tradicionalmente `super(...)` era a primeira instrução do construtor; desde o Java 25
  (JEP 513), instruções sem acesso a `this`/`super` podem precedê-lo (ver 5.6).
- Todo construtor chama `super()` implicitamente quando nenhum é indicado e não há
  chamada `this(...)`.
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
- `this(...)` tradicionalmente devia ser a primeira instrução do construtor; desde o
  Java 25, instruções que não acessam `this`/`super` podem vir antes (ver 5.6).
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

### @interface

**Categoria:** declaração de tipo de anotação.

Declara uma anotação (metadado) que pode ser aplicada a declarações e tipos; compila
para uma interface que estende `java.lang.annotation.Annotation`.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Auditavel {
    String valor() default "";
}

@Auditavel("salvar")
public void salvar() { }
```

Notas:

- Elementos são métodos sem parâmetros, sem `throws` e com tipos limitados
  (primitivos, `String`, `Class`, enum, anotação ou arrays); `default` não pode ser `null`.
- `@Retention`, `@Target`, `@Documented`, `@Inherited` e `@Repeatable` são as
  meta-anotações disponíveis.
- Detalhes, anotações de tipo e processamento em compilação: capítulo 14.

### _

**Categoria:** palavra reservada (Java 9+; padrão sem nome desde Java 21/22).

Underscore sozinho não pode ser usado como identificador. No Java 21, com
`--enable-preview` (JEP 456), `_` passou a ser palavra-chave reservada e a indicar
variáveis/padrões sem nome; no Java 22 o recurso foi finalizado, tornando
`int _ = 1;` um erro de compilação.

```java
// inválido no Java 22+:
// int _ = 10;

// válido em pattern matching (Java 21 preview / Java 22+): ignora o componente
// case Ponto(int x, _) -> ...
// try { ... } catch (IOException _) { ... }
```

Notas:

- Use nomes significativos; `_` serve apenas para descartar valores sem uso.
- Entre Java 9 e 20, declarar `_` como nome de variável gerava erro ou aviso de
  depreciação, mas ainda não havia padrão sem nome.

---

## 21. Glossário

| Termo | Definição |
|---|---|
| **API** | Interface pública de uma biblioteca/serviço (classes, métodos, contratos). |
| **Anotação** | Metadado declarativo (`@Nome`) aplicável a declarações e tipos; pode ser lido por reflexão ou processadores. |
| **Annotation processing** | Processamento de anotações pelo `javac` em tempo de compilação, capaz de gerar código sem reflexão em runtime. |
| **Autoboxing** | Conversão automática entre primitivo e wrapper (`int` ↔ `Integer`). |
| **Bean** | Objeto com campos, construtor sem args e getters/setters (convenção de frameworks). |
| **Cleaner** | Mecanismo de limpeza de recursos não gerenciados quando um objeto se torna inalcançável; substitui `finalize()`. |
| **Bytecode** | Instruções intermediárias produzidas pelo `javac` e executadas pela JVM. |
| **Checked exception** | Exceção que o compilador exige tratar ou declarar. |
| **Classpath** | Lista de diretórios/jars onde a JVM procura classes. |
| **Classe** | Molde que define estado (campos) e comportamento (métodos) de objetos. |
| **Compact source file** | Arquivo `.java` do Java 25 sem declaração de classe, com `void main()` em classe implícita. |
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
| **FFM API** | *Foreign Function & Memory API* (`java.lang.foreign`): chama código nativo e acessa memória fora do heap sem JNI. |
| **Garbage collector** | Componente da JVM que libera objetos inalcançáveis. |
| **Heap** | Área de memória onde vivem os objetos. |
| **Heap pollution** | Referência tipada que aponta para objeto de tipo incompatível devido a erasure/generics (ex.: varargs genéricos). |
| **Herança** | Relação "é um" entre tipos. |
| **Imutável** | Objeto cujo estado não muda após a construção. |
| **Interface funcional** | Interface com exatamente um método abstrato. |
| **JEP** | *JDK Enhancement Proposal*: proposta/documento que especifica cada evolução do JDK. |
| **JFR** | *Java Flight Recorder*: gravação de eventos de diagnóstico de baixo overhead da JVM. |
| **JIT** | Compilação just-in-time de bytecode para código de máquina. |
| **JDK / JRE / JVM** | Kit de desenvolvimento / ambiente de execução / máquina virtual. |
| **JSpecify** | Especificação comum de anotações de nulidade (`@NullMarked`, `@Nullable`) para analisadores estáticos. |
| **JPMS** | Java Platform Module System (módulos). |
| **LTS** | Long-Term Support: versão com suporte estendido. |
| **Lambda** | Função anônima que implementa uma interface funcional. |
| **Método** | Comportamento definido em uma classe/interface. |
| **MethodHandle / VarHandle** | Referências tipadas e otimizáveis a métodos/campos (java.lang.invoke), alternativa mais rápida à reflexão clássica. |
| **Module path** | Caminho de módulos JPMS, distinto do classpath clássico. |
| **Null** | Referência ausente; acesso a ela causa `NullPointerException`. |
| **Objeto** | Instância de uma classe. |
| **Overload / Override** | Sobrecarga (assinatura diferente) / sobrescrita (reescreve herança). |
| **POJO** | Plain Old Java Object: classe simples sem dependências de framework. |
| **Polimorfismo** | Mesma operação com implementações diferentes por tipo. |
| **Pinning** | Fixação de uma virtual thread a uma carrier platform thread durante `synchronized` com I/O bloqueante. |
| **Preview** | Recurso que pode mudar ou sumir antes de ser estável; exige `--enable-preview` no JDK da versão. |
| **Record** | Classe de dados com componentes imutáveis e métodos gerados. |
| **Record pattern** | Padrão que desestrutura os componentes de um record em `instanceof`/`switch`. |
| **Refatoração** | Mudança estrutural sem alterar comportamento observável. |
| **ScopedValue** | Valor imutável vinculado a um escopo dinâmico de execução e propagado a tarefas filhas (Java 25). |
| **SequencedCollection** | Coleção com ordem bem definida e operações `getFirst`/`getLast`/`reversed` (Java 21+). |
| **Serialização** | Converter objeto em bytes (ou formato textual) e vice-versa. |
| **ServiceLoader** | Mecanismo de descoberta de implementações de serviço (`uses`/`provides` ou `META-INF/services`). |
| **Stream** | Pipeline declarativo e lazy de elementos. |
| **Thread** | Unidade de execução concorrente. |
| **Thread-safe** | Código que funciona corretamente com múltiplas threads. |
| **Tiered compilation** | Combinação de compilação rápida (C1) e otimizada (C2) pelo JIT conforme o código aquece. |
| **Unchecked exception** | `RuntimeException`/`Error`: não exigida pelo compilador. |
| **Varargs** | Parâmetro variádico (`String... args`), recebido como array. |
| **Virtual machine** | Software que executa bytecode (JVM). |
| **Virtual thread** | Thread leve gerenciada pela JVM, econômica para tarefas bloqueantes de I/O (Java 21+). |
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

### UnsupportedClassVersionError

Bytecode compilado com JDK mais novo que o JDK que tenta executá-lo
(`class file version 65.0`, por exemplo, é Java 21). Compile com `--release N`
compatível com o ambiente de produção ou atualize o JRE/JDK de execução.

### NoClassDefFoundError x ClassNotFoundException

| Erro | Momento | Causa típica |
|---|---|---|
| `ClassNotFoundException` | `Class.forName(...)` / class loader | nome não encontrado no classpath/module path |
| `NoClassDefFoundError` | resolução/linkagem ou inicialização | faltou dependência em runtime, ou a classe falhou ao inicializar (`ExceptionInInitializerError` antes) |

Não são o mesmo problema: o primeiro é checado ao carregar por nome; o segundo é
um `Error` lançado quando a JVM tenta vincular uma classe que já era esperada.

### InaccessibleObjectException e IllegalAccessException

- `IllegalAccessException`: `setAccessible(true)` ou `invoke` sem permissão de acesso.
- `InaccessibleObjectException` (Java 9+): reflexão profunda em pacote não aberto pelo
  módulo (`opens` ausente).

```text
module app does not "opens com.exemplo.modelo" to module com.fasterxml.jackson.databind
```

Correção: declare `opens com.exemplo.modelo to <modulo>;` no `module-info.java`,
ou `--add-opens` como medida temporária. Detalhes no capítulo 14 e 15.

### InvocationTargetException

Não é um erro de reflexão em si: a exceção **lançada pelo método invocado** foi
empacotada. Inspecione `e.getCause()` para ver a falha real (ver 14.6).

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

### NoSuchElementException

Acesso a um elemento inexistente: `Optional.get()` sem valor, `Iterator.next()` sem
`hasNext()`, `ScopedValue.get()` fora do escopo, `StringTokenizer.nextToken()` no fim.
Use `orElse`/`orElseThrow` com mensagem em `Optional`, e verifique `hasNext()`.

### InvalidClassException

Falha na desserialização (`Serializable`), em geral porque `serialVersionUID` não
confere com a versão da classe gravada ou o fluxo está corrompido/inseguro. Prefira
formatos explícitos (JSON) e mantenha `serialVersionUID` estável quando precisar
manter compatibilidade.

### FindException / module not found (JPMS)

```text
java.lang.module.FindException: Module xxx not found
Error occurred during initialization of boot layer
```

Módulo ausente no `--module-path`, nome errado em `requires`, ou jar sem
`module-info.java` tratado como módulo automático com nome derivado do arquivo.
Verifique `java --list-modules` e `jar --describe-module --file=lib.jar`.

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

### BigDecimal, Optional e datas úteis

```java
BigDecimal valor = new BigDecimal("19.90");       // nunca new BigDecimal(19.90)
BigDecimal total = valor.multiply(BigDecimal.valueOf(3))
                         .setScale(2, RoundingMode.HALF_UP);
if (a.compareTo(b) == 0) { }                      // compara valor, não escala

String nome = buscar(id).map(Usuario::nome)
                        .orElse("anônimo");
Optional<String> apelido = buscar(id).filter(u -> !u.ativo());

LocalDate fim = LocalDate.now().with(TemporalAdjusters.lastDayOfMonth());
Duration d = Duration.between(inicio, fim);
```

### Anotações e reflexão

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD, ElementType.TYPE})
public @interface Auditavel { String valor() default ""; }

Class<?> c = Pessoa.class;                         // ou obj.getClass() / Class.forName("...")
for (Method m : c.getDeclaredMethods()) {
    if (m.isAnnotationPresent(Auditavel.class)) {
        System.out.println(m.getAnnotation(Auditavel.class).valor());
    }
}
Method m = c.getDeclaredMethod("salvar");
m.invoke(c.getDeclaredConstructor().newInstance());
```

### Módulos, HTTP e ScopedValue

```java
// module-info.java
module app {
    requires java.net.http;
    requires java.logging;
    exports com.exemplo.api;
    opens com.exemplo.modelo to com.fasterxml.jackson.databind;
    uses com.exemplo.Plugin;
    provides com.exemplo.Plugin with com.exemplo.PluginPadrao;
}

// Java 25: arquivo-fonte compacto
import module java.base;
void main() { System.out.println("oi"); }

// HttpClient (Java 11+)
HttpResponse<String> r = HttpClient.newHttpClient().send(
    HttpRequest.newBuilder(URI.create("https://api.exemplo.com")).GET().build(),
    HttpResponse.BodyHandlers.ofString());

// ScopedValue (Java 25)
private static final ScopedValue<String> USER = ScopedValue.newInstance();
ScopedValue.where(USER, "ana").run(() -> atender());
```

### JUnit 5

```java
class CalculadoraTest {
    @Test void soma() { assertEquals(5, new Calculadora().soma(2, 3)); }
    @Test void falha() {
        assertThrows(IllegalArgumentException.class, () -> validar(-1));
    }
    @ParameterizedTest @ValueSource(ints = {1, 2, 3})
    void positivos(int n) { assertTrue(n > 0); }
}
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
> em Markdown puro, com exemplos executáveis e seções organizadas por tema.

