# Conceitos Basicos de C# 12

## Introducao ao C#

O C# (pronuncia-se "C Sharp") e uma linguagem de programacao moderna, orientada a objetos, desenvolvida pela Microsoft em 2000 por Anders Hejlsberg. Foi criada para competir com o Java e oferece uma estrutura robusta para criacao de aplicacoes Windows e muito mais.

### Historia e Evolucao

```
+------------------------------------------------------------------+
|                    HISTORIA DO C#                                 |
+------------------------------------------------------------------+
|                                                                  |
|  2000 - C# 1.0                                                   |
|         Lancamento inicial com .NET Framework                    |
|                                                                  |
|  2005 - C# 2.0                                                   |
|         Generics, tipos nullable, iterators                      |
|                                                                  |
|  2007 - C# 3.0                                                   |
|         LINQ, expressoes lambda, tipos anonimos                  |
|                                                                  |
|  2010 - C# 4.0                                                   |
|         Tipos dinamicos, parametros opcionais                    |
|                                                                  |
|  2012 - C# 5.0                                                   |
|         async/await (programacao assincrona)                     |
|                                                                  |
|  2015 - C# 6.0                                                   |
|         Interpolacao de strings, null-conditional               |
|                                                                  |
|  2017 - C# 7.0                                                   |
|         Tuplas, pattern matching, out variables                  |
|                                                                  |
|  2019 - C# 8.0                                                   |
|         Nullable reference types, ranges, indices                |
|                                                                  |
|  2020 - C# 9.0                                                   |
|         Records, top-level statements, init-only                 |
|                                                                  |
|  2021 - C# 10.0                                                  |
|         Global usings, file-scoped namespaces                    |
|                                                                  |
|  2022 - C# 11.0                                                  |
|         Raw string literals, required members                    |
|                                                                  |
|  2023 - C# 12.0                                                  |
|         Primary constructors, collection expressions    
2
|
|                                                                  |
+------------------------------------------------------------------+
```

### Porque Usar C#?

```
+------------------------------------------------------------------+
|                    VANTAGENS DO C#                                |
+------------------------------------------------------------------+
|                                                                  |
|  1. LINGUAGEM FORTEMENTE TIPADA (Strong Typed)                   |
|  +------------------------------------------------------------+  |
|  | O compilador verifica os tipos em tempo de compilacao.     |  |
|  | Isto previne muitos erros antes do programa executar.      |  |
|  |                                                            |  |
|  | int numero = "texto";  // ERRO! O compilador nao permite   |  |
|  | int numero = 42;       // OK! Tipos compativeis            |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  2. ORIENTACAO A OBJETOS                                         |
|  +------------------------------------------------------------+  |
|  | Suporta todos os pilares da OOP:                           |  |
|  |                                                            |  |
|  | ENCAPSULAMENTO - Esconder detalhes internos                |  |
|  |   private int _saldo;                                      |  |
|  |   public int Saldo => _saldo; // So leitura               |  |
|  |                                                            |  |
|  | HERANCA - Reutilizar codigo de classes pai                 |  |
|  |   class Carro : Veiculo { }                                |  |
|  |                                                            |  |
|  | POLIMORFISMO - Mesma interface, comportamentos diferentes  |  |
|  |   veiculo.Mover(); // Carro move diferente de Barco        |  |
|  |                                                            |  |
|  | ABSTRACAO - Simplificar complexidade                       |  |
|  |   abstract class Forma { abstract double Area(); }         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  3. GESTAO AUTOMATICA DE MEMORIA                                 |
|  +------------------------------------------------------------+  |
|  | O Garbage Collector liberta memoria automaticamente.       |  |
|  | Nao precisas de fazer free() ou delete como em C/C++.      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  4. PROGRAMACAO ASSINCRONA                                       |
|  +------------------------------------------------------------+  |
|  | async/await torna facil escrever codigo nao-bloqueante:    |  |
|  |                                                            |  |
|  | async Task<string> ObterDadosAsync()                       |  |
|  | {                                                          |  |
|  |     var dados = await httpClient.GetStringAsync(url);      |  |
|  |     return dados;                                          |  |
|  | }                                                          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  5. ECOSSISTEMA RICO                                             |
|  +------------------------------------------------------------+  |
|  | - Visual Studio (IDE poderoso)                             |  |
|  | - NuGet (gestor de pacotes)                                |  |
|  | - Azure (cloud da Microsoft)                               |  |
|  | - Entity Framework (ORM)                                   |  |
|  | - ASP.NET Core (web framework)                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Paradigmas Suportados

```
+------------------------------------------------------------------+
|                 PARADIGMAS DE PROGRAMACAO                         |
+------------------------------------------------------------------+
|                                                                  |
|  ORIENTADO A OBJETOS (Principal)                                 |
|  +------------------------------------------------------------+  |
|  | public class Pessoa                                        |  |
|  | {                                                          |  |
|  |     public string Nome { get; set; }                       |  |
|  |     public void Apresentar() => Console.WriteLine(Nome);   |  |
|  | }                                                          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  FUNCIONAL                                                       |
|  +------------------------------------------------------------+  |
|  | var pares = numeros.Where(n => n % 2 == 0)                 |  |
|  |                    .Select(n => n * 2)                     |  |
|  |                    .ToList();                              |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  ORIENTADO A COMPONENTES                                         |
|  +------------------------------------------------------------+  |
|  | Criacao de componentes reutilizaveis (DLLs, NuGet packages)|  |
|  | que podem ser partilhados entre projetos.                  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  ASSINCRONO/REATIVO                                              |
|  +------------------------------------------------------------+  |
|  | await Task.WhenAll(tarefa1, tarefa2, tarefa3);             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Caracteristicas Principais

```
+------------------------------------------+
|           CARACTERISTICAS C#             |
+------------------------------------------+
|                                          |
|  [x] Linguagem Fortemente Tipada         |
|      (Strong Typed)                      |
|                                          |
|  [x] Orientada a Objetos                 |
|      - Classes                           |
|      - Heranca                           |
|      - Polimorfismo                      |
|      - Encapsulamento                    |
|                                          |
|  [x] Programacao Assincrona              |
|      (async/await)                       |
|                                          |
|  [x] Integracao Microsoft                |
|      - Azure                             |
|      - SQL Server                        |
|      - Visual Studio                     |
|                                          |
|  [x] Seguranca                           |
|      - Verificacao de tipos              |
|      - Garbage Collector                 |
|      - Tratamento de excecoes            |
|                                          |
+------------------------------------------+
```

---

## 1. Namespaces

### O que e um Namespace?

Um **namespace** e uma forma de organizar e agrupar classes, interfaces, structs e outros tipos relacionados. Funciona como uma "pasta virtual" para o codigo.

### Para que serve?

- **Organizar codigo** em grupos logicos
- **Evitar conflitos de nomes** - podes ter duas classes com o mesmo nome desde que estejam em namespaces diferentes
- **Facilitar a manutencao** do projeto

### Exemplo Pratico

```csharp
// Namespace da empresa
namespace MinhaEmpresa.Vendas
{
    public class Cliente
    {
        public string Nome { get; set; }
        public string Email { get; set; }
    }
}

// Outro namespace com uma classe Cliente diferente
namespace MinhaEmpresa.Suporte
{
    public class Cliente
    {
        public string Nome { get; set; }
        public int NumeroTicket { get; set; }
    }
}

// Como usar ambas as classes
namespace MinhaAplicacao
{
    class Program
    {
        static void Main()
        {
            // Cliente de vendas
            var clienteVendas = new MinhaEmpresa.Vendas.Cliente();
            
            // Cliente de suporte
            var clienteSuporte = new MinhaEmpresa.Suporte.Cliente();
        }
    }
}
```

### Diagrama de Namespaces

```
+--------------------------------------------------+
|                  MinhaEmpresa                    |
|                  (Namespace Raiz)                |
+--------------------------------------------------+
          |                          |
          v                          v
+------------------+      +------------------+
|     Vendas       |      |     Suporte      |
+------------------+      +------------------+
|  - Cliente       |      |  - Cliente       |
|  - Produto       |      |  - Ticket        |
|  - Pedido        |      |  - Atendente     |
+------------------+      +------------------+
```

---

## 2. Assemblies

### O que e um Assembly?

Um **assembly** e uma unidade de codigo compilado que o .NET utiliza. E o "produto final" da compilacao do teu codigo.

### Tipos de Ficheiros

| Extensao | Descricao |
|----------|-----------|
| `.exe` | Executavel - aplicacao que pode ser executada |
| `.dll` | Dynamic Link Library - biblioteca de codigo reutilizavel |

### O que contem um Assembly?

```
+------------------------------------------------+
|                   ASSEMBLY                     |
|                  (.exe ou .dll)                |
+------------------------------------------------+
|                                                |
|  +------------------------------------------+  |
|  |              METADADOS                   |  |
|  |  - Informacao sobre tipos               |  |
|  |  - Versao do assembly                   |  |
|  |  - Cultura/Idioma                       |  |
|  |  - Referencias a outros assemblies      |  |
|  +------------------------------------------+  |
|                                                |
|  +------------------------------------------+  |
|  |           CODIGO IL (MSIL)              |  |
|  |  - Instrucoes compiladas                |  |
|  |  - Sera convertido para codigo nativo   |  |
|  +------------------------------------------+  |
|                                                |
|  +------------------------------------------+  |
|  |              RECURSOS                    |  |
|  |  - Imagens                              |  |
|  |  - Ficheiros de configuracao            |  |
|  |  - Strings localizadas                  |  |
|  +------------------------------------------+  |
|                                                |
+------------------------------------------------+
```

### Tipos de Assemblies

#### 1. Private Assembly (Assembly Privado)

- Usado por **uma unica aplicacao**
- Armazenado na **pasta da aplicacao**
- Mais simples de gerir

```
MinhaPasta/
    |-- MinhaAplicacao.exe
    |-- MinhaLibraria.dll      <-- Private Assembly
    |-- OutraLibraria.dll      <-- Private Assembly
```

#### 2. Shared Assembly (Assembly Partilhado)

- Usado por **varias aplicacoes**
- Armazenado no **GAC** (Global Assembly Cache)
- Requer **Strong Naming**

### Strong Naming (Nome Forte)

O Strong Naming garante a **identidade unica** e **integridade** de um assembly.

```
+--------------------------------------------+
|            STRONG NAME                     |
+--------------------------------------------+
|                                            |
|  Nome do Assembly: MinhaLibraria           |
|  Versao: 1.0.0.0                          |
|  Cultura: neutral                          |
|  Chave Publica: a5d015c7d5a0b012...       |
|  Assinatura Digital: [hash criptografico]  |
|                                            |
+--------------------------------------------+
```

**Porque usar Strong Naming?**
- Garante que o assembly nao foi modificado
- Permite ter varias versoes do mesmo assembly
- Necessario para colocar no GAC

---

## 3. GAC (Global Assembly Cache)

### O que e o GAC?

O **GAC** e uma pasta especial do Windows onde ficam guardados os assemblies partilhados por todas as aplicacoes .NET da maquina.

### Localizacao

```
Windows:
C:\Windows\Microsoft.NET\assembly\GAC_MSIL\
```

### Vantagens do GAC

```
+--------------------------------------------------+
|              VANTAGENS DO GAC                    |
+--------------------------------------------------+
|                                                  |
|  1. PARTILHA DE CODIGO                          |
|     - Multiplas aplicacoes usam o mesmo         |
|       assembly sem duplicacao                   |
|                                                  |
|  2. CONTROLO DE VERSOES                         |
|     - Diferentes versoes do mesmo assembly      |
|       podem coexistir                           |
|                                                  |
|  3. SEGURANCA                                   |
|     - Apenas assemblies com strong name         |
|       podem ser instalados                      |
|                                                  |
|  4. EXECUCAO LADO A LADO                        |
|     - App1 usa v1.0 enquanto App2 usa v2.0      |
|                                                  |
+--------------------------------------------------+
```

### Exemplo de Versoes Lado a Lado

```
GAC/
    |-- MinhaLibraria/
            |-- v1.0.0.0/
            |       |-- MinhaLibraria.dll
            |
            |-- v2.0.0.0/
            |       |-- MinhaLibraria.dll
            |
            |-- v3.0.0.0/
                    |-- MinhaLibraria.dll

+----------------+          +----------------+
|    App1        |          |    App2        |
|  (usa v1.0)    |          |  (usa v3.0)    |
+-------+--------+          +-------+--------+
        |                           |
        v                           v
+-------+--------+          +-------+--------+
| MinhaLibraria  |          | MinhaLibraria  |
|    v1.0.0.0    |          |    v3.0.0.0    |
+----------------+          +----------------+
```

---

## 4. CTS (Common Type System)

### O que e o CTS?

O **CTS** define como os tipos de dados sao declarados, usados e geridos no .NET. Garante que codigo escrito em diferentes linguagens .NET (C#, VB.NET, F#) pode interagir.

### Hierarquia de Tipos

```
                    +------------+
                    |   Object   |
                    +-----+------+
                          |
          +---------------+---------------+
          |                               |
    +-----+------+                  +-----+------+
    | Value Type |                  |Reference   |
    |            |                  |Type        |
    +-----+------+                  +-----+------+
          |                               |
    +-----+-----+               +---------+---------+
    |           |               |         |         |
+---+---+ +-----+----+    +-----+--+ +----+---+ +---+----+
|Struct | |  Enum    |    | Class  | |Interface| | Array |
+-------+ +----------+    +--------+ +---------+ +-------+
```

### Tipos de Valor vs Tipos de Referencia

| Caracteristica | Tipo de Valor | Tipo de Referencia |
|----------------|---------------|-------------------|
| **Armazenamento** | Stack | Heap |
| **Contem** | Dados diretamente | Referencia para dados |
| **Atribuicao** | Copia o valor | Copia a referencia |
| **Exemplos** | int, bool, struct | class, string, array |

### Exemplo Visual

```
TIPO DE VALOR (int)
+------------------+
|      Stack       |
+------------------+
|  int x = 10      |  --> Valor 10 armazenado diretamente
+------------------+

TIPO DE REFERENCIA (class)
+------------------+        +------------------+
|      Stack       |        |       Heap       |
+------------------+        +------------------+
|  Pessoa p = ref ------>   | Nome: "Maria"    |
+------------------+        | Idade: 25        |
                            +------------------+
```

### Tipos Primitivos no CTS

```csharp
// Tipos de Valor (Value Types)
int numero = 42;           // System.Int32
double preco = 19.99;      // System.Double
bool ativo = true;         // System.Boolean
char letra = 'A';          // System.Char
DateTime data;             // System.DateTime

// Tipos de Referencia (Reference Types)
string nome = "Maria";     // System.String
object obj = new object(); // System.Object
int[] numeros = {1, 2, 3}; // System.Array
```

---

## 5. CLI (Common Language Infrastructure)

### O que e o CLI?

O **CLI** e uma especificacao aberta que descreve como codigo de diferentes linguagens pode ser executado em diferentes plataformas sem reescrita.

### Como Funciona?

```
+------------------+  +------------------+  +------------------+
|       C#         |  |      F#          |  |    VB.NET        |
+--------+---------+  +--------+---------+  +--------+---------+
         |                     |                     |
         v                     v                     v
+------------------------------------------------------------------+
|                     COMPILADORES                                 |
+------------------------------------------------------------------+
         |                     |                     |
         v                     v                     v
+------------------------------------------------------------------+
|                    CODIGO IL (MSIL/CIL)                         |
|              (Linguagem Intermediaria Comum)                    |
+------------------------------------------------------------------+
                               |
                               v
+------------------------------------------------------------------+
|                         CLR                                      |
|              (Common Language Runtime)                          |
+------------------------------------------------------------------+
                               |
         +---------------------+---------------------+
         |                     |                     |
         v                     v                     v
+------------------+  +------------------+  +------------------+
|     Windows      |  |      Linux       |  |      macOS       |
+------------------+  +------------------+  +------------------+
```

### Beneficios do CLI

1. **Independencia de Linguagem** - Podes usar C#, F#, VB.NET
2. **Independencia de Plataforma** - Corre em Windows, Linux, macOS
3. **Interoperabilidade** - Codigo de diferentes linguagens pode interagir

---

## 6. CLR (Common Language Runtime)

### O que e o CLR?

O **CLR** e o "motor" que executa as aplicacoes .NET. E responsavel por gerir a execucao do codigo.

### Responsabilidades do CLR

```
+----------------------------------------------------------+
|                         CLR                               |
|              (Common Language Runtime)                    |
+----------------------------------------------------------+
|                                                          |
|  +----------------------------------------------------+  |
|  |              GESTAO DE MEMORIA                     |  |
|  |  - Alocacao de memoria                            |  |
|  |  - Garbage Collection automatico                   |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |              GESTAO DE THREADS                     |  |
|  |  - Criacao e gestao de threads                     |  |
|  |  - Sincronizacao                                   |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |           TRATAMENTO DE EXCECOES                   |  |
|  |  - Captura de erros                               |  |
|  |  - Propagacao de excecoes                         |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |                 SEGURANCA                          |  |
|  |  - Verificacao de tipos                           |  |
|  |  - Controlo de acesso                             |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |           COMPILACAO JIT                           |  |
|  |  - Converte IL para codigo nativo                 |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Fluxo de Execucao

```
+-----------------+
|  Codigo C#      |
|  (.cs files)    |
+--------+--------+
         |
         | Compilacao
         v
+-----------------+
|  Assembly       |
|  (.exe/.dll)    |
|  [Codigo IL]    |
+--------+--------+
         |
         | Carregamento
         v
+-----------------+
|     CLR         |
+--------+--------+
         |
         | JIT Compilation
         v
+-----------------+
| Codigo Nativo   |
| (CPU especifica)|
+--------+--------+
         |
         | Execucao
         v
+-----------------+
|   Resultado     |
+-----------------+
```

---

## 7. GC (Garbage Collector)

### O que e o Garbage Collector?

O **Garbage Collector** e um sistema automatico de gestao de memoria que liberta memoria ocupada por objetos que ja nao sao utilizados.

### Porque e Importante?

Sem GC, o programador teria que:
- Alocar memoria manualmente
- Libertar memoria manualmente
- Evitar memory leaks (fugas de memoria)

### Como Funciona?

```
ANTES DO GARBAGE COLLECTOR
+----------------------------------------------------------+
|                        HEAP                               |
+----------------------------------------------------------+
|  +--------+  +--------+  +--------+  +--------+          |
|  | Obj A  |  | Obj B  |  | Obj C  |  | Obj D  |          |
|  | (usado)|  | (nao   |  | (usado)|  | (nao   |          |
|  |        |  |  usado)|  |        |  |  usado)|          |
|  +--------+  +--------+  +--------+  +--------+          |
+----------------------------------------------------------+

              | Garbage Collector executa |
              v                           v

DEPOIS DO GARBAGE COLLECTOR
+----------------------------------------------------------+
|                        HEAP                               |
+----------------------------------------------------------+
|  +--------+             +--------+                        |
|  | Obj A  |             | Obj C  |     [Espaco Livre]    |
|  | (usado)|             | (usado)|                        |
|  +--------+             +--------+                        |
+----------------------------------------------------------+
```

### Geracoes do GC

O GC organiza os objetos em **geracoes** para otimizar a coleta:

```
+----------------------------------------------------------+
|                    GERACOES DO GC                        |
+----------------------------------------------------------+
|                                                          |
|  GERACAO 0 (Gen 0) - Objetos Novos                      |
|  +--------------------------------------------------+   |
|  | Objetos recem-criados                            |   |
|  | Coletados com MAIS frequencia                    |   |
|  | A maioria dos objetos "morre" aqui               |   |
|  +--------------------------------------------------+   |
|                         |                                |
|                         | Sobrevive                      |
|                         v                                |
|  GERACAO 1 (Gen 1) - Buffer                             |
|  +--------------------------------------------------+   |
|  | Objetos que sobreviveram a Gen 0                 |   |
|  | Coletados com frequencia MEDIA                   |   |
|  +--------------------------------------------------+   |
|                         |                                |
|                         | Sobrevive                      |
|                         v                                |
|  GERACAO 2 (Gen 2) - Objetos de Longa Duracao           |
|  +--------------------------------------------------+   |
|  | Objetos que sobreviveram a Gen 1                 |   |
|  | Coletados com MENOS frequencia                   |   |
|  | Singletons, caches, objetos estaticos            |   |
|  +--------------------------------------------------+   |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo Pratico

```csharp
public class ExemploGC
{
    public void MetodoExemplo()
    {
        // Objeto criado - vai para Gen 0
        var pessoa = new Pessoa("Maria");
        
        // Usar o objeto
        Console.WriteLine(pessoa.Nome);
        
    } // Aqui 'pessoa' sai do scope
      // O GC vai eventualmente libertar a memoria
    
    // Forcar GC (NAO recomendado em producao!)
    public void ForcarGC()
    {
        GC.Collect();           // Forca coleta
        GC.WaitForPendingFinalizers(); // Espera finalizacao
    }
}
```

---

## 8. BCL (Base Class Library)

### O que e a BCL?

A **BCL** e o conjunto basico de classes, interfaces e tipos que vem incluido no .NET. Fornece funcionalidades fundamentais.

### Principais Namespaces da BCL

```
+----------------------------------------------------------+
|                    BCL - NAMESPACES                       |
+----------------------------------------------------------+
|                                                          |
|  System                                                  |
|  +-- Tipos basicos (Int32, String, Boolean, etc.)       |
|  +-- Console, Math, Convert, DateTime                    |
|                                                          |
|  System.Collections                                      |
|  +-- ArrayList, Hashtable (nao genericas)               |
|                                                          |
|  System.Collections.Generic                              |
|  +-- List<T>, Dictionary<K,V>, Queue<T>, Stack<T>       |
|                                                          |
|  System.IO                                               |
|  +-- File, Directory, Stream, StreamReader              |
|                                                          |
|  System.Text                                             |
|  +-- StringBuilder, Encoding, RegularExpressions        |
|                                                          |
|  System.Threading                                        |
|  +-- Thread, Task, Mutex, Semaphore                     |
|                                                          |
|  System.Linq                                             |
|  +-- Extensoes para consultas em colecoes               |
|                                                          |
+----------------------------------------------------------+
```

### Exemplos de Uso

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;

class ExemploBCL
{
    void Exemplos()
    {
        // System - Tipos basicos
        int numero = 42;
        string texto = "Ola Mundo";
        DateTime agora = DateTime.Now;
        
        // System.Collections.Generic - Colecoes
        List<string> lista = new List<string> { "A", "B", "C" };
        Dictionary<int, string> dicionario = new Dictionary<int, string>();
        
        // System.IO - Ficheiros
        string conteudo = File.ReadAllText("ficheiro.txt");
        
        // System.Text - Manipulacao de texto
        StringBuilder sb = new StringBuilder();
        sb.Append("Ola ");
        sb.Append("Mundo");
    }
}
```

---

## 9. FCL (Framework Class Library)

### O que e a FCL?

A **FCL** e uma biblioteca mais abrangente que inclui a BCL mais bibliotecas adicionais para cenarios especificos.

### Relacao BCL vs FCL

```
+----------------------------------------------------------+
|                         FCL                               |
|            (Framework Class Library)                      |
+----------------------------------------------------------+
|                                                          |
|  +----------------------------------------------------+  |
|  |                      BCL                           |  |
|  |           (Base Class Library)                     |  |
|  |                                                    |  |
|  |  - Tipos basicos                                  |  |
|  |  - Colecoes                                       |  |
|  |  - I/O                                            |  |
|  |  - Threading                                      |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |             BIBLIOTECAS ADICIONAIS                 |  |
|  |                                                    |  |
|  |  - System.Data (Bases de dados)                   |  |
|  |  - System.Web (Aplicacoes Web)                    |  |
|  |  - System.Windows.Forms (Desktop)                 |  |
|  |  - System.Xml (Processamento XML)                 |  |
|  |  - System.Net (Networking)                        |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

## 10. MSIL/CIL (Microsoft/Common Intermediate Language)

### O que e MSIL/CIL?

O **MSIL** (ou **CIL**) e uma linguagem de baixo nivel, independente de CPU, para a qual todo o codigo .NET e compilado.

### Processo de Compilacao

```
+------------------+
|   Codigo C#      |
|                  |
|  int x = 5;      |
|  int y = 10;     |
|  int z = x + y;  |
+--------+---------+
         |
         | Compilador C#
         v
+------------------+
|   Codigo IL      |
|                  |
|  ldc.i4.5        |  <-- Carrega 5
|  stloc.0         |  <-- Armazena em x
|  ldc.i4.s 10     |  <-- Carrega 10
|  stloc.1         |  <-- Armazena em y
|  ldloc.0         |  <-- Carrega x
|  ldloc.1         |  <-- Carrega y
|  add             |  <-- Soma
|  stloc.2         |  <-- Armazena em z
+--------+---------+
         |
         | JIT Compiler
         v
+------------------+
|  Codigo Nativo   |
|  (x86, x64, ARM) |
+------------------+
```

### Vantagens do IL

1. **Portabilidade** - O mesmo IL corre em qualquer plataforma com CLR
2. **Seguranca** - O CLR pode verificar o codigo antes de executar
3. **Otimizacao** - O JIT pode otimizar para a CPU especifica

---

## 11. PE (Portable Executable)

### O que e PE?

**PE** e o formato de ficheiro usado para executaveis (.exe) e bibliotecas (.dll) no Windows.

### Estrutura de um Ficheiro PE

```
+----------------------------------------------------------+
|                    FICHEIRO PE                            |
+----------------------------------------------------------+
|                                                          |
|  +----------------------------------------------------+  |
|  |               DOS HEADER                           |  |
|  |  - Compatibilidade com DOS                        |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |               PE HEADER                            |  |
|  |  - Assinatura PE                                  |  |
|  |  - Informacao da maquina                          |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |            OPTIONAL HEADER                         |  |
|  |  - Ponto de entrada                               |  |
|  |  - Tamanho da imagem                              |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |             SECTION HEADERS                        |  |
|  |  - .text (codigo)                                 |  |
|  |  - .data (dados)                                  |  |
|  |  - .rsrc (recursos)                               |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  |               SECTIONS                             |  |
|  |  - Codigo IL                                      |  |
|  |  - Metadados                                      |  |
|  |  - Recursos                                       |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

## 12. JIT (Just-In-Time Compilation)

### O que e JIT?

O **JIT** e o processo de converter codigo IL para codigo nativo da maquina **no momento da execucao**.

### Tipos de Compilacao

```
+----------------------------------------------------------+
|              COMPILACAO TRADICIONAL                       |
+----------------------------------------------------------+
|                                                          |
|  Codigo Fonte --> Compilador --> Codigo Nativo           |
|                                                          |
|  - Compilado uma vez                                     |
|  - Especifico para uma plataforma                        |
+----------------------------------------------------------+

+----------------------------------------------------------+
|              COMPILACAO JIT (.NET)                        |
+----------------------------------------------------------+
|                                                          |
|  Codigo Fonte --> Compilador --> IL --> JIT --> Nativo   |
|                                                          |
|  - IL e portavel                                         |
|  - JIT compila em tempo de execucao                      |
|  - Otimizado para a CPU atual                            |
+----------------------------------------------------------+
```

### Funcionamento do JIT

```
+------------------+
|   Metodo A()     |
|   [Codigo IL]    |
+--------+---------+
         |
         | Primeira chamada a A()
         v
+------------------+
|  JIT Compiler    |
|                  |
|  Converte IL     |
|  para codigo     |
|  nativo          |
+--------+---------+
         |
         v
+------------------+
|  Codigo Nativo   |
|  [Em cache]      |
+--------+---------+
         |
         | Proximas chamadas a A()
         v
+------------------+
|  Executa codigo  |
|  nativo cached   |
|  (mais rapido!)  |
+------------------+
```

### AOT (Ahead-Of-Time) vs JIT

| Aspecto | JIT | AOT |
|---------|-----|-----|
| Quando compila | Em tempo de execucao | Antes da execucao |
| Tempo de arranque | Mais lento (primeira vez) | Mais rapido |
| Tamanho | Menor (so compila o necessario) | Maior |
| Otimizacao | Para CPU atual | Generica |

---

## Resumo Visual

```
+------------------------------------------------------------------+
|                    ARQUITETURA .NET                               |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------+  +------------------+  +------------------+ |
|  |      C#         |  |       F#         |  |     VB.NET       | |
|  +--------+--------+  +--------+---------+  +--------+---------+ |
|           |                    |                     |           |
|           +--------------------+---------------------+           |
|                                |                                 |
|                                v                                 |
|  +----------------------------------------------------------+   |
|  |                    COMPILADORES                          |   |
|  +----------------------------------------------------------+   |
|                                |                                 |
|                                v                                 |
|  +----------------------------------------------------------+   |
|  |              ASSEMBLIES (IL + Metadados)                 |   |
|  |                      [.exe / .dll]                       |   |
|  +----------------------------------------------------------+   |
|                                |                                 |
|                                v                                 |
|  +----------------------------------------------------------+   |
|  |                         CLR                               |   |
|  |  +------------+  +------------+  +------------+          |   |
|  |  |    JIT     |  |     GC     |  |  Seguranca |          |   |
|  |  +------------+  +------------+  +------------+          |   |
|  +----------------------------------------------------------+   |
|                                |                                 |
|                                v                                 |
|  +----------------------------------------------------------+   |
|  |                   BCL / FCL                               |   |
|  |           (Bibliotecas de Classes Base)                   |   |
|  +----------------------------------------------------------+   |
|                                |                                 |
|                                v                                 |
|  +----------------------------------------------------------+   |
|  |              SISTEMA OPERATIVO                            |   |
|  |          (Windows / Linux / macOS)                        |   |
|  +----------------------------------------------------------+   |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [02_CSharp_Conceitos_Avancados.md](./02_CSharp_Conceitos_Avancados.md)
