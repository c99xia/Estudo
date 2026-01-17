# Docker e Containers

## 1. O que e Docker?

### Definicao

**Docker** e uma plataforma que permite empacotar aplicacoes em **containers** - ambientes isolados que incluem tudo o que a aplicacao precisa para funcionar.

```
+----------------------------------------------------------+
|                    O QUE E DOCKER?                        |
+----------------------------------------------------------+
|                                                          |
|  PROBLEMA: "Funciona no meu computador!"                 |
|  +----------------------------------------------------+  |
|  |  Dev A: Windows 11, .NET 8, SQL Server 2022        |  |
|  |  Dev B: macOS, .NET 7, PostgreSQL                  |  |
|  |  Servidor: Linux, .NET 6, MySQL                    |  |
|  |                                                    |  |
|  |  Cada ambiente e diferente!                        |  |
|  +----------------------------------------------------+  |
|                                                          |
|  SOLUCAO: Containers Docker                              |
|  +----------------------------------------------------+  |
|  |  Container = Aplicacao + Dependencias + Config     |  |
|  |                                                    |  |
|  |  Mesmo container funciona igual em QUALQUER lugar! |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Containers vs Maquinas Virtuais

```
+------------------------------------------------------------------+
|           CONTAINERS vs MAQUINAS VIRTUAIS                         |
+------------------------------------------------------------------+
|                                                                  |
|  MAQUINAS VIRTUAIS                                               |
|  +------------------------------------------------------------+  |
|  |  +------+  +------+  +------+                              |  |
|  |  | App1 |  | App2 |  | App3 |                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  | Bins |  | Bins |  | Bins |                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  |Guest |  |Guest |  |Guest | <-- SO completo cada uma!    |  |
|  |  | OS   |  | OS   |  | OS   |                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  +----------------------------------+                      |  |
|  |  |         HYPERVISOR               |                      |  |
|  |  +----------------------------------+                      |  |
|  |  +----------------------------------+                      |  |
|  |  |           HOST OS                |                      |  |
|  |  +----------------------------------+                      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  CONTAINERS                                                      |
|  +------------------------------------------------------------+  |
|  |  +------+  +------+  +------+                              |  |
|  |  | App1 |  | App2 |  | App3 |                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  +------+  +------+  +------+                              |  |
|  |  | Bins |  | Bins |  | Bins | <-- Apenas dependencias!     |  |
|  |  +------+  +------+  +------+                              |  |
|  |  +----------------------------------+                      |  |
|  |  |         DOCKER ENGINE            |                      |  |
|  |  +----------------------------------+                      |  |
|  |  +----------------------------------+                      |  |
|  |  |           HOST OS                | <-- Um SO apenas!    |  |
|  |  +----------------------------------+                      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Vantagens dos Containers

```
+----------------------------------------------------------+
|              VANTAGENS DOS CONTAINERS                     |
+----------------------------------------------------------+
|                                                          |
|  [+] PORTABILIDADE                                       |
|      Funciona igual em qualquer ambiente                 |
|                                                          |
|  [+] LEVEZA                                              |
|      Inicia em segundos (vs minutos para VMs)            |
|                                                          |
|  [+] ISOLAMENTO                                          |
|      Cada container e independente                       |
|                                                          |
|  [+] EFICIENCIA                                          |
|      Partilha recursos do host                           |
|                                                          |
|  [+] CONSISTENCIA                                        |
|      Dev = Test = Producao                               |
|                                                          |
|  [+] ESCALABILIDADE                                      |
|      Facil criar multiplas instancias                    |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. Conceitos Fundamentais

### Imagem vs Container

```
+----------------------------------------------------------+
|              IMAGEM vs CONTAINER                          |
+----------------------------------------------------------+
|                                                          |
|  IMAGEM (Template)                                       |
|  +----------------------------------------------------+  |
|  | - Template de apenas leitura                       |  |
|  | - Definida no Dockerfile                           |  |
|  | - Pode ser partilhada (Docker Hub)                 |  |
|  | - Versoes com tags (app:1.0, app:latest)           |  |
|  +----------------------------------------------------+  |
|                                                          |
|  CONTAINER (Instancia)                                   |
|  +----------------------------------------------------+  |
|  | - Instancia executavel de uma imagem               |  |
|  | - Pode ser iniciado, parado, removido              |  |
|  | - Tem estado proprio (mas efemero por padrao)      |  |
|  | - Multiplos containers da mesma imagem             |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Analogia:                                               |
|  IMAGEM = Classe em C#                                   |
|  CONTAINER = Instancia (objeto) da classe                |
|                                                          |
+----------------------------------------------------------+
```

```
DIAGRAMA: IMAGEM --> CONTAINERS
+----------------------------------------------------------+
|                                                          |
|                    +---------------+                     |
|                    |    IMAGEM     |                     |
|                    |  minha-app:1.0|                     |
|                    +-------+-------+                     |
|                            |                             |
|         +------------------+------------------+          |
|         |                  |                  |          |
|         v                  v                  v          |
|  +-------------+    +-------------+    +-------------+   |
|  | CONTAINER 1 |    | CONTAINER 2 |    | CONTAINER 3 |   |
|  |   (web-1)   |    |   (web-2)   |    |   (web-3)   |   |
|  +-------------+    +-------------+    +-------------+   |
|                                                          |
|  3 containers identicos a partir da mesma imagem!        |
|                                                          |
+----------------------------------------------------------+
```

---

## 3. Dockerfile

### O que e?

O **Dockerfile** e um ficheiro de texto com instrucoes para construir uma imagem Docker.

### Estrutura Basica

```dockerfile
# Imagem base
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

# Fase de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["MinhaApp.csproj", "."]
RUN dotnet restore
COPY . .
RUN dotnet build -c Release -o /app/build

# Fase de publicacao
FROM build AS publish
RUN dotnet publish -c Release -o /app/publish

# Imagem final
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MinhaApp.dll"]
```

### Instrucoes Principais

```
+----------------------------------------------------------+
|              INSTRUCOES DOCKERFILE                        |
+----------------------------------------------------------+
|                                                          |
|  FROM       Imagem base                                  |
|             FROM mcr.microsoft.com/dotnet/aspnet:8.0     |
|                                                          |
|  WORKDIR    Define diretorio de trabalho                 |
|             WORKDIR /app                                 |
|                                                          |
|  COPY       Copia ficheiros para o container             |
|             COPY . .                                     |
|                                                          |
|  RUN        Executa comando durante build                |
|             RUN dotnet restore                           |
|                                                          |
|  EXPOSE     Documenta portas expostas                    |
|             EXPOSE 80                                    |
|                                                          |
|  ENV        Define variaveis de ambiente                 |
|             ENV ASPNETCORE_ENVIRONMENT=Production        |
|                                                          |
|  ENTRYPOINT Comando ao iniciar o container               |
|             ENTRYPOINT ["dotnet", "MinhaApp.dll"]        |
|                                                          |
|  CMD        Argumentos padrao para ENTRYPOINT            |
|             CMD ["--urls", "http://+:80"]                |
|                                                          |
+----------------------------------------------------------+
```

### Multi-Stage Build

```
MULTI-STAGE BUILD (OTIMIZADO)
+----------------------------------------------------------+
|                                                          |
|  STAGE 1: BUILD (SDK - grande, com ferramentas)          |
|  +----------------------------------------------------+  |
|  | FROM dotnet/sdk:8.0                                |  |
|  | - Restaurar pacotes                                |  |
|  | - Compilar codigo                                  |  |
|  | - Publicar aplicacao                               |  |
|  +----------------------------------------------------+  |
|                         |                                |
|                         | Copia apenas os ficheiros      |
|                         | publicados                     |
|                         v                                |
|  STAGE 2: RUNTIME (ASP.NET - pequeno, so runtime)        |
|  +----------------------------------------------------+  |
|  | FROM dotnet/aspnet:8.0                             |  |
|  | - Copia ficheiros publicados                       |  |
|  | - Define ENTRYPOINT                                |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Resultado: Imagem MUITO menor!                          |
|  SDK: ~700MB  -->  ASP.NET Runtime: ~200MB               |
|                                                          |
+----------------------------------------------------------+
```

---

## 4. Comandos Docker Essenciais

### Gestao de Imagens

```bash
# Construir imagem a partir do Dockerfile
docker build -t minha-app:1.0 .

# Listar imagens
docker images

# Remover imagem
docker rmi minha-app:1.0

# Descarregar imagem do Docker Hub
docker pull mcr.microsoft.com/dotnet/aspnet:8.0

# Enviar imagem para Docker Hub
docker push meu-usuario/minha-app:1.0
```

### Gestao de Containers

```bash
# Executar container
docker run -d -p 8080:80 --name meu-container minha-app:1.0
# -d = detached (background)
# -p = mapear porta host:container
# --name = nome do container

# Listar containers em execucao
docker ps

# Listar todos os containers (incluindo parados)
docker ps -a

# Parar container
docker stop meu-container

# Iniciar container parado
docker start meu-container

# Remover container
docker rm meu-container

# Ver logs do container
docker logs meu-container

# Executar comando dentro do container
docker exec -it meu-container bash
```

### Exemplo Completo

```bash
# 1. Construir a imagem
docker build -t minha-api:1.0 .

# 2. Executar o container
docker run -d \
  -p 5000:80 \
  -e "ConnectionStrings__Default=Server=db;..." \
  --name api-container \
  minha-api:1.0

# 3. Ver se esta a funcionar
docker ps
docker logs api-container

# 4. Testar
curl http://localhost:5000/api/health

# 5. Parar e remover
docker stop api-container
docker rm api-container
```

---

## 5. Docker Compose

### O que e?

**Docker Compose** permite definir e executar aplicacoes multi-container.

### Exemplo: API + Base de Dados

```yaml
# docker-compose.yml
version: '3.8'

services:
  # Servico da API
  api:
    build: .
    ports:
      - "5000:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__Default=Server=db;Database=MinhaApp;User=sa;Password=SenhaForte123!;TrustServerCertificate=True
    depends_on:
      - db
    networks:
      - minha-rede

  # Servico da Base de Dados
  db:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=SenhaForte123!
    ports:
      - "1433:1433"
    volumes:
      - dados-sql:/var/opt/mssql
    networks:
      - minha-rede

networks:
  minha-rede:
    driver: bridge

volumes:
  dados-sql:
```

### Comandos Docker Compose

```bash
# Iniciar todos os servicos
docker-compose up

# Iniciar em background
docker-compose up -d

# Parar todos os servicos
docker-compose down

# Ver logs de todos os servicos
docker-compose logs

# Ver logs de um servico especifico
docker-compose logs api

# Reconstruir imagens
docker-compose build

# Escalar servico (multiplas instancias)
docker-compose up -d --scale api=3
```

```
DIAGRAMA: DOCKER COMPOSE
+----------------------------------------------------------+
|                                                          |
|                    docker-compose.yml                    |
|                           |                              |
|         +-----------------+-----------------+            |
|         |                                   |            |
|         v                                   v            |
|  +-------------+                     +-------------+     |
|  |   api       |                     |    db       |     |
|  |-------------|                     |-------------|     |
|  | build: .    |                     | image: mssql|     |
|  | ports: 5000 |------ depends_on--->| ports: 1433 |     |
|  +-------------+                     +-------------+     |
|         |                                   |            |
|         +------- minha-rede (network) ------+            |
|                                                          |
|  Os containers comunicam pelo NOME do servico            |
|  api pode aceder a db via "Server=db"                    |
|                                                          |
+----------------------------------------------------------+
```

---

## 6. Docker com .NET

### Dockerfile Otimizado para .NET

```dockerfile
# syntax=docker/dockerfile:1

# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copiar ficheiros de projeto e restaurar
COPY *.csproj ./
RUN dotnet restore

# Copiar resto do codigo e compilar
COPY . ./
RUN dotnet publish -c Release -o /app/publish --no-restore

# Stage 2: Runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

# Criar utilizador nao-root para seguranca
RUN adduser --disabled-password --gecos '' appuser
USER appuser

# Copiar ficheiros publicados
COPY --from=build /app/publish .

# Configurar variaveis de ambiente
ENV ASPNETCORE_URLS=http://+:80
ENV ASPNETCORE_ENVIRONMENT=Production

# Expor porta
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/health || exit 1

# Ponto de entrada
ENTRYPOINT ["dotnet", "MinhaApp.dll"]
```

### .dockerignore

```
# .dockerignore
bin/
obj/
.git/
.vs/
*.md
Dockerfile*
docker-compose*
.dockerignore
```

---

## 7. Boas Praticas

```
+----------------------------------------------------------+
|              BOAS PRATICAS DOCKER                         |
+----------------------------------------------------------+
|                                                          |
|  1. IMAGENS PEQUENAS                                     |
|     - Usar multi-stage builds                            |
|     - Usar imagens alpine quando possivel                |
|     - Remover ficheiros desnecessarios                   |
|                                                          |
|  2. SEGURANCA                                            |
|     - Nao executar como root                             |
|     - Usar imagens oficiais                              |
|     - Nao guardar segredos na imagem                     |
|     - Atualizar imagens base regularmente                |
|                                                          |
|  3. EFICIENCIA DE BUILD                                  |
|     - Ordenar instrucoes da menos mutavel para mais      |
|     - Copiar package.json/csproj primeiro (cache)        |
|     - Usar .dockerignore                                 |
|                                                          |
|  4. CONFIGURACAO                                         |
|     - Usar variaveis de ambiente                         |
|     - Nao hardcode valores                               |
|     - Separar configuracao de codigo                     |
|                                                          |
|  5. LOGS E MONITORIZACAO                                 |
|     - Escrever logs para stdout/stderr                   |
|     - Implementar health checks                          |
|                                                          |
+----------------------------------------------------------+
```

---

## Resumo

```
+------------------------------------------------------------------+
|                    RESUMO - DOCKER                                |
+------------------------------------------------------------------+
|                                                                  |
|  DOCKER = Plataforma de containerizacao                          |
|                                                                  |
|  CONCEITOS:                                                      |
|  - Imagem: Template (como uma classe)                            |
|  - Container: Instancia executavel (como um objeto)              |
|  - Dockerfile: Instrucoes para construir imagem                  |
|  - Docker Compose: Orquestrar multiplos containers               |
|                                                                  |
|  COMANDOS ESSENCIAIS:                                            |
|  - docker build -t nome:tag .                                    |
|  - docker run -d -p host:container nome:tag                      |
|  - docker ps / docker logs / docker stop                         |
|  - docker-compose up / down                                      |
|                                                                  |
|  VANTAGENS:                                                      |
|  - Portabilidade                                                 |
|  - Consistencia entre ambientes                                  |
|  - Isolamento                                                    |
|  - Escalabilidade                                                |
|                                                                  |
+------------------------------------------------------------------+
```

---

Este e o ultimo ficheiro da serie. Boa sorte nos estudos! :)
