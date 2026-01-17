# Entity Framework Core

## 1. O que e Entity Framework?

### Definicao

**Entity Framework (EF)** e um ORM (Object-Relational Mapper) que permite trabalhar com bases de dados usando objetos C# em vez de SQL puro.

```
+----------------------------------------------------------+
|                    ENTITY FRAMEWORK                       |
+----------------------------------------------------------+
|                                                          |
|  SEM ORM (SQL puro):                                     |
|  +----------------------------------------------------+  |
|  | var cmd = new SqlCommand(                          |  |
|  |   "SELECT * FROM Pessoas WHERE Id = @id");         |  |
|  | cmd.Parameters.AddWithValue("@id", 1);             |  |
|  | var reader = cmd.ExecuteReader();                  |  |
|  | while(reader.Read()) {                             |  |
|  |   pessoa.Nome = reader["Nome"].ToString();         |  |
|  |   // ... muito codigo!                             |  |
|  | }                                                  |  |
|  +----------------------------------------------------+  |
|                                                          |
|  COM Entity Framework:                                   |
|  +----------------------------------------------------+  |
|  | var pessoa = await _context.Pessoas.FindAsync(1);  |  |
|  | // Pronto! Ja tens o objeto!                       |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Como Funciona?

```
+----------------------------------------------------------+
|                    ARQUITETURA EF                         |
+----------------------------------------------------------+
|                                                          |
|  +----------------+                                      |
|  |  Codigo C#     |                                      |
|  |  (Objetos)     |                                      |
|  +-------+--------+                                      |
|          |                                               |
|          v                                               |
|  +----------------+                                      |
|  | DbContext      |                                      |
|  | (Contexto EF)  |                                      |
|  +-------+--------+                                      |
|          |                                               |
|          v                                               |
|  +----------------+                                      |
|  | Entity         |                                      |
|  | Framework      |                                      |
|  | Core           |                                      |
|  +-------+--------+                                      |
|          |                                               |
|          v  (Gera SQL automaticamente)                   |
|  +----------------+                                      |
|  | Base de Dados  |                                      |
|  | (SQL Server,   |                                      |
|  |  SQLite, etc.) |                                      |
|  +----------------+                                      |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. Abordagens do Entity Framework

### Code First

Crias as **classes primeiro**, o EF gera a base de dados.

```
CLASSES C#  -->  MIGRACOES  -->  BASE DE DADOS
```

```csharp
// 1. Criar a classe (entidade)
public class Pessoa
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public string Email { get; set; }
    public DateTime DataNascimento { get; set; }
}

// 2. EF cria a tabela automaticamente!
// CREATE TABLE Pessoas (
//     Id INT PRIMARY KEY IDENTITY,
//     Nome NVARCHAR(MAX),
//     Email NVARCHAR(MAX),
//     DataNascimento DATETIME2
// )
```

### Database First

Tens uma **base de dados existente**, o EF gera as classes.

```
BASE DE DADOS EXISTENTE  -->  SCAFFOLD  -->  CLASSES C#
```

```bash
# Comando para gerar classes a partir da BD
dotnet ef dbcontext scaffold "ConnectionString" Microsoft.EntityFrameworkCore.SqlServer
```

### Model First

Usas um **designer visual** para criar o modelo. (Menos usado atualmente)

```
+----------------------------------------------------------+
|               QUANDO USAR CADA ABORDAGEM?                 |
+----------------------------------------------------------+
|                                                          |
|  CODE FIRST                                              |
|  - Projetos novos                                        |
|  - Controlo total sobre o modelo                         |
|  - Desenvolvimento agil                                  |
|                                                          |
|  DATABASE FIRST                                          |
|  - Base de dados ja existente                            |
|  - Base de dados complexa/legacy                         |
|  - DBA controla a estrutura                              |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Configurar Entity Framework

### 1. Instalar Pacotes NuGet

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

### 2. Criar Entidades (Classes de Dominio)

```csharp
// Models/Pessoa.cs
public class Pessoa
{
    public int Id { get; set; }
    public string Nome { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public DateTime DataNascimento { get; set; }
    
    // Navegacao - Relacao com Pedidos
    public ICollection<Pedido> Pedidos { get; set; } = new List<Pedido>();
}

// Models/Pedido.cs
public class Pedido
{
    public int Id { get; set; }
    public DateTime Data { get; set; }
    public decimal Total { get; set; }
    
    // Chave estrangeira
    public int PessoaId { get; set; }
    
    // Navegacao
    public Pessoa Pessoa { get; set; } = null!;
}
```

### 3. Criar o DbContext

```csharp
// Data/AppDbContext.cs
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) 
        : base(options)
    {
    }
    
    // DbSet = Tabela na base de dados
    public DbSet<Pessoa> Pessoas { get; set; }
    public DbSet<Pedido> Pedidos { get; set; }
    
    // Configuracoes adicionais (opcional)
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Configurar relacoes, indices, etc.
        modelBuilder.Entity<Pessoa>()
            .HasMany(p => p.Pedidos)
            .WithOne(p => p.Pessoa)
            .HasForeignKey(p => p.PessoaId);
    }
}
```

### 4. Configurar Connection String

```json
// appsettings.json
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=MinhaBD;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

### 5. Registar no Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// Registar o DbContext
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

var app = builder.Build();
```

```
DIAGRAMA: ESTRUTURA COMPLETA
+----------------------------------------------------------+
|                                                          |
|  appsettings.json                                        |
|  +--------------------------------------------------+   |
|  | "ConnectionStrings": {                           |   |
|  |   "Default": "Server=...;Database=..."           |   |
|  | }                                                |   |
|  +--------------------------------------------------+   |
|                         |                                |
|                         v                                |
|  Program.cs                                              |
|  +--------------------------------------------------+   |
|  | services.AddDbContext<AppDbContext>(options =>   |   |
|  |   options.UseSqlServer(connectionString));       |   |
|  +--------------------------------------------------+   |
|                         |                                |
|                         v                                |
|  AppDbContext                                            |
|  +--------------------------------------------------+   |
|  | DbSet<Pessoa> Pessoas                            |   |
|  | DbSet<Pedido> Pedidos                            |   |
|  +--------------------------------------------------+   |
|                         |                                |
|                         v                                |
|  Entidades (Classes)                                     |
|  +--------------------------------------------------+   |
|  | Pessoa { Id, Nome, Email, Pedidos }              |   |
|  | Pedido { Id, Data, Total, PessoaId }             |   |
|  +--------------------------------------------------+   |
|                                                          |
+----------------------------------------------------------+
```

---

## 4. Migracoes

### O que sao?

**Migracoes** sao o mecanismo para criar e atualizar a estrutura da base de dados a partir das classes C#.

```
CLASSES C#  --(Migracao)-->  SCRIPTS SQL  --(Update)-->  BASE DE DADOS
```

### Comandos Essenciais

```bash
# Criar uma migracao (gera codigo de alteracao)
dotnet ef migrations add NomeDaMigracao

# Aplicar migracoes a base de dados
dotnet ef database update

# Reverter para migracao anterior
dotnet ef database update NomeMigracaoAnterior

# Remover ultima migracao (se nao aplicada)
dotnet ef migrations remove

# Ver migracoes pendentes
dotnet ef migrations list
```

### Exemplo de Migracao

```csharp
// Migrations/20240115_CriarTabelaPessoas.cs
public partial class CriarTabelaPessoas : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Pessoas",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Nome = table.Column<string>(nullable: true),
                Email = table.Column<string>(nullable: true),
                DataNascimento = table.Column<DateTime>(nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Pessoas", x => x.Id);
            });
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Pessoas");
    }
}
```

```
FLUXO DE MIGRACOES
+----------------------------------------------------------+
|                                                          |
|  1. Alteras uma classe                                   |
|     public class Pessoa                                  |
|     {                                                    |
|         ...                                              |
|         public string Telefone { get; set; }  // NOVO!   |
|     }                                                    |
|                                                          |
|  2. Crias migracao                                       |
|     dotnet ef migrations add AdicionarTelefone           |
|                                                          |
|  3. Aplicas a BD                                         |
|     dotnet ef database update                            |
|                                                          |
|  4. BD atualizada!                                       |
|     ALTER TABLE Pessoas ADD Telefone NVARCHAR(MAX)       |
|                                                          |
+----------------------------------------------------------+
```

---

## 5. Data Annotations

### O que sao?

**Data Annotations** sao atributos que colocas nas propriedades das classes para configurar validacao e mapeamento.

### Annotations Comuns

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

public class Produto
{
    // Chave primaria (automatica se nome for "Id")
    [Key]
    public int ProdutoId { get; set; }
    
    // Campo obrigatorio
    [Required(ErrorMessage = "Nome e obrigatorio")]
    // Tamanho maximo
    [MaxLength(100)]
    [MinLength(3)]
    public string Nome { get; set; }
    
    // Tamanho exato da coluna na BD
    [StringLength(500)]
    public string Descricao { get; set; }
    
    // Tipo de dados especifico
    [Column(TypeName = "decimal(18,2)")]
    public decimal Preco { get; set; }
    
    // Nao mapear para BD
    [NotMapped]
    public string DescricaoCompleta => $"{Nome} - {Preco:C}";
    
    // Nome da coluna na BD
    [Column("preco_custo")]
    public decimal PrecoCusto { get; set; }
    
    // Validacao de intervalo
    [Range(0, 10000)]
    public int Stock { get; set; }
    
    // Validacao de email
    [EmailAddress]
    public string EmailFornecedor { get; set; }
    
    // Validacao com regex
    [RegularExpression(@"^\d{9}$", ErrorMessage = "NIF invalido")]
    public string NIF { get; set; }
    
    // Chave estrangeira
    [ForeignKey("Categoria")]
    public int CategoriaId { get; set; }
    public Categoria Categoria { get; set; }
}
```

### Tabela de Annotations

```
+----------------------------------------------------------+
|              DATA ANNOTATIONS                             |
+----------------------------------------------------------+
|                                                          |
| VALIDACAO                                                |
| +------------------------------------------------------+ |
| | [Required]        | Campo obrigatorio                | |
| | [MaxLength(n)]    | Tamanho maximo                   | |
| | [MinLength(n)]    | Tamanho minimo                   | |
| | [StringLength(n)] | Tamanho string                   | |
| | [Range(min,max)]  | Intervalo de valores             | |
| | [EmailAddress]    | Valida formato email             | |
| | [Phone]           | Valida formato telefone          | |
| | [Url]             | Valida formato URL               | |
| | [RegularExpression]| Validacao com regex             | |
| +------------------------------------------------------+ |
|                                                          |
| MAPEAMENTO BD                                            |
| +------------------------------------------------------+ |
| | [Key]             | Define chave primaria            | |
| | [Column("nome")]  | Nome da coluna na BD             | |
| | [Table("nome")]   | Nome da tabela na BD             | |
| | [NotMapped]       | Nao mapeia para BD               | |
| | [ForeignKey]      | Define chave estrangeira         | |
| | [Index]           | Cria indice                      | |
| +------------------------------------------------------+ |
|                                                          |
+----------------------------------------------------------+
```

---

## 6. Operacoes CRUD

### Create (Criar)

```csharp
public async Task AdicionarPessoaAsync(Pessoa pessoa)
{
    _context.Pessoas.Add(pessoa);
    await _context.SaveChangesAsync();
}

// Adicionar varios
public async Task AdicionarVariosAsync(List<Pessoa> pessoas)
{
    _context.Pessoas.AddRange(pessoas);
    await _context.SaveChangesAsync();
}
```

### Read (Ler)

```csharp
// Obter por ID
public async Task<Pessoa?> ObterPorIdAsync(int id)
{
    return await _context.Pessoas.FindAsync(id);
}

// Obter todos
public async Task<List<Pessoa>> ObterTodosAsync()
{
    return await _context.Pessoas.ToListAsync();
}

// Com filtro
public async Task<List<Pessoa>> ObterPorNomeAsync(string nome)
{
    return await _context.Pessoas
        .Where(p => p.Nome.Contains(nome))
        .ToListAsync();
}

// Com relacoes (Include)
public async Task<Pessoa?> ObterComPedidosAsync(int id)
{
    return await _context.Pessoas
        .Include(p => p.Pedidos)
        .FirstOrDefaultAsync(p => p.Id == id);
}
```

### Update (Atualizar)

```csharp
public async Task AtualizarPessoaAsync(Pessoa pessoa)
{
    _context.Pessoas.Update(pessoa);
    await _context.SaveChangesAsync();
}

// Atualizar campos especificos
public async Task AtualizarEmailAsync(int id, string novoEmail)
{
    var pessoa = await _context.Pessoas.FindAsync(id);
    if (pessoa != null)
    {
        pessoa.Email = novoEmail;
        await _context.SaveChangesAsync();
    }
}
```

### Delete (Remover)

```csharp
public async Task RemoverPessoaAsync(int id)
{
    var pessoa = await _context.Pessoas.FindAsync(id);
    if (pessoa != null)
    {
        _context.Pessoas.Remove(pessoa);
        await _context.SaveChangesAsync();
    }
}
```

---

## 7. LINQ com Entity Framework

### O que e LINQ?

**LINQ** (Language Integrated Query) permite escrever queries de forma elegante em C#.

### Sintaxe de Metodo vs Query

```csharp
// SINTAXE DE METODO (mais comum)
var adultos = await _context.Pessoas
    .Where(p => p.Idade >= 18)
    .OrderBy(p => p.Nome)
    .ToListAsync();

// SINTAXE DE QUERY (estilo SQL)
var adultos = await (
    from p in _context.Pessoas
    where p.Idade >= 18
    orderby p.Nome
    select p
).ToListAsync();
```

### Operacoes LINQ Comuns

```csharp
// FILTRAR
var ativos = _context.Pessoas.Where(p => p.Ativo);

// ORDENAR
var ordenados = _context.Pessoas.OrderBy(p => p.Nome);
var descrescente = _context.Pessoas.OrderByDescending(p => p.DataCriacao);

// PROJECAO (selecionar campos especificos)
var nomes = _context.Pessoas.Select(p => new { p.Nome, p.Email });

// PRIMEIRO / UNICO
var primeiro = await _context.Pessoas.FirstOrDefaultAsync();
var unico = await _context.Pessoas.SingleOrDefaultAsync(p => p.Email == email);

// VERIFICAR EXISTENCIA
bool existe = await _context.Pessoas.AnyAsync(p => p.Email == email);
bool todosAtivos = await _context.Pessoas.AllAsync(p => p.Ativo);

// CONTAR
int total = await _context.Pessoas.CountAsync();
int ativos = await _context.Pessoas.CountAsync(p => p.Ativo);

// AGREGACOES
decimal soma = await _context.Pedidos.SumAsync(p => p.Total);
decimal media = await _context.Pedidos.AverageAsync(p => p.Total);
decimal max = await _context.Pedidos.MaxAsync(p => p.Total);

// PAGINACAO
var pagina = await _context.Pessoas
    .Skip(20)    // Salta os primeiros 20
    .Take(10)    // Pega 10
    .ToListAsync();

// INCLUDE (Carregar relacoes)
var pessoaComPedidos = await _context.Pessoas
    .Include(p => p.Pedidos)
    .ThenInclude(ped => ped.Itens)
    .FirstOrDefaultAsync(p => p.Id == id);

// AGRUPAMENTO
var porCidade = await _context.Pessoas
    .GroupBy(p => p.Cidade)
    .Select(g => new { Cidade = g.Key, Total = g.Count() })
    .ToListAsync();
```

### IQueryable vs IEnumerable

```
+----------------------------------------------------------+
|           IQueryable vs IEnumerable                       |
+----------------------------------------------------------+
|                                                          |
|  IQueryable<T>                                           |
|  +----------------------------------------------------+  |
|  | - Query executada na BASE DE DADOS                 |  |
|  | - SQL gerado e enviado ao servidor                 |  |
|  | - Mais eficiente (filtra no servidor)              |  |
|  |                                                    |  |
|  | var pessoas = _context.Pessoas                     |  |
|  |     .Where(p => p.Idade > 18);  // SQL no servidor |  |
|  +----------------------------------------------------+  |
|                                                          |
|  IEnumerable<T>                                          |
|  +----------------------------------------------------+  |
|  | - Query executada em MEMORIA                       |  |
|  | - Todos os dados carregados primeiro               |  |
|  | - Menos eficiente para grandes volumes             |  |
|  |                                                    |  |
|  | var pessoas = _context.Pessoas.ToList()            |  |
|  |     .Where(p => p.Idade > 18);  // Filtra em memoria|  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Deferred vs Immediate Execution

```csharp
// DEFERRED (Diferido) - Query ainda nao executada
var query = _context.Pessoas.Where(p => p.Ativo);
// Nenhum SQL foi executado ainda!

// IMMEDIATE (Imediato) - Query executada agora
var lista = await query.ToListAsync();  // SQL executado!
var primeiro = await query.FirstAsync(); // SQL executado!
int count = await query.CountAsync();    // SQL executado!
```

```
EXECUCAO DIFERIDA vs IMEDIATA
+----------------------------------------------------------+
|                                                          |
|  var query = context.Pessoas.Where(p => p.Ativo);        |
|  // Nenhum SQL executado - so define a query             |
|                                                          |
|  +----------------------------------------------------+  |
|  | METODOS QUE EXECUTAM (Immediate)                   |  |
|  |                                                    |  |
|  | ToList(), ToArray()     - Retorna colecao          |  |
|  | First(), Single()       - Retorna um elemento      |  |
|  | Count(), Sum(), Max()   - Retorna valor            |  |
|  | Any(), All()            - Retorna bool             |  |
|  +----------------------------------------------------+  |
|                                                          |
|  +----------------------------------------------------+  |
|  | METODOS QUE NAO EXECUTAM (Deferred)                |  |
|  |                                                    |  |
|  | Where(), Select()       - Filtra/Projeta           |  |
|  | OrderBy(), Skip()       - Ordena/Pagina            |  |
|  | Include()               - Inclui relacoes          |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

## 8. Relacoes entre Entidades

### Um para Muitos (1:N)

```csharp
// Uma Pessoa tem muitos Pedidos
public class Pessoa
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    // Navegacao - colecao de pedidos
    public ICollection<Pedido> Pedidos { get; set; }
}

public class Pedido
{
    public int Id { get; set; }
    public decimal Total { get; set; }
    
    // Chave estrangeira
    public int PessoaId { get; set; }
    
    // Navegacao - referencia a pessoa
    public Pessoa Pessoa { get; set; }
}
```

```
DIAGRAMA: UM PARA MUITOS
+----------------------------------------------------------+
|                                                          |
|  +------------+           +------------+                 |
|  |   Pessoa   |           |   Pedido   |                 |
|  +------------+           +------------+                 |
|  | Id (PK)    |<----------| PessoaId(FK)|                |
|  | Nome       |     1:N   | Id (PK)    |                 |
|  +------------+           | Total      |                 |
|                           +------------+                 |
|                                                          |
+----------------------------------------------------------+
```

### Muitos para Muitos (N:N)

```csharp
// Produto pode ter muitas Tags
// Tag pode estar em muitos Produtos
public class Produto
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    public ICollection<Tag> Tags { get; set; }
}

public class Tag
{
    public int Id { get; set; }
    public string Nome { get; set; }
    
    public ICollection<Produto> Produtos { get; set; }
}

// No DbContext (EF Core 5+ cria tabela automaticamente)
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Produto>()
        .HasMany(p => p.Tags)
        .WithMany(t => t.Produtos);
}
```

---

## Resumo

```
+------------------------------------------------------------------+
|                RESUMO - ENTITY FRAMEWORK                          |
+------------------------------------------------------------------+
|                                                                  |
|  EF = ORM que mapeia objetos C# para tabelas SQL                 |
|                                                                  |
|  ABORDAGENS:                                                     |
|  - Code First: Classes --> BD                                    |
|  - Database First: BD --> Classes                                |
|                                                                  |
|  COMPONENTES:                                                    |
|  - DbContext: Ponte entre codigo e BD                            |
|  - DbSet<T>: Representa uma tabela                               |
|  - Migracoes: Versionamento da BD                                |
|                                                                  |
|  LINQ:                                                           |
|  - Where, Select, OrderBy, Include                               |
|  - First, Single, Any, Count                                     |
|  - ToList executa a query                                        |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [09_Seguranca_Autenticacao.md](./09_Seguranca_Autenticacao.md)
