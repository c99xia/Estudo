# Delegates, Lambdas e Expressoes

## 1. Delegates

### O que e um Delegate?

Um **delegate** e um tipo que representa referencias a metodos. Funciona como um "ponteiro seguro" para funcoes.

### Analogia Simples

Imagina um delegate como um **controlo remoto**:
- O controlo remoto pode controlar qualquer TV
- Desde que a TV tenha os botoes certos (mesma assinatura)
- O delegate pode "apontar" para qualquer metodo
- Desde que o metodo tenha os parametros e retorno certos

```
+----------------------------------------------------------+
|                    DELEGATE                               |
+----------------------------------------------------------+
|                                                          |
|  Delegate = "Contrato" para metodos                      |
|                                                          |
|  +----------------------------------------------------+  |
|  |  delegate void MeuDelegate(string mensagem);       |  |
|  +----------------------------------------------------+  |
|           |                  |                |          |
|           v                  v                v          |
|  +-------------+    +-------------+    +-------------+   |
|  |  Metodo A   |    |  Metodo B   |    |  Metodo C   |   |
|  | void(string)|    | void(string)|    | void(string)|   |
|  +-------------+    +-------------+    +-------------+   |
|                                                          |
|  Qualquer metodo com esta assinatura pode ser usado!     |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo Basico

```csharp
// 1. Declarar o delegate (o "contrato")
public delegate void MostradorMensagem(string msg);

// 2. Criar metodos que correspondem ao contrato
public static void MostrarConsola(string mensagem)
{
    Console.WriteLine($"Consola: {mensagem}");
}

public static void MostrarMaiusculas(string mensagem)
{
    Console.WriteLine($"MAIUSCULAS: {mensagem.ToUpper()}");
}

// 3. Usar o delegate
class Program
{
    static void Main()
    {
        // Criar instancia do delegate apontando para um metodo
        MostradorMensagem mostrador = MostrarConsola;
        
        // Invocar o delegate (chama o metodo)
        mostrador("Ola Mundo!");  // Output: Consola: Ola Mundo!
        
        // Mudar para outro metodo
        mostrador = MostrarMaiusculas;
        mostrador("Ola Mundo!");  // Output: MAIUSCULAS: OLA MUNDO!
    }
}
```

### Multicast Delegates

Um delegate pode apontar para **varios metodos** ao mesmo tempo!

```csharp
MostradorMensagem mostrador = MostrarConsola;
mostrador += MostrarMaiusculas;  // Adiciona outro metodo

mostrador("Ola!");
// Output:
// Consola: Ola!
// MAIUSCULAS: OLA!

mostrador -= MostrarConsola;  // Remove um metodo
mostrador("Adeus!");
// Output:
// MAIUSCULAS: ADEUS!
```

```
MULTICAST DELEGATE
+----------------------------------------------------------+
|                                                          |
|  mostrador += MetodoA;                                   |
|  mostrador += MetodoB;                                   |
|  mostrador += MetodoC;                                   |
|                                                          |
|  +------------+                                          |
|  | mostrador  |                                          |
|  +-----+------+                                          |
|        |                                                 |
|        +---------> MetodoA() --> MetodoB() --> MetodoC() |
|                                                          |
|  Quando invocas mostrador(), todos sao chamados!         |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. Metodos Anonimos

### O que sao?

Metodos **sem nome** que podes definir inline, diretamente onde precisas.

```csharp
// Delegate tradicional com metodo nomeado
public delegate void Acao(string msg);

void MetodoNormal(string msg)
{
    Console.WriteLine(msg);
}

Acao acao1 = MetodoNormal;

// Metodo anonimo - definido inline!
Acao acao2 = delegate(string msg)
{
    Console.WriteLine(msg);
};

// Usar
acao2("Ola do metodo anonimo!");
```

### Caracteristicas

```
+----------------------------------------------------------+
|              METODOS ANONIMOS                             |
+----------------------------------------------------------+
|                                                          |
|  [x] Sem nome                                            |
|  [x] Sem modificador de acesso (public, private...)      |
|  [x] Definidos inline                                    |
|  [x] Podem capturar variaveis do scope externo           |
|                                                          |
+----------------------------------------------------------+
```

### Captura de Variaveis

```csharp
int multiplicador = 10;

// O metodo anonimo "captura" a variavel multiplicador
Func<int, int> multiplicar = delegate(int x)
{
    return x * multiplicador;  // Usa variavel externa!
};

Console.WriteLine(multiplicar(5));  // Output: 50

multiplicador = 20;
Console.WriteLine(multiplicar(5));  // Output: 100 (usa o novo valor!)
```

---

## 3. Tipos de Delegates Predefinidos

O .NET fornece delegates genericos prontos a usar:

### Func<T, TResult>

Representa um metodo que **retorna um valor**.

```
+----------------------------------------------------------+
|                      FUNC<>                               |
+----------------------------------------------------------+
|                                                          |
|  Func<TResult>           - Sem parametros, retorna T     |
|  Func<T, TResult>        - 1 parametro, retorna T        |
|  Func<T1, T2, TResult>   - 2 parametros, retorna T       |
|  ...ate 16 parametros                                    |
|                                                          |
|  O ULTIMO tipo e sempre o tipo de RETORNO!               |
|                                                          |
+----------------------------------------------------------+
```

```csharp
// Func sem parametros, retorna int
Func<int> obterNumero = () => 42;
int num = obterNumero();  // 42

// Func com 1 parametro
Func<int, int> dobro = x => x * 2;
int resultado = dobro(5);  // 10

// Func com 2 parametros
Func<int, int, int> soma = (a, b) => a + b;
int total = soma(3, 4);  // 7

// Func mais complexo
Func<string, string, bool> comparar = (s1, s2) => s1 == s2;
bool igual = comparar("ola", "ola");  // true
```

### Action<T>

Representa um metodo que **NAO retorna valor** (void).

```
+----------------------------------------------------------+
|                     ACTION<>                              |
+----------------------------------------------------------+
|                                                          |
|  Action              - Sem parametros, sem retorno       |
|  Action<T>           - 1 parametro, sem retorno          |
|  Action<T1, T2>      - 2 parametros, sem retorno         |
|  ...ate 16 parametros                                    |
|                                                          |
|  NUNCA retorna valor (equivalente a void)!               |
|                                                          |
+----------------------------------------------------------+
```

```csharp
// Action sem parametros
Action dizerOla = () => Console.WriteLine("Ola!");
dizerOla();  // Output: Ola!

// Action com 1 parametro
Action<string> mostrar = msg => Console.WriteLine(msg);
mostrar("Mensagem");  // Output: Mensagem

// Action com 2 parametros
Action<string, int> repetir = (msg, vezes) =>
{
    for (int i = 0; i < vezes; i++)
        Console.WriteLine(msg);
};
repetir("Ola", 3);
```

### Predicate<T>

Representa um metodo que recebe um parametro e **retorna bool**.

```
+----------------------------------------------------------+
|                   PREDICATE<>                             |
+----------------------------------------------------------+
|                                                          |
|  Predicate<T> - Recebe T, retorna bool                   |
|                                                          |
|  Usado para: verificacoes, filtros, condicoes            |
|                                                          |
|  Equivalente a: Func<T, bool>                            |
|                                                          |
+----------------------------------------------------------+
```

```csharp
// Predicate para verificar se numero e par
Predicate<int> ePar = num => num % 2 == 0;

Console.WriteLine(ePar(4));   // true
Console.WriteLine(ePar(7));   // false

// Predicate para verificar string
Predicate<string> eVazia = s => string.IsNullOrEmpty(s);

Console.WriteLine(eVazia(""));     // true
Console.WriteLine(eVazia("ola"));  // false

// Uso comum: em metodos de colecoes
List<int> numeros = new List<int> { 1, 2, 3, 4, 5, 6 };

// Find usa Predicate internamente
int primeiroPar = numeros.Find(n => n % 2 == 0);  // 2

// FindAll usa Predicate
List<int> todosOsPares = numeros.FindAll(n => n % 2 == 0);  // [2, 4, 6]
```

### Comparacao Visual

```
+----------------------------------------------------------+
|              FUNC vs ACTION vs PREDICATE                  |
+----------------------------------------------------------+
|                                                          |
|  +----------------+----------------+----------------+     |
|  |      FUNC      |     ACTION     |   PREDICATE    |     |
|  +----------------+----------------+----------------+     |
|  | Retorna valor  | Nao retorna    | Retorna bool   |     |
|  |                | (void)         |                |     |
|  +----------------+----------------+----------------+     |
|  | 0-16 params    | 0-16 params    | 1 param        |     |
|  +----------------+----------------+----------------+     |
|  | Func<int,int>  | Action<string> | Predicate<int> |     |
|  | x => x * 2     | s => Print(s)  | n => n > 0     |     |
|  +----------------+----------------+----------------+     |
|                                                          |
+----------------------------------------------------------+
```

---

## 4. Expressoes Lambda

### O que sao?

**Expressoes lambda** sao uma forma mais concisa de escrever metodos anonimos.

### Sintaxe

```
(parametros) => expressao_ou_bloco
```

### Evolucao da Sintaxe

```csharp
// 1. Metodo tradicional
int Quadrado(int x)
{
    return x * x;
}

// 2. Metodo anonimo
Func<int, int> quadrado = delegate(int x)
{
    return x * x;
};

// 3. Lambda com bloco
Func<int, int> quadrado = (int x) =>
{
    return x * x;
};

// 4. Lambda com tipo inferido
Func<int, int> quadrado = (x) =>
{
    return x * x;
};

// 5. Lambda sem parenteses (1 parametro)
Func<int, int> quadrado = x =>
{
    return x * x;
};

// 6. Lambda expressao (sem bloco, sem return)
Func<int, int> quadrado = x => x * x;
```

### Exemplos Praticos

```csharp
// Sem parametros
Func<int> obterAno = () => DateTime.Now.Year;

// Um parametro
Func<int, bool> eMaior = idade => idade >= 18;

// Dois parametros
Func<int, int, int> soma = (a, b) => a + b;

// Com bloco (multiplas linhas)
Func<int, int, int> calcular = (a, b) =>
{
    int resultado = a + b;
    resultado *= 2;
    return resultado;
};

// Sem retorno (Action)
Action<string> saudar = nome => Console.WriteLine($"Ola, {nome}!");
```

### Lambda em Colecoes

```csharp
List<int> numeros = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Filtrar (Where)
var pares = numeros.Where(n => n % 2 == 0);  // [2, 4, 6, 8, 10]

// Transformar (Select)
var dobros = numeros.Select(n => n * 2);  // [2, 4, 6, 8, ...]

// Ordenar (OrderBy)
var ordenados = numeros.OrderByDescending(n => n);  // [10, 9, 8, ...]

// Verificar (Any, All)
bool temPar = numeros.Any(n => n % 2 == 0);     // true
bool todosPares = numeros.All(n => n % 2 == 0); // false

// Encontrar (First, FirstOrDefault)
int primeiroPar = numeros.First(n => n % 2 == 0);  // 2

// Agregar (Sum, Count, Average)
int somaPares = numeros.Where(n => n % 2 == 0).Sum();  // 30
```

---

## 5. Expression-Bodied Members (C# 6+)

### O que sao?

Sintaxe simplificada para membros de classe usando `=>`.

### Metodos

```csharp
// Tradicional
public int Somar(int a, int b)
{
    return a + b;
}

// Expression-bodied
public int Somar(int a, int b) => a + b;
```

### Propriedades

```csharp
public class Pessoa
{
    public string PrimeiroNome { get; set; }
    public string UltimoNome { get; set; }
    
    // Propriedade so de leitura
    public string NomeCompleto => $"{PrimeiroNome} {UltimoNome}";
    
    // Propriedade com get e set (C# 7+)
    private int _idade;
    public int Idade
    {
        get => _idade;
        set => _idade = value >= 0 ? value : 0;
    }
}
```

### Construtores e Finalizadores

```csharp
public class Pessoa
{
    public string Nome { get; }
    
    // Construtor expression-bodied
    public Pessoa(string nome) => Nome = nome;
    
    // Finalizador expression-bodied
    ~Pessoa() => Console.WriteLine("Destruido");
}
```

---

## 6. Parametros Lambda Padrao (C# 12)

### Nova Funcionalidade

A partir do C# 12, podes definir valores padrao em lambdas.

```csharp
// Antes do C# 12 - nao era possivel
// var saudar = (string nome = "Amigo") => $"Ola {nome}!";  // ERRO!

// C# 12 - agora e possivel!
var saudar = (string nome = "Amigo") => $"Ola {nome}!";

Console.WriteLine(saudar());        // Ola Amigo!
Console.WriteLine(saudar("Maria")); // Ola Maria!
```

---

## 7. Alias de Qualquer Tipo (C# 12)

### O que e?

Podes criar um alias (apelido) para qualquer tipo, incluindo tuplas.

```csharp
// Criar alias
using Ponto = (int X, int Y);
using ListaDeNomes = System.Collections.Generic.List<string>;

// Usar
Ponto p = (10, 20);
Console.WriteLine($"X: {p.X}, Y: {p.Y}");

ListaDeNomes nomes = new ListaDeNomes { "Ana", "Maria" };
```

---

## Diagrama Resumo

```
+------------------------------------------------------------------+
|           DELEGATES E LAMBDAS - RESUMO                            |
+------------------------------------------------------------------+
|                                                                  |
|  DELEGATE (Base de tudo)                                         |
|  +------------------------------------------------------------+  |
|  | delegate TipoRetorno Nome(Parametros);                     |  |
|  | - Ponteiro seguro para metodos                             |  |
|  | - Permite multicast (+= / -=)                              |  |
|  +------------------------------------------------------------+  |
|                         |                                        |
|          +--------------+-------------+                          |
|          v              v             v                          |
|  +-------------+  +----------+  +-------------+                  |
|  | Func<T,R>   |  | Action<T>|  | Predicate<T>|                  |
|  | Retorna R   |  | void     |  | Retorna bool|                  |
|  +-------------+  +----------+  +-------------+                  |
|                                                                  |
|  LAMBDA (Sintaxe simplificada)                                   |
|  +------------------------------------------------------------+  |
|  |  () => expressao           // sem parametros               |  |
|  |  x => expressao            // 1 parametro                  |  |
|  |  (x, y) => expressao       // multiplos parametros         |  |
|  |  x => { bloco; return; }   // com bloco                    |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [04_AspNet_Core_Blazor.md](./04_AspNet_Core_Blazor.md)
