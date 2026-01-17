# LINQ - Language Integrated Query (Guia Completo)

## 1. O que e LINQ?

### Definicao

**LINQ** (Language Integrated Query) e uma funcionalidade do C# que permite escrever consultas diretamente no codigo, de forma tipada e legivel. Funciona com qualquer fonte de dados: arrays, listas, bases de dados, XML, etc.

```
+------------------------------------------------------------------+
|                        O QUE E LINQ?                              |
+------------------------------------------------------------------+
|                                                                  |
|  ANTES DO LINQ:                                                  |
|  +------------------------------------------------------------+  |
|  | // Filtrar numeros pares - forma tradicional               |  |
|  | List<int> pares = new List<int>();                         |  |
|  | foreach (int n in numeros)                                 |  |
|  | {                                                          |  |
|  |     if (n % 2 == 0)                                        |  |
|  |     {                                                      |  |
|  |         pares.Add(n);                                      |  |
|  |     }                                                      |  |
|  | }                                                          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  COM LINQ:                                                       |
|  +------------------------------------------------------------+  |
|  | // Filtrar numeros pares - uma linha!                      |  |
|  | var pares = numeros.Where(n => n % 2 == 0).ToList();       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  VANTAGENS:                                                      |
|  - Codigo mais legivel e conciso                                 |
|  - Verificacao de tipos em tempo de compilacao                   |
|  - IntelliSense (autocomplete) no Visual Studio                  |
|  - Funciona com qualquer fonte de dados                          |
|  - Facilmente composavel (encadear operacoes)                    |
|                                                                  |
+------------------------------------------------------------------+
```

### Fontes de Dados Suportadas

```
+------------------------------------------------------------------+
|                    FONTES DE DADOS LINQ                           |
+------------------------------------------------------------------+
|                                                                  |
|  LINQ to Objects (em memoria)                                    |
|  +------------------------------------------------------------+  |
|  | - Arrays: int[], string[]                                  |  |
|  | - Listas: List<T>, IEnumerable<T>                          |  |
|  | - Dicionarios: Dictionary<K,V>                             |  |
|  | - Qualquer colecao IEnumerable<T>                          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  LINQ to Entities (Entity Framework)                             |
|  +------------------------------------------------------------+  |
|  | - DbSet<T> (tabelas de base de dados)                      |  |
|  | - Queries traduzidas para SQL                              |  |
|  | - Execucao na base de dados (eficiente)                    |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  LINQ to XML                                                     |
|  +------------------------------------------------------------+  |
|  | - XDocument, XElement                                      |  |
|  | - Consultar e manipular XML                                |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  Outros                                                          |
|  +------------------------------------------------------------+  |
|  | - LINQ to JSON (Newtonsoft.Json)                           |  |
|  | - Parallel LINQ (PLINQ) - consultas paralelas              |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 2. Duas Sintaxes de LINQ

### Sintaxe de Metodo (Mais Comum)

```csharp
// Usa metodos de extensao encadeados
var resultado = colecao
    .Where(x => x.Condicao)
    .OrderBy(x => x.Campo)
    .Select(x => x.Propriedade);
```

### Sintaxe de Query (Estilo SQL)

```csharp
// Usa keywords como from, where, select
var resultado = from x in colecao
                where x.Condicao
                orderby x.Campo
                select x.Propriedade;
```

### Comparacao das Duas Sintaxes

```csharp
List<Pessoa> pessoas = ObterPessoas();

// SINTAXE DE METODO
var adultos1 = pessoas
    .Where(p => p.Idade >= 18)
    .OrderBy(p => p.Nome)
    .Select(p => new { p.Nome, p.Email });

// SINTAXE DE QUERY (equivalente)
var adultos2 = from p in pessoas
               where p.Idade >= 18
               orderby p.Nome
               select new { p.Nome, p.Email };

// Ambas produzem o mesmo resultado!
```

```
+------------------------------------------------------------------+
|           SINTAXE DE METODO vs SINTAXE DE QUERY                   |
+------------------------------------------------------------------+
|                                                                  |
|  SINTAXE DE METODO                                               |
|  +------------------------------------------------------------+  |
|  | [+] Mais comum na industria                                |  |
|  | [+] Suporta TODAS as operacoes LINQ                        |  |
|  | [+] Facil de encadear                                      |  |
|  | [+] Melhor autocomplete no IDE                             |  |
|  | [-] Pode ficar confuso com muitas operacoes                |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  SINTAXE DE QUERY                                                |
|  +------------------------------------------------------------+  |
|  | [+] Mais familiar para quem sabe SQL                       |  |
|  | [+] Mais legivel para queries complexas                    |  |
|  | [+] Melhor para joins                                      |  |
|  | [-] Nao suporta todas as operacoes (ex: Count, Sum)        |  |
|  | [-] Menos usado na pratica                                 |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 3. Operacoes LINQ Detalhadas

### Dados de Exemplo

```csharp
// Classes de exemplo
public class Pessoa
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public int Idade { get; set; }
    public string Cidade { get; set; }
    public decimal Salario { get; set; }
    public int DepartamentoId { get; set; }
}

public class Departamento
{
    public int Id { get; set; }
    public string Nome { get; set; }
}

// Dados de teste
List<Pessoa> pessoas = new List<Pessoa>
{
    new Pessoa { Id = 1, Nome = "Ana", Idade = 25, Cidade = "Lisboa", Salario = 1500, DepartamentoId = 1 },
    new Pessoa { Id = 2, Nome = "Bruno", Idade = 32, Cidade = "Porto", Salario = 2000, DepartamentoId = 1 },
    new Pessoa { Id = 3, Nome = "Carla", Idade = 28, Cidade = "Lisboa", Salario = 1800, DepartamentoId = 2 },
    new Pessoa { Id = 4, Nome = "David", Idade = 45, Cidade = "Faro", Salario = 3000, DepartamentoId = 2 },
    new Pessoa { Id = 5, Nome = "Eva", Idade = 22, Cidade = "Lisboa", Salario = 1200, DepartamentoId = 3 }
};

List<Departamento> departamentos = new List<Departamento>
{
    new Departamento { Id = 1, Nome = "TI" },
    new Departamento { Id = 2, Nome = "Vendas" },
    new Departamento { Id = 3, Nome = "Marketing" }
};
```

---

### 3.1 WHERE - Filtrar

```csharp
// Filtrar por uma condicao
var adultos = pessoas.Where(p => p.Idade >= 18);

// Multiplas condicoes (AND)
var lisboaAdultos = pessoas.Where(p => p.Idade >= 18 && p.Cidade == "Lisboa");

// Multiplas condicoes (OR)
var lisboaOuPorto = pessoas.Where(p => p.Cidade == "Lisboa" || p.Cidade == "Porto");

// Com indice (posicao na colecao)
var primeiros3 = pessoas.Where((p, index) => index < 3);

// Filtro complexo
var resultado = pessoas.Where(p => 
    p.Idade >= 25 && 
    p.Salario > 1500 && 
    p.Cidade.StartsWith("L"));
```

```
WHERE - Diagrama
+----------------------------------------------------------+
|                                                          |
|  ENTRADA: [Ana, Bruno, Carla, David, Eva]                |
|                                                          |
|  .Where(p => p.Cidade == "Lisboa")                       |
|                                                          |
|  PROCESSO:                                               |
|  Ana    -> Lisboa? SIM -> Passa                          |
|  Bruno  -> Lisboa? NAO -> Filtrado                       |
|  Carla  -> Lisboa? SIM -> Passa                          |
|  David  -> Lisboa? NAO -> Filtrado                       |
|  Eva    -> Lisboa? SIM -> Passa                          |
|                                                          |
|  SAIDA: [Ana, Carla, Eva]                                |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.2 SELECT - Projetar/Transformar

```csharp
// Selecionar uma propriedade
var nomes = pessoas.Select(p => p.Nome);
// ["Ana", "Bruno", "Carla", "David", "Eva"]

// Criar tipo anonimo
var resumo = pessoas.Select(p => new 
{ 
    p.Nome, 
    p.Email 
});

// Transformar valores
var nomesUpper = pessoas.Select(p => p.Nome.ToUpper());
// ["ANA", "BRUNO", "CARLA", "DAVID", "EVA"]

// Calcular novo valor
var comBonus = pessoas.Select(p => new 
{ 
    p.Nome, 
    SalarioComBonus = p.Salario * 1.1m 
});

// Com indice
var comPosicao = pessoas.Select((p, index) => new 
{ 
    Posicao = index + 1, 
    p.Nome 
});
```

```
SELECT - Diagrama
+----------------------------------------------------------+
|                                                          |
|  ENTRADA: [Pessoa{Nome,Idade,Cidade,...}, ...]           |
|                                                          |
|  .Select(p => new { p.Nome, p.Cidade })                  |
|                                                          |
|  PROCESSO:                                               |
|  Pessoa completa -> Extrai Nome e Cidade                 |
|                                                          |
|  SAIDA: [{Nome="Ana",Cidade="Lisboa"}, ...]              |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.3 ORDERBY / ORDERBYDESCENDING - Ordenar

```csharp
// Ordenar ascendente
var porNome = pessoas.OrderBy(p => p.Nome);

// Ordenar descendente
var porIdadeDesc = pessoas.OrderByDescending(p => p.Idade);

// Ordenar por multiplos campos
var ordenado = pessoas
    .OrderBy(p => p.Cidade)           // Primeiro por cidade
    .ThenByDescending(p => p.Salario); // Depois por salario (desc)

// Ordenacao personalizada
var porTamanhoNome = pessoas.OrderBy(p => p.Nome.Length);
```

```
ORDERBY - Diagrama
+----------------------------------------------------------+
|                                                          |
|  ENTRADA: [Ana(25), Bruno(32), Eva(22), David(45)]       |
|                                                          |
|  .OrderBy(p => p.Idade)                                  |
|                                                          |
|  SAIDA: [Eva(22), Ana(25), Bruno(32), David(45)]         |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  .OrderByDescending(p => p.Idade)                        |
|                                                          |
|  SAIDA: [David(45), Bruno(32), Ana(25), Eva(22)]         |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.4 FIRST / FIRSTORDEFAULT - Primeiro Elemento

```csharp
// Primeiro elemento (lanca excecao se vazio)
var primeiro = pessoas.First();

// Primeiro que satisfaz condicao
var primeiroAdulto = pessoas.First(p => p.Idade >= 18);

// Primeiro ou default (null se vazio) - MAIS SEGURO
var primeiroOuNull = pessoas.FirstOrDefault();

// Com condicao
var primeiroLisboa = pessoas.FirstOrDefault(p => p.Cidade == "Lisboa");

// Com valor default personalizado
var primeiroOuDefault = pessoas.FirstOrDefault(p => p.Idade > 100) 
    ?? new Pessoa { Nome = "Nao encontrado" };
```

```
+----------------------------------------------------------+
|           FIRST vs FIRSTORDEFAULT                         |
+----------------------------------------------------------+
|                                                          |
|  First()                                                 |
|  +----------------------------------------------------+  |
|  | - Retorna o PRIMEIRO elemento                      |  |
|  | - LANCA EXCECAO se colecao vazia                   |  |
|  | - Usar quando TENS CERTEZA que existe elemento     |  |
|  +----------------------------------------------------+  |
|                                                          |
|  FirstOrDefault()                                        |
|  +----------------------------------------------------+  |
|  | - Retorna o PRIMEIRO elemento                      |  |
|  | - Retorna NULL/DEFAULT se colecao vazia            |  |
|  | - Mais SEGURO, evita excecoes                      |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.5 SINGLE / SINGLEORDEFAULT - Elemento Unico

```csharp
// Unico elemento (lanca excecao se 0 ou mais de 1)
var unico = pessoas.Single(p => p.Id == 1);

// Unico ou default (null se 0, excecao se mais de 1)
var unicoOuNull = pessoas.SingleOrDefault(p => p.Id == 999);
```

```
+----------------------------------------------------------+
|        SINGLE vs FIRST - QUANDO USAR?                     |
+----------------------------------------------------------+
|                                                          |
|  SINGLE                                                  |
|  - Quando ESPERAS exatamente 1 resultado                 |
|  - Exemplo: Buscar por ID unico                          |
|  - Lanca excecao se encontrar mais de 1                  |
|                                                          |
|  FIRST                                                   |
|  - Quando queres apenas o primeiro de possiveis varios   |
|  - Exemplo: Primeiro cliente de Lisboa                   |
|  - Ignora se existem mais                                |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.6 ANY / ALL - Verificacoes

```csharp
// ANY - Existe pelo menos um?
bool existeAdulto = pessoas.Any(p => p.Idade >= 18);      // true
bool existeIdoso = pessoas.Any(p => p.Idade >= 65);       // false
bool temElementos = pessoas.Any();                         // true (nao vazia)

// ALL - Todos satisfazem?
bool todosAdultos = pessoas.All(p => p.Idade >= 18);      // true
bool todosMesmoSalario = pessoas.All(p => p.Salario == 1500); // false
```

```
ANY e ALL - Diagrama
+----------------------------------------------------------+
|                                                          |
|  .Any(p => p.Cidade == "Lisboa")                         |
|                                                          |
|  Ana(Lisboa)? SIM --> PARA e retorna TRUE                |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  .All(p => p.Idade >= 18)                                |
|                                                          |
|  Ana(25)? SIM                                            |
|  Bruno(32)? SIM                                          |
|  Eva(22)? SIM                                            |
|  ... todos SIM --> Retorna TRUE                          |
|                                                          |
|  Se UM falhar --> PARA e retorna FALSE                   |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.7 COUNT / SUM / AVERAGE / MIN / MAX - Agregacoes

```csharp
// COUNT - Contar elementos
int total = pessoas.Count();                               // 5
int adultos = pessoas.Count(p => p.Idade >= 18);          // 5
int lisboa = pessoas.Count(p => p.Cidade == "Lisboa");    // 3

// SUM - Somar valores
decimal totalSalarios = pessoas.Sum(p => p.Salario);      // 9500
int somaIdades = pessoas.Sum(p => p.Idade);               // 152

// AVERAGE - Media
double mediaIdade = pessoas.Average(p => p.Idade);        // 30.4
decimal mediaSalario = pessoas.Average(p => p.Salario);   // 1900

// MIN / MAX
int menorIdade = pessoas.Min(p => p.Idade);               // 22
int maiorIdade = pessoas.Max(p => p.Idade);               // 45
decimal menorSalario = pessoas.Min(p => p.Salario);       // 1200
decimal maiorSalario = pessoas.Max(p => p.Salario);       // 3000

// MinBy / MaxBy (C# 10+) - Retorna o objeto completo
var maisNovo = pessoas.MinBy(p => p.Idade);               // Eva
var maisVelho = pessoas.MaxBy(p => p.Idade);              // David
```

---

### 3.8 GROUPBY - Agrupar

```csharp
// Agrupar por cidade
var porCidade = pessoas.GroupBy(p => p.Cidade);

foreach (var grupo in porCidade)
{
    Console.WriteLine($"Cidade: {grupo.Key}");
    foreach (var pessoa in grupo)
    {
        Console.WriteLine($"  - {pessoa.Nome}");
    }
}
// Cidade: Lisboa
//   - Ana
//   - Carla
//   - Eva
// Cidade: Porto
//   - Bruno
// Cidade: Faro
//   - David

// Agrupar com contagem
var contagemPorCidade = pessoas
    .GroupBy(p => p.Cidade)
    .Select(g => new 
    { 
        Cidade = g.Key, 
        Total = g.Count(),
        MediaSalario = g.Average(p => p.Salario)
    });

// Agrupar por multiplos campos
var porCidadeEDept = pessoas
    .GroupBy(p => new { p.Cidade, p.DepartamentoId })
    .Select(g => new
    {
        g.Key.Cidade,
        g.Key.DepartamentoId,
        Total = g.Count()
    });
```

```
GROUPBY - Diagrama
+----------------------------------------------------------+
|                                                          |
|  ENTRADA: [Ana(Lisboa), Bruno(Porto), Carla(Lisboa),     |
|            David(Faro), Eva(Lisboa)]                     |
|                                                          |
|  .GroupBy(p => p.Cidade)                                 |
|                                                          |
|  SAIDA:                                                  |
|  +--------------------------------------------------+   |
|  | Key: "Lisboa"  -> [Ana, Carla, Eva]              |   |
|  | Key: "Porto"   -> [Bruno]                        |   |
|  | Key: "Faro"    -> [David]                        |   |
|  +--------------------------------------------------+   |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.9 JOIN - Juntar Colecoes

```csharp
// INNER JOIN - Apenas registos com correspondencia
var pessoasComDept = pessoas.Join(
    departamentos,                          // Segunda colecao
    pessoa => pessoa.DepartamentoId,        // Chave da primeira
    departamento => departamento.Id,        // Chave da segunda
    (pessoa, departamento) => new           // Resultado
    {
        pessoa.Nome,
        Departamento = departamento.Nome
    });

// Resultado:
// Ana - TI
// Bruno - TI
// Carla - Vendas
// David - Vendas
// Eva - Marketing

// Sintaxe de Query (mais legivel para joins)
var resultado = from p in pessoas
                join d in departamentos on p.DepartamentoId equals d.Id
                select new { p.Nome, Departamento = d.Nome };

// LEFT JOIN (incluir todos da esquerda)
var pessoasComOuSemDept = from p in pessoas
                          join d in departamentos on p.DepartamentoId equals d.Id 
                          into departamentoGroup
                          from dept in departamentoGroup.DefaultIfEmpty()
                          select new 
                          { 
                              p.Nome, 
                              Departamento = dept?.Nome ?? "Sem departamento" 
                          };
```

```
JOIN - Diagrama
+----------------------------------------------------------+
|                                                          |
|  PESSOAS                    DEPARTAMENTOS                |
|  +------------+            +------------+                |
|  | Id | DeptId|            | Id | Nome  |                |
|  +------------+            +------------+                |
|  | 1  |   1   |            |  1 | TI    |                |
|  | 2  |   1   |            |  2 | Vendas|                |
|  | 3  |   2   |            |  3 | Mkt   |                |
|  +------------+            +------------+                |
|                                                          |
|  JOIN em DeptId = Id                                     |
|                                                          |
|  RESULTADO:                                              |
|  +--------------------+                                  |
|  | Pessoa | Dept      |                                  |
|  +--------------------+                                  |
|  | 1      | TI        |                                  |
|  | 2      | TI        |                                  |
|  | 3      | Vendas    |                                  |
|  +--------------------+                                  |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.10 SKIP / TAKE - Paginacao

```csharp
// TAKE - Pegar os primeiros N
var primeiros3 = pessoas.Take(3);

// SKIP - Saltar os primeiros N
var apartirDo3 = pessoas.Skip(2);

// PAGINACAO
int pagina = 2;
int itensPorPagina = 10;

var paginaAtual = pessoas
    .Skip((pagina - 1) * itensPorPagina)
    .Take(itensPorPagina);

// TakeLast / SkipLast (ultimos elementos)
var ultimos2 = pessoas.TakeLast(2);
var semUltimos2 = pessoas.SkipLast(2);

// TakeWhile / SkipWhile (ate/enquanto condicao)
var ateEncontrarAdulto = pessoas.TakeWhile(p => p.Idade < 30);
var depoisPrimeiroAdulto = pessoas.SkipWhile(p => p.Idade < 30);
```

```
PAGINACAO - Diagrama
+----------------------------------------------------------+
|                                                          |
|  Lista: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]                  |
|                                                          |
|  Pagina 1 (itensPorPagina = 3):                          |
|  .Skip(0).Take(3) = [1, 2, 3]                            |
|                                                          |
|  Pagina 2:                                               |
|  .Skip(3).Take(3) = [4, 5, 6]                            |
|                                                          |
|  Pagina 3:                                               |
|  .Skip(6).Take(3) = [7, 8, 9]                            |
|                                                          |
|  Pagina 4:                                               |
|  .Skip(9).Take(3) = [10]                                 |
|                                                          |
+----------------------------------------------------------+
```

---

### 3.11 DISTINCT - Remover Duplicados

```csharp
// Valores unicos
int[] numeros = { 1, 2, 2, 3, 3, 3 };
var unicos = numeros.Distinct();  // [1, 2, 3]

// Cidades unicas
var cidadesUnicas = pessoas.Select(p => p.Cidade).Distinct();
// ["Lisboa", "Porto", "Faro"]

// DistinctBy (C# 10+) - Por uma propriedade
var umaPorCidade = pessoas.DistinctBy(p => p.Cidade);
// [Ana(Lisboa), Bruno(Porto), David(Faro)]
```

---

### 3.12 CONCAT / UNION - Combinar Colecoes

```csharp
int[] lista1 = { 1, 2, 3 };
int[] lista2 = { 3, 4, 5 };

// CONCAT - Junta tudo (inclui duplicados)
var concatenado = lista1.Concat(lista2);
// [1, 2, 3, 3, 4, 5]

// UNION - Junta sem duplicados
var uniao = lista1.Union(lista2);
// [1, 2, 3, 4, 5]

// INTERSECT - Apenas elementos em comum
var intersecao = lista1.Intersect(lista2);
// [3]

// EXCEPT - Elementos da primeira que nao estao na segunda
var diferenca = lista1.Except(lista2);
// [1, 2]
```

---

## 4. IQueryable vs IEnumerable

### Diferenca Fundamental

```
+------------------------------------------------------------------+
|              IEnumerable vs IQueryable                            |
+------------------------------------------------------------------+
|                                                                  |
|  IEnumerable<T> (LINQ to Objects)                                |
|  +------------------------------------------------------------+  |
|  | - Execucao em MEMORIA                                      |  |
|  | - Todos os dados carregados primeiro                       |  |
|  | - Ideal para colecoes pequenas em memoria                  |  |
|  | - Usa delegates (Func<T, bool>)                            |  |
|  |                                                            |  |
|  | var lista = pessoas.ToList();                              |  |
|  | var filtrado = lista.Where(p => p.Idade > 18);             |  |
|  | // Filtra em memoria - todos ja carregados                 |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  IQueryable<T> (LINQ to Entities)                                |
|  +------------------------------------------------------------+  |
|  | - Execucao na FONTE DE DADOS (ex: SQL Server)              |  |
|  | - Query traduzida para SQL                                 |  |
|  | - Apenas dados necessarios sao carregados                  |  |
|  | - Usa expression trees (Expression<Func<T, bool>>)         |  |
|  |                                                            |  |
|  | var filtrado = _context.Pessoas.Where(p => p.Idade > 18);  |  |
|  | // Gera: SELECT * FROM Pessoas WHERE Idade > 18            |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Exemplo da Diferenca

```csharp
// MAU - Carrega TODOS os dados, filtra em memoria
var resultado = _context.Pessoas
    .ToList()                              // Carrega TUDO!
    .Where(p => p.Cidade == "Lisboa");     // Filtra em memoria

// BOM - Filtra na base de dados
var resultado = _context.Pessoas
    .Where(p => p.Cidade == "Lisboa")      // Gera SQL com WHERE
    .ToList();                             // So carrega os de Lisboa

// SQL gerado:
// SELECT * FROM Pessoas WHERE Cidade = 'Lisboa'
```

---

## 5. Execucao Diferida vs Imediata

### Execucao Diferida (Deferred)

```csharp
// A query NAO e executada aqui!
var query = pessoas.Where(p => p.Idade > 18);

// A query AINDA nao foi executada!
Console.WriteLine("Query definida");

// A query E EXECUTADA aqui (quando iteramos)!
foreach (var p in query)
{
    Console.WriteLine(p.Nome);
}

// OU quando chamamos um metodo que "materializa"
var lista = query.ToList();  // Executa!
```

### Execucao Imediata

```csharp
// Estes metodos EXECUTAM imediatamente:
var lista = pessoas.ToList();              // Materializa
var array = pessoas.ToArray();             // Materializa
var primeiro = pessoas.First();            // Executa
var conta = pessoas.Count();               // Executa
var existe = pessoas.Any(p => p.Ativo);    // Executa
var soma = pessoas.Sum(p => p.Salario);    // Executa
```

```
+------------------------------------------------------------------+
|           EXECUCAO DIFERIDA vs IMEDIATA                           |
+------------------------------------------------------------------+
|                                                                  |
|  METODOS QUE NAO EXECUTAM (Diferido)                             |
|  +------------------------------------------------------------+  |
|  | Where, Select, OrderBy, GroupBy, Join, Skip, Take          |  |
|  | Distinct, Concat, Union, Intersect, Except                 |  |
|  |                                                            |  |
|  | Retornam IEnumerable/IQueryable (query composta)           |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  METODOS QUE EXECUTAM (Imediato)                                 |
|  +------------------------------------------------------------+  |
|  | ToList, ToArray, ToDictionary, ToHashSet                   |  |
|  | First, FirstOrDefault, Single, SingleOrDefault             |  |
|  | Count, Sum, Average, Min, Max                              |  |
|  | Any, All, Contains                                         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 6. Boas Praticas

```
+------------------------------------------------------------------+
|                 BOAS PRATICAS LINQ                                |
+------------------------------------------------------------------+
|                                                                  |
|  1. FILTRAR CEDO                                                 |
|  +------------------------------------------------------------+  |
|  | // MAU - carrega tudo, depois filtra                       |  |
|  | var r = context.Pessoas.ToList().Where(p => p.Ativo);      |  |
|  |                                                            |  |
|  | // BOM - filtra na BD                                      |  |
|  | var r = context.Pessoas.Where(p => p.Ativo).ToList();      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  2. SELECIONAR SO O NECESSARIO                                   |
|  +------------------------------------------------------------+  |
|  | // MAU - carrega todas as colunas                          |  |
|  | var r = context.Pessoas.ToList();                          |  |
|  |                                                            |  |
|  | // BOM - carrega so o que precisa                          |  |
|  | var r = context.Pessoas.Select(p => new {p.Nome}).ToList();|  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  3. USAR AsNoTracking PARA LEITURA                               |
|  +------------------------------------------------------------+  |
|  | var r = context.Pessoas                                    |  |
|  |     .AsNoTracking()  // Nao rastrear mudancas              |  |
|  |     .Where(p => p.Ativo)                                   |  |
|  |     .ToList();                                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  4. EVITAR N+1 QUERIES (Usar Include)                            |
|  +------------------------------------------------------------+  |
|  | // MAU - 1 query para pessoas + N queries para pedidos     |  |
|  | var pessoas = context.Pessoas.ToList();                    |  |
|  | foreach (var p in pessoas)                                 |  |
|  |     var pedidos = p.Pedidos; // Query extra!               |  |
|  |                                                            |  |
|  | // BOM - 1 query com JOIN                                  |  |
|  | var pessoas = context.Pessoas                              |  |
|  |     .Include(p => p.Pedidos)                               |  |
|  |     .ToList();                                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## Resumo

```
+------------------------------------------------------------------+
|                    RESUMO - LINQ                                  |
+------------------------------------------------------------------+
|                                                                  |
|  LINQ = Queries tipadas diretamente em C#                        |
|                                                                  |
|  OPERACOES PRINCIPAIS:                                           |
|  - Where (filtrar)                                               |
|  - Select (projetar)                                             |
|  - OrderBy/ThenBy (ordenar)                                      |
|  - First/Single (um elemento)                                    |
|  - Any/All (verificar)                                           |
|  - Count/Sum/Average/Min/Max (agregar)                           |
|  - GroupBy (agrupar)                                             |
|  - Join (juntar)                                                 |
|  - Skip/Take (paginar)                                           |
|                                                                  |
|  EXECUCAO:                                                       |
|  - Diferida: Where, Select, OrderBy...                           |
|  - Imediata: ToList, Count, First...                             |
|                                                                  |
|  TIPOS:                                                          |
|  - IEnumerable: em memoria                                       |
|  - IQueryable: traduzido para SQL                                |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Ficheiro anterior:** [08_Entity_Framework.md](./08_Entity_Framework.md)
