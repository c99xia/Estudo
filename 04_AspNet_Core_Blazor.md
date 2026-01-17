# ASP.NET Core 8 e Blazor

## 1. Introducao ao ASP.NET Core 8

### O que e ASP.NET Core?

**ASP.NET Core** e uma framework da Microsoft para desenvolvimento de aplicacoes web. E uma versao moderna, multiplataforma e de alto desempenho do ASP.NET.

```
+----------------------------------------------------------+
|              ASP.NET CORE - CARACTERISTICAS               |
+----------------------------------------------------------+
|                                                          |
|  [x] Multiplataforma (Windows, Linux, macOS)             |
|  [x] Alto desempenho                                     |
|  [x] Modular (usa apenas o necessario)                   |
|  [x] Open Source                                         |
|  [x] Suporte a multiplos padroes (MVC, Razor, API, etc.) |
|  [x] Injecao de dependencias integrada                   |
|  [x] Configuracao flexivel                               |
|                                                          |
+----------------------------------------------------------+
```

### Novidades do .NET 8

```
+----------------------------------------------------------+
|                  NOVIDADES .NET 8                         |
+----------------------------------------------------------+
|                                                          |
|  1. CONSTRUTORES PRIMARIOS                               |
|     - Simplifica definicao de construtores               |
|                                                          |
|  2. EXPRESSOES DE COLECAO                                |
|     - Nova sintaxe: [1, 2, 3] em vez de new List<>{}     |
|                                                          |
|  3. PARAMETROS LAMBDA PADRAO                             |
|     - (string nome = "default") => ...                   |
|                                                          |
|  4. ALIAS DE QUALQUER TIPO                               |
|     - using Ponto = (int X, int Y);                      |
|                                                          |
|  5. MELHORIAS NO BLAZOR                                  |
|     - Renderizacao do lado do servidor                   |
|     - Streaming rendering                                |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo: Construtor Primario (C# 12)

```csharp
// Antes
public class Pessoa
{
    private string _nome;
    private int _idade;
    
    public Pessoa(string nome, int idade)
    {
        _nome = nome;
        _idade = idade;
    }
    
    public string Nome => _nome;
    public int Idade => _idade;
}

// Agora com Construtor Primario
public class Pessoa(string nome, int idade)
{
    public string Nome => nome;
    public int Idade => idade;
}
```

---

## 2. Estrutura de uma Aplicacao .NET Core 8

### Estrutura de Pastas

```
MinhAplicacao/
|
|-- Program.cs              # Ponto de entrada
|-- appsettings.json        # Configuracoes
|-- appsettings.Development.json
|
|-- wwwroot/                # Ficheiros estaticos
|   |-- css/
|   |-- js/
|   |-- images/
|
|-- Components/             # Componentes Blazor
|   |-- Layout/
|   |   |-- MainLayout.razor
|   |   |-- NavMenu.razor
|   |-- Pages/
|       |-- Home.razor
|       |-- Counter.razor
|
|-- Data/                   # Modelos e DbContext
|   |-- ApplicationDbContext.cs
|   |-- Pessoa.cs
|
|-- Services/               # Servicos da aplicacao
|   |-- IPessoaService.cs
|   |-- PessoaService.cs
|
|-- MinhAplicacao.csproj    # Ficheiro do projeto
```

### Ficheiro Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. CONFIGURAR SERVICOS
// Adicionar servicos ao container de DI
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

builder.Services.AddScoped<IPessoaService, PessoaService>();

// 2. CONSTRUIR A APLICACAO
var app = builder.Build();

// 3. CONFIGURAR O PIPELINE HTTP
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseAntiforgery();

// 4. MAPEAR COMPONENTES BLAZOR
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

// 5. EXECUTAR
app.Run();
```

```
FLUXO DE CONFIGURACAO
+----------------------------------------------------------+
|                                                          |
|  1. CreateBuilder()                                      |
|     +-- Configura host, logging, configuracao            |
|                                                          |
|  2. Services.Add...()                                    |
|     +-- Regista servicos no container DI                 |
|                                                          |
|  3. Build()                                              |
|     +-- Cria a aplicacao                                 |
|                                                          |
|  4. Use...() / Map...()                                  |
|     +-- Configura middlewares e rotas                    |
|                                                          |
|  5. Run()                                                |
|     +-- Inicia o servidor                                |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Blazor

### O que e Blazor?

**Blazor** permite escrever interfaces web interativas usando **C#** em vez de JavaScript!

```
+----------------------------------------------------------+
|                      BLAZOR                               |
+----------------------------------------------------------+
|                                                          |
|  Tradicional:                                            |
|  +------------+    +------------+    +------------+      |
|  |   HTML     | +  |    CSS     | +  | JavaScript |      |
|  +------------+    +------------+    +------------+      |
|                                                          |
|  Com Blazor:                                             |
|  +------------+    +------------+    +------------+      |
|  |   HTML     | +  |    CSS     | +  |    C#      |      |
|  +------------+    +------------+    +------------+      |
|                                                          |
|  Mesmo codigo, mesmo ecosistema, mesma equipa!           |
|                                                          |
+----------------------------------------------------------+
```

### Modelos de Hospedagem

```
+------------------------------------------------------------------+
|               MODELOS DE HOSPEDAGEM BLAZOR                        |
+------------------------------------------------------------------+
|                                                                  |
|  +--------------------+  +--------------------+  +-------------+ |
|  | BLAZOR SERVER      |  | BLAZOR WEBASSEMBLY |  | BLAZOR      | |
|  |                    |  |                    |  | HYBRID      | |
|  +--------------------+  +--------------------+  +-------------+ |
|  |                    |  |                    |  |             | |
|  | Executa no         |  | Executa no         |  | Executa em  | |
|  | SERVIDOR           |  | BROWSER            |  | apps NATIVAS| |
|  |                    |  |                    |  |             | |
|  | Usa SignalR        |  | Usa WebAssembly    |  | Desktop/    | |
|  | (tempo real)       |  |                    |  | Mobile      | |
|  +--------------------+  +--------------------+  +-------------+ |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 4. Blazor Server

### Como Funciona?

```
BLAZOR SERVER - ARQUITETURA
+----------------------------------------------------------+
|                                                          |
|     BROWSER                         SERVIDOR             |
|  +-------------+                 +---------------+       |
|  |             |    SignalR      |               |       |
|  |   HTML/CSS  |<--------------->|  Componentes  |       |
|  |   (DOM)     |   (WebSocket)   |    Blazor     |       |
|  |             |                 |               |       |
|  +-------------+                 +-------+-------+       |
|        ^                                 |               |
|        |                                 v               |
|        |                         +---------------+       |
|        |                         |    Logica     |       |
|        +-------------------------|    C#         |       |
|           Atualizacoes DOM       |    (Servidor) |       |
|                                  +---------------+       |
|                                                          |
+----------------------------------------------------------+
```

### Fluxo de Eventos

```
1. Utilizador clica num botao
   |
   v
2. Evento enviado ao servidor via SignalR
   |
   v
3. Servidor processa o evento (codigo C#)
   |
   v
4. Servidor calcula mudancas no DOM
   |
   v
5. Apenas as mudancas sao enviadas ao browser
   |
   v
6. JavaScript atualiza o DOM
```

### Vantagens e Desvantagens

```
+---------------------------+---------------------------+
|        VANTAGENS          |       DESVANTAGENS        |
+---------------------------+---------------------------+
|                           |                           |
| [+] Carregamento inicial  | [-] Requer conexao        |
|     mais rapido           |     constante             |
|                           |                           |
| [+] Acesso direto a       | [-] Latencia em cada      |
|     recursos servidor     |     interacao             |
|                           |                           |
| [+] Codigo seguro         | [-] Escalabilidade        |
|     (nao exposto)         |     (mais recursos)       |
|                           |                           |
| [+] Funciona em browsers  | [-] Depende do servidor   |
|     antigos               |                           |
|                           |                           |
+---------------------------+---------------------------+
```

### Exemplo Componente Blazor Server

```razor
@page "/contador"
@rendermode InteractiveServer

<h1>Contador</h1>

<p>Contagem atual: @contagem</p>

<button class="btn btn-primary" @onclick="Incrementar">
    Clica aqui
</button>

@code {
    private int contagem = 0;
    
    private void Incrementar()
    {
        contagem++;
    }
}
```

---

## 5. Blazor WebAssembly

### Como Funciona?

```
BLAZOR WEBASSEMBLY - ARQUITETURA
+----------------------------------------------------------+
|                                                          |
|     BROWSER                                              |
|  +----------------------------------------------------+  |
|  |                                                    |  |
|  |  +----------------+    +---------------------+     |  |
|  |  |   HTML/CSS     |    |   WebAssembly       |     |  |
|  |  |   (DOM)        |<-->|   Runtime .NET      |     |  |
|  |  +----------------+    +----------+----------+     |  |
|  |                               |                    |  |
|  |                               v                    |  |
|  |                        +----------------+          |  |
|  |                        | Componentes    |          |  |
|  |                        | Blazor (C#)    |          |  |
|  |                        +----------------+          |  |
|  |                                                    |  |
|  +----------------------------------------------------+  |
|                              |                           |
|                              | HTTP/API (quando precisa) |
|                              v                           |
|                       +-------------+                    |
|                       |  SERVIDOR   |                    |
|                       |  (API)      |                    |
|                       +-------------+                    |
|                                                          |
+----------------------------------------------------------+
```

### O que e WebAssembly?

```
+----------------------------------------------------------+
|                    WEBASSEMBLY (WASM)                     |
+----------------------------------------------------------+
|                                                          |
|  WebAssembly e um formato binario que permite            |
|  executar codigo de alto desempenho no browser.          |
|                                                          |
|  +----------------------------------------------------+  |
|  |  Codigo C#  -->  Compilador  -->  WebAssembly      |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Caracteristicas:                                        |
|  - Execucao quase nativa                                |
|  - Seguro (sandbox do browser)                          |
|  - Portavel (funciona em qualquer browser moderno)      |
|                                                          |
+----------------------------------------------------------+
```

### Vantagens e Desvantagens

```
+---------------------------+---------------------------+
|        VANTAGENS          |       DESVANTAGENS        |
+---------------------------+---------------------------+
|                           |                           |
| [+] Funciona offline      | [-] Download inicial      |
|     (apos carregar)       |     maior (runtime .NET)  |
|                           |                           |
| [+] Sem latencia de       | [-] Limitado aos recursos |
|     servidor              |     do browser            |
|                           |                           |
| [+] Escalavel             | [-] Codigo visivel        |
|     (cliente processa)    |     (no browser)          |
|                           |                           |
| [+] Pode ser hospedado    | [-] Requer browser        |
|     em CDN                |     moderno               |
|                           |                           |
+---------------------------+---------------------------+
```

---

## 6. Blazor Hybrid (Web + Server)

### Como Funciona?

Combina o melhor dos dois mundos!

```
BLAZOR HYBRID - ARQUITETURA
+----------------------------------------------------------+
|                                                          |
|  CARREGAMENTO INICIAL                                    |
|  +----------------------------------------------------+  |
|  |  1. Browser pede pagina                            |  |
|  |  2. Servidor envia HTML pre-renderizado            |  |
|  |  3. Em paralelo: descarrega runtime WebAssembly    |  |
|  +----------------------------------------------------+  |
|                                                          |
|  APOS CARREGAMENTO                                       |
|  +----------------------------------------------------+  |
|  |  4. WebAssembly assume a renderizacao              |  |
|  |  5. Interacoes processadas no cliente              |  |
|  |  6. API chamada apenas quando necessario           |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

```
TIMELINE
+----------------------------------------------------------+
|                                                          |
|  t=0     Pedido HTTP                                     |
|  |                                                       |
|  t=1     HTML pre-renderizado (Server) --> VISIVEL!      |
|  |       [Download WASM em background]                   |
|  |                                                       |
|  t=2     WASM pronto                                     |
|  |                                                       |
|  t=3+    Interacoes no CLIENTE (rapidas!)               |
|                                                          |
+----------------------------------------------------------+
```

### Vantagens

```
+----------------------------------------------------------+
|              VANTAGENS BLAZOR HYBRID                      |
+----------------------------------------------------------+
|                                                          |
|  [+] Tempo para primeira visualizacao RAPIDO             |
|      (HTML pre-renderizado)                              |
|                                                          |
|  [+] Interacoes RAPIDAS apos carregamento                |
|      (WebAssembly no cliente)                            |
|                                                          |
|  [+] SEO friendly                                        |
|      (conteudo renderizado no servidor)                  |
|                                                          |
|  [+] Escalavel                                           |
|      (maior parte do trabalho no cliente)                |
|                                                          |
+----------------------------------------------------------+
```

---

## 7. Blazor MAUI

### O que e?

**Blazor MAUI** permite criar aplicacoes nativas para multiplas plataformas usando Blazor.

```
+----------------------------------------------------------+
|                    BLAZOR MAUI                            |
+----------------------------------------------------------+
|                                                          |
|               CODIGO BLAZOR (C# + Razor)                 |
|                         |                                |
|         +---------------+---------------+                |
|         |               |               |                |
|         v               v               v                |
|  +------------+  +------------+  +------------+          |
|  |  Windows   |  |   macOS    |  |   Linux    |          |
|  +------------+  +------------+  +------------+          |
|         |               |               |                |
|         v               v               v                |
|  +------------+  +------------+  +------------+          |
|  |   iOS      |  |  Android   |  |   Tizen    |          |
|  +------------+  +------------+  +------------+          |
|                                                          |
|  UM CODIGO --> MULTIPLAS PLATAFORMAS!                    |
|                                                          |
+----------------------------------------------------------+
```

### Diferenca para Blazor Web

```
+---------------------------+---------------------------+
|       BLAZOR WEB          |       BLAZOR MAUI         |
+---------------------------+---------------------------+
|                           |                           |
| Executa no BROWSER        | Executa NATIVAMENTE       |
|                           |                           |
| Usa WebView               | Usa controlos nativos     |
|                           |                           |
| Limitado ao browser       | Acesso total ao           |
|                           | dispositivo               |
|                           |                           |
| Web standards             | APIs nativas              |
| (HTML, CSS)               | (camera, GPS, etc.)       |
|                           |                           |
+---------------------------+---------------------------+
```

---

## 8. Razor Class Library (RCL)

### O que e?

Uma **Razor Class Library** permite empacotar componentes Blazor para reutilizacao em multiplos projetos.

```
+----------------------------------------------------------+
|              RAZOR CLASS LIBRARY                          |
+----------------------------------------------------------+
|                                                          |
|  +----------------------------------------------------+  |
|  |              MinhaLibraria.RCL                     |  |
|  |                                                    |  |
|  |  Components/                                       |  |
|  |  |-- BotaoPersonalizado.razor                     |  |
|  |  |-- TabelaDados.razor                            |  |
|  |  |-- FormularioLogin.razor                        |  |
|  |                                                    |  |
|  |  wwwroot/                                          |  |
|  |  |-- styles.css                                   |  |
|  |  |-- scripts.js                                   |  |
|  +----------------------------------------------------+  |
|                         |                                |
|          +--------------+---------------+                |
|          |              |               |                |
|          v              v               v                |
|  +-------------+  +------------+  +------------+         |
|  | Projeto Web |  |  Projeto   |  |  Projeto   |         |
|  | Blazor      |  |  MAUI      |  |  Outro     |         |
|  +-------------+  +------------+  +------------+         |
|                                                          |
|  ESCREVE UMA VEZ --> USA EM QUALQUER LUGAR!              |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo de Componente Reutilizavel

```razor
<!-- BotaoPersonalizado.razor na RCL -->
<button class="btn @ClasseCss" @onclick="OnClick">
    @ChildContent
</button>

@code {
    [Parameter]
    public string ClasseCss { get; set; } = "btn-primary";
    
    [Parameter]
    public RenderFragment ChildContent { get; set; }
    
    [Parameter]
    public EventCallback OnClick { get; set; }
}
```

```razor
<!-- Uso em qualquer projeto -->
@using MinhaLibraria.RCL

<BotaoPersonalizado ClasseCss="btn-success" OnClick="Guardar">
    Guardar Dados
</BotaoPersonalizado>

@code {
    private void Guardar()
    {
        // logica
    }
}
```

---

## 9. SignalR

### O que e?

**SignalR** e uma biblioteca para comunicacao em **tempo real** entre servidor e clientes.

```
+----------------------------------------------------------+
|                       SIGNALR                             |
+----------------------------------------------------------+
|                                                          |
|  SEM SIGNALR (Polling tradicional):                      |
|                                                          |
|  Cliente: "Ha novidades?" --> Servidor: "Nao"            |
|  Cliente: "Ha novidades?" --> Servidor: "Nao"            |
|  Cliente: "Ha novidades?" --> Servidor: "SIM!"           |
|                                                          |
|  [Desperdicio de recursos!]                              |
|                                                          |
|  --------------------------------------------------------|
|                                                          |
|  COM SIGNALR (Push):                                     |
|                                                          |
|  Cliente <------ conexao persistente -----> Servidor     |
|                                                          |
|  Servidor: "Tenho novidade!" --> Cliente                 |
|                                                          |
|  [Eficiente! Tempo real!]                                |
|                                                          |
+----------------------------------------------------------+
```

### Como Funciona?

```
SIGNALR - ARQUITETURA
+----------------------------------------------------------+
|                                                          |
|  +----------+     WebSocket      +----------+            |
|  | Cliente 1|<==================>|          |            |
|  +----------+                    |          |            |
|                                  |          |            |
|  +----------+     WebSocket      |   HUB    |            |
|  | Cliente 2|<==================>| SignalR  |            |
|  +----------+                    |          |            |
|                                  |          |            |
|  +----------+     WebSocket      |          |            |
|  | Cliente 3|<==================>|          |            |
|  +----------+                    +----------+            |
|                                                          |
|  O HUB pode enviar mensagens para:                       |
|  - Um cliente especifico                                 |
|  - Um grupo de clientes                                  |
|  - Todos os clientes                                     |
|                                                          |
+----------------------------------------------------------+
```

### Exemplo Pratico - Chat

```csharp
// Hub no servidor
public class ChatHub : Hub
{
    public async Task EnviarMensagem(string utilizador, string mensagem)
    {
        // Envia para TODOS os clientes conectados
        await Clients.All.SendAsync("ReceberMensagem", utilizador, mensagem);
    }
    
    public async Task EntrarGrupo(string nomeGrupo)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, nomeGrupo);
    }
    
    public async Task MensagemGrupo(string grupo, string mensagem)
    {
        // Envia apenas para o grupo
        await Clients.Group(grupo).SendAsync("ReceberMensagem", mensagem);
    }
}
```

```razor
@* Componente Blazor cliente *@
@inject NavigationManager Navigation
@implements IAsyncDisposable

<input @bind="mensagem" />
<button @onclick="Enviar">Enviar</button>

<ul>
    @foreach (var msg in mensagens)
    {
        <li>@msg</li>
    }
</ul>

@code {
    private HubConnection? hubConnection;
    private List<string> mensagens = new();
    private string mensagem = "";
    
    protected override async Task OnInitializedAsync()
    {
        hubConnection = new HubConnectionBuilder()
            .WithUrl(Navigation.ToAbsoluteUri("/chathub"))
            .Build();
        
        hubConnection.On<string, string>("ReceberMensagem", (user, msg) =>
        {
            mensagens.Add($"{user}: {msg}");
            InvokeAsync(StateHasChanged);
        });
        
        await hubConnection.StartAsync();
    }
    
    private async Task Enviar()
    {
        if (hubConnection is not null)
        {
            await hubConnection.SendAsync("EnviarMensagem", "Eu", mensagem);
            mensagem = "";
        }
    }
    
    public async ValueTask DisposeAsync()
    {
        if (hubConnection is not null)
        {
            await hubConnection.DisposeAsync();
        }
    }
}
```

### Caracteristicas SignalR

```
+----------------------------------------------------------+
|              CARACTERISTICAS SIGNALR                      |
+----------------------------------------------------------+
|                                                          |
|  [x] Comunicacao em tempo real                           |
|                                                          |
|  [x] Religacao automatica                                |
|      (se a conexao cair, tenta reconectar)               |
|                                                          |
|  [x] Fallback automatico de transporte                   |
|      WebSocket --> Server-Sent Events --> Long Polling   |
|                                                          |
|  [x] Escalavel (suporta milhares de conexoes)            |
|                                                          |
|  [x] Grupos e utilizadores                               |
|      (enviar para subconjuntos de clientes)              |
|                                                          |
+----------------------------------------------------------+
```

---

## Resumo Comparativo

```
+------------------------------------------------------------------+
|            COMPARACAO MODELOS BLAZOR                              |
+------------------------------------------------------------------+
|                                                                  |
|              | Server  | WebAssembly | Hybrid  | MAUI            |
| -------------|---------|-------------|---------|-----------------|
| Execucao     | Servidor| Browser     | Ambos   | Nativo          |
| Conexao      | Sempre  | Nao         | Inicial | Nao             |
| Offline      | Nao     | Sim         | Parcial | Sim             |
| Performance  | Dep.rede| Alta        | Alta    | Nativa          |
| Seguranca    | Alta    | Media       | Alta    | Alta            |
| SEO          | Bom     | Mau         | Bom     | N/A             |
| Plataformas  | Web     | Web         | Web     | Todas           |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [05_Arquiteturas_Web.md](./05_Arquiteturas_Web.md)
