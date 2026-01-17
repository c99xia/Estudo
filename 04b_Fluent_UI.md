# Fluent UI no .NET 8

## 1. O que e Fluent UI?

### Definicao

**Fluent UI** e um sistema de design da Microsoft que fornece componentes de interface de utilizador consistentes, acessiveis e modernos. No contexto do .NET 8, usamos principalmente o **Fluent UI Blazor** (anteriormente conhecido como Microsoft Fast Blazor).

```
+------------------------------------------------------------------+
|                    O QUE E FLUENT UI?                             |
+------------------------------------------------------------------+
|                                                                  |
|  Fluent UI e:                                                    |
|  +------------------------------------------------------------+  |
|  | - Sistema de design criado pela Microsoft                  |  |
|  | - Componentes visuais pre-construidos                      |  |
|  | - Baseado nos principios de design Fluent                  |  |
|  | - Usado no Microsoft 365, Windows 11, Teams                |  |
|  | - Disponivel para Blazor, React, Web Components            |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  Fluent UI Blazor fornece:                                       |
|  +------------------------------------------------------------+  |
|  | - 40+ componentes prontos a usar                           |  |
|  | - Temas claro e escuro                                     |  |
|  | - Acessibilidade integrada (WCAG 2.1)                      |  |
|  | - Suporte a Blazor Server e WebAssembly                    |  |
|  | - Personalizacao via design tokens                         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Principios do Design Fluent

```
+------------------------------------------------------------------+
|                 PRINCIPIOS FLUENT DESIGN                          |
+------------------------------------------------------------------+
|                                                                  |
|  1. LUZ (Light)                                                  |
|  +------------------------------------------------------------+  |
|  | Uso de luz e sombra para criar profundidade e hierarquia.  |  |
|  | Elementos parecem "flutuar" sobre a superficie.            |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  2. PROFUNDIDADE (Depth)                                         |
|  +------------------------------------------------------------+  |
|  | Camadas visuais que ajudam o utilizador a entender         |  |
|  | a relacao entre elementos da interface.                    |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  3. MOVIMENTO (Motion)                                           |
|  +------------------------------------------------------------+  |
|  | Animacoes suaves e naturais que guiam a atencao            |  |
|  | do utilizador e fornecem feedback.                         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  4. MATERIAL                                                     |
|  +------------------------------------------------------------+  |
|  | Efeitos como "Acrylic" (vidro fosco) e "Reveal"            |  |
|  | que dao textura e interesse visual.                        |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  5. ESCALA (Scale)                                               |
|  +------------------------------------------------------------+  |
|  | Design responsivo que funciona em qualquer dispositivo,    |  |
|  | de telemoveis a monitores grandes.                         |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 2. Configurar Fluent UI Blazor

### Instalacao

```bash
# Instalar o pacote NuGet
dotnet add package Microsoft.FluentUI.AspNetCore.Components
```

### Configuracao no Program.cs

```csharp
using Microsoft.FluentUI.AspNetCore.Components;

var builder = WebApplication.CreateBuilder(args);

// Adicionar servicos Blazor
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents();

// Adicionar Fluent UI
builder.Services.AddFluentUIComponents();

var app = builder.Build();

app.UseStaticFiles();
app.UseAntiforgery();

app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();

app.Run();
```

### Configurar no _Imports.razor

```razor
@using Microsoft.FluentUI.AspNetCore.Components
```

### Adicionar Estilos no App.razor ou _Host.cshtml

```html
<head>
    <!-- Fluent UI CSS -->
    <link href="_content/Microsoft.FluentUI.AspNetCore.Components/css/reboot.css" rel="stylesheet" />
</head>

<body>
    <!-- No final do body -->
    <script src="_content/Microsoft.FluentUI.AspNetCore.Components/js/web-components-v2.min.js"></script>
</body>
```

---

## 3. Componentes Principais

### Visao Geral dos Componentes

```
+------------------------------------------------------------------+
|                 COMPONENTES FLUENT UI                             |
+------------------------------------------------------------------+
|                                                                  |
|  INPUTS (Entrada de dados)                                       |
|  +------------------------------------------------------------+  |
|  | FluentTextField     - Campo de texto                       |  |
|  | FluentTextArea      - Area de texto multilinhas            |  |
|  | FluentNumberField   - Campo numerico                       |  |
|  | FluentCheckbox      - Caixa de selecao                     |  |
|  | FluentRadio         - Botao de opcao                       |  |
|  | FluentSwitch        - Interruptor on/off                   |  |
|  | FluentSelect        - Lista suspensa                       |  |
|  | FluentCombobox      - Combobox com pesquisa                |  |
|  | FluentSlider        - Controlo deslizante                  |  |
|  | FluentDatePicker    - Seletor de data                      |  |
|  | FluentTimePicker    - Seletor de hora                      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  BOTOES E ACOES                                                  |
|  +------------------------------------------------------------+  |
|  | FluentButton        - Botao padrao                         |  |
|  | FluentAnchor        - Link estilizado                      |  |
|  | FluentMenuButton    - Botao com menu                       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  LAYOUT                                                          |
|  +------------------------------------------------------------+  |
|  | FluentCard          - Cartao de conteudo                   |  |
|  | FluentStack         - Empilhar elementos                   |  |
|  | FluentGrid          - Grelha responsiva                    |  |
|  | FluentDivider       - Divisor/separador                    |  |
|  | FluentSpacer        - Espacador flexivel                   |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  NAVEGACAO                                                       |
|  +------------------------------------------------------------+  |
|  | FluentNavMenu       - Menu de navegacao                    |  |
|  | FluentTabs          - Separadores/tabs                     |  |
|  | FluentBreadcrumb    - Caminho de navegacao                 |  |
|  | FluentPaginator     - Paginacao                            |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  FEEDBACK                                                        |
|  +------------------------------------------------------------+  |
|  | FluentDialog        - Dialogo modal                        |  |
|  | FluentToast         - Notificacao temporaria               |  |
|  | FluentProgress      - Barra de progresso                   |  |
|  | FluentSpinner       - Indicador de carregamento            |  |
|  | FluentBadge         - Emblema/etiqueta                     |  |
|  | FluentMessageBar    - Barra de mensagem                    |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  DADOS                                                           |
|  +------------------------------------------------------------+  |
|  | FluentDataGrid      - Tabela de dados avancada             |  |
|  | FluentTreeView      - Vista em arvore                      |  |
|  | FluentAccordion     - Acordeao expansivel                  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 4. Exemplos de Uso

### Formulario Basico

```razor
@page "/formulario"

<FluentCard>
    <h2>Registo de Utilizador</h2>
    
    <FluentStack Orientation="Orientation.Vertical" VerticalGap="10">
        
        <FluentTextField 
            @bind-Value="nome"
            Label="Nome Completo"
            Placeholder="Introduz o teu nome"
            Required="true" />
        
        <FluentTextField 
            @bind-Value="email"
            Label="Email"
            TextFieldType="TextFieldType.Email"
            Placeholder="exemplo@email.com" />
        
        <FluentNumberField 
            @bind-Value="idade"
            Label="Idade"
            Min="0"
            Max="120" />
        
        <FluentSelect 
            @bind-Value="pais"
            Label="Pais">
            <FluentOption Value="PT">Portugal</FluentOption>
            <FluentOption Value="BR">Brasil</FluentOption>
            <FluentOption Value="ES">Espanha</FluentOption>
        </FluentSelect>
        
        <FluentCheckbox 
            @bind-Value="aceitaTermos"
            Label="Aceito os termos e condicoes" />
        
        <FluentButton 
            Appearance="Appearance.Accent"
            OnClick="@Submeter"
            Disabled="@(!aceitaTermos)">
            Registar
        </FluentButton>
        
    </FluentStack>
</FluentCard>

@code {
    private string nome = "";
    private string email = "";
    private int idade = 18;
    private string pais = "PT";
    private bool aceitaTermos = false;
    
    private void Submeter()
    {
        // Logica de submissao
    }
}
```

### Data Grid (Tabela de Dados)

```razor
@page "/produtos"

<h1>Lista de Produtos</h1>

<FluentDataGrid Items="@produtos" Pagination="@paginacao">
    
    <PropertyColumn Property="@(p => p.Id)" Title="ID" Sortable="true" />
    
    <PropertyColumn Property="@(p => p.Nome)" Title="Nome" Sortable="true" />
    
    <PropertyColumn Property="@(p => p.Preco)" Title="Preco" Format="C2" Sortable="true" />
    
    <PropertyColumn Property="@(p => p.Stock)" Title="Stock" Sortable="true" />
    
    <TemplateColumn Title="Estado">
        <FluentBadge Appearance="@(context.Stock > 0 ? Appearance.Accent : Appearance.Lightweight)">
            @(context.Stock > 0 ? "Disponivel" : "Esgotado")
        </FluentBadge>
    </TemplateColumn>
    
    <TemplateColumn Title="Acoes">
        <FluentButton Appearance="Appearance.Stealth" OnClick="@(() => Editar(context))">
            Editar
        </FluentButton>
        <FluentButton Appearance="Appearance.Stealth" OnClick="@(() => Remover(context))">
            Remover
        </FluentButton>
    </TemplateColumn>
    
</FluentDataGrid>

<FluentPaginator State="@paginacao" />

@code {
    private IQueryable<Produto> produtos;
    private PaginationState paginacao = new PaginationState { ItemsPerPage = 10 };
    
    protected override void OnInitialized()
    {
        produtos = ObterProdutos().AsQueryable();
    }
    
    private List<Produto> ObterProdutos()
    {
        return new List<Produto>
        {
            new Produto { Id = 1, Nome = "Laptop", Preco = 999.99m, Stock = 5 },
            new Produto { Id = 2, Nome = "Teclado", Preco = 49.99m, Stock = 0 },
            // ...
        };
    }
    
    private void Editar(Produto produto) { /* ... */ }
    private void Remover(Produto produto) { /* ... */ }
}
```

### Dialogo Modal

```razor
@page "/dialogo"

<FluentButton OnClick="@(() => dialogoVisivel = true)">
    Abrir Dialogo
</FluentButton>

<FluentDialog @bind-Hidden="@dialogoEscondido" Modal="true">
    <FluentDialogHeader>
        <h2>Confirmar Acao</h2>
    </FluentDialogHeader>
    
    <FluentDialogBody>
        <p>Tens a certeza que queres continuar com esta acao?</p>
        <p>Esta operacao nao pode ser revertida.</p>
    </FluentDialogBody>
    
    <FluentDialogFooter>
        <FluentButton Appearance="Appearance.Accent" OnClick="@Confirmar">
            Confirmar
        </FluentButton>
        <FluentButton Appearance="Appearance.Stealth" OnClick="@Cancelar">
            Cancelar
        </FluentButton>
    </FluentDialogFooter>
</FluentDialog>

@code {
    private bool dialogoEscondido = true;
    
    private void Confirmar()
    {
        // Logica de confirmacao
        dialogoEscondido = true;
    }
    
    private void Cancelar()
    {
        dialogoEscondido = true;
    }
}
```

### Menu de Navegacao

```razor
<FluentNavMenu Width="250">
    
    <FluentNavLink Href="/" Match="NavLinkMatch.All" Icon="@(new Icons.Regular.Size20.Home())">
        Inicio
    </FluentNavLink>
    
    <FluentNavGroup Title="Gestao" Icon="@(new Icons.Regular.Size20.Settings())">
        <FluentNavLink Href="/utilizadores">Utilizadores</FluentNavLink>
        <FluentNavLink Href="/produtos">Produtos</FluentNavLink>
        <FluentNavLink Href="/pedidos">Pedidos</FluentNavLink>
    </FluentNavGroup>
    
    <FluentNavGroup Title="Relatorios" Icon="@(new Icons.Regular.Size20.ChartMultiple())">
        <FluentNavLink Href="/relatorios/vendas">Vendas</FluentNavLink>
        <FluentNavLink Href="/relatorios/stock">Stock</FluentNavLink>
    </FluentNavGroup>
    
    <FluentNavLink Href="/definicoes" Icon="@(new Icons.Regular.Size20.Options())">
        Definicoes
    </FluentNavLink>
    
</FluentNavMenu>
```

### Toast/Notificacoes

```razor
@page "/notificacoes"
@inject IToastService ToastService

<FluentButton OnClick="@MostrarSucesso">Mostrar Sucesso</FluentButton>
<FluentButton OnClick="@MostrarErro">Mostrar Erro</FluentButton>
<FluentButton OnClick="@MostrarAviso">Mostrar Aviso</FluentButton>
<FluentButton OnClick="@MostrarInfo">Mostrar Info</FluentButton>

<FluentToastProvider />

@code {
    private void MostrarSucesso()
    {
        ToastService.ShowSuccess("Operacao realizada com sucesso!");
    }
    
    private void MostrarErro()
    {
        ToastService.ShowError("Ocorreu um erro ao processar o pedido.");
    }
    
    private void MostrarAviso()
    {
        ToastService.ShowWarning("Atencao: Stock baixo!");
    }
    
    private void MostrarInfo()
    {
        ToastService.ShowInfo("Dica: Podes usar atalhos de teclado.");
    }
}
```

---

## 5. Temas e Personalizacao

### Tema Claro e Escuro

```razor
@* No componente principal (App.razor ou MainLayout.razor) *@

<FluentDesignTheme @bind-Mode="@modoTema" StorageName="tema" />

<FluentButton OnClick="@AlternarTema">
    @(modoTema == DesignThemeModes.Dark ? "Modo Claro" : "Modo Escuro")
</FluentButton>

@code {
    private DesignThemeModes modoTema = DesignThemeModes.System;
    
    private void AlternarTema()
    {
        modoTema = modoTema == DesignThemeModes.Dark 
            ? DesignThemeModes.Light 
            : DesignThemeModes.Dark;
    }
}
```

### Cores Personalizadas

```razor
<FluentDesignTheme 
    @bind-Mode="@modoTema"
    CustomColor="#0078D4"
    StorageName="tema" />
```

### Design Tokens

```
+------------------------------------------------------------------+
|                    DESIGN TOKENS                                  |
+------------------------------------------------------------------+
|                                                                  |
|  Design Tokens sao variaveis CSS que controlam a aparencia:      |
|                                                                  |
|  CORES                                                           |
|  +------------------------------------------------------------+  |
|  | --accent-base-color       | Cor principal de destaque      |  |
|  | --neutral-base-color      | Cor neutra base                |  |
|  | --fill-color              | Cor de preenchimento           |  |
|  | --stroke-color            | Cor de contorno                |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  TIPOGRAFIA                                                      |
|  +------------------------------------------------------------+  |
|  | --type-ramp-base-font-size    | Tamanho base da fonte      |  |
|  | --type-ramp-base-line-height  | Altura da linha            |  |
|  | --body-font                   | Fonte do corpo             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  ESPACAMENTO                                                     |
|  +------------------------------------------------------------+  |
|  | --design-unit              | Unidade base (4px)            |  |
|  | --density                  | Densidade do layout           |  |
|  | --base-height-multiplier   | Multiplicador de altura       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  CANTOS E BORDAS                                                 |
|  +------------------------------------------------------------+  |
|  | --control-corner-radius    | Raio dos cantos               |  |
|  | --stroke-width             | Largura do contorno           |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 6. Comparacao com Outros Frameworks UI

```
+------------------------------------------------------------------+
|              FLUENT UI vs OUTROS FRAMEWORKS                       |
+------------------------------------------------------------------+
|                                                                  |
|                | Fluent UI  | MudBlazor | Radzen  | Bootstrap   |
|  --------------|------------|-----------|---------|-------------|
|  Estilo Visual | Microsoft  | Material  | Proprio | Classico    |
|  Componentes   | 40+        | 60+       | 70+     | Basico      |
|  Tema Escuro   | Sim        | Sim       | Sim     | Manual      |
|  Data Grid     | Excelente  | Excelente | Excelente| Basico     |
|  Gratuito      | Sim        | Sim       | Parcial | Sim         |
|  Documentacao  | Boa        | Excelente | Boa     | Excelente   |
|  Tamanho       | Medio      | Medio     | Grande  | Pequeno     |
|                                                                  |
|  QUANDO USAR FLUENT UI:                                          |
|  +------------------------------------------------------------+  |
|  | - Aplicacoes que devem parecer "Microsoft"                 |  |
|  | - Integracao com Microsoft 365 / Teams                     |  |
|  | - Consistencia com Windows 11                              |  |
|  | - Projetos empresariais Microsoft-centric                  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 7. Icones

### Usar Icones Fluent

```razor
@using Microsoft.FluentUI.AspNetCore.Components.Icons

<!-- Icone inline -->
<FluentIcon Value="@(new Icons.Regular.Size20.Home())" />

<!-- Icone em botao -->
<FluentButton>
    <FluentIcon Value="@(new Icons.Regular.Size16.Save())" Slot="start" />
    Guardar
</FluentButton>

<!-- Icone com cor personalizada -->
<FluentIcon 
    Value="@(new Icons.Regular.Size24.Heart())" 
    Color="Color.Error" />
```

### Categorias de Icones

```
+----------------------------------------------------------+
|                 CATEGORIAS DE ICONES                      |
+----------------------------------------------------------+
|                                                          |
|  TAMANHOS                                                |
|  - Size10, Size12, Size16, Size20, Size24, Size28, etc.  |
|                                                          |
|  ESTILOS                                                 |
|  - Regular (contorno)                                    |
|  - Filled (preenchido)                                   |
|                                                          |
|  Exemplo: Icons.Regular.Size20.Home                      |
|           Icons.Filled.Size20.Home                       |
|                                                          |
+----------------------------------------------------------+
```

---

## Resumo

```
+------------------------------------------------------------------+
|                    RESUMO - FLUENT UI                             |
+------------------------------------------------------------------+
|                                                                  |
|  FLUENT UI = Sistema de design da Microsoft para Blazor          |
|                                                                  |
|  VANTAGENS:                                                      |
|  - Visual consistente com produtos Microsoft                     |
|  - 40+ componentes prontos                                       |
|  - Temas claro/escuro                                            |
|  - Acessibilidade integrada                                      |
|  - Data Grid poderoso                                            |
|                                                                  |
|  INSTALACAO:                                                     |
|  dotnet add package Microsoft.FluentUI.AspNetCore.Components     |
|                                                                  |
|  COMPONENTES PRINCIPAIS:                                         |
|  - FluentTextField, FluentButton, FluentSelect                   |
|  - FluentDataGrid, FluentDialog, FluentToast                     |
|  - FluentNavMenu, FluentTabs, FluentCard                         |
|                                                                  |
|  PERSONALIZACAO:                                                 |
|  - FluentDesignTheme para temas                                  |
|  - Design Tokens para customizacao fina                          |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [05_Arquiteturas_Web.md](./05_Arquiteturas_Web.md)
