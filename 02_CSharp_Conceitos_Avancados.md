# Conceitos Avancados de C# 12

## 13. Boxing e Unboxing

### O que e Boxing?

**Boxing** e o processo de converter um **tipo de valor** (value type) num **tipo de referencia** (reference type).

### O que e Unboxing?

**Unboxing** e o processo inverso - converter um **tipo de referencia** de volta para um **tipo de valor**.

### Diagrama Visual

```
BOXING (Value Type --> Reference Type)
+----------------------------------------------------------+
|                                                          |
|    STACK                          HEAP                   |
|  +-----------+                  +------------+           |
|  | int i = 5 |                  |            |           |
|  +-----------+                  +------------+           |
|        |                                                 |
|        | object o = i;  (BOXING)                        |
|        v                                                 |
|  +-----------+                  +------------+           |
|  | object o -|----------------->|  valor: 5  |           |
|  +-----------+                  +------------+           |
|                                                          |
+----------------------------------------------------------+

UNBOXING (Reference Type --> Value Type)
+----------------------------------------------------------+
|                                                          |
|    STACK                          HEAP                   |
|  +-----------+                  +------------+           |
|  | object o -|----------------->|  valor: 5  |           |
|  +-----------+                  +------------+           |
|        |                               |                 |
|        | int j = (int)o;  (UNBOXING)  |                 |
|        v                               |                 |
|  +-----------+                         |                 |
|  | int j = 5 |<------------------------+                 |
|  +-----------+                                           |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo em Codigo

```csharp
// BOXING - Tipo de valor para tipo de referencia
int numero = 10;
object obj = numero;  // Boxing automatico

// UNBOXING - Tipo de referencia para tipo de valor
int outroNumero = (int)obj;  // Unboxing com cast explicito

// ATENCAO: Unboxing incorreto causa erro!
// double d = (double)obj;  // ERRO! InvalidCastException
```

### Impacto no Desempenho

```
+----------------------------------------------------------+
|              CUSTO DO BOXING/UNBOXING                     |
+----------------------------------------------------------+
|                                                          |
|  [!] BOXING:                                             |
|      - Aloca memoria no Heap                             |
|      - Copia o valor para o Heap                         |
|      - Cria referencia no Stack                          |
|                                                          |
|  [!] UNBOXING:                                           |
|      - Verifica o tipo no runtime                        |
|      - Copia o valor do Heap para o Stack                |
|                                                          |
|  [SOLUCAO] Usar Generics para evitar boxing:             |
|                                                          |
|      // MAU - causa boxing                               |
|      ArrayList lista = new ArrayList();                  |
|      lista.Add(10);  // boxing                           |
|                                                          |
|      // BOM - sem boxing                                 |
|      List<int> lista = new List<int>();                  |
|      lista.Add(10);  // sem boxing                       |
|                                                          |
+----------------------------------------------------------+
```

---

## 14. Managed vs Unmanaged Code

### Managed Code (Codigo Gerido)

Codigo que e executado sob o controlo do **CLR**.

```
+----------------------------------------------------------+
|                    MANAGED CODE                           |
+----------------------------------------------------------+
|                                                          |
|  Caracteristicas:                                        |
|  +----------------------------------------------------+  |
|  | [x] Executado pelo CLR                             |  |
|  | [x] Gestao automatica de memoria (GC)              |  |
|  | [x] Verificacao de tipos em runtime                |  |
|  | [x] Tratamento de excecoes estruturado             |  |
|  | [x] Seguranca de codigo                            |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Exemplos:                                               |
|  - Codigo C#, VB.NET, F#                                |
|  - Qualquer codigo compilado para IL                    |
|                                                          |
+----------------------------------------------------------+
```

### Unmanaged Code (Codigo Nao Gerido)

Codigo que e executado diretamente pelo **Sistema Operativo**.

```
+----------------------------------------------------------+
|                   UNMANAGED CODE                          |
+----------------------------------------------------------+
|                                                          |
|  Caracteristicas:                                        |
|  +----------------------------------------------------+  |
|  | [x] Executado diretamente no SO                    |  |
|  | [!] Gestao manual de memoria                       |  |
|  | [!] Sem verificacao de tipos automatica            |  |
|  | [!] Maior risco de erros (memory leaks, crashes)   |  |
|  | [x] Acesso direto a recursos do sistema            |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Exemplos:                                               |
|  - Codigo C/C++ nativo                                  |
|  - DLLs do Windows (Win32 API)                          |
|  - Drivers                                              |
|                                                          |
+----------------------------------------------------------+
```

### Comparacao Visual

```
+---------------------------+---------------------------+
|      MANAGED CODE         |     UNMANAGED CODE        |
+---------------------------+---------------------------+
|                           |                           |
|  +-------------------+    |    +-------------------+  |
|  |   Codigo C#       |    |    |   Codigo C++      |  |
|  +--------+----------+    |    +--------+----------+  |
|           |               |             |             |
|           v               |             v             |
|  +-------------------+    |    +-------------------+  |
|  |       CLR         |    |    |  Sistema Operativo|  |
|  | - GC              |    |    |  (Direto)         |  |
|  | - Seguranca       |    |    +--------+----------+  |
|  | - Excecoes        |    |             |             |
|  +--------+----------+    |             v             |
|           |               |    +-------------------+  |
|           v               |    |       CPU         |  |
|  +-------------------+    |    +-------------------+  |
|  |  Sistema Operativo|    |                           |
|  +--------+----------+    |                           |
|           |               |                           |
|           v               |                           |
|  +-------------------+    |                           |
|  |       CPU         |    |                           |
|  +-------------------+    |                           |
|                           |                           |
+---------------------------+---------------------------+
```

### Interoperabilidade (P/Invoke)

```csharp
using System.Runtime.InteropServices;

class ExemploInterop
{
    // Chamar funcao de DLL nativa (unmanaged)
    [DllImport("user32.dll")]
    public static extern int MessageBox(
        IntPtr hWnd, 
        string text, 
        string caption, 
        uint type);
    
    void MostrarMensagem()
    {
        // Chamar codigo unmanaged a partir de codigo managed
        MessageBox(IntPtr.Zero, "Ola!", "Titulo", 0);
    }
}
```

---

## 15. Passagem de Parametros

### Por Valor (Comportamento Padrao)

Quando passas uma variavel por valor, uma **copia** e criada.

```csharp
void AlterarValor(int numero)
{
    numero = 100;  // Altera apenas a copia local
}

int x = 10;
AlterarValor(x);
Console.WriteLine(x);  // Output: 10 (nao foi alterado!)
```

```
PASSAGEM POR VALOR
+----------------------------------------------------------+
|                                                          |
|  Antes da chamada:                                       |
|  +----------+                                            |
|  |  x = 10  |  (variavel original)                       |
|  +----------+                                            |
|                                                          |
|  Durante a chamada:                                      |
|  +----------+         +----------+                       |
|  |  x = 10  |         |numero=10 | (copia)               |
|  +----------+         +----------+                       |
|                              |                           |
|                              v                           |
|                       +----------+                       |
|                       |numero=100| (alterado)            |
|                       +----------+                       |
|                                                          |
|  Apos a chamada:                                         |
|  +----------+                                            |
|  |  x = 10  |  (inalterado!)                             |
|  +----------+                                            |
|                                                          |
+----------------------------------------------------------+
```

### Por Referencia (ref)

Quando usas `ref`, a funcao recebe a **referencia** para a variavel original.

```csharp
void AlterarValorRef(ref int numero)
{
    numero = 100;  // Altera a variavel original!
}

int x = 10;
AlterarValorRef(ref x);
Console.WriteLine(x);  // Output: 100 (foi alterado!)
```

```
PASSAGEM POR REFERENCIA (ref)
+----------------------------------------------------------+
|                                                          |
|  Antes da chamada:                                       |
|  +----------+                                            |
|  |  x = 10  |                                            |
|  +----------+                                            |
|       ^                                                  |
|       |                                                  |
|  Durante a chamada:                                      |
|  +----------+                                            |
|  |  x = 10  |<-------- numero (aponta para x)            |
|  +----------+                                            |
|       |                                                  |
|       v                                                  |
|  +----------+                                            |
|  |  x = 100 |  (alterado diretamente!)                   |
|  +----------+                                            |
|                                                          |
|  Apos a chamada:                                         |
|  +----------+                                            |
|  |  x = 100 |  (permanece alterado)                      |
|  +----------+                                            |
|                                                          |
+----------------------------------------------------------+
```

---

## 16. Out Keyword

### Para que serve?

A keyword `out` e similar a `ref`, mas:
- A variavel **nao precisa** de ser inicializada antes
- O metodo **deve** atribuir um valor antes de retornar

```csharp
// Metodo que usa out
bool TentarConverter(string texto, out int resultado)
{
    if (int.TryParse(texto, out resultado))
    {
        return true;
    }
    resultado = 0;  // OBRIGATORIO atribuir valor!
    return false;
}

// Uso
if (TentarConverter("123", out int numero))
{
    Console.WriteLine($"Convertido: {numero}");
}
```

### Comparacao ref vs out

```
+---------------------------+---------------------------+
|           ref             |           out             |
+---------------------------+---------------------------+
|                           |                           |
| Variavel DEVE ser         | Variavel NAO precisa      |
| inicializada antes        | ser inicializada antes    |
|                           |                           |
| Metodo PODE alterar       | Metodo DEVE atribuir      |
| ou nao o valor            | um valor                  |
|                           |                           |
| Usado para entrada/saida  | Usado principalmente      |
|                           | para saida                |
|                           |                           |
+---------------------------+---------------------------+
```

### Exemplo Pratico com out

```csharp
// Padrao comum: TryParse
string input = "42";

// Com out inline (C# 7+)
if (int.TryParse(input, out int resultado))
{
    Console.WriteLine($"Sucesso: {resultado}");
}
else
{
    Console.WriteLine("Falhou a conversao");
}

// Multiplos valores de retorno
void ObterDimensoes(out int largura, out int altura)
{
    largura = 1920;
    altura = 1080;
}

ObterDimensoes(out int w, out int h);
Console.WriteLine($"Resolucao: {w}x{h}");
```

---

## 17. As & Is Keywords

### is Keyword

Verifica se um objeto e de um determinado tipo. Retorna `true` ou `false`.

```csharp
object obj = "Ola Mundo";

// Verificar tipo
if (obj is string)
{
    Console.WriteLine("E uma string!");
}

// is com pattern matching (C# 7+)
if (obj is string texto)
{
    Console.WriteLine($"Texto: {texto}");
}

// Verificar null
if (obj is not null)
{
    Console.WriteLine("Nao e null");
}
```

### as Keyword

Tenta converter um objeto para um tipo especifico. Retorna `null` se falhar.

```csharp
object obj = "Ola Mundo";

// Tentar converter
string texto = obj as string;

if (texto != null)
{
    Console.WriteLine($"Convertido: {texto}");
}
else
{
    Console.WriteLine("Conversao falhou");
}

// ATENCAO: 'as' so funciona com tipos de referencia!
// int numero = obj as int;  // ERRO de compilacao!
```

### Comparacao Cast vs As

```
+----------------------------------------------------------+
|                  CAST vs AS                               |
+----------------------------------------------------------+
|                                                          |
|  CAST DIRETO:                                            |
|  +----------------------------------------------------+  |
|  |  string texto = (string)obj;                       |  |
|  |                                                    |  |
|  |  - Lanca InvalidCastException se falhar           |  |
|  |  - Funciona com value types                       |  |
|  +----------------------------------------------------+  |
|                                                          |
|  AS:                                                     |
|  +----------------------------------------------------+  |
|  |  string texto = obj as string;                     |  |
|  |                                                    |  |
|  |  - Retorna null se falhar                         |  |
|  |  - Mais seguro (sem excecoes)                     |  |
|  |  - So funciona com reference types                |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Diagrama de Decisao

```
                     +-------------------+
                     | Preciso verificar |
                     | ou converter tipo |
                     +--------+----------+
                              |
              +---------------+---------------+
              |                               |
              v                               v
    +-------------------+           +-------------------+
    | So verificar?     |           | Converter?        |
    +--------+----------+           +--------+----------+
             |                               |
             v                               |
    +-------------------+         +----------+----------+
    |    Usar 'is'      |         |                     |
    | if (obj is Tipo)  |         v                     v
    +-------------------+   +------------+      +------------+
                            | Tipo de    |      | Tipo de    |
                            | referencia?|      | valor?     |
                            +-----+------+      +-----+------+
                                  |                   |
                                  v                   v
                            +------------+      +------------+
                            | Usar 'as'  |      | Usar cast  |
                            | obj as Tipo|      | (Tipo)obj  |
                            +------------+      +------------+
```

---

## 18. Top Level Statements (C# 9+)

### O que sao?

Permitem escrever codigo sem a estrutura tradicional de `class Program` e `static void Main`.

### Antes (Forma Tradicional)

```csharp
using System;

namespace MinhaAplicacao
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Ola Mundo!");
        }
    }
}
```

### Depois (Top Level Statements)

```csharp
// Ficheiro Program.cs - todo o codigo!
Console.WriteLine("Ola Mundo!");
```

### Quando Usar?

```
+----------------------------------------------------------+
|           TOP LEVEL STATEMENTS                            |
+----------------------------------------------------------+
|                                                          |
|  [IDEAL PARA]                                            |
|  - Scripts rapidos                                       |
|  - Prototipos                                            |
|  - Pequenas aplicacoes de consola                        |
|  - Tutoriais e exemplos                                  |
|                                                          |
|  [NAO IDEAL PARA]                                        |
|  - Aplicacoes grandes e complexas                        |
|  - Quando precisas de multiplos pontos de entrada        |
|                                                          |
+----------------------------------------------------------+
```

---

## 19. Interpolacao de Strings

### Sintaxe

Usa o prefixo `$` para interpolar variaveis diretamente na string.

```csharp
string nome = "Maria";
int idade = 25;

// Forma antiga (concatenacao)
string msg1 = "O nome e " + nome + " e tem " + idade + " anos.";

// Interpolacao de strings
string msg2 = $"O nome e {nome} e tem {idade} anos.";

// Com expressoes
string msg3 = $"Daqui a 10 anos tera {idade + 10} anos.";

// Com formatacao
decimal preco = 19.99m;
string msg4 = $"O preco e {preco:C2}";  // "O preco e 19,99 EUR"

DateTime agora = DateTime.Now;
string msg5 = $"Data: {agora:dd/MM/yyyy}";  // "Data: 15/01/2024"
```

### Formatacoes Comuns

| Formato | Descricao | Exemplo |
|---------|-----------|---------|
| `{valor:C}` | Moeda | `19,99 EUR` |
| `{valor:N2}` | Numero com 2 decimais | `1.234,56` |
| `{valor:P}` | Percentagem | `75,00%` |
| `{valor:D4}` | Digitos (padding) | `0042` |
| `{data:dd/MM/yyyy}` | Data | `15/01/2024` |
| `{data:HH:mm}` | Hora | `14:30` |

---

## 20. Caracter @ (Verbatim Strings)

### Para que serve?

O caracter `@` antes de uma string permite:
- Ignorar sequencias de escape
- Criar strings multi-linha

### Exemplos

```csharp
// SEM @ - precisas de escape
string caminho1 = "C:\\Users\\Maria\\Documentos\\ficheiro.txt";

// COM @ - muito mais simples!
string caminho2 = @"C:\Users\Maria\Documentos\ficheiro.txt";

// String multi-linha
string texto = @"Cara Maria,

Este e um email muito importante.
Por favor, le com atencao.

Cumprimentos,
Joao";

// SQL Query formatada
string sql = @"
    SELECT 
        Id, 
        Nome, 
        Email
    FROM 
        Utilizadores
    WHERE 
        Ativo = 1
    ORDER BY 
        Nome";
```

### Combinar @ com $

```csharp
string nome = "Maria";
string pasta = "Documentos";

// Interpolacao + Verbatim (C# 8+)
string caminho = $@"C:\Users\{nome}\{pasta}\ficheiro.txt";

// Ou na ordem inversa
string caminho2 = @$"C:\Users\{nome}\{pasta}\ficheiro.txt";
```

---

## 21. Operadores Especiais

### 1. Operador Condicional Nulo (?.)

Acede a membros apenas se o objeto nao for null.

```csharp
class Pessoa
{
    public string Nome { get; set; }
    public Endereco Endereco { get; set; }
}

class Endereco
{
    public string Cidade { get; set; }
}

Pessoa pessoa = null;

// SEM operador ?. - pode lancar NullReferenceException!
// string cidade = pessoa.Endereco.Cidade;  // ERRO!

// COM operador ?. - seguro
string cidade = pessoa?.Endereco?.Cidade;  // cidade = null
```

```
OPERADOR ?.
+----------------------------------------------------------+
|                                                          |
|  pessoa?.Endereco?.Cidade                                |
|                                                          |
|  1. pessoa e null?                                       |
|     +-- SIM --> retorna null                             |
|     +-- NAO --> continua                                 |
|                                                          |
|  2. pessoa.Endereco e null?                              |
|     +-- SIM --> retorna null                             |
|     +-- NAO --> continua                                 |
|                                                          |
|  3. Retorna pessoa.Endereco.Cidade                       |
|                                                          |
+----------------------------------------------------------+
```

### 2. Operador Null-Coalescing (??)

Fornece um valor padrao se a expressao for null.

```csharp
string nome = null;

// Sem ??
string resultado1;
if (nome != null)
    resultado1 = nome;
else
    resultado1 = "Desconhecido";

// Com ?? - muito mais simples!
string resultado2 = nome ?? "Desconhecido";

// Encadeamento
string nome1 = null;
string nome2 = null;
string nome3 = "Maria";

string final = nome1 ?? nome2 ?? nome3 ?? "Padrao";
// final = "Maria"
```

### 3. Operador Null-Coalescing Assignment (??=)

Atribui valor apenas se a variavel for null.

```csharp
string nome = null;

// Antes
if (nome == null)
    nome = "Desconhecido";

// Agora com ??=
nome ??= "Desconhecido";
```

### 4. Operador Ternario (? :)

Versao compacta de if-else.

```csharp
int idade = 20;

// Com if-else
string classificacao1;
if (idade >= 18)
    classificacao1 = "Adulto";
else
    classificacao1 = "Menor";

// Com operador ternario
string classificacao2 = idade >= 18 ? "Adulto" : "Menor";

// Aninhado (cuidado com legibilidade!)
string faixaEtaria = idade < 13 ? "Crianca" 
                   : idade < 18 ? "Adolescente" 
                   : idade < 65 ? "Adulto" 
                   : "Idoso";
```

### 5. Operador Null-Forgiving (!)

Indica ao compilador que sabes que o valor nao e null.

```csharp
#nullable enable

string? nome = ObterNome();  // Pode ser null

// O compilador avisa que pode ser null
// Console.WriteLine(nome.Length);  // Warning!

// Com ! dizes "eu sei que nao e null"
Console.WriteLine(nome!.Length);  // Sem warning

// CUIDADO: Se for null, vai lancar excecao!
```

---

## 22. Colecoes

### Tipos de Colecoes

```
+----------------------------------------------------------+
|                    COLECOES .NET                          |
+----------------------------------------------------------+
|                                                          |
|  NON-GENERIC (System.Collections) - EVITAR!              |
|  +----------------------------------------------------+  |
|  | ArrayList, Hashtable, Queue, Stack                 |  |
|  | - Trabalham com 'object'                           |  |
|  | - Causam boxing/unboxing                           |  |
|  | - Menos seguras (sem verificacao de tipos)         |  |
|  +----------------------------------------------------+  |
|                                                          |
|  GENERIC (System.Collections.Generic) - USAR!            |
|  +----------------------------------------------------+  |
|  | List<T>, Dictionary<K,V>, Queue<T>, Stack<T>       |  |
|  | - Fortemente tipadas                               |  |
|  | - Sem boxing/unboxing                              |  |
|  | - Mais seguras e performantes                      |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### List<T>

```csharp
// Criar lista
List<string> nomes = new List<string>();

// Inicializar com valores
List<int> numeros = new List<int> { 1, 2, 3, 4, 5 };

// Adicionar elementos
nomes.Add("Maria");
nomes.Add("Joao");
nomes.AddRange(new[] { "Ana", "Pedro" });

// Aceder elementos
string primeiro = nomes[0];  // "Maria"
string ultimo = nomes[^1];   // "Pedro" (C# 8+)

// Remover
nomes.Remove("Joao");
nomes.RemoveAt(0);

// Verificar
bool existe = nomes.Contains("Ana");
int indice = nomes.IndexOf("Ana");

// Contar
int total = nomes.Count;
```

### Dictionary<TKey, TValue>

```csharp
// Criar dicionario
Dictionary<string, int> idades = new Dictionary<string, int>();

// Inicializar
var capitais = new Dictionary<string, string>
{
    { "Portugal", "Lisboa" },
    { "Espanha", "Madrid" },
    { "Franca", "Paris" }
};

// Adicionar
idades["Maria"] = 25;
idades.Add("Joao", 30);

// Aceder
int idadeMaria = idades["Maria"];

// Acesso seguro
if (idades.TryGetValue("Pedro", out int idade))
{
    Console.WriteLine($"Pedro tem {idade} anos");
}

// Iterar
foreach (var par in idades)
{
    Console.WriteLine($"{par.Key}: {par.Value}");
}
```

### Cuidado com Referencias!

```csharp
// PROBLEMA: Atribuicao copia a REFERENCIA, nao os dados!
var lista1 = new List<int> { 1, 2, 3 };
var lista2 = lista1;  // lista2 aponta para a mesma lista!

lista2.Add(4);

Console.WriteLine(lista1.Count);  // 4 (tambem foi alterada!)
Console.WriteLine(lista2.Count);  // 4
```

```
ATRIBUICAO DE REFERENCIA
+----------------------------------------------------------+
|                                                          |
|    var lista2 = lista1;                                  |
|                                                          |
|    STACK                    HEAP                         |
|  +---------+              +-------------+                |
|  | lista1 -|------------->| 1, 2, 3     |                |
|  +---------+        +---->+-------------+                |
|  | lista2 -|--------+                                    |
|  +---------+                                             |
|                                                          |
|    Ambas apontam para O MESMO objeto!                    |
|                                                          |
+----------------------------------------------------------+
```

```csharp
// SOLUCAO: Criar nova lista com copia dos elementos
var lista1 = new List<int> { 1, 2, 3 };
var lista2 = new List<int>(lista1);  // Copia real!

lista2.Add(4);

Console.WriteLine(lista1.Count);  // 3 (nao foi alterada)
Console.WriteLine(lista2.Count);  // 4
```

```
COPIA DE LISTA
+----------------------------------------------------------+
|                                                          |
|    var lista2 = new List<int>(lista1);                   |
|                                                          |
|    STACK                    HEAP                         |
|  +---------+              +-------------+                |
|  | lista1 -|------------->| 1, 2, 3     |                |
|  +---------+              +-------------+                |
|  | lista2 -|------------->| 1, 2, 3     | (copia!)       |
|  +---------+              +-------------+                |
|                                                          |
|    Cada variavel tem o seu proprio objeto!               |
|                                                          |
+----------------------------------------------------------+
```

---

## 23. Expressoes de Colecao (C# 12)

### Nova Sintaxe

```csharp
// C# 11 e anterior
List<int> numeros = new List<int> { 1, 2, 3 };
int[] array = new int[] { 1, 2, 3 };

// C# 12 - Expressoes de colecao
List<int> numeros = [1, 2, 3];
int[] array = [1, 2, 3];

// Spread operator (..)
int[] parte1 = [1, 2, 3];
int[] parte2 = [4, 5, 6];
int[] todos = [..parte1, ..parte2];  // [1, 2, 3, 4, 5, 6]
```

---

## Resumo Visual

```
+------------------------------------------------------------------+
|              CONCEITOS AVANCADOS C#                               |
+------------------------------------------------------------------+
|                                                                  |
|  TIPOS E CONVERSOES                                              |
|  +------------------------------------------------------------+  |
|  | Boxing/Unboxing | Value Type <--> Reference Type           |  |
|  | as keyword      | Conversao segura (retorna null se falha) |  |
|  | is keyword      | Verificacao de tipo (true/false)         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  PASSAGEM DE PARAMETROS                                          |
|  +------------------------------------------------------------+  |
|  | Por valor (default) | Cria copia, original inalterado      |  |
|  | ref                 | Passa referencia, altera original    |  |
|  | out                 | Retorna valor, nao precisa inicializar|  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  OPERADORES ESPECIAIS                                            |
|  +------------------------------------------------------------+  |
|  | ?.   | Acesso condicional null                             |  |
|  | ??   | Valor padrao se null                                |  |
|  | ??=  | Atribui se null                                     |  |
|  | ? :  | Ternario (if-else compacto)                         |  |
|  | !    | Null-forgiving                                      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [03_Delegates_Lambdas.md](./03_Delegates_Lambdas.md)
