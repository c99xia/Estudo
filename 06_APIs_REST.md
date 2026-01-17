# APIs e REST

## 1. O que e uma API?

### Definicao

**API** (Application Programming Interface) e um conjunto de regras que permite que aplicacoes comuniquem entre si.

```
+----------------------------------------------------------+
|                    API - CONCEITO                         |
+----------------------------------------------------------+
|                                                          |
|  Analogia: RESTAURANTE                                   |
|                                                          |
|  +----------+         +----------+         +----------+  |
|  | Cliente  |         |  Garcom  |         | Cozinha  |  |
|  | (Tu)     |<------->|  (API)   |<------->| (Servidor)|  |
|  +----------+         +----------+         +----------+  |
|                                                          |
|  1. Tu fazes o pedido ao garcom                          |
|  2. O garcom leva o pedido a cozinha                     |
|  3. A cozinha prepara                                    |
|  4. O garcom traz a comida                               |
|                                                          |
|  Tu nao precisas de saber COMO a cozinha funciona!       |
|  So precisas de saber COMO pedir (a interface).          |
|                                                          |
+----------------------------------------------------------+
```

### APIs na Pratica

```
+----------------------------------------------------------+
|                 EXEMPLOS DE USO DE APIs                   |
+----------------------------------------------------------+
|                                                          |
|  +----------------+     API      +----------------+      |
|  |   App Mobile   |<------------>| Backend Server |      |
|  +----------------+              +----------------+      |
|                                                          |
|  +----------------+     API      +----------------+      |
|  |    Website     |<------------>| Servico Pagamentos|   |
|  +----------------+              +----------------+      |
|                                                          |
|  +----------------+     API      +----------------+      |
|  |  Tua Aplicacao |<------------>| Google Maps    |      |
|  +----------------+              +----------------+      |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. REST (Representational State Transfer)

### O que e REST?

**REST** e um estilo arquitetural para criar APIs web. APIs que seguem REST chamam-se **RESTful APIs**.

### Principios REST

```
+----------------------------------------------------------+
|                 PRINCIPIOS REST                           |
+----------------------------------------------------------+
|                                                          |
|  1. CLIENTE-SERVIDOR                                     |
|     Cliente e servidor sao independentes                 |
|                                                          |
|  2. STATELESS (Sem estado)                               |
|     Cada pedido contem toda a informacao necessaria      |
|     O servidor nao guarda estado do cliente              |
|                                                          |
|  3. CACHEAVEL                                            |
|     Respostas podem ser guardadas em cache               |
|                                                          |
|  4. INTERFACE UNIFORME                                   |
|     URLs consistentes, metodos HTTP padrao               |
|                                                          |
|  5. SISTEMA EM CAMADAS                                   |
|     Cliente nao sabe se fala com servidor final          |
|                                                          |
|  6. CODIGO SOB DEMANDA (opcional)                        |
|     Servidor pode enviar codigo executavel               |
|                                                          |
+----------------------------------------------------------+
```

### Recursos e URLs

Em REST, tudo e um **recurso**, identificado por uma **URL**.

```
+----------------------------------------------------------+
|                 RECURSOS E URLs                           |
+----------------------------------------------------------+
|                                                          |
|  RECURSO: Pessoa                                         |
|  URL Base: /api/pessoas                                  |
|                                                          |
|  +------------------------------------+                  |
|  | Operacao       | URL              |                  |
|  +------------------------------------+                  |
|  | Listar todos   | GET /api/pessoas |                  |
|  | Obter um       | GET /api/pessoas/1|                  |
|  | Criar          | POST /api/pessoas|                  |
|  | Atualizar      | PUT /api/pessoas/1|                  |
|  | Remover        | DELETE /api/pessoas/1|               |
|  +------------------------------------+                  |
|                                                          |
|  RECURSOS ANINHADOS:                                     |
|  GET /api/pessoas/1/pedidos          (pedidos da pessoa 1)|
|  GET /api/pessoas/1/pedidos/5        (pedido 5 da pessoa 1)|
|                                                          |
+----------------------------------------------------------+
```

### Metodos HTTP

```
+------------------------------------------------------------------+
|                      METODOS HTTP                                 |
+------------------------------------------------------------------+
|                                                                  |
|  +----------+--------------------------------------------------+ |
|  | METODO   | DESCRICAO                       | IDEMPOTENTE    | |
|  +----------+--------------------------------------------------+ |
|  | GET      | Obter recurso(s)                | Sim            | |
|  |          | Nao altera dados                |                | |
|  +----------+--------------------------------------------------+ |
|  | POST     | Criar novo recurso              | Nao            | |
|  |          | Dados no corpo do pedido        |                | |
|  +----------+--------------------------------------------------+ |
|  | PUT      | Atualizar recurso completo      | Sim            | |
|  |          | Substitui totalmente            |                | |
|  +----------+--------------------------------------------------+ |
|  | PATCH    | Atualizar parcialmente          | Nao            | |
|  |          | Apenas campos especificos       |                | |
|  +----------+--------------------------------------------------+ |
|  | DELETE   | Remover recurso                 | Sim            | |
|  +----------+--------------------------------------------------+ |
|                                                                  |
|  IDEMPOTENTE = Multiplas chamadas iguais produzem mesmo resultado|
|                                                                  |
+------------------------------------------------------------------+
```

### Codigos de Estado HTTP

```
+----------------------------------------------------------+
|                 CODIGOS HTTP                              |
+----------------------------------------------------------+
|                                                          |
|  2xx - SUCESSO                                           |
|  +----------------------------------------------------+  |
|  | 200 OK          | Pedido bem sucedido              |  |
|  | 201 Created     | Recurso criado                   |  |
|  | 204 No Content  | Sucesso sem conteudo (DELETE)   |  |
|  +----------------------------------------------------+  |
|                                                          |
|  4xx - ERRO DO CLIENTE                                   |
|  +----------------------------------------------------+  |
|  | 400 Bad Request | Pedido mal formado               |  |
|  | 401 Unauthorized| Nao autenticado                  |  |
|  | 403 Forbidden   | Nao autorizado                   |  |
|  | 404 Not Found   | Recurso nao encontrado           |  |
|  | 409 Conflict    | Conflito (ex: duplicado)        |  |
|  +----------------------------------------------------+  |
|                                                          |
|  5xx - ERRO DO SERVIDOR                                  |
|  +----------------------------------------------------+  |
|  | 500 Internal    | Erro interno do servidor         |  |
|  | 503 Unavailable | Servico indisponivel             |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Criar uma API em ASP.NET Core

### Controller API

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]  // api/pessoas
public class PessoasController : ControllerBase
{
    private readonly IPessoaService _pessoaService;
    
    public PessoasController(IPessoaService pessoaService)
    {
        _pessoaService = pessoaService;
    }
    
    // GET: api/pessoas
    [HttpGet]
    public async Task<ActionResult<IEnumerable<Pessoa>>> ObterTodos()
    {
        var pessoas = await _pessoaService.ObterTodosAsync();
        return Ok(pessoas);
    }
    
    // GET: api/pessoas/5
    [HttpGet("{id}")]
    public async Task<ActionResult<Pessoa>> ObterPorId(int id)
    {
        var pessoa = await _pessoaService.ObterPorIdAsync(id);
        
        if (pessoa == null)
            return NotFound();
            
        return Ok(pessoa);
    }
    
    // POST: api/pessoas
    [HttpPost]
    public async Task<ActionResult<Pessoa>> Criar(PessoaDto pessoaDto)
    {
        var pessoa = await _pessoaService.CriarAsync(pessoaDto);
        
        // Retorna 201 Created com localizacao do novo recurso
        return CreatedAtAction(
            nameof(ObterPorId), 
            new { id = pessoa.Id }, 
            pessoa);
    }
    
    // PUT: api/pessoas/5
    [HttpPut("{id}")]
    public async Task<IActionResult> Atualizar(int id, PessoaDto pessoaDto)
    {
        if (!await _pessoaService.ExisteAsync(id))
            return NotFound();
            
        await _pessoaService.AtualizarAsync(id, pessoaDto);
        return NoContent();
    }
    
    // DELETE: api/pessoas/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> Remover(int id)
    {
        if (!await _pessoaService.ExisteAsync(id))
            return NotFound();
            
        await _pessoaService.RemoverAsync(id);
        return NoContent();
    }
}
```

### Configuracao no Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// Adicionar servicos de controllers
builder.Services.AddControllers();

// Adicionar documentacao Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Registar servicos
builder.Services.AddScoped<IPessoaService, PessoaService>();

var app = builder.Build();

// Configurar Swagger (so em desenvolvimento)
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## 4. Minimal APIs (.NET 6+)

### O que sao?

**Minimal APIs** sao uma forma mais simples de criar APIs, sem controllers.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Registar servicos
builder.Services.AddScoped<IPessoaService, PessoaService>();

var app = builder.Build();

// Definir endpoints diretamente
app.MapGet("/api/pessoas", async (IPessoaService service) =>
{
    var pessoas = await service.ObterTodosAsync();
    return Results.Ok(pessoas);
});

app.MapGet("/api/pessoas/{id}", async (int id, IPessoaService service) =>
{
    var pessoa = await service.ObterPorIdAsync(id);
    return pessoa is null 
        ? Results.NotFound() 
        : Results.Ok(pessoa);
});

app.MapPost("/api/pessoas", async (PessoaDto dto, IPessoaService service) =>
{
    var pessoa = await service.CriarAsync(dto);
    return Results.Created($"/api/pessoas/{pessoa.Id}", pessoa);
});

app.MapPut("/api/pessoas/{id}", async (int id, PessoaDto dto, IPessoaService service) =>
{
    if (!await service.ExisteAsync(id))
        return Results.NotFound();
        
    await service.AtualizarAsync(id, dto);
    return Results.NoContent();
});

app.MapDelete("/api/pessoas/{id}", async (int id, IPessoaService service) =>
{
    if (!await service.ExisteAsync(id))
        return Results.NotFound();
        
    await service.RemoverAsync(id);
    return Results.NoContent();
});

app.Run();
```

### Controllers vs Minimal APIs

```
+----------------------------------------------------------+
|           CONTROLLERS vs MINIMAL APIs                     |
+----------------------------------------------------------+
|                                                          |
|  CONTROLLERS                 | MINIMAL APIs              |
|  ----------------------------|---------------------------|
|  Mais estruturado            | Mais simples              |
|  Melhor para APIs grandes    | Melhor para APIs pequenas |
|  Filtros e atributos         | Menos ceremonia           |
|  Separacao clara             | Tudo num ficheiro         |
|  Convencoes MVC              | Flexivel                  |
|                                                          |
+----------------------------------------------------------+
```

---

## 5. Tipos de APIs

### Comparacao

```
+------------------------------------------------------------------+
|                      TIPOS DE APIs                                |
+------------------------------------------------------------------+
|                                                                  |
|  REST                                                            |
|  +------------------------------------------------------------+  |
|  | - Usa HTTP e JSON/XML                                      |  |
|  | - Recursos identificados por URLs                          |  |
|  | - Sem estado                                               |  |
|  | - Simples e amplamente usado                               |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  SOAP                                                            |
|  +------------------------------------------------------------+  |
|  | - Protocolo baseado em XML                                 |  |
|  | - Mais complexo e verboso                                  |  |
|  | - Suporta transacoes e seguranca avancada                  |  |
|  | - Usado em sistemas empresariais legacy                    |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  GraphQL                                                         |
|  +------------------------------------------------------------+  |
|  | - Linguagem de query para APIs                             |  |
|  | - Cliente pede exatamente o que precisa                    |  |
|  | - Um unico endpoint                                        |  |
|  | - Evita over-fetching e under-fetching                     |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  gRPC                                                            |
|  +------------------------------------------------------------+  |
|  | - Alto desempenho (Protocol Buffers)                       |  |
|  | - Streaming bidirecional                                   |  |
|  | - Ideal para microservicos                                 |  |
|  | - Contratos fortemente tipados                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### REST vs GraphQL

```
+----------------------------------------------------------+
|                  REST vs GraphQL                          |
+----------------------------------------------------------+
|                                                          |
|  REST - Multiplos endpoints                              |
|                                                          |
|  GET /api/utilizador/1                                   |
|  --> { id, nome, email, ... 20 campos }                  |
|                                                          |
|  GET /api/utilizador/1/pedidos                           |
|  --> [ { pedido1 }, { pedido2 } ]                        |
|                                                          |
|  2 pedidos, dados extra que nao precisas!                |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  GraphQL - Um endpoint, pedes so o que precisas          |
|                                                          |
|  POST /graphql                                           |
|  {                                                       |
|    utilizador(id: 1) {                                   |
|      nome                                                |
|      pedidos {                                           |
|        id                                                |
|        total                                             |
|      }                                                   |
|    }                                                     |
|  }                                                       |
|                                                          |
|  1 pedido, apenas os dados necessarios!                  |
|                                                          |
+----------------------------------------------------------+
```

---

## 6. Principios de Design de API

### Boas Praticas

```
+----------------------------------------------------------+
|              PRINCIPIOS DE DESIGN                         |
+----------------------------------------------------------+
|                                                          |
|  1. CONSISTENCIA                                         |
|     - Nomenclatura consistente                           |
|     - Estrutura previsivel                               |
|                                                          |
|     BOM:  /api/utilizadores, /api/produtos               |
|     MAU:  /api/getUsers, /api/produto_lista              |
|                                                          |
|  2. USAR SUBSTANTIVOS, NAO VERBOS                        |
|                                                          |
|     BOM:  GET /api/utilizadores                          |
|     MAU:  GET /api/obterUtilizadores                     |
|                                                          |
|  3. PLURAIS PARA COLECOES                                |
|                                                          |
|     BOM:  /api/produtos                                  |
|     MAU:  /api/produto                                   |
|                                                          |
|  4. VERSIONAMENTO                                        |
|                                                          |
|     /api/v1/utilizadores                                 |
|     /api/v2/utilizadores                                 |
|                                                          |
|  5. FILTROS E PAGINACAO                                  |
|                                                          |
|     /api/produtos?categoria=eletronico&pagina=2&limite=10|
|                                                          |
+----------------------------------------------------------+
```

### Versionamento

```
+----------------------------------------------------------+
|                   VERSIONAMENTO                           |
+----------------------------------------------------------+
|                                                          |
|  1. URL                                                  |
|     /api/v1/produtos                                     |
|     /api/v2/produtos                                     |
|                                                          |
|  2. HEADER                                               |
|     Header: Api-Version: 2                               |
|     Header: Accept: application/vnd.api.v2+json          |
|                                                          |
|  3. QUERY STRING                                         |
|     /api/produtos?version=2                              |
|                                                          |
|  Mais comum: URL (mais explicito)                        |
|                                                          |
+----------------------------------------------------------+
```

---

## 7. Tratamento de Erros

### Respostas de Erro Padronizadas

```csharp
// Modelo de erro
public class ApiError
{
    public int StatusCode { get; set; }
    public string Message { get; set; }
    public string[] Details { get; set; }
}

// Middleware de tratamento de erros
public class ErrorHandlingMiddleware
{
    private readonly RequestDelegate _next;
    
    public ErrorHandlingMiddleware(RequestDelegate next)
    {
        _next = next;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }
    
    private static Task HandleExceptionAsync(HttpContext context, Exception ex)
    {
        var error = new ApiError
        {
            StatusCode = 500,
            Message = "Ocorreu um erro interno"
        };
        
        if (ex is NotFoundException)
        {
            error.StatusCode = 404;
            error.Message = ex.Message;
        }
        else if (ex is ValidationException validationEx)
        {
            error.StatusCode = 400;
            error.Message = "Dados invalidos";
            error.Details = validationEx.Errors;
        }
        
        context.Response.ContentType = "application/json";
        context.Response.StatusCode = error.StatusCode;
        
        return context.Response.WriteAsJsonAsync(error);
    }
}

// Registar no Program.cs
app.UseMiddleware<ErrorHandlingMiddleware>();
```

---

## Resumo

```
+------------------------------------------------------------------+
|                       RESUMO APIs                                 |
+------------------------------------------------------------------+
|                                                                  |
|  API = Interface para comunicacao entre aplicacoes               |
|                                                                  |
|  REST = Estilo arquitetural mais comum                           |
|  - Recursos identificados por URLs                               |
|  - Metodos HTTP: GET, POST, PUT, DELETE                          |
|  - Sem estado (stateless)                                        |
|                                                                  |
|  CODIGOS HTTP                                                    |
|  - 2xx = Sucesso                                                 |
|  - 4xx = Erro do cliente                                         |
|  - 5xx = Erro do servidor                                        |
|                                                                  |
|  ASP.NET CORE                                                    |
|  - Controllers (estruturado)                                     |
|  - Minimal APIs (simples)                                        |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [07_Injecao_Dependencias.md](./07_Injecao_Dependencias.md)
