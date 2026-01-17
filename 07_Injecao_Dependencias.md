# Injecao de Dependencias

## 1. O que e Injecao de Dependencias?

### Conceito

**Injecao de Dependencias (DI)** e uma tecnica onde um objeto recebe as suas dependencias de fora, em vez de as criar internamente.

### Analogia

```
+----------------------------------------------------------+
|              ANALOGIA: RESTAURANTE                        |
+----------------------------------------------------------+
|                                                          |
|  SEM INJECAO DE DEPENDENCIAS:                            |
|  +----------------------------------------------------+  |
|  | O cozinheiro tem de:                               |  |
|  | - Ir buscar ingredientes ao mercado                |  |
|  | - Preparar os ingredientes                         |  |
|  | - Cozinhar                                         |  |
|  | - Lavar a louca                                    |  |
|  | PROBLEMA: Faz tudo, dificil testar/substituir!     |  |
|  +----------------------------------------------------+  |
|                                                          |
|  COM INJECAO DE DEPENDENCIAS:                            |
|  +----------------------------------------------------+  |
|  | - Fornecedor ENTREGA ingredientes                  |  |
|  | - Ajudante PREPARA ingredientes                    |  |
|  | - Cozinheiro so COZINHA                            |  |
|  | - Alguem LAVA a louca                              |  |
|  | VANTAGEM: Cada um faz a sua parte!                 |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Problema Sem DI

```csharp
// SEM Injecao de Dependencias
public class PedidoService
{
    private readonly PedidoRepository _repository;
    private readonly EmailService _emailService;
    
    public PedidoService()
    {
        // Cria as dependencias internamente
        _repository = new PedidoRepository(); // Problema!
        _emailService = new EmailService();    // Problema!
    }
    
    public void CriarPedido(Pedido pedido)
    {
        _repository.Guardar(pedido);
        _emailService.EnviarConfirmacao(pedido.Email);
    }
}
```

**Problemas:**
- Acoplamento forte (dificil trocar implementacoes)
- Dificil testar (nao consegues usar mocks)
- Violacao do principio de responsabilidade unica

### Solucao Com DI

```csharp
// COM Injecao de Dependencias
public class PedidoService
{
    private readonly IPedidoRepository _repository;
    private readonly IEmailService _emailService;
    
    // Dependencias sao INJETADAS pelo construtor
    public PedidoService(IPedidoRepository repository, IEmailService emailService)
    {
        _repository = repository;
        _emailService = emailService;
    }
    
    public void CriarPedido(Pedido pedido)
    {
        _repository.Guardar(pedido);
        _emailService.EnviarConfirmacao(pedido.Email);
    }
}
```

```
DIAGRAMA: ANTES vs DEPOIS
+----------------------------------------------------------+
|                                                          |
|  ANTES (Sem DI):                                         |
|                                                          |
|  +----------------+                                      |
|  | PedidoService  |                                      |
|  |                |                                      |
|  |  new Repository()  <-- Cria internamente             |
|  |  new EmailService() <-- Cria internamente            |
|  +----------------+                                      |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  DEPOIS (Com DI):                                        |
|                                                          |
|  +-------------+     Injeta      +--------------+        |
|  | Container   |---------------->| PedidoService|        |
|  | IoC         |                 |              |        |
|  +-------------+                 | IRepository  |        |
|        |                         | IEmailService|        |
|        |                         +--------------+        |
|        |                                                 |
|        +---> Cria e gere as dependencias                 |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. IoC Container (Inversao de Controlo)

### O que e?

O **IoC Container** (ou Container de DI) e responsavel por:
- Criar instancias dos servicos
- Gerir o ciclo de vida dos objetos
- Injetar dependencias onde necessario

### Como Funciona no ASP.NET Core

```csharp
// Program.cs

var builder = WebApplication.CreateBuilder(args);

// REGISTAR servicos no container
builder.Services.AddScoped<IPedidoRepository, PedidoRepository>();
builder.Services.AddScoped<IEmailService, EmailService>();
builder.Services.AddScoped<IPedidoService, PedidoService>();

var app = builder.Build();

// O container trata de criar e injetar as dependencias!
```

```
FLUXO DO IoC CONTAINER
+----------------------------------------------------------+
|                                                          |
|  1. REGISTO (Startup)                                    |
|     builder.Services.AddScoped<IService, Service>();     |
|                                                          |
|  2. PEDIDO (Runtime)                                     |
|     Controller precisa de IService                       |
|                                                          |
|  3. RESOLUCAO (Container)                                |
|     Container cria Service e injeta no Controller        |
|                                                          |
|  +---------------+                                       |
|  |   Container   |                                       |
|  +-------+-------+                                       |
|          |                                               |
|          | 1. Pedido: Preciso de IPedidoService          |
|          v                                               |
|  +---------------+                                       |
|  | IPedidoService|                                       |
|  | precisa de:   |                                       |
|  | - IRepository |                                       |
|  | - IEmailSvc   |                                       |
|  +-------+-------+                                       |
|          |                                               |
|          | 2. Container cria tudo                        |
|          v                                               |
|  +---------------+     +---------------+                 |
|  |  Repository   |     |  EmailService |                 |
|  +-------+-------+     +-------+-------+                 |
|          |                     |                         |
|          +----------+----------+                         |
|                     |                                    |
|                     v                                    |
|          +-------------------+                           |
|          |   PedidoService   |                           |
|          | (com dependencias)|                           |
|          +-------------------+                           |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Tipos de Injecao

### 1. Injecao de Construtor (Mais Comum)

```csharp
public class PedidoService
{
    private readonly IPedidoRepository _repository;
    
    // Dependencia injetada pelo construtor
    public PedidoService(IPedidoRepository repository)
    {
        _repository = repository;
    }
}
```

### 2. Injecao de Propriedade

```csharp
public class PedidoService
{
    // Dependencia injetada por propriedade
    [Inject]
    public IPedidoRepository Repository { get; set; }
}

// Em Blazor:
@inject IPedidoService PedidoService
```

### 3. Injecao de Metodo

```csharp
public class PedidoService
{
    public void ProcessarPedido(Pedido pedido, IEmailService emailService)
    {
        // emailService injetado como parametro
        emailService.Enviar(pedido.Email, "Confirmacao");
    }
}
```

---

## 4. Tempos de Vida (Lifetimes)

### Tres Tipos Principais

```
+------------------------------------------------------------------+
|                    TEMPOS DE VIDA                                 |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------------------------------------------+  |
|  |                     SINGLETON                              |  |
|  +------------------------------------------------------------+  |
|  |  - UMA instancia para toda a aplicacao                     |  |
|  |  - Criado na primeira utilizacao                           |  |
|  |  - Mantido em memoria ate a aplicacao terminar             |  |
|  |  - CUIDADO com estado partilhado!                          |  |
|  |                                                            |  |
|  |  builder.Services.AddSingleton<IService, Service>();       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  +------------------------------------------------------------+  |
|  |                      SCOPED                                |  |
|  +------------------------------------------------------------+  |
|  |  - UMA instancia por PEDIDO HTTP                           |  |
|  |  - Criado quando o pedido comeca                           |  |
|  |  - Descartado quando o pedido termina                      |  |
|  |  - Ideal para DbContext, servicos de negocio               |  |
|  |                                                            |  |
|  |  builder.Services.AddScoped<IService, Service>();          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  +------------------------------------------------------------+  |
|  |                    TRANSIENT                               |  |
|  +------------------------------------------------------------+  |
|  |  - NOVA instancia cada vez que e pedido                    |  |
|  |  - Mais leve em memoria                                    |  |
|  |  - Sem estado partilhado                                   |  |
|  |                                                            |  |
|  |  builder.Services.AddTransient<IService, Service>();       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Diagrama Visual

```
SINGLETON
+----------------------------------------------------------+
|                                                          |
|  Pedido 1 ----+                                          |
|               |                                          |
|  Pedido 2 ----+---> [  MESMA INSTANCIA  ]                |
|               |                                          |
|  Pedido 3 ----+                                          |
|                                                          |
|  Todos os pedidos partilham a MESMA instancia            |
|                                                          |
+----------------------------------------------------------+

SCOPED
+----------------------------------------------------------+
|                                                          |
|  Pedido 1 ---------> [ Instancia A ]                     |
|                                                          |
|  Pedido 2 ---------> [ Instancia B ]                     |
|                                                          |
|  Pedido 3 ---------> [ Instancia C ]                     |
|                                                          |
|  Cada pedido HTTP tem a SUA instancia                    |
|                                                          |
+----------------------------------------------------------+

TRANSIENT
+----------------------------------------------------------+
|                                                          |
|  Pedido 1:                                               |
|    Service1 ---------> [ Instancia A ]                   |
|    Service2 ---------> [ Instancia B ]                   |
|                                                          |
|  Pedido 2:                                               |
|    Service1 ---------> [ Instancia C ]                   |
|    Service2 ---------> [ Instancia D ]                   |
|                                                          |
|  NOVA instancia SEMPRE que pedido                        |
|                                                          |
+----------------------------------------------------------+
```

### Quando Usar Cada Um?

```
+----------------------------------------------------------+
|               QUANDO USAR?                                |
+----------------------------------------------------------+
|                                                          |
|  SINGLETON                                               |
|  +----------------------------------------------------+  |
|  | - Servicos de configuracao                         |  |
|  | - Caches                                           |  |
|  | - Logging                                          |  |
|  | - Servicos HTTP clients (HttpClientFactory)        |  |
|  | - Servicos sem estado mutavel                      |  |
|  +----------------------------------------------------+  |
|                                                          |
|  SCOPED                                                  |
|  +----------------------------------------------------+  |
|  | - DbContext (Entity Framework)                     |  |
|  | - Servicos de negocio                              |  |
|  | - Unit of Work                                     |  |
|  | - Repositorios                                     |  |
|  | - Autenticacao por pedido                          |  |
|  +----------------------------------------------------+  |
|                                                          |
|  TRANSIENT                                               |
|  +----------------------------------------------------+  |
|  | - Servicos leves e sem estado                      |  |
|  | - Operacoes isoladas                               |  |
|  | - Factories                                        |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo Pratico

```csharp
var builder = WebApplication.CreateBuilder(args);

// SINGLETON - Uma instancia para toda a aplicacao
builder.Services.AddSingleton<IConfigService, ConfigService>();
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();

// SCOPED - Uma instancia por pedido HTTP
builder.Services.AddScoped<AppDbContext>();
builder.Services.AddScoped<IPedidoService, PedidoService>();
builder.Services.AddScoped<IProdutoRepository, ProdutoRepository>();

// TRANSIENT - Nova instancia sempre
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddTransient<IGuidGenerator, GuidGenerator>();

var app = builder.Build();
```

---

## 5. Exemplo Completo

### Estrutura do Projeto

```
MeuProjeto/
|-- Interfaces/
|   |-- IProdutoRepository.cs
|   |-- IProdutoService.cs
|-- Services/
|   |-- ProdutoService.cs
|-- Repositories/
|   |-- ProdutoRepository.cs
|-- Models/
|   |-- Produto.cs
|-- Program.cs
```

### Codigo

```csharp
// Interfaces/IProdutoRepository.cs
public interface IProdutoRepository
{
    Task<Produto?> ObterPorIdAsync(int id);
    Task<IEnumerable<Produto>> ObterTodosAsync();
    Task AdicionarAsync(Produto produto);
}

// Interfaces/IProdutoService.cs
public interface IProdutoService
{
    Task<Produto?> ObterProdutoAsync(int id);
    Task<IEnumerable<Produto>> ListarProdutosAsync();
    Task<bool> CriarProdutoAsync(Produto produto);
}

// Repositories/ProdutoRepository.cs
public class ProdutoRepository : IProdutoRepository
{
    private readonly AppDbContext _context;
    
    public ProdutoRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<Produto?> ObterPorIdAsync(int id)
    {
        return await _context.Produtos.FindAsync(id);
    }
    
    public async Task<IEnumerable<Produto>> ObterTodosAsync()
    {
        return await _context.Produtos.ToListAsync();
    }
    
    public async Task AdicionarAsync(Produto produto)
    {
        _context.Produtos.Add(produto);
        await _context.SaveChangesAsync();
    }
}

// Services/ProdutoService.cs
public class ProdutoService : IProdutoService
{
    private readonly IProdutoRepository _repository;
    private readonly ILogger<ProdutoService> _logger;
    
    public ProdutoService(
        IProdutoRepository repository,
        ILogger<ProdutoService> logger)
    {
        _repository = repository;
        _logger = logger;
    }
    
    public async Task<Produto?> ObterProdutoAsync(int id)
    {
        _logger.LogInformation("A obter produto {Id}", id);
        return await _repository.ObterPorIdAsync(id);
    }
    
    public async Task<IEnumerable<Produto>> ListarProdutosAsync()
    {
        return await _repository.ObterTodosAsync();
    }
    
    public async Task<bool> CriarProdutoAsync(Produto produto)
    {
        if (string.IsNullOrEmpty(produto.Nome))
        {
            _logger.LogWarning("Tentativa de criar produto sem nome");
            return false;
        }
        
        await _repository.AdicionarAsync(produto);
        _logger.LogInformation("Produto {Nome} criado", produto.Nome);
        return true;
    }
}

// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Registar DbContext
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

// Registar servicos
builder.Services.AddScoped<IProdutoRepository, ProdutoRepository>();
builder.Services.AddScoped<IProdutoService, ProdutoService>();

builder.Services.AddControllers();

var app = builder.Build();

app.MapControllers();
app.Run();
```

---

## 6. Beneficios da Injecao de Dependencias

```
+----------------------------------------------------------+
|           BENEFICIOS DA DI                                |
+----------------------------------------------------------+
|                                                          |
|  1. TESTABILIDADE                                        |
|  +----------------------------------------------------+  |
|  | Podes substituir dependencias reais por mocks       |  |
|  |                                                    |  |
|  | // Teste unitario                                  |  |
|  | var mockRepo = new Mock<IProdutoRepository>();     |  |
|  | var service = new ProdutoService(mockRepo.Object); |  |
|  +----------------------------------------------------+  |
|                                                          |
|  2. ACOPLAMENTO FRACO                                    |
|  +----------------------------------------------------+  |
|  | Classes dependem de abstracoes, nao implementacoes |  |
|  | Podes trocar SqlRepository por MongoRepository     |  |
|  | sem alterar o codigo que usa                       |  |
|  +----------------------------------------------------+  |
|                                                          |
|  3. CODIGO MAIS LIMPO                                    |
|  +----------------------------------------------------+  |
|  | Cada classe tem uma responsabilidade              |  |
|  | Dependencias sao explicitas no construtor         |  |
|  +----------------------------------------------------+  |
|                                                          |
|  4. FLEXIBILIDADE                                        |
|  +----------------------------------------------------+  |
|  | Facil trocar implementacoes                       |  |
|  | Configuracao centralizada                         |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

## Resumo

```
+------------------------------------------------------------------+
|                RESUMO - INJECAO DE DEPENDENCIAS                   |
+------------------------------------------------------------------+
|                                                                  |
|  DI = Dependencias sao fornecidas de fora                        |
|                                                                  |
|  IoC CONTAINER = Gere criacao e injecao de dependencias          |
|                                                                  |
|  TEMPOS DE VIDA:                                                 |
|  +------------------------------------------------------------+  |
|  | Singleton  | Uma instancia para toda a aplicacao          |  |
|  | Scoped     | Uma instancia por pedido HTTP                |  |
|  | Transient  | Nova instancia sempre que pedido             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  COMO REGISTAR:                                                  |
|  builder.Services.AddSingleton<IInterface, Implementacao>();     |
|  builder.Services.AddScoped<IInterface, Implementacao>();        |
|  builder.Services.AddTransient<IInterface, Implementacao>();     |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [08_Entity_Framework.md](./08_Entity_Framework.md)
