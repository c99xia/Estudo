# Indice de Estudos - .NET Core 8 e C#

## Bem-vinda!

Este conjunto de ficheiros foi criado para ajudar no estudo de C# e .NET Core 8. Cada ficheiro contem explicacoes detalhadas, diagramas ASCII, e exemplos de codigo.

---

## Estrutura dos Ficheiros

### 1. Conceitos de Programacao em C# 12

| Ficheiro | Topicos |
|----------|---------|
| [01_CSharp_Conceitos_Basicos.md](./01_CSharp_Conceitos_Basicos.md) | Namespaces, Assemblies, GAC, CTS, CLI, CLR, GC, BCL, FCL, MSIL, PE, JIT |
| [02_CSharp_Conceitos_Avancados.md](./02_CSharp_Conceitos_Avancados.md) | Boxing/Unboxing, Managed/Unmanaged Code, Passagem de Parametros, ref/out, as/is, Operadores, Colecoes |
| [03_Delegates_Lambdas.md](./03_Delegates_Lambdas.md) | Delegates, Func/Action/Predicate, Metodos Anonimos, Expressoes Lambda |

### 2. Construcao de Websites em .NET Core 8

| Ficheiro | Topicos |
|----------|---------|
| [04_AspNet_Core_Blazor.md](./04_AspNet_Core_Blazor.md) | ASP.NET Core 8, Blazor Server, Blazor WebAssembly, Blazor Hybrid, MAUI, Razor Class Library, SignalR |
| [04b_Fluent_UI.md](./04b_Fluent_UI.md) | **NOVO!** Fluent UI Blazor, Componentes, Temas, Design Tokens, Icones |
| [05_Arquiteturas_Web.md](./05_Arquiteturas_Web.md) | Arquitetura N-Tier, Clean Architecture, Microservicos, Micro-Frontends |
| [06_APIs_REST.md](./06_APIs_REST.md) | APIs, REST, Metodos HTTP, Controllers, Minimal APIs, Tipos de APIs |
| [07_Injecao_Dependencias.md](./07_Injecao_Dependencias.md) | Injecao de Dependencias, IoC Container, Singleton/Scoped/Transient |
| [07b_Regras_Negocio.md](./07b_Regras_Negocio.md) | **NOVO!** Regras de Negocio, Services, Validators, FluentValidation, Specification Pattern |

### 3. Manipulacao de Dados em .NET Core 8

| Ficheiro | Topicos |
|----------|---------|
| [08_Entity_Framework.md](./08_Entity_Framework.md) | Entity Framework Core, Code First, Migracoes, Data Annotations, Relacoes |
| [08b_LINQ_Detalhado.md](./08b_LINQ_Detalhado.md) | **NOVO!** LINQ Completo - Where, Select, OrderBy, GroupBy, Join, Paginacao, IQueryable vs IEnumerable |

### 4. Seguranca em .NET Core 8

| Ficheiro | Topicos |
|----------|---------|
| [09_Seguranca_Autenticacao.md](./09_Seguranca_Autenticacao.md) | Autenticacao vs Autorizacao, JWT, ASP.NET Core Identity, Boas Praticas |

### 5. Extras

| Ficheiro | Topicos |
|----------|---------|
| [10_Docker_Containers.md](./10_Docker_Containers.md) | Docker, Containers, Dockerfile, Docker Compose |

---

## Como Estudar

### Ordem Sugerida

```
1. Conceitos Basicos C# (01)
        |
        v
2. Conceitos Avancados C# (02)
        |
        v
3. Delegates e Lambdas (03)
        |
        v
4. ASP.NET Core e Blazor (04)
        |
        v
5. Arquiteturas Web (05)
        |
        v
6. APIs REST (06)
        |
        v
7. Injecao de Dependencias (07)
        |
        v
8. Entity Framework (08)
        |
        v
9. Seguranca (09)
        |
        v
10. Docker (10)
```

### Dicas de Estudo

```
+----------------------------------------------------------+
|                 DICAS DE ESTUDO                           |
+----------------------------------------------------------+
|                                                          |
|  1. LE ATIVAMENTE                                        |
|     - Nao leias apenas, tenta explicar por palavras      |
|       tuas cada conceito                                 |
|                                                          |
|  2. PRATICA COM CODIGO                                   |
|     - Escreve os exemplos no Visual Studio               |
|     - Modifica e experimenta                             |
|                                                          |
|  3. DESENHA OS DIAGRAMAS                                 |
|     - Redesenha os diagramas de memoria                  |
|     - Ajuda a fixar conceitos                            |
|                                                          |
|  4. FAZ RESUMOS                                          |
|     - Cria os teus proprios resumos                      |
|     - Usa flashcards para conceitos chave                |
|                                                          |
|  5. ENSINA A ALGUEM                                      |
|     - Explicar a outra pessoa ajuda a consolidar         |
|                                                          |
|  6. REVISA REGULARMENTE                                  |
|     - Nao estudes tudo de uma vez                        |
|     - Revisoes espacadas funcionam melhor                |
|                                                          |
+----------------------------------------------------------+
```

---

## Mapa Mental Geral

```
                           +------------------+
                           |    .NET CORE 8   |
                           +--------+---------+
                                    |
        +---------------------------+---------------------------+
        |                           |                           |
        v                           v                           v
+---------------+           +---------------+           +---------------+
|   LINGUAGEM   |           |     WEB       |           |    DADOS      |
|     C#        |           |               |           |               |
+---------------+           +---------------+           +---------------+
|               |           |               |           |               |
| - Tipos       |           | - ASP.NET     |           | - EF Core     |
| - Colecoes    |           | - Blazor      |           | - LINQ        |
| - Delegates   |           | - APIs REST   |           | - Migracoes   |
| - LINQ        |           | - SignalR     |           |               |
|               |           |               |           |               |
+---------------+           +---------------+           +---------------+
        |                           |                           |
        |                           v                           |
        |                   +---------------+                   |
        +------------------>|  ARQUITETURA  |<------------------+
                            +---------------+
                            |               |
                            | - N-Tier      |
                            | - Clean Arch  |
                            | - DI/IoC      |
                            | - Docker      |
                            |               |
                            +---------------+
                                    |
                                    v
                            +---------------+
                            |   SEGURANCA   |
                            +---------------+
                            |               |
                            | - JWT         |
                            | - Identity    |
                            | - Auth/Authz  |
                            |               |
                            +---------------+
```

---

## Legenda dos Diagramas

```
+----------------------------------------------------------+
|                  LEGENDA DOS DIAGRAMAS                    |
+----------------------------------------------------------+
|                                                          |
|  +------+                                                |
|  | Box  |  = Componente/Conceito                         |
|  +------+                                                |
|                                                          |
|  ------->  = Fluxo/Direcao                              |
|                                                          |
|  <------->  = Comunicacao bidirecional                  |
|                                                          |
|  [x]       = Caracteristica/Item de lista               |
|                                                          |
|  [+]       = Vantagem                                   |
|                                                          |
|  [-]       = Desvantagem                                |
|                                                          |
|  [!]       = Atencao/Cuidado                            |
|                                                          |
|  1:N       = Relacao um para muitos                     |
|                                                          |
|  N:N       = Relacao muitos para muitos                 |
|                                                          |
+----------------------------------------------------------+
```

---

Bons estudos! Qualquer duvida, e so perguntar! :)
