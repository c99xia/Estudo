# Arquiteturas para Desenvolvimento Web

## 1. Arquitetura N-Tier (Camadas)

### O que e?

A **arquitetura em camadas** divide a aplicacao em partes independentes, cada uma com uma responsabilidade especifica.

### As 3 Camadas Principais

```
+------------------------------------------------------------------+
|                    ARQUITETURA 3-TIER                             |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------------------------------------------+  |
|  |              PRESENTATION LAYER (UI)                       |  |
|  |                                                            |  |
|  |  - Interface do utilizador                                 |  |
|  |  - Formularios, paginas, componentes                       |  |
|  |  - Validacao de entrada (frontend)                         |  |
|  |  - Exibe dados ao utilizador                               |  |
|  |                                                            |  |
|  |  Tecnologias: Blazor, Razor Pages, MVC Views               |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  +------------------------------------------------------------+  |
|  |              BUSINESS LOGIC LAYER (BLL)                    |  |
|  |                                                            |  |
|  |  - Regras de negocio                                       |  |
|  |  - Validacoes complexas                                    |  |
|  |  - Calculos e processamento                                |  |
|  |  - Orquestracao de operacoes                               |  |
|  |                                                            |  |
|  |  Tecnologias: Services, Domain Models                      |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  +------------------------------------------------------------+  |
|  |              DATA ACCESS LAYER (DAL)                       |  |
|  |                                                            |  |
|  |  - Acesso a base de dados                                  |  |
|  |  - Operacoes CRUD                                          |  |
|  |  - Queries e comandos                                      |  |
|  |  - Mapeamento objeto-relacional                            |  |
|  |                                                            |  |
|  |  Tecnologias: Entity Framework, Repositories               |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  +------------------------------------------------------------+  |
|  |                    BASE DE DADOS                           |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Exemplo Pratico

```
ESTRUTURA DE PROJETO N-TIER
+----------------------------------------------------------+
|                                                          |
|  MinhaSolucao/                                           |
|  |                                                       |
|  |-- MinhaApp.Web/              (Presentation Layer)     |
|  |   |-- Pages/                                          |
|  |   |-- Components/                                     |
|  |   |-- wwwroot/                                        |
|  |   |-- Program.cs                                      |
|  |                                                       |
|  |-- MinhaApp.Business/         (Business Logic Layer)   |
|  |   |-- Services/                                       |
|  |   |   |-- IPessoaService.cs                          |
|  |   |   |-- PessoaService.cs                           |
|  |   |-- Validators/                                     |
|  |                                                       |
|  |-- MinhaApp.Data/             (Data Access Layer)      |
|  |   |-- Repositories/                                   |
|  |   |   |-- IPessoaRepository.cs                       |
|  |   |   |-- PessoaRepository.cs                        |
|  |   |-- AppDbContext.cs                                |
|  |                                                       |
|  |-- MinhaApp.Domain/           (Modelos partilhados)    |
|      |-- Entities/                                       |
|      |   |-- Pessoa.cs                                  |
|      |-- DTOs/                                          |
|                                                          |
+----------------------------------------------------------+
```

### Codigo Exemplo

```csharp
// DOMAIN LAYER - Entidade
public class Pessoa
{
    public int Id { get; set; }
    public string Nome { get; set; }
    public string Email { get; set; }
    public DateTime DataNascimento { get; set; }
}

// DATA ACCESS LAYER - Repository
public interface IPessoaRepository
{
    Task<Pessoa?> ObterPorIdAsync(int id);
    Task<IEnumerable<Pessoa>> ObterTodosAsync();
    Task AdicionarAsync(Pessoa pessoa);
    Task AtualizarAsync(Pessoa pessoa);
    Task RemoverAsync(int id);
}

public class PessoaRepository : IPessoaRepository
{
    private readonly AppDbContext _context;
    
    public PessoaRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<Pessoa?> ObterPorIdAsync(int id)
    {
        return await _context.Pessoas.FindAsync(id);
    }
    
    public async Task<IEnumerable<Pessoa>> ObterTodosAsync()
    {
        return await _context.Pessoas.ToListAsync();
    }
    
    // ... outros metodos
}

// BUSINESS LOGIC LAYER - Service
public interface IPessoaService
{
    Task<Pessoa?> ObterPessoaAsync(int id);
    Task<bool> CriarPessoaAsync(Pessoa pessoa);
}

public class PessoaService : IPessoaService
{
    private readonly IPessoaRepository _repository;
    
    public PessoaService(IPessoaRepository repository)
    {
        _repository = repository;
    }
    
    public async Task<Pessoa?> ObterPessoaAsync(int id)
    {
        return await _repository.ObterPorIdAsync(id);
    }
    
    public async Task<bool> CriarPessoaAsync(Pessoa pessoa)
    {
        // Regras de negocio
        if (string.IsNullOrEmpty(pessoa.Nome))
            return false;
            
        if (pessoa.DataNascimento > DateTime.Now)
            return false;
        
        await _repository.AdicionarAsync(pessoa);
        return true;
    }
}

// PRESENTATION LAYER - Componente Blazor
@page "/pessoas"
@inject IPessoaService PessoaService

<h1>Lista de Pessoas</h1>

@if (pessoas == null)
{
    <p>A carregar...</p>
}
else
{
    <ul>
        @foreach (var pessoa in pessoas)
        {
            <li>@pessoa.Nome - @pessoa.Email</li>
        }
    </ul>
}

@code {
    private IEnumerable<Pessoa>? pessoas;
    
    protected override async Task OnInitializedAsync()
    {
        pessoas = await PessoaService.ObterTodosAsync();
    }
}
```

### Vantagens

```
+----------------------------------------------------------+
|              VANTAGENS N-TIER                             |
+----------------------------------------------------------+
|                                                          |
|  [+] SEPARACAO DE RESPONSABILIDADES                      |
|      Cada camada tem uma funcao especifica               |
|                                                          |
|  [+] MANUTENCAO FACILITADA                               |
|      Alteracoes numa camada nao afetam outras            |
|                                                          |
|  [+] TESTABILIDADE                                       |
|      Cada camada pode ser testada isoladamente           |
|                                                          |
|  [+] REUTILIZACAO                                        |
|      Camadas podem ser reutilizadas em projetos          |
|                                                          |
|  [+] ESCALABILIDADE                                      |
|      Camadas podem escalar independentemente             |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. Clean Architecture

### O que e?

**Clean Architecture** e um padrao que organiza o codigo em camadas concentricas, onde as dependencias apontam sempre para dentro.

### Diagrama

```
+------------------------------------------------------------------+
|                     CLEAN ARCHITECTURE                            |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------------------------------------------+  |
|  |                      FRAMEWORKS & DRIVERS                  |  |
|  |    (UI, Base de Dados, Web, Dispositivos externos)         |  |
|  |  +------------------------------------------------------+  |  |
|  |  |                    INTERFACE ADAPTERS                |  |  |
|  |  |      (Controllers, Gateways, Presenters)            |  |  |
|  |  |  +------------------------------------------------+  |  |  |
|  |  |  |                 USE CASES                      |  |  |  |
|  |  |  |        (Application Business Rules)            |  |  |  |
|  |  |  |  +------------------------------------------+  |  |  |  |
|  |  |  |  |                ENTITIES                  |  |  |  |  |
|  |  |  |  |       (Enterprise Business Rules)        |  |  |  |  |
|  |  |  |  |                                          |  |  |  |  |
|  |  |  |  +------------------------------------------+  |  |  |  |
|  |  |  +------------------------------------------------+  |  |  |
|  |  +------------------------------------------------------+  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  REGRA: Dependencias apontam SEMPRE para o CENTRO!               |
|                                                                  |
+------------------------------------------------------------------+
```

### Camadas Explicadas

```
+----------------------------------------------------------+
|                    CAMADAS                                |
+----------------------------------------------------------+
|                                                          |
|  1. ENTITIES (Centro)                                    |
|     - Regras de negocio da empresa                       |
|     - Independente de qualquer tecnologia                |
|     - Nao muda com alteracoes externas                   |
|                                                          |
|  2. USE CASES                                            |
|     - Logica especifica da aplicacao                     |
|     - Orquestra o fluxo de dados                         |
|     - Define interfaces para camadas externas            |
|                                                          |
|  3. INTERFACE ADAPTERS                                   |
|     - Converte dados entre formatos                      |
|     - Controllers, Presenters, Gateways                  |
|     - Implementacoes de interfaces                       |
|                                                          |
|  4. FRAMEWORKS & DRIVERS (Exterior)                      |
|     - Detalhes tecnicos                                  |
|     - UI, Base de dados, Web frameworks                  |
|     - Facilmente substituiveis                           |
|                                                          |
+----------------------------------------------------------+
```

### Estrutura de Projeto

```
MinhaApp/
|
|-- MinhaApp.Domain/              (Entities)
|   |-- Entities/
|   |   |-- Produto.cs
|   |   |-- Pedido.cs
|   |-- ValueObjects/
|   |-- Exceptions/
|
|-- MinhaApp.Application/         (Use Cases)
|   |-- Interfaces/
|   |   |-- IProdutoRepository.cs
|   |   |-- IPedidoService.cs
|   |-- UseCases/
|   |   |-- CriarPedido/
|   |   |   |-- CriarPedidoCommand.cs
|   |   |   |-- CriarPedidoHandler.cs
|   |-- DTOs/
|
|-- MinhaApp.Infrastructure/      (Interface Adapters)
|   |-- Repositories/
|   |   |-- ProdutoRepository.cs
|   |-- Services/
|   |-- Data/
|       |-- AppDbContext.cs
|
|-- MinhaApp.API/                 (Frameworks & Drivers)
|   |-- Controllers/
|   |-- Program.cs
```

### Principio da Inversao de Dependencia

```
+----------------------------------------------------------+
|           INVERSAO DE DEPENDENCIA                         |
+----------------------------------------------------------+
|                                                          |
|  ERRADO (Dependencia direta):                            |
|                                                          |
|  +-------------+        +------------------+             |
|  | UseCase     |------->| SqlRepository    |             |
|  +-------------+        +------------------+             |
|                                                          |
|  O UseCase depende de uma implementacao concreta!        |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  CORRETO (Inversao):                                     |
|                                                          |
|  +-------------+        +------------------+             |
|  | UseCase     |------->| IRepository      |  (interface)|
|  +-------------+        +--------+---------+             |
|                                  ^                       |
|                                  |                       |
|                         +--------+---------+             |
|                         | SqlRepository    | (implementa)|
|                         +------------------+             |
|                                                          |
|  O UseCase depende de uma ABSTRACAO!                     |
|  A implementacao pode ser trocada facilmente.            |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Microservicos e Micro-Frontends

### O que sao Microservicos?

Dividem uma aplicacao monolitica em servicos pequenos e independentes.

```
+------------------------------------------------------------------+
|                       MONOLITO vs MICROSERVICOS                   |
+------------------------------------------------------------------+
|                                                                  |
|  MONOLITO:                                                       |
|  +------------------------------------------------------------+  |
|  |                    APLICACAO UNICA                         |  |
|  |  +----------+  +----------+  +----------+  +----------+    |  |
|  |  | Usuarios |  | Produtos |  | Pedidos  |  | Pagamentos|   |  |
|  |  +----------+  +----------+  +----------+  +----------+    |  |
|  |                    BASE DE DADOS UNICA                     |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  MICROSERVICOS:                                                  |
|  +------------+  +------------+  +------------+  +------------+  |
|  |  Servico   |  |  Servico   |  |  Servico   |  |  Servico   |  |
|  |  Usuarios  |  |  Produtos  |  |  Pedidos   |  | Pagamentos |  |
|  +-----+------+  +-----+------+  +-----+------+  +-----+------+  |
|        |               |               |               |         |
|        v               v               v               v         |
|  +-----+------+  +-----+------+  +-----+------+  +-----+------+  |
|  |    BD      |  |    BD      |  |    BD      |  |    BD      |  |
|  +------------+  +------------+  +------------+  +------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Comunicacao entre Microservicos

```
+----------------------------------------------------------+
|                    COMUNICACAO                            |
+----------------------------------------------------------+
|                                                          |
|  1. SINCRONA (HTTP/REST)                                 |
|                                                          |
|  +----------+    HTTP     +----------+                   |
|  | Servico A|------------>| Servico B|                   |
|  +----------+    Request  +----------+                   |
|       ^          Response      |                         |
|       +------------------------+                         |
|                                                          |
|  2. ASSINCRONA (Message Queue)                           |
|                                                          |
|  +----------+           +----------+           +-------+ |
|  | Servico A|--Publica->|  Queue   |--Consome->|Serv. B| |
|  +----------+           +----------+           +-------+ |
|                                                          |
|  Tecnologias: RabbitMQ, Azure Service Bus, Kafka         |
|                                                          |
+----------------------------------------------------------+
```

### Micro-Frontends

O mesmo conceito aplicado ao frontend!

```
+------------------------------------------------------------------+
|                      MICRO-FRONTENDS                              |
+------------------------------------------------------------------+
|                                                                  |
|                    +------------------------+                    |
|                    |    SHELL/CONTAINER     |                    |
|                    +------------------------+                    |
|                              |                                   |
|         +-------------------+|+-------------------+              |
|         |                    |                    |              |
|         v                    v                    v              |
|  +-------------+     +-------------+     +-------------+         |
|  | MF Produtos |     | MF Carrinho |     | MF Checkout |         |
|  |  (React)    |     |  (Vue)      |     |  (Blazor)   |         |
|  +-------------+     +-------------+     +-------------+         |
|         |                    |                    |              |
|         v                    v                    v              |
|  +-------------+     +-------------+     +-------------+         |
|  |   API       |     |   API       |     |   API       |         |
|  |  Produtos   |     |  Carrinho   |     |  Pagamentos |         |
|  +-------------+     +-------------+     +-------------+         |
|                                                                  |
+------------------------------------------------------------------+
```

### Vantagens

```
+----------------------------------------------------------+
|              VANTAGENS MICROSERVICOS                      |
+----------------------------------------------------------+
|                                                          |
|  [+] ESCALABILIDADE INDEPENDENTE                         |
|      Cada servico escala conforme necessidade            |
|                                                          |
|  [+] AUTONOMIA DE EQUIPAS                                |
|      Equipas trabalham independentemente                 |
|                                                          |
|  [+] TECNOLOGIAS DIFERENTES                              |
|      Cada servico pode usar stack diferente              |
|                                                          |
|  [+] DEPLOY INDEPENDENTE                                 |
|      Atualizar um servico sem afetar outros              |
|                                                          |
|  [+] RESILIENCIA                                         |
|      Falha num servico nao derruba tudo                  |
|                                                          |
+----------------------------------------------------------+
```

### Desvantagens

```
+----------------------------------------------------------+
|              DESVANTAGENS MICROSERVICOS                   |
+----------------------------------------------------------+
|                                                          |
|  [-] COMPLEXIDADE                                        |
|      Mais servicos = mais para gerir                     |
|                                                          |
|  [-] COMUNICACAO                                         |
|      Latencia de rede, falhas de comunicacao             |
|                                                          |
|  [-] CONSISTENCIA DE DADOS                               |
|      Transacoes distribuidas sao dificeis                |
|                                                          |
|  [-] DEBUGGING                                           |
|      Mais dificil rastrear problemas                     |
|                                                          |
|  [-] OVERHEAD OPERACIONAL                                |
|      Mais deploys, mais monitorizacao                    |
|                                                          |
+----------------------------------------------------------+
```

---

## 4. Quando Usar Cada Arquitetura?

```
+------------------------------------------------------------------+
|               GUIA DE DECISAO                                     |
+------------------------------------------------------------------+
|                                                                  |
|  PROJETO PEQUENO/SIMPLES?                                        |
|  +-----------------------------+                                 |
|  | --> Monolito simples        |                                 |
|  |     ou N-Tier basico        |                                 |
|  +-----------------------------+                                 |
|                                                                  |
|  PROJETO MEDIO COM REGRAS DE NEGOCIO COMPLEXAS?                  |
|  +-----------------------------+                                 |
|  | --> Clean Architecture      |                                 |
|  |     N-Tier bem estruturado  |                                 |
|  +-----------------------------+                                 |
|                                                                  |
|  PROJETO GRANDE COM EQUIPAS MULTIPLAS?                           |
|  +-----------------------------+                                 |
|  | --> Microservicos           |                                 |
|  |     + Micro-frontends       |                                 |
|  +-----------------------------+                                 |
|                                                                  |
|  REGRA: Comecar simples, evoluir conforme necessidade!           |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [06_APIs_REST.md](./06_APIs_REST.md)
