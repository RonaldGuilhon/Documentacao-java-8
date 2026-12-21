# Java — Documentação Completa e Prática

> **Projeto:** Nocturne  
> **Escopo:** linguagem Java, plataforma Java SE e APIs centrais  
> **Compatibilidade:** evolução do Java 1.0 até Java 25 (LTS)  
> **Público:** estudantes, desenvolvedores e agentes de IA que analisam ou modificam projetos Java  
> **Objetivo:** explicar conceitos, sintaxe, funcionamento, exemplos, erros comuns, boas práticas e compatibilidade entre versões.

> **Importante:** “Java” não é uma única versão. Antes de usar qualquer recurso, identifique a versão do JDK, a versão-alvo de compilação e a versão da JVM de execução do projeto. Exemplos modernos neste documento devem ser identificados pela versão em que foram introduzidos.

---

## Sumário

1. [Como usar esta documentação](#1-como-usar-esta-documentação)
2. [História e versões do Java](#2-história-e-versões-do-java)
3. [JDK, JRE, JVM e bytecode](#3-jdk-jre-jvm-e-bytecode)
4. [Estrutura de um programa](#4-estrutura-de-um-programa)
5. [Palavras-chave, literais e palavras contextuais](#5-palavras-chave-literais-e-palavras-contextuais)
6. [Identificadores e convenções](#6-identificadores-e-convenções)
7. [Tipos de dados](#7-tipos-de-dados)
8. [Variáveis, constantes e escopo](#8-variáveis-constantes-e-escopo)
9. [Conversões e promoção numérica](#9-conversões-e-promoção-numérica)
10. [Operadores](#10-operadores)
11. [Controle de fluxo](#11-controle-de-fluxo)
12. [Arrays e varargs](#12-arrays-e-varargs)
13. [Classes e objetos](#13-classes-e-objetos)
14. [Encapsulamento e acesso](#14-encapsulamento-e-acesso)
15. [Herança e polimorfismo](#15-herança-e-polimorfismo)
16. [Abstração e interfaces](#16-abstração-e-interfaces)
17. [Enums, records e classes seladas](#17-enums-records-e-classes-seladas)
18. [Métodos, construtores e inicialização](#18-métodos-construtores-e-inicialização)
19. [Pacotes e módulos](#19-pacotes-e-módulos)
20. [Exceções](#20-exceções)
21. [Generics](#21-generics)
22. [Collections Framework](#22-collections-framework)
23. [Wrappers, boxing e Optional](#23-wrappers-boxing-e-optional)
24. [Lambdas e interfaces funcionais](#24-lambdas-e-interfaces-funcionais)
25. [Stream API](#25-stream-api)
26. [Referências de método](#26-referências-de-método)
27. [Anotações e reflexão](#27-anotações-e-reflexão)
28. [Concorrência e paralelismo](#28-concorrência-e-paralelismo)
29. [Entrada e saída](#29-entrada-e-saída)
30. [Arquivos e NIO](#30-arquivos-e-nio)
31. [Data e hora](#31-data-e-hora)
32. [Strings, Unicode e regex](#32-strings-unicode-e-regex)
33. [JDBC e banco de dados](#33-jdbc-e-banco-de-dados)
34. [Rede e HTTP](#34-rede-e-http)
35. [Testes e qualidade](#35-testes-e-qualidade)
36. [Build, dependências e empacotamento](#36-build-dependências-e-empacotamento)
37. [JVM, memória e desempenho](#37-jvm-memória-e-desempenho)
38. [Segurança e boas práticas](#38-segurança-e-boas-práticas)
39. [Recursos por versão](#39-recursos-por-versão)
40. [Erros frequentes e diagnóstico](#40-erros-frequentes-e-diagnóstico)
41. [Guia de decisão para projetos](#41-guia-de-decisão-para-projetos)
42. [Checklist de revisão](#42-checklist-de-revisão)
43. [Referências oficiais](#43-referências-oficiais)

---

## 1. Como usar esta documentação

Esta documentação tem três objetivos:

1. **Aprendizado:** apresentar conceitos em uma sequência didática.
2. **Consulta:** permitir localizar rapidamente sintaxe, regras e exemplos.
3. **Contexto para IA:** fornecer definições explícitas para agentes que analisam código.

### 1.1 Legenda de compatibilidade

- **Java 8+:** disponível no Java 8 e versões posteriores.
- **Java 9+:** introduzido no Java 9.
- **Java 10+:** introduzido no Java 10.
- **Java 11+:** introduzido no Java 11.
- **Java 14+:** introduzido como recurso final no Java 14, salvo indicação diferente.
- **Java 16+:** introduzido como recurso final no Java 16, salvo indicação diferente.
- **Java 17+:** introduzido como recurso final no Java 17, salvo indicação diferente.
- **Java 21+:** introduzido como recurso final no Java 21, salvo indicação diferente.
- **Java 25+:** introduzido como recurso final no Java 25, salvo indicação diferente.

Alguns recursos passaram por versões de preview antes de se tornarem definitivos. Um recurso em preview exige habilitação específica no compilador e na JVM e não deve ser tratado como API estável.

### 1.2 Como interpretar os exemplos

Os exemplos são independentes, a menos que indiquem explicitamente dependência de outro trecho. Imports e classes auxiliares podem ser omitidos em exemplos pequenos, mas devem ser incluídos em código destinado a compilação direta.

### 1.3 Para agentes de IA

Antes de sugerir código:

- Identifique a versão do Java configurada no projeto.
- Verifique `pom.xml`, `build.gradle`, configurações da IDE, CI e imagem de execução.
- Diferencie recurso da linguagem, API da plataforma e biblioteca externa.
- Não substitua APIs existentes sem avaliar compatibilidade.
- Preserve arquitetura, convenções e contratos do projeto.
- Indique claramente quando uma sugestão exige versão superior à utilizada.

---

## 2. História e versões do Java

Java evolui por versões. Algumas versões são LTS (*Long-Term Support*), isto é, recebem suporte prolongado de fornecedores, mas a duração e as condições dependem da distribuição.

### 2.1 Linha do tempo resumida

| Versão | Ano | Destaques |
|---|---:|---|
| Java 1.0 | 1996 | Primeira versão pública da plataforma. |
| Java 1.1 | 1997 | Inner classes, JDBC, JavaBeans e melhorias de eventos. |
| Java 1.2 | 1998 | Collections Framework e expansão da plataforma. |
| Java 1.3 | 2000 | Melhorias de desempenho e APIs. |
| Java 1.4 | 2002 | `assert`, NIO inicial, expressões regulares e logging. |
| Java 5 | 2004 | Generics, annotations, enums, autoboxing, varargs e enhanced for. |
| Java 6 | 2006 | Melhorias de APIs, compilador e desempenho. |
| Java 7 | 2011 | Diamond operator, try-with-resources, multi-catch, NIO.2 e strings em switch. |
| Java 8 (LTS) | 2014 | Lambdas, Stream API, métodos default, Optional e `java.time`. |
| Java 9 | 2017 | Sistema de módulos, JShell, métodos privados em interfaces e melhorias de coleções. |
| Java 10 | 2018 | Inferência de tipo local com `var`. |
| Java 11 (LTS) | 2018 | HTTP Client padronizado, APIs de String e execução de arquivo-fonte. |
| Java 12 | 2019 | Melhorias de switch em preview e APIs de desempenho. |
| Java 13 | 2019 | Text blocks em preview e melhorias de linguagem. |
| Java 14 | 2020 | Switch expressions finalizadas, records e pattern matching de `instanceof` em preview. |
| Java 15 | 2020 | Text blocks finalizados e sealed classes em preview. |
| Java 16 | 2021 | Records e pattern matching de `instanceof` finalizados. |
| Java 17 (LTS) | 2021 | Sealed classes finalizadas e encapsulamento forte de internals. |
| Java 18 | 2022 | UTF-8 como charset padrão e servidor HTTP simples para desenvolvimento. |
| Java 19 | 2022 | Virtual threads em preview e structured concurrency em incubação. |
| Java 20 | 2023 | Continuidade de recursos de concorrência e linguagem em preview. |
| Java 21 (LTS) | 2023 | Virtual threads, record patterns e pattern matching de switch finalizados. |
| Java 22 | 2024 | Foreign Function & Memory API finalizada e melhorias de linguagem. |
| Java 23 | 2024 | Melhorias em linguagem, bibliotecas e ferramentas. |
| Java 24 | 2025 | Melhorias de desempenho, segurança, linguagem e bibliotecas. |
| Java 25 (LTS) | 2025 | Nova versão LTS, com evolução de linguagem, JVM e bibliotecas. |

> A tabela é um panorama, não um inventário de todas as JEPs. Consulte as notas oficiais de cada versão para detalhes e mudanças de comportamento.

### 2.2 LTS e versões não LTS

LTS é uma designação de suporte de fornecedores, não uma propriedade que garante suporte idêntico em todas as distribuições. Ao escolher uma versão, considere:

- política de suporte da empresa ou fornecedor;
- compatibilidade com frameworks e bibliotecas;
- ferramentas de build e CI;
- ambiente de produção;
- requisitos de segurança;
- custo de migração.

### 2.3 Compatibilidade

Um projeto pode ser compilado com um JDK recente para uma versão anterior, desde que o compilador suporte essa versão-alvo e que o código e as APIs utilizadas sejam compatíveis.

Exemplo com JDK moderno:

```bash
javac --release 8 Programa.java
```

`--release` limita a linguagem, o formato de bytecode e as APIs disponíveis para a versão indicada. Não confunda isso com executar o programa em uma JVM antiga: a JVM de destino também precisa ser compatível.

---

## 3. JDK, JRE, JVM e bytecode

### 3.1 JDK

O Java Development Kit fornece ferramentas de desenvolvimento, como:

- `javac`: compilador Java;
- `java`: lançador de aplicações;
- `jar`: ferramenta de arquivos JAR;
- `javadoc`: gerador de documentação;
- `jshell`: shell interativo, disponível a partir do Java 9;
- `jdb`: depurador;
- `jdeps`: analisador de dependências, disponível a partir do Java 8.

### 3.2 JVM

A Java Virtual Machine executa bytecode. Entre suas responsabilidades estão:

- carregar classes;
- verificar bytecode;
- gerenciar memória;
- executar instruções;
- realizar otimizações JIT;
- oferecer mecanismos de sincronização e tratamento de exceções.

### 3.3 Compilação e execução

```text
Programa.java
    |
    | javac
    v
Programa.class (bytecode)
    |
    | java / JVM
    v
Execução
```

### 3.4 JIT

O compilador JIT (*Just-In-Time*) pode compilar trechos frequentemente executados para código nativo durante a execução, otimizando o desempenho.

### 3.5 JAR

JAR é um formato de arquivo baseado em ZIP usado para distribuir classes, recursos e metadados Java.

```bash
jar --create --file aplicacao.jar --main-class br.com.exemplo.Main -C out .
```

A sintaxe exata das opções pode variar conforme a versão da ferramenta.

---

## 4. Estrutura de um programa

```java
package br.com.nocturne.exemplo;

import java.util.Scanner;

public class Programa {

    public static void main(String[] args) {
        try (Scanner scanner = new Scanner(System.in)) {
            System.out.print("Nome: ");
            String nome = scanner.nextLine();
            System.out.println("Olá, " + nome);
        }
    }
}
```

Elementos:

- `package`: pacote da unidade de compilação.
- `import`: disponibiliza nomes de tipos para uso simples.
- `public`: modificador de acesso.
- `class`: declaração de classe.
- `static`: membro associado à classe.
- `void`: método sem retorno.
- `main`: nome convencional do ponto de entrada.
- `String[] args`: argumentos da linha de comando.

### 4.1 Arquivos e tipos públicos

Em uma unidade de compilação tradicional, uma classe pública de nível superior deve estar em arquivo com nome correspondente. Por exemplo, `Programa.java` para `public class Programa`.

### 4.2 Ponto de entrada

A forma tradicional é:

```java
public static void main(String[] args)
```

A assinatura e o modo de inicialização podem receber evoluções em versões mais recentes; para portabilidade entre versões, mantenha a forma convencional quando apropriado.

---

## 5. Palavras-chave, literais e palavras contextuais

Palavras-chave são tokens reservados pela linguagem. Não podem ser usadas como identificadores.

### 5.1 Palavras-chave tradicionais

O conjunto tradicional de palavras-chave inclui:

`abstract`, `assert`, `boolean`, `break`, `byte`, `case`, `catch`, `char`, `class`, `const`, `continue`, `default`, `do`, `double`, `else`, `enum`, `extends`, `final`, `finally`, `float`, `for`, `goto`, `if`, `implements`, `import`, `instanceof`, `int`, `interface`, `long`, `native`, `new`, `package`, `private`, `protected`, `public`, `return`, `short`, `static`, `strictfp`, `super`, `switch`, `synchronized`, `this`, `throw`, `throws`, `transient`, `try`, `void`, `volatile`, `while`.

`const` e `goto` são reservadas, mas não possuem uso válido como instruções Java.

### 5.2 Literais reservados

- `true`: booleano verdadeiro.
- `false`: booleano falso.
- `null`: referência nula.

Não são palavras-chave no mesmo sentido das palavras listadas acima; são literais.

### 5.3 Palavras contextuais e evolução

Alguns termos têm significado especial apenas em determinados contextos ou versões:

| Termo | Contexto |
|---|---|
| `var` | Inferência de tipo local, Java 10+. |
| `module`, `open`, `opens`, `exports`, `requires`, `transitive`, `to`, `uses`, `provides`, `with` | Declarações de módulos, Java 9+. |
| `yield` | Identificador contextual associado a switch expressions, Java 14+. |
| `record` | Declaração de records, Java 16+. |
| `sealed`, `non-sealed`, `permits` | Hierarquias seladas, Java 17+. |
| `when` | Guarda de padrões em switch, Java 21+. |

A classificação lexical exata é definida pela especificação de cada versão. Não trate toda palavra contextual como palavra-chave global.

### 5.4 Termos que não são palavras-chave

`String`, `System`, `Integer`, `List`, `ArrayList`, `Scanner`, `main`, `println` e `print` são nomes de classes, interfaces ou métodos, não palavras-chave.

### 5.5 `_` isolado

No Java 8, `_` isolado podia ser usado como identificador, embora o compilador emitisse aviso. A partir do Java 9, `_` isolado não pode ser usado como identificador.

### 5.6 Descrição das palavras-chave por categoria

| Palavra | Finalidade |
|---|---|
| `abstract` | Declara classe ou método abstrato. |
| `assert` | Verifica uma condição quando assertions estão habilitadas. |
| `boolean` | Tipo primitivo lógico. |
| `break` | Encerra laço ou `switch`. |
| `byte` | Inteiro com sinal de 8 bits. |
| `case` | Define alternativa de `switch`. |
| `catch` | Captura exceção. |
| `char` | Unidade de código UTF-16 de 16 bits. |
| `class` | Declara classe. |
| `const` | Reservada, sem uso válido. |
| `continue` | Avança para a próxima iteração. |
| `default` | Alternativa padrão de `switch` ou método default de interface. |
| `do` | Inicia laço `do-while`. |
| `double` | Ponto flutuante de 64 bits. |
| `else` | Caminho alternativo de `if`. |
| `enum` | Declara tipo enumerado. |
| `extends` | Estende classe ou interface. |
| `final` | Impede reatribuição, sobrescrita ou herança conforme o contexto. |
| `finally` | Bloco de finalização de tratamento de exceção. |
| `float` | Ponto flutuante de 32 bits. |
| `for` | Laço tradicional ou enhanced for. |
| `goto` | Reservada, sem uso válido. |
| `if` | Decisão condicional. |
| `implements` | Declara interfaces implementadas. |
| `import` | Importa nomes de tipos ou membros estáticos. |
| `instanceof` | Testa compatibilidade de tipo; pode participar de pattern matching em versões modernas. |
| `int` | Inteiro de 32 bits. |
| `interface` | Declara interface. |
| `long` | Inteiro de 64 bits. |
| `native` | Método implementado fora da linguagem Java. |
| `new` | Cria objetos ou arrays. |
| `package` | Declara pacote. |
| `private` | Acesso restrito à classe que declara o membro. |
| `protected` | Acesso no pacote e em subclasses, conforme regras específicas. |
| `public` | Acesso público. |
| `return` | Encerra método e pode devolver valor. |
| `short` | Inteiro de 16 bits. |
| `static` | Membro associado à classe. |
| `strictfp` | Aplica regras estritas de ponto flutuante; tornou-se redundante em versões posteriores devido à evolução da especificação. |
| `super` | Referencia superclasse ou chama seu construtor. |
| `switch` | Seleção entre alternativas. |
| `synchronized` | Protege região por monitor. |
| `this` | Referência à instância atual. |
| `throw` | Lança exceção. |
| `throws` | Declara exceções propagáveis. |
| `transient` | Exclui campo da serialização padrão. |
| `try` | Inicia tratamento ou gerenciamento de recursos. |
| `void` | Ausência de retorno. |
| `volatile` | Define visibilidade e ordenação de acesso a campo entre threads. |
| `while` | Laço condicionado. |

---

## 6. Identificadores e convenções

Identificadores nomeiam tipos, métodos, campos, variáveis e pacotes.

Regras gerais:

- Não podem começar com dígito.
- Não podem ser palavras-chave.
- Diferenciam maiúsculas e minúsculas.
- Podem usar caracteres Unicode permitidos pela especificação.
- `$` é permitido, mas normalmente deve ser evitado em código escrito manualmente.
- `_` isolado depende da versão: inválido como identificador desde Java 9.

### 6.1 Convenções

| Elemento | Convenção | Exemplo |
|---|---|---|
| Classe | PascalCase | `PedidoVenda` |
| Interface | PascalCase | `Repositorio` |
| Método | camelCase | `calcularTotal()` |
| Variável | camelCase | `valorTotal` |
| Constante | MAIÚSCULAS_COM_UNDERSCORE | `LIMITE_MAXIMO` |
| Pacote | minúsculas | `br.com.empresa.vendas` |
| Enum | PascalCase; constantes maiúsculas | `StatusPedido.APROVADO` |
| Record | PascalCase | `ClienteResumo` |

### 6.2 Comentários

```java
// Comentário de uma linha

/*
 * Comentário de múltiplas linhas.
 */

/**
 * Comentário JavaDoc.
 */
```

Comentários devem explicar intenção, restrições ou decisões não óbvias, e não repetir literalmente cada instrução.

---

## 7. Tipos de dados

Java possui tipos primitivos e tipos de referência.

### 7.1 Tipos primitivos

| Tipo | Tamanho | Característica |
|---|---:|---|
| `byte` | 8 bits | Inteiro com sinal |
| `short` | 16 bits | Inteiro com sinal |
| `int` | 32 bits | Inteiro com sinal |
| `long` | 64 bits | Inteiro com sinal |
| `float` | 32 bits | IEEE 754 |
| `double` | 64 bits | IEEE 754 |
| `char` | 16 bits | Unidade UTF-16 |
| `boolean` | Especificado pela JVM | `true` ou `false` |

Valores padrão de campos: zero para tipos numéricos, `false` para boolean e `'\u0000'` para char. Referências recebem `null`. Variáveis locais precisam ser inicializadas antes do uso.

### 7.2 Tipos de referência

Incluem classes, interfaces, enums, arrays, records e outros tipos de referência. Uma variável de referência pode conter `null` ou referenciar um objeto.

### 7.3 `char` e Unicode

`char` representa uma unidade de código UTF-16, não necessariamente um caractere Unicode completo. Alguns caracteres fora do plano básico são representados por um par substituto (`surrogate pair`).

Para percorrer pontos de código Unicode, considere métodos de `String` e `Character`, como `codePointAt()` e `codePoints()`.

### 7.4 BigDecimal

Para dinheiro e cálculos decimais exatos, considere `BigDecimal`:

```java
BigDecimal preco = new BigDecimal("19.90");
BigDecimal quantidade = new BigDecimal("3");
BigDecimal total = preco.multiply(quantidade);
```

Evite construir valores financeiros com `new BigDecimal(0.1)`, pois o `double` já pode conter aproximação binária.

---

## 8. Variáveis, constantes e escopo

### 8.1 Declaração

```java
int idade = 30;
String nome = "Ana";
```

### 8.2 Categorias

- Local: declarada dentro de método ou bloco.
- Parâmetro: declarada na assinatura de método ou construtor.
- Instância: campo pertencente a cada objeto.
- Estática: campo compartilhado pela classe.
- `final`: recebe atribuição uma única vez.

### 8.3 `final`

```java
public static final int MAX_TENTATIVAS = 3;
```

Uma referência `final` não pode apontar para outro objeto depois de inicializada, mas o objeto pode continuar mutável.

### 8.4 `var` (Java 10+)

`var` permite inferência de tipo para variáveis locais com inicializador:

```java
var nome = "Ana";       // String
var quantidade = 10;    // int
```

Não significa tipagem dinâmica: o tipo continua definido em compilação. Não pode ser usado como tipo de campo, tipo de parâmetro ou retorno de método. Não use em código destinado ao Java 8.

### 8.5 Escopo e shadowing

Um bloco cria escopo para variáveis locais. Evite declarar variáveis com nomes que escondam campos ou variáveis externas, pois isso dificulta a leitura.

---

## 9. Conversões e promoção numérica

### 9.1 Widening

Conversão numérica que amplia o tipo, normalmente implícita:

```java
int numero = 10;
long maior = numero;
double decimal = maior;
```

### 9.2 Narrowing

Conversão que pode perder informação e exige cast:

```java
double valor = 9.8;
int inteiro = (int) valor; // 9
```

### 9.3 Promoção numérica

`byte`, `short` e `char` são normalmente promovidos a `int` em expressões aritméticas.

```java
byte a = 10;
byte b = 20;
// byte c = a + b; // erro
int c = a + b;
```

### 9.4 Conversão textual

```java
int idade = Integer.parseInt("30");
double preco = Double.parseDouble("12.5");
String texto = String.valueOf(idade);
```

Trate `NumberFormatException` quando o texto vier de entrada externa.

---

## 10. Operadores

### 10.1 Aritméticos

`+`, `-`, `*`, `/`, `%`.

Na divisão entre inteiros, a parte fracionária é descartada.

### 10.2 Atribuição

`=`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`.

### 10.3 Comparação

`==`, `!=`, `>`, `<`, `>=`, `<=`.

Em referências, `==` compara identidade de referência. Use `equals()` para igualdade de conteúdo, quando implementado adequadamente.

### 10.4 Lógicos

- `&&`: AND com curto-circuito.
- `||`: OR com curto-circuito.
- `!`: negação.
- `&`, `|`, `^`: operações bit a bit; também podem operar sobre boolean sem curto-circuito.

### 10.5 Incremento

`++` e `--`, prefixados ou pós-fixados.

### 10.6 Bit a bit

`&`, `|`, `^`, `~`, `<<`, `>>`, `>>>`.

### 10.7 Ternário

```java
String situacao = idade >= 18 ? "Adulto" : "Menor";
```

### 10.8 Precedência

Multiplicação e divisão precedem soma e subtração; comparações precedem `&&` e `||`; atribuições possuem baixa precedência. Use parênteses para explicitar a intenção.

---

## 11. Controle de fluxo

### 11.1 if / else

```java
if (nota >= 7) {
    System.out.println("Aprovado");
} else if (nota >= 5) {
    System.out.println("Recuperação");
} else {
    System.out.println("Reprovado");
}
```

A condição deve ser booleana; Java não converte inteiros em boolean.

### 11.2 switch tradicional

```java
switch (status) {
    case "ABERTO":
        System.out.println("Em andamento");
        break;
    case "FECHADO":
        System.out.println("Concluído");
        break;
    default:
        System.out.println("Desconhecido");
}
```

No Java 8, `switch` aceita tipos inteiros compatíveis, wrappers correspondentes, `enum` e `String`. Sem `break`, pode ocorrer fall-through.

### 11.3 Switch expressions (Java 14+)

```java
String descricao = switch (status) {
    case "ABERTO" -> "Em andamento";
    case "FECHADO" -> "Concluído";
    default -> "Desconhecido";
};
```

A sintaxe acima não compila em Java 8. Switch expressions foram finalizadas no Java 14. Em blocos de switch expression, `yield` pode fornecer o valor de um bloco.

### 11.4 Laços

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}

while (condicao) {
    executar();
}

do {
    executar();
} while (condicao);
```

### 11.5 Enhanced for

```java
for (String nome : nomes) {
    System.out.println(nome);
}
```

### 11.6 break, continue e labels

- `break`: encerra o laço ou switch mais próximo.
- `continue`: avança para a próxima iteração.
- Labels permitem direcionar break/continue a estruturas externas. Use com moderação.

### 11.7 Pattern matching de instanceof (Java 16+)

```java
if (objeto instanceof String texto) {
    System.out.println(texto.length());
}
```

O padrão declara uma variável de padrão quando a verificação é bem-sucedida. Não é sintaxe Java 8.

### 11.8 Pattern matching em switch (Java 21+)

Permite selecionar por tipo e, em versões recentes, usar guardas:

```java
String resultado = switch (objeto) {
    case null -> "nulo";
    case String texto when !texto.isEmpty() -> texto;
    case String texto -> "texto vazio";
    default -> "outro tipo";
};
```

A sintaxe e as regras de exaustividade dependem da versão. Não use em projetos Java 8.

---

## 12. Arrays e varargs

### 12.1 Array unidimensional

```java
int[] numeros = {10, 20, 30};
System.out.println(numeros[0]);
System.out.println(numeros.length);
```

Array tem tamanho fixo e índices iniciados em zero. Índice inválido gera `ArrayIndexOutOfBoundsException`.

### 12.2 Array multidimensional

```java
int[][] matriz = {
    {1, 2},
    {3, 4}
};
```

Arrays multidimensionais são arrays de arrays e podem ser irregulares.

### 12.3 Arrays utilitários

```java
Arrays.sort(numeros);
System.out.println(Arrays.toString(numeros));
```

### 12.4 Varargs

```java
public static int somar(int... valores) {
    int total = 0;
    for (int valor : valores) {
        total += valor;
    }
    return total;
}
```

Varargs é tratado como array no corpo do método. Só pode haver um parâmetro varargs, e ele deve ser o último.

---

## 13. Classes e objetos

### 13.1 Classe

```java
public class Produto {
    private final String nome;
    private BigDecimal preco;

    public Produto(String nome, BigDecimal preco) {
        this.nome = nome;
        this.preco = preco;
    }

    public String getNome() {
        return nome;
    }

    public BigDecimal getPreco() {
        return preco;
    }
}
```

### 13.2 Objeto

```java
Produto produto = new Produto(
    "Teclado", new BigDecimal("100.00"));
```

Objeto é uma instância de uma classe. Possui estado e comportamento.

### 13.3 this

`this` referencia a instância atual. Pode acessar campos, métodos e chamar outro construtor por `this(...)`, desde que essa chamada seja a primeira instrução do construtor.

### 13.4 static

Membros estáticos pertencem à classe:

```java
public class Contador {
    private static int quantidade;

    public Contador() {
        quantidade++;
    }

    public static int getQuantidade() {
        return quantidade;
    }
}
```

Métodos estáticos não possuem `this` e não acessam diretamente membros de instância sem uma referência.

### 13.5 Inicialização

A inicialização de classe e objeto envolve valores padrão, inicializadores de campos, blocos de inicialização e construtores. A ordem de inicialização importa; evite lógica complexa em inicializadores.

---

## 14. Encapsulamento e acesso

Encapsulamento protege invariantes e reduz dependência da estrutura interna.

### 14.1 Modificadores

| Acesso | Classe | Pacote | Subclasse em outro pacote | Geral |
|---|---:|---:|---:|---:|
| `private` | Sim | Não | Não diretamente | Não |
| package-private | Sim | Sim | Não por acesso herdado | Não |
| `protected` | Sim | Sim | Sim, sujeito às regras de referência | Não irrestrito |
| `public` | Sim | Sim | Sim | Sim |

### 14.2 Exemplo

```java
public class Conta {
    private BigDecimal saldo = BigDecimal.ZERO;

    public void depositar(BigDecimal valor) {
        if (valor == null || valor.signum() <= 0) {
            throw new IllegalArgumentException("Valor inválido");
        }
        saldo = saldo.add(valor);
    }

    public BigDecimal getSaldo() {
        return saldo;
    }
}
```

Não exponha setters automaticamente. Um objeto pode oferecer operações de negócio em vez de permitir alteração arbitrária de cada campo.

---

## 15. Herança e polimorfismo

### 15.1 extends

```java
public class Funcionario {
    public void trabalhar() {
        System.out.println("Trabalhando");
    }
}

public class Desenvolvedor extends Funcionario {
    public void programar() {
        System.out.println("Programando");
    }
}
```

Uma classe estende diretamente apenas uma classe, mas pode implementar várias interfaces.

### 15.2 super

`super` acessa membros da superclasse e invoca seu construtor. `super(...)`, quando usado, deve ser a primeira instrução do construtor.

### 15.3 Sobrescrita

```java
@Override
public void trabalhar() {
    System.out.println("Desenvolvendo software");
}
```

A implementação é escolhida em tempo de execução conforme o tipo real do objeto.

### 15.4 Sobrecarga

Métodos com mesmo nome e listas de parâmetros diferentes. Alterar apenas o retorno não cria sobrecarga.

### 15.5 Polimorfismo

```java
Funcionario funcionario = new Desenvolvedor();
funcionario.trabalhar();
```

A referência é do tipo `Funcionario`, mas a implementação sobrescrita executada pertence ao objeto `Desenvolvedor`.

### 15.6 final

- Classe final: não pode ser estendida.
- Método final: não pode ser sobrescrito.
- Variável final: recebe uma única atribuição.

### 15.7 Composição

Composição modela relações “tem um” e frequentemente oferece menor acoplamento que herança:

```java
public class Pedido {
    private final Cliente cliente;
}
```

---

## 16. Abstração e interfaces

### 16.1 Classe abstrata

```java
public abstract class Forma {
    public abstract double calcularArea();

    public void exibir() {
        System.out.println("Forma");
    }
}
```

Não pode ser instanciada diretamente. Pode conter estado, construtores e métodos concretos.

### 16.2 Interface

```java
public interface Repositorio<T> {
    T buscarPorId(Long id);

    default boolean existe(Long id) {
        return buscarPorId(id) != null;
    }

    static void validarId(Long id) {
        if (id == null || id <= 0) {
            throw new IllegalArgumentException("ID inválido");
        }
    }
}
```

Java 8 introduziu métodos `default` e métodos `static` em interfaces. Métodos abstratos de interface são implicitamente públicos. Campos declarados em interfaces são implicitamente `public static final`.

### 16.3 Métodos privados em interfaces (Java 9+)

Métodos privados podem ser utilizados para compartilhar implementação entre métodos default ou static da própria interface. Não são herdados como parte do contrato público.

### 16.4 Interface funcional

Uma interface funcional possui um único método abstrato relevante para sua função. Pode conter métodos default e static.

---

## 17. Enums, records e classes seladas

### 17.1 Enum (Java 5+)

```java
public enum StatusPedido {
    ABERTO,
    PROCESSANDO,
    APROVADO,
    CANCELADO
}
```

Enums podem ter campos, construtores e métodos:

```java
public enum Prioridade {
    BAIXA(1), MEDIA(2), ALTA(3);

    private final int nivel;

    Prioridade(int nivel) {
        this.nivel = nivel;
    }

    public int getNivel() {
        return nivel;
    }
}
```

### 17.2 Records (Java 16+)

Records são classes concisas destinadas principalmente a transportar dados:

```java
public record ClienteResumo(Long id, String nome) {
    public ClienteResumo {
        if (id == null) {
            throw new IllegalArgumentException("ID obrigatório");
        }
    }
}
```

O compilador gera componentes, acessores, `equals`, `hashCode` e `toString`. Records são implicitamente finais e seus componentes são finais, mas isso não torna automaticamente imutáveis os objetos mutáveis guardados em seus componentes.

Não são compatíveis com Java 8.

### 17.3 Sealed classes (Java 17+)

Restringem quais classes ou interfaces podem estender ou implementar determinado tipo:

```java
public sealed interface Resultado
    permits Sucesso, Falha {
}

public final class Sucesso implements Resultado {
}

public final class Falha implements Resultado {
}
```

Subtipos diretos precisam declarar-se `final`, `sealed` ou `non-sealed`, conforme as regras da linguagem.

### 17.4 Pattern matching e records (Java 21+)

Record patterns permitem decompor componentes de records em padrões. Combine com switch pattern matching quando a versão-alvo suportar.

---

## 18. Métodos, construtores e inicialização

### 18.1 Método

```java
public static double calcularMedia(double a, double b) {
    return (a + b) / 2;
}
```

### 18.2 Construtor

```java
public class Usuario {
    private final String nome;

    public Usuario() {
        this("Sem nome");
    }

    public Usuario(String nome) {
        this.nome = nome;
    }
}
```

Se nenhum construtor for declarado, o compilador fornece um construtor sem argumentos. Se um construtor for declarado, o construtor padrão não é gerado automaticamente.

### 18.3 Passagem por valor

Java sempre passa argumentos por valor. Para objetos, copia-se o valor da referência. O método pode alterar o estado do objeto, mas reatribuir o parâmetro não altera a variável do chamador.

### 18.4 Sobrecarga e retorno

A sobrecarga é determinada pelos parâmetros, não apenas pelo retorno.

### 18.5 Métodos genéricos

```java
public static <T> T primeiro(T[] itens) {
    return itens[0];
}
```

---

## 19. Pacotes e módulos

### 19.1 Pacotes

```java
package br.com.empresa.vendas;
```

Pacotes organizam tipos e ajudam a evitar colisões de nomes.

### 19.2 Imports

```java
import java.util.List;
import java.util.ArrayList;
```

`import java.util.*` não importa subpacotes.

### 19.3 static import

```java
import static java.lang.Math.PI;
import static java.lang.Math.sqrt;
```

Use com moderação para manter clara a origem dos membros.

### 19.4 Sistema de módulos (Java 9+)

O Java Platform Module System permite declarar dependências e expor pacotes explicitamente.

Exemplo de `module-info.java`:

```java
module br.com.exemplo.app {
    requires java.sql;
    exports br.com.exemplo.api;
}
```

Diretivas principais:

- `requires`: declara dependência de módulo.
- `exports`: torna pacote acessível a outros módulos.
- `opens`: permite acesso reflexivo profundo a pacote.
- `uses`: declara serviço consumido.
- `provides ... with`: declara implementação de serviço.
- `transitive`: propaga dependência para módulos consumidores.
- `static`: dependência opcional em tempo de execução, conforme regras de módulos.

### 19.5 Classpath e module path

- **Classpath:** mecanismo tradicional de localização de classes e JARs.
- **Module path:** mecanismo de localização de módulos nomeados.

Não misture os conceitos sem entender como o ambiente está configurado.

---

## 20. Exceções

### 20.1 Hierarquia

```text
Throwable
├── Error
└── Exception
    └── RuntimeException
```

- Checked: subclasses de `Exception`, exceto `RuntimeException` e suas subclasses; precisam ser capturadas ou declaradas.
- Unchecked: `RuntimeException` e subclasses.
- `Error`: falhas graves, normalmente não tratadas pela aplicação.

### 20.2 try/catch

```java
try {
    int valor = Integer.parseInt("abc");
} catch (NumberFormatException e) {
    System.err.println("Número inválido: " + e.getMessage());
}
```

### 20.3 Multi-catch (Java 7+)

```java
try {
    executar();
} catch (IOException | SQLException e) {
    registrar(e);
}
```

### 20.4 finally

Executa na conclusão normal do bloco try/catch, salvo encerramento abrupto ou condições excepcionais. Não substitui gerenciamento correto de recursos.

### 20.5 throw e throws

- `throw`: lança uma exceção.
- `throws`: declara exceções propagáveis.

### 20.6 Exceção personalizada

```java
public class RegraNegocioException extends Exception {
    public RegraNegocioException(String mensagem) {
        super(mensagem);
    }
}
```

### 20.7 Try-with-resources (Java 7+)

```java
try (BufferedReader reader =
         new BufferedReader(new FileReader("dados.txt"))) {
    System.out.println(reader.readLine());
}
```

Fecha automaticamente recursos `AutoCloseable`.

### 20.8 Boas práticas

- Capture apenas o que consegue tratar.
- Preserve a causa ao encapsular falhas.
- Não ignore exceções.
- Não use exceções para controle normal de fluxo.
- Evite mensagens genéricas sem contexto.
- Não exponha detalhes sensíveis em mensagens para usuários finais.

---

## 21. Generics

### 21.1 Classe genérica

```java
public class Caixa<T> {
    private T valor;

    public void guardar(T valor) {
        this.valor = valor;
    }

    public T obter() {
        return valor;
    }
}
```

### 21.2 Limites

```java
public static <T extends Number> double converter(T numero) {
    return numero.doubleValue();
}
```

### 21.3 Wildcards

- `<?>`: tipo desconhecido.
- `<? extends T>`: produtor de valores compatíveis com T.
- `<? super T>`: consumidor de valores T.

PECS: Producer Extends, Consumer Super.

### 21.4 Type erasure

A informação genérica é em grande parte apagada na compilação. Por isso, não se pode usar `new T()`, testar `instanceof List<String>` diretamente ou criar diretamente `new T[10]`.

### 21.5 Tipos primitivos

Generics usam tipos de referência. Utilize wrappers, como `Integer`, em vez de `int`.

---

## 22. Collections Framework

### 22.1 Interfaces

| Interface | Característica |
|---|---|
| `Collection` | Interface-base de coleções. |
| `List` | Sequência ordenada, permite duplicatas. |
| `Set` | Elementos sem duplicidade conforme igualdade/ordenação. |
| `Queue` | Fila de processamento. |
| `Deque` | Fila de duas extremidades. |
| `Map` | Mapeia chaves a valores; não estende Collection. |

### 22.2 Implementações

| Tipo | Característica |
|---|---|
| `ArrayList` | Lista baseada em array dinâmico. |
| `LinkedList` | Lista duplamente encadeada e deque. |
| `HashSet` | Conjunto baseado em hash, sem ordem garantida. |
| `LinkedHashSet` | Conjunto que preserva ordem de iteração. |
| `TreeSet` | Conjunto ordenado. |
| `HashMap` | Mapa baseado em hash, sem ordem garantida. |
| `LinkedHashMap` | Mapa com ordem de iteração definida. |
| `TreeMap` | Mapa ordenado pelas chaves. |
| `PriorityQueue` | Fila de prioridade. |
| `ArrayDeque` | Deque eficiente para uso geral. |

### 22.3 List

```java
List<String> nomes = new ArrayList<String>();
nomes.add("Ana");
nomes.add("Bruno");
nomes.add("Ana");
```

### 22.4 Set

```java
Set<String> codigos = new HashSet<String>();
codigos.add("A1");
codigos.add("A1");
```

### 22.5 Map

```java
Map<Long, String> clientes = new HashMap<Long, String>();
clientes.put(1L, "Ana");
String nome = clientes.get(1L);
```

### 22.6 Iteração

```java
for (Map.Entry<Long, String> item : clientes.entrySet()) {
    System.out.println(item.getKey() + ": " + item.getValue());
}
```

### 22.7 Ordenação

Use `Comparable` para ordenação natural e `Comparator` para critérios externos.

```java
nomes.sort(Comparator.naturalOrder());
```

`List.sort` está disponível desde Java 8.

### 22.8 equals e hashCode

Se dois objetos são iguais por `equals()`, devem retornar o mesmo `hashCode()`. Essa regra é fundamental para `HashMap` e `HashSet`.

### 22.9 Coleções imutáveis e fábricas

`Collections.unmodifiableList(lista)` cria uma visão não modificável, mas a lista original pode continuar mutável.

`List.of(...)`, `Set.of(...)` e `Map.of(...)` foram introduzidos no Java 9 e criam coleções não modificáveis. Não estão disponíveis no Java 8.

---

## 23. Wrappers, boxing e Optional

### 23.1 Wrappers

`Boolean`, `Byte`, `Character`, `Short`, `Integer`, `Long`, `Float` e `Double` correspondem aos tipos primitivos.

### 23.2 Autoboxing

```java
Integer numero = 10;
int valor = numero;
```

Unboxing de `null` causa `NullPointerException`.

### 23.3 Optional (Java 8+)

```java
Optional<String> nome = Optional.ofNullable(buscarNome());
String resultado = nome.orElse("Não informado");
```

Métodos importantes: `of`, `ofNullable`, `empty`, `isPresent`, `ifPresent`, `orElse`, `orElseGet`, `orElseThrow`, `map`, `flatMap` e `filter`.

Use principalmente como retorno para expressar ausência. Evite chamar `get()` sem verificar presença.

### 23.4 Optional.or (Java 9+)

`or()` permite fornecer outro Optional quando o atual está vazio. Não existe no Java 8.

### 23.5 Optional.stream (Java 9+)

Converte Optional em Stream com zero ou um elemento. Não existe no Java 8.

---

## 24. Lambdas e interfaces funcionais

### 24.1 Lambda (Java 8+)

```java
Runnable tarefa = () -> System.out.println("Executando");
```

### 24.2 Interfaces funcionais

| Interface | Método | Finalidade |
|---|---|---|
| `Predicate<T>` | `boolean test(T)` | Condição. |
| `Function<T,R>` | `R apply(T)` | Transformação. |
| `Consumer<T>` | `void accept(T)` | Consumo. |
| `Supplier<T>` | `T get()` | Fornecimento. |
| `UnaryOperator<T>` | `T apply(T)` | Operação sobre mesmo tipo. |
| `BinaryOperator<T>` | `T apply(T,T)` | Operação entre dois valores do mesmo tipo. |
| `BiFunction<T,U,R>` | `R apply(T,U)` | Transformação de dois valores. |
| `BiPredicate<T,U>` | `boolean test(T,U)` | Teste de dois valores. |

### 24.3 Captura de variáveis

Lambdas podem capturar variáveis locais `final` ou efetivamente finais. Isso não torna automaticamente imutável o objeto referenciado.

### 24.4 Exemplo

```java
Predicate<Integer> maiorDeIdade = idade -> idade >= 18;
System.out.println(maiorDeIdade.test(20));
```

---

## 25. Stream API

Stream descreve processamento de dados; não é uma coleção que armazena os elementos.

### 25.1 Pipeline

```text
Fonte -> operações intermediárias -> operação terminal
```

### 25.2 Operações intermediárias

`filter`, `map`, `flatMap`, `distinct`, `sorted`, `peek`, `limit`, `skip`.

### 25.3 Operações terminais

`forEach`, `collect`, `reduce`, `count`, `min`, `max`, `anyMatch`, `allMatch`, `noneMatch`, `findFirst`, `findAny`, `toArray`.

### 25.4 Exemplo

```java
List<String> resultado = nomes.stream()
    .filter(nome -> nome.startsWith("A"))
    .map(String::toUpperCase)
    .sorted()
    .collect(Collectors.toList());
```

### 25.5 Collectors

`toList`, `toSet`, `toMap`, `joining`, `groupingBy`, `partitioningBy`, `counting`, `mapping` e `summarizingInt`.

### 25.6 Streams paralelas

`parallelStream()` pode executar processamento em paralelo, mas não garante melhoria. Avalie tamanho, custo por elemento, estado compartilhado, ordenação e recursos disponíveis.

### 25.7 APIs posteriores

- `Stream.ofNullable`: Java 9+.
- `takeWhile` e `dropWhile`: Java 9+.
- `Stream.toList()`: Java 16+; retorna lista não modificável.
- `mapMulti`: Java 16+.

Em Java 8, use `collect(Collectors.toList())` para coletar em lista.

---

## 26. Referências de método

### 26.1 Método estático

```java
Function<String, Integer> conversor = Integer::parseInt;
```

### 26.2 Método de objeto específico

```java
Consumer<String> impressor = System.out::println;
```

### 26.3 Método de instância de objeto arbitrário

```java
Function<String, String> maiusculo = String::toUpperCase;
```

### 26.4 Construtor

```java
Supplier<ArrayList<String>> criador = ArrayList::new;
```

---

## 27. Anotações e reflexão

### 27.1 Anotações comuns

- `@Override`: sobrescrita.
- `@Deprecated`: uso desaconselhado.
- `@SuppressWarnings`: supressão de avisos.
- `@FunctionalInterface`: contrato de interface funcional.
- `@SafeVarargs`: segurança de varargs genéricos, quando aplicável.

### 27.2 Criando anotação

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Auditoria {
    String descricao();
}
```

### 27.3 Meta-anotações

`@Target`, `@Retention`, `@Documented`, `@Inherited` e `@Repeatable`.

### 27.4 Reflexão

Reflection permite inspecionar classes, métodos, campos e construtores em tempo de execução.

```java
Class<?> tipo = Class.forName("br.com.exemplo.Cliente");
for (Method metodo : tipo.getDeclaredMethods()) {
    System.out.println(metodo.getName());
}
```

Use reflexão com cuidado: pode reduzir segurança de tipos, dificultar refatorações e sofrer restrições do sistema de módulos.

### 27.5 Encapsulamento forte (Java 9+)

Acesso reflexivo a internals de módulos pode ser restringido. Não dependa de APIs internas do JDK.

---

## 28. Concorrência e paralelismo

### 28.1 Thread e Runnable

```java
Thread thread = new Thread(() -> {
    System.out.println("Outra thread");
});
thread.start();
```

`start()` inicia nova execução; chamar `run()` diretamente não inicia uma thread nova.

### 28.2 ExecutorService

```java
ExecutorService executor = Executors.newFixedThreadPool(2);
try {
    executor.submit(() -> processar());
} finally {
    executor.shutdown();
}
```

### 28.3 Callable e Future

`Callable<V>` retorna resultado e pode lançar exceção. `Future<V>` representa resultado futuro.

### 28.4 synchronized

Protege região por monitor:

```java
synchronized (lock) {
    contador++;
}
```

### 28.5 volatile

Garante visibilidade e regras de ordenação para leituras/escritas de campo entre threads, mas não torna `contador++` atômico.

### 28.6 Atomic

`AtomicInteger`, `AtomicLong` e outras classes oferecem operações atômicas.

### 28.7 Problemas

- Race condition.
- Deadlock.
- Starvation.
- Problemas de visibilidade.
- Contenção excessiva.
- Vazamento de threads ou tarefas.

### 28.8 CompletableFuture (Java 8+)

```java
CompletableFuture.supplyAsync(() -> "Java")
    .thenApply(String::toUpperCase)
    .thenAccept(System.out::println);
```

Considere executor, exceções, cancelamento e ciclo de vida.

### 28.9 Virtual threads (Java 21+)

Virtual threads são threads leves gerenciadas pela JVM, úteis especialmente para aplicações com muitas tarefas bloqueantes de I/O. Não tornam automaticamente operações CPU-bound mais rápidas.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> consultarServico());
}
```

A forma de gerenciamento e as APIs devem ser verificadas conforme a versão exata do JDK. O exemplo acima exige Java 21+.

---

## 29. Entrada e saída

### 29.1 Scanner

```java
Scanner scanner = new Scanner(System.in);
String nome = scanner.nextLine();
```

Atenção ao uso conjunto de `nextInt()` e `nextLine()`: a quebra de linha pode permanecer no buffer.

### 29.2 BufferedReader

```java
BufferedReader reader =
    new BufferedReader(new InputStreamReader(System.in));
String linha = reader.readLine();
```

### 29.3 Saída formatada

```java
System.out.printf("Total: %.2f%n", 19.90);
```

`System.out` é saída padrão; `System.err` é saída de erro.

---

## 30. Arquivos e NIO

### 30.1 NIO.2 (Java 7+)

```java
Path caminho = Paths.get("dados", "clientes.txt");
Files.write(caminho, Arrays.asList("Ana", "Bruno"), StandardCharsets.UTF_8);
List<String> linhas = Files.readAllLines(caminho, StandardCharsets.UTF_8);
```

### 30.2 Operações

- `Files.exists`: verifica existência.
- `Files.copy`: copia.
- `Files.move`: move.
- `Files.delete`: exclui.
- `Files.createDirectories`: cria diretórios.
- `Files.list`: lista entradas de diretório.
- `Files.walk`: percorre árvore de diretórios.

Streams retornadas por `Files.list` e `Files.walk` devem ser fechadas.

### 30.3 Charset

Defina explicitamente a codificação de arquivos e protocolos. UTF-8 é geralmente recomendado.

### 30.4 APIs posteriores

- `Files.readString` e `Files.writeString`: Java 11+.
- `Path.of`: Java 11+.
- `Files.mismatch`: Java 12+.

Em Java 8, utilize `Paths.get` e métodos disponíveis na API dessa versão.

---

## 31. Data e hora

### 31.1 java.time (Java 8+)

| Tipo | Significado |
|---|---|
| `LocalDate` | Data sem hora/fuso. |
| `LocalTime` | Hora sem data/fuso. |
| `LocalDateTime` | Data e hora sem fuso. |
| `ZonedDateTime` | Data e hora com zona. |
| `OffsetDateTime` | Data e hora com offset. |
| `Instant` | Instante UTC. |
| `Duration` | Duração baseada em tempo. |
| `Period` | Período baseado em datas. |
| `DateTimeFormatter` | Formatação/análise. |

### 31.2 Exemplo

```java
LocalDate hoje = LocalDate.now();
LocalDate amanha = hoje.plusDays(1);

DateTimeFormatter formato =
    DateTimeFormatter.ofPattern("dd/MM/yyyy");

String texto = hoje.format(formato);
```

### 31.3 Fuso

```java
ZonedDateTime agora = ZonedDateTime.now(
    ZoneId.of("America/Manaus"));
```

Prefira IDs de zona IANA em vez de offsets fixos quando a regra depender de uma região.

### 31.4 API legada

`Date`, `Calendar` e `SimpleDateFormat` são APIs antigas. Podem ser necessárias em sistemas legados, mas `java.time` é preferível em novos códigos.

---

## 32. Strings, Unicode e regex

### 32.1 String é imutável

```java
String nome = "Java";
String maiusculo = nome.toUpperCase();
```

A operação retorna uma nova String.

### 32.2 Comparação

```java
a.equals(b);
a.equalsIgnoreCase(b);
```

`==` compara referências.

### 32.3 StringBuilder

```java
StringBuilder texto = new StringBuilder();
texto.append("Java").append(" moderno");
```

### 32.4 Text blocks (Java 15+)

```java
String json = """
    {
      "nome": "Ana",
      "ativo": true
    }
    """;
```

Não use em Java 8. Text blocks passaram por versões de preview antes de serem finalizados.

### 32.5 Métodos modernos de String

- `isBlank`, `strip`, `stripLeading`, `stripTrailing`, `lines`, `repeat`: Java 11+.
- `formatted`: Java 15+.
- `indent`, `transform`: Java 12+.
- `stripIndent`, `translateEscapes`: Java 15+.

### 32.6 Expressões regulares

```java
Pattern padrao = Pattern.compile("^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+$");
Matcher matcher = padrao.matcher(email);
boolean valido = matcher.matches();
```

`matches()` verifica a string inteira. Para procurar uma ocorrência, use `find()`.

---

## 33. JDBC e banco de dados

### 33.1 Fluxo

1. Obter conexão.
2. Preparar SQL.
3. Definir parâmetros.
4. Executar.
5. Processar resultado.
6. Fechar recursos.

### 33.2 PreparedStatement

```java
String sql = "SELECT id, nome FROM cliente WHERE id = ?";

try (Connection conexao = dataSource.getConnection();
     PreparedStatement comando = conexao.prepareStatement(sql)) {

    comando.setLong(1, 10L);

    try (ResultSet rs = comando.executeQuery()) {
        while (rs.next()) {
            System.out.println(rs.getLong("id"));
            System.out.println(rs.getString("nome"));
        }
    }
}
```

`DataSource` é normalmente preferível a criar conexões diretamente por `DriverManager` em aplicações gerenciadas.

### 33.3 Execução

- `executeQuery()`: consulta com ResultSet.
- `executeUpdate()`: insert/update/delete e comandos que retornam quantidade afetada.
- `execute()`: execução genérica.

### 33.4 Transações

```java
try (Connection conexao = dataSource.getConnection()) {
    conexao.setAutoCommit(false);
    try {
        executarOperacaoA(conexao);
        executarOperacaoB(conexao);
        conexao.commit();
    } catch (SQLException e) {
        conexao.rollback();
        throw e;
    }
}
```

Considere também isolamento, timeout, falhas de rollback e gestão de pool.

### 33.5 Segurança

Use parâmetros para valores. Identificadores SQL dinâmicos, como nomes de tabela ou coluna, normalmente não podem ser parametrizados como valores; valide-os por lista permitida.

---

## 34. Rede e HTTP

### 34.1 APIs clássicas

Java possui APIs de rede como `URL`, `URLConnection`, `Socket` e `ServerSocket`.

### 34.2 HTTP Client (Java 11+)

```java
HttpClient cliente = HttpClient.newHttpClient();

HttpRequest requisicao = HttpRequest.newBuilder()
    .uri(URI.create("https://example.com"))
    .GET()
    .build();

HttpResponse<String> resposta =
    cliente.send(requisicao, HttpResponse.BodyHandlers.ofString());

System.out.println(resposta.statusCode());
```

`java.net.http.HttpClient` foi padronizado no Java 11. Não está disponível no Java 8; projetos Java 8 podem utilizar `HttpURLConnection` ou bibliotecas compatíveis, conforme dependências aprovadas.

### 34.3 Cuidados

- Defina timeouts.
- Valide certificados TLS.
- Não desative validação TLS em produção.
- Trate códigos HTTP e falhas de rede.
- Evite registrar tokens, senhas e dados pessoais.
- Considere limites, retries e idempotência.

---

## 35. Testes e qualidade

### 35.1 Tipos de teste

- Unitário: testa unidade isolada.
- Integração: verifica interação entre componentes.
- Contrato: verifica compatibilidade de interfaces entre sistemas.
- End-to-end: valida fluxo completo.
- Regressão: detecta retorno de defeitos anteriores.

### 35.2 JUnit

JUnit é biblioteca externa, não parte da linguagem Java. Verifique a versão compatível com o JDK do projeto.

Exemplo ilustrativo com JUnit 5:

```java
@Test
void deveSomarDoisNumeros() {
    assertEquals(5, Calculadora.somar(2, 3));
}
```

JUnit 5 não deve ser confundido com JUnit 4, cuja API e imports são diferentes.

### 35.3 Testabilidade

- Separe regras de negócio de infraestrutura.
- Evite dependências globais difíceis de substituir.
- Injete dependências quando apropriado.
- Teste casos de borda e falhas.
- Evite testes que dependam de estado externo instável.

### 35.4 Ferramentas

Maven, Gradle, JaCoCo, Checkstyle, SpotBugs e SonarQube são ferramentas externas. Sua compatibilidade depende das versões e configurações escolhidas.

---

## 36. Build, dependências e empacotamento

### 36.1 Maven

Maven utiliza `pom.xml` para declarar projeto, dependências, plugins e ciclo de build.

Exemplo reduzido:

```xml
<properties>
    <maven.compiler.release>8</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

A propriedade `maven.compiler.release` requer versão de plugin/compiler compatível. Em projetos antigos, pode ser necessário configurar `source` e `target`, compreendendo suas limitações.

### 36.2 Gradle

Gradle usa arquivos como `build.gradle` ou `build.gradle.kts`. A configuração de toolchain permite selecionar o JDK de compilação.

### 36.3 Dependências

- Declare versões de forma controlada.
- Evite dependências sem manutenção.
- Avalie licenças e vulnerabilidades.
- Prefira repositórios confiáveis.
- Não inclua bibliotecas que dupliquem funcionalidades já disponíveis sem justificativa.

### 36.4 Empacotamento

Aplicações podem ser distribuídas como JAR, WAR ou outros formatos, conforme o tipo de aplicação e o servidor utilizado.

---

## 37. JVM, memória e desempenho

### 37.1 Áreas de memória conceituais

- Heap: objetos e arrays.
- Stack: frames de métodos, variáveis locais e dados de execução por thread.
- Metaspace: metadados de classes na JVM HotSpot moderna.
- Memória nativa: recursos fora do heap Java, incluindo buffers e bibliotecas nativas.

A organização física exata depende da JVM.

### 37.2 Garbage Collector

O GC identifica objetos não alcançáveis e recupera memória. Não existe garantia de que um objeto seja coletado imediatamente após perder referências.

### 37.3 Vazamentos de memória

Podem ocorrer quando referências desnecessárias permanecem alcançáveis, por exemplo em caches sem limite, listeners não removidos ou coleções estáticas que crescem continuamente.

### 37.4 JIT e profiling

Meça antes de otimizar. Use ferramentas de profiling para identificar CPU, alocação, bloqueios e I/O. O custo de banco de dados e rede frequentemente supera o custo de pequenas operações locais.

### 37.5 Diagnóstico

Ferramentas como `jcmd`, `jstack`, `jmap` e Java Flight Recorder dependem da distribuição e versão do JDK. Consulte a documentação da ferramenta instalada.

---

## 38. Segurança e boas práticas

### 38.1 Código

- Prefira nomes explícitos e métodos com responsabilidade clara.
- Mantenha classes coesas.
- Evite duplicação.
- Prefira composição quando adequada.
- Programe para interfaces quando reduzir acoplamento.
- Evite mutabilidade compartilhada desnecessária.

### 38.2 Entradas e dados

- Valide dados em fronteiras do sistema.
- Não confie em parâmetros recebidos.
- Utilize PreparedStatement.
- Codifique corretamente dados em HTML, SQL, URL e outros contextos.
- Defina limites de tamanho e tempo para entradas externas.

### 38.3 Segredos

- Não armazene senhas, tokens ou chaves no repositório.
- Utilize mecanismos de configuração e secret management.
- Não registre credenciais ou dados sensíveis em logs.

### 38.4 Dependências

- Mantenha JDK e bibliotecas atualizados conforme política de suporte.
- Verifique CVEs e avisos de segurança.
- Remova dependências sem uso.
- Evite APIs internas e não suportadas.

### 38.5 Concorrência

- Prefira imutabilidade quando possível.
- Defina claramente propriedade e ciclo de vida de recursos.
- Evite bloqueios extensos.
- Não suponha que `volatile` substitua sincronização para operações compostas.

---

## 39. Recursos por versão

Esta seção é um mapa de compatibilidade. Recursos podem ter sido preview ou incubator antes de se tornarem definitivos.

### Java 5

- Generics.
- Enhanced for.
- Enums.
- Anotações.
- Autoboxing/unboxing.
- Varargs.
- Imports estáticos.

### Java 7

- Diamond operator (`<>`).
- Try-with-resources.
- Multi-catch.
- Strings em `switch`.
- Literais binários.
- Underscores em literais numéricos.
- NIO.2 (`Path`, `Files`).

Exemplo diamond:

```java
List<String> nomes = new ArrayList<>();
```

### Java 8

- Lambda expressions.
- Method references.
- Stream API.
- Optional.
- Métodos default e static em interfaces.
- `java.time`.
- `CompletableFuture`.
- `Base64` na biblioteca padrão.
- Anotações em tipos e repetíveis.

### Java 9

- Sistema de módulos.
- JShell.
- Métodos privados em interfaces.
- Métodos de fábrica para coleções (`List.of`, `Set.of`, `Map.of`).
- `Stream.takeWhile`, `dropWhile` e `ofNullable`.
- `Optional.or`, `ifPresentOrElse` e `stream`.
- `try` com variável efetivamente final declarada anteriormente.

### Java 10

- `var` para variáveis locais.
- Melhorias de inferência e APIs.

### Java 11

- HTTP Client padronizado.
- `String.isBlank`, `strip`, `lines`, `repeat`.
- `Files.readString` e `writeString`.
- Execução de arquivo-fonte com `java Arquivo.java` em cenários suportados.
- APIs de coleções e JVM aprimoradas.

### Java 12

- Switch expressions em preview.
- `String.indent` e `transform`.
- Melhorias de JVM e bibliotecas.

### Java 13

- Text blocks em preview.
- Evoluções de switch expressions em preview.
- Melhorias da plataforma.

### Java 14

- Switch expressions finalizadas.
- Records em preview.
- Pattern matching de `instanceof` em preview.
- Helpful NullPointerExceptions em recursos da JVM.

### Java 15

- Text blocks finalizados.
- Sealed classes em preview.
- Records e pattern matching de `instanceof` em preview.
- Hidden classes.

### Java 16

- Records finalizados.
- Pattern matching de `instanceof` finalizado.
- `Stream.toList`.
- `mapMulti`.
- Encapsulamento forte de internals do JDK.

### Java 17

- Sealed classes finalizadas.
- Pattern matching for switch em preview.
- Melhorias de linguagem e JVM.
- Fortalecimento de encapsulamento de APIs internas.

### Java 18

- UTF-8 como charset padrão.
- Simple Web Server para desenvolvimento e testes.
- Evolução da API de reflexão e documentação.

### Java 19

- Virtual threads em preview.
- Record patterns em preview.
- Pattern matching for switch em preview.
- Structured concurrency em incubação.

### Java 20

- Continuidade de virtual threads, record patterns e pattern matching for switch em preview.
- Evolução de structured concurrency e scoped values em incubação/preview.

### Java 21

- Virtual threads finalizadas.
- Record patterns finalizados.
- Pattern matching for switch finalizado.
- Sequenced Collections.
- String templates em preview nesta versão, posteriormente retirados/reavaliados; não trate como recurso final do Java 21.

### Java 22

- Foreign Function & Memory API finalizada.
- Unnamed variables and patterns.
- Evolução de statements antes de `super(...)` em preview.
- Class-File API em preview.

### Java 23

- Primitive types in patterns, `instanceof` e `switch` em preview.
- Module import declarations em preview.
- Markdown documentation comments em preview.
- Melhorias de bibliotecas e JVM.

### Java 24

- Melhorias de linguagem e APIs, incluindo evolução de recursos de preview.
- Melhorias de desempenho, segurança e ferramentas.
- Consulte as notas oficiais para identificar quais recursos foram finalizados, modificados ou retirados.

### Java 25

- Nova versão LTS.
- Evolução de linguagem, biblioteca padrão, JVM e ferramentas.
- Consulte JEPs e notas de lançamento para verificar o status final de cada recurso.
- Não presuma que um recurso anunciado em preview numa versão anterior permaneceu igual ou foi finalizado.

> **Regra de ouro:** para cada recurso moderno, consulte a JLS, API e release notes da versão-alvo. A presença de um recurso em preview não significa que ele esteja habilitado por padrão ou que sua sintaxe seja estável.

---

## 40. Erros frequentes e diagnóstico

| Erro | Causa provável | Prevenção |
|---|---|---|
| `NullPointerException` | Uso de referência nula. | Validar contratos e referências. |
| `NumberFormatException` | Texto numérico inválido. | Validar entrada e tratar conversão. |
| `ArrayIndexOutOfBoundsException` | Índice inválido. | Verificar limites. |
| `ClassCastException` | Cast incompatível. | Usar tipos e polimorfismo corretamente. |
| `ConcurrentModificationException` | Alteração estrutural durante iteração incompatível. | Usar Iterator ou estratégia adequada. |
| `NoSuchMethodError` | Incompatibilidade binária de dependências. | Alinhar versões de bibliotecas. |
| `UnsupportedClassVersionError` | Bytecode mais novo que a JVM. | Executar com JVM compatível. |
| `ClassNotFoundException` | Classe ausente em carregamento explícito. | Verificar classpath/module path. |
| `NoClassDefFoundError` | Classe necessária não disponível em execução ou falha anterior de inicialização. | Verificar empacotamento e logs. |
| `OutOfMemoryError` | Memória insuficiente ou retenção excessiva. | Analisar heap, alocações e referências. |
| `StackOverflowError` | Recursão excessiva ou ciclo de chamadas. | Revisar recursão e profundidade. |
| Erro de compilação por API | API não existe na versão-alvo. | Conferir versão do JDK e `--release`. |

### 40.1 Roteiro de diagnóstico

1. Leia a primeira causa relevante do stack trace.
2. Identifique classe, método e linha.
3. Verifique a versão do JDK de compilação e execução.
4. Confira dependências e classpath/module path.
5. Reproduza com entrada controlada.
6. Crie teste que reproduza a falha.
7. Corrija a causa, não apenas o sintoma.
8. Execute testes de regressão.

---

## 41. Guia de decisão para projetos

### 41.1 Escolha de versão

Considere:

- compatibilidade com o legado;
- suporte do fornecedor;
- frameworks utilizados;
- servidores de aplicação;
- drivers e bibliotecas;
- ferramentas de build;
- ambiente de produção;
- capacidade de testar migração.

### 41.2 Java 8 em sistemas legados

Ao trabalhar em Java 8:

- Não utilize `var`, records, sealed classes, text blocks ou switch expressions.
- Use `Paths.get`, não `Path.of`.
- Use `Collectors.toList()`, não `Stream.toList()`.
- Não use `List.of`.
- Use `HttpURLConnection` ou cliente HTTP de biblioteca compatível, não `java.net.http.HttpClient`.
- Verifique se dependências ainda suportam Java 8.
- Considere riscos de suporte e segurança do runtime.

### 41.3 Migração

Uma migração segura deve incluir:

1. Inventário de JDK, frameworks, bibliotecas e plugins.
2. Análise de APIs removidas, encapsuladas ou alteradas.
3. Atualização de ferramentas de build.
4. Compilação com versão-alvo.
5. Testes automatizados.
6. Testes de integração e desempenho.
7. Validação em ambiente semelhante à produção.
8. Plano de rollback.

---

## 42. Checklist de revisão

- [ ] A versão do JDK e a versão-alvo foram identificadas.
- [ ] A sintaxe é compatível com a versão do projeto.
- [ ] As APIs utilizadas existem na versão-alvo.
- [ ] Os tipos e conversões são adequados.
- [ ] Variáveis locais são inicializadas.
- [ ] Strings e objetos são comparados corretamente.
- [ ] Arrays e coleções são acessados dentro dos limites.
- [ ] Exceções são tratadas ou propagadas adequadamente.
- [ ] Recursos são fechados.
- [ ] SQL utiliza parâmetros.
- [ ] Segredos não estão no código.
- [ ] O estado interno está encapsulado.
- [ ] Concorrência e visibilidade foram avaliadas.
- [ ] Há testes de sucesso, falha e limites.
- [ ] Documentação pública está atualizada.
- [ ] Dependências e licenças foram verificadas.

---

## 43. Referências oficiais

Priorize documentação da Oracle e do OpenJDK para validar regras e diferenças entre versões.

- [Java SE Documentation](https://docs.oracle.com/en/java/)
- [Java Language Specification](https://docs.oracle.com/javase/specs/)
- [Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/jvms/se25/html/)
- [Java SE 8 Documentation](https://docs.oracle.com/javase/8/docs/)
- [Java SE 8 API](https://docs.oracle.com/javase/8/docs/api/)
- [OpenJDK](https://openjdk.org/)
- [JDK Enhancement Proposals (JEPs)](https://openjdk.org/jeps/0)
- [Java Release Notes](https://www.oracle.com/java/technologies/javase/jdk-relnotes-index.html)
- [Dev.java — Learn Java](https://dev.java/learn/)

---

## Apêndice A — Instrução de contexto para agentes da Nocturne

Ao utilizar esta documentação como contexto:

1. Trate a versão configurada no projeto como autoridade sobre a versão do exemplo.
2. Não introduza recursos de versão superior sem avisar.
3. Diferencie linguagem Java, Java SE API, JVM, ferramentas JDK e bibliotecas externas.
4. Ao explicar código, descreva finalidade, fluxo, dependências, entradas, saídas, exceções e efeitos colaterais.
5. Ao modificar código, preserve contratos públicos e convenções existentes.
6. Não invente classes, métodos, tabelas ou dependências que não estejam no projeto.
7. Se houver dúvida sobre uma API, solicite ou consulte a documentação da versão correta.
8. Apresente exemplos mínimos reproduzíveis e indique a versão mínima exigida.
9. Não trate código de preview como recurso final.
10. Ao recomendar migração, descreva impacto, riscos, arquivos afetados e testes necessários.

## Apêndice B — Modelo para documentar um recurso Java

Use este padrão ao ampliar a documentação:

```markdown
### Nome do recurso

**Disponibilidade:** Java X+

**Categoria:** linguagem / API / JVM / ferramenta

**Finalidade:** o que resolve e por que existe.

**Sintaxe:**
```java
// exemplo compatível
```

**Funcionamento:**
Explique o comportamento e as regras.

**Exemplo prático:**
Inclua cenário realista e resultado esperado.

**Erros comuns:**
Liste usos incorretos e suas consequências.

**Boas práticas:**
Indique quando usar, quando evitar e alternativas.

**Compatibilidade:**
Informe diferenças entre versões relevantes.

**Referências:**
Inclua documentação oficial.
```
