# Seguranca e Autenticacao

## 1. Autenticacao vs Autorizacao

### Definicoes

```
+----------------------------------------------------------+
|           AUTENTICACAO vs AUTORIZACAO                     |
+----------------------------------------------------------+
|                                                          |
|  AUTENTICACAO (Quem es tu?)                              |
|  +----------------------------------------------------+  |
|  | Processo de VERIFICAR a identidade                 |  |
|  |                                                    |  |
|  | Exemplos:                                          |  |
|  | - Login com username/password                      |  |
|  | - Login com impressao digital                      |  |
|  | - Login com cartao de cidadao                      |  |
|  +----------------------------------------------------+  |
|                                                          |
|  AUTORIZACAO (O que podes fazer?)                        |
|  +----------------------------------------------------+  |
|  | Processo de DETERMINAR permissoes                  |  |
|  |                                                    |  |
|  | Exemplos:                                          |  |
|  | - Admin pode ver todos os utilizadores             |  |
|  | - User so pode ver os seus dados                   |  |
|  | - Guest so pode ver paginas publicas               |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Analogia

```
+----------------------------------------------------------+
|                    ANALOGIA: HOTEL                        |
+----------------------------------------------------------+
|                                                          |
|  AUTENTICACAO = Mostrar identificacao na recepcao        |
|  +----------------------------------------------------+  |
|  |  "Ola, sou o Joao Silva, aqui esta o meu BI"       |  |
|  |  --> Rececionista verifica identidade              |  |
|  |  --> Da-te o cartao do quarto                      |  |
|  +----------------------------------------------------+  |
|                                                          |
|  AUTORIZACAO = O que o cartao permite fazer              |
|  +----------------------------------------------------+  |
|  |  - Quarto 101: ACESSO                              |  |
|  |  - Ginasio: ACESSO (incluido no pacote)            |  |
|  |  - Spa: SEM ACESSO (nao incluido)                  |  |
|  |  - Cozinha: SEM ACESSO (so funcionarios)           |  |
|  +----------------------------------------------------+  |
|                                                          |
+----------------------------------------------------------+
```

### Fluxo Completo

```
+----------------------------------------------------------+
|                    FLUXO DE SEGURANCA                     |
+----------------------------------------------------------+
|                                                          |
|  1. PEDIDO DE ACESSO                                     |
|     Utilizador quer aceder a /admin/dashboard            |
|                           |                              |
|                           v                              |
|  2. AUTENTICACAO                                         |
|     +------------------------------------------------+   |
|     | Tem credenciais validas?                       |   |
|     | - Token JWT valido?                            |   |
|     | - Cookie de sessao valido?                     |   |
|     +------------------------------------------------+   |
|              |                      |                    |
|             NAO                    SIM                   |
|              |                      |                    |
|              v                      v                    |
|     +-------------+        3. AUTORIZACAO               |
|     | 401         |        +------------------------+   |
|     | Unauthorized|        | Tem permissao?         |   |
|     +-------------+        | - E admin?             |   |
|                            | - Tem role correta?    |   |
|                            +------------------------+   |
|                                   |           |         |
|                                  NAO         SIM        |
|                                   |           |         |
|                                   v           v         |
|                            +---------+  +---------+     |
|                            | 403     |  | 200 OK  |     |
|                            |Forbidden|  | Acesso! |     |
|                            +---------+  +---------+     |
|                                                          |
+----------------------------------------------------------+
```

---

## 2. Tipos de Autenticacao

### Comparacao

```
+------------------------------------------------------------------+
|                 TIPOS DE AUTENTICACAO                             |
+------------------------------------------------------------------+
|                                                                  |
|  1. AUTENTICACAO BASICA                                          |
|  +------------------------------------------------------------+  |
|  | - Username:Password em Base64 no header                    |  |
|  | - Simples mas INSEGURO (sem HTTPS)                         |  |
|  | - Nao recomendado para producao                            |  |
|  |                                                            |  |
|  | Header: Authorization: Basic dXNlcjpwYXNz                  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  2. AUTENTICACAO POR COOKIE                                      |
|  +------------------------------------------------------------+  |
|  | - Tradicional em aplicacoes web                            |  |
|  | - Sessao guardada no servidor                              |  |
|  | - Cookie enviado em cada pedido                            |  |
|  |                                                            |  |
|  | Set-Cookie: .AspNetCore.Session=abc123; HttpOnly           |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  3. AUTENTICACAO POR TOKEN (JWT)                                 |
|  +------------------------------------------------------------+  |
|  | - Token auto-contido com informacao do utilizador          |  |
|  | - Stateless (servidor nao guarda sessao)                   |  |
|  | - Ideal para APIs                                          |  |
|  |                                                            |  |
|  | Header: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...      |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  4. API KEY                                                      |
|  +------------------------------------------------------------+  |
|  | - Chave unica por cliente/aplicacao                        |  |
|  | - Simples para integracao entre sistemas                   |  |
|  |                                                            |  |
|  | Header: X-API-Key: sua-chave-secreta                       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  5. OAUTH 2.0                                                    |
|  +------------------------------------------------------------+  |
|  | - Delegacao de autorizacao                                 |  |
|  | - "Login com Google/Facebook/Microsoft"                    |  |
|  | - Mais complexo mas muito seguro                           |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 3. JWT (JSON Web Tokens)

### O que e?

**JWT** e um padrao aberto para transmitir informacao de forma segura entre partes como um objeto JSON.

### Estrutura do JWT

```
+------------------------------------------------------------------+
|                      ESTRUTURA JWT                                |
+------------------------------------------------------------------+
|                                                                  |
|  eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.                           |
|  eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4iLCJhZG1pbiI6dHJ1ZX0.|
|  TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ                      |
|                                                                  |
|  +------------------------+                                      |
|  |       HEADER           |  (Algoritmo + Tipo)                  |
|  +------------------------+                                      |
|  | {                      |                                      |
|  |   "alg": "HS256",      |  <-- Algoritmo de assinatura         |
|  |   "typ": "JWT"         |  <-- Tipo de token                   |
|  | }                      |                                      |
|  +------------------------+                                      |
|            .                                                     |
|  +------------------------+                                      |
|  |       PAYLOAD          |  (Dados/Claims)                      |
|  +------------------------+                                      |
|  | {                      |                                      |
|  |   "sub": "123",        |  <-- ID do utilizador                |
|  |   "name": "Maria",     |  <-- Nome                            |
|  |   "role": "Admin",     |  <-- Role                            |
|  |   "exp": 1516239022    |  <-- Expiracao                       |
|  | }                      |                                      |
|  +------------------------+                                      |
|            .                                                     |
|  +------------------------+                                      |
|  |      SIGNATURE         |  (Verificacao)                       |
|  +------------------------+                                      |
|  | HMACSHA256(            |                                      |
|  |   base64(header) +     |                                      |
|  |   base64(payload),     |                                      |
|  |   secret               |                                      |
|  | )                      |                                      |
|  +------------------------+                                      |
|                                                                  |
+------------------------------------------------------------------+
```

### Fluxo de Autenticacao JWT

```
+------------------------------------------------------------------+
|                    FLUXO JWT                                      |
+------------------------------------------------------------------+
|                                                                  |
|  1. LOGIN                                                        |
|  +-------+                              +--------+               |
|  |Cliente|  -- POST /login -----------> |Servidor|               |
|  |       |     {email, password}        |        |               |
|  +-------+                              +--------+               |
|                                              |                   |
|                                              v                   |
|                                    Valida credenciais            |
|                                    Cria JWT com claims           |
|                                              |                   |
|  +-------+                              +--------+               |
|  |Cliente|  <-- 200 {token: "eyJ..."} --|Servidor|               |
|  +-------+                              +--------+               |
|      |                                                           |
|      | Guarda token                                              |
|      v                                                           |
|  2. PEDIDOS AUTENTICADOS                                         |
|  +-------+                              +--------+               |
|  |Cliente|  -- GET /api/dados --------> |Servidor|               |
|  |       |     Header: Bearer eyJ...    |        |               |
|  +-------+                              +--------+               |
|                                              |                   |
|                                              v                   |
|                                    Valida assinatura JWT         |
|                                    Extrai claims                 |
|                                    Verifica autorizacao          |
|                                              |                   |
|  +-------+                              +--------+               |
|  |Cliente|  <-- 200 {dados...} ---------|Servidor|               |
|  +-------+                              +--------+               |
|                                                                  |
+------------------------------------------------------------------+
```

### Implementacao em ASP.NET Core

#### 1. Configuracao

```csharp
// appsettings.json
{
  "Jwt": {
    "Key": "ChaveSecretaMuitoSeguraComPeloMenos32Caracteres!",
    "Issuer": "MinhaAplicacao",
    "Audience": "MinhaAplicacao",
    "ExpirationMinutes": 60
  }
}
```

#### 2. Configurar Servicos

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Configurar autenticacao JWT
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidAudience = builder.Configuration["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
    };
});

builder.Services.AddAuthorization();

var app = builder.Build();

// Usar autenticacao e autorizacao
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();
```

#### 3. Servico de Geracao de Token

```csharp
public interface ITokenService
{
    string GerarToken(Utilizador utilizador);
}

public class TokenService : ITokenService
{
    private readonly IConfiguration _config;
    
    public TokenService(IConfiguration config)
    {
        _config = config;
    }
    
    public string GerarToken(Utilizador utilizador)
    {
        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.NameIdentifier, utilizador.Id.ToString()),
            new Claim(ClaimTypes.Name, utilizador.Nome),
            new Claim(ClaimTypes.Email, utilizador.Email),
            new Claim(ClaimTypes.Role, utilizador.Role)
        };
        
        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);
        
        var expiracao = DateTime.UtcNow.AddMinutes(
            int.Parse(_config["Jwt:ExpirationMinutes"]!));
        
        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: expiracao,
            signingCredentials: credentials
        );
        
        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

#### 4. Controller de Autenticacao

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly ITokenService _tokenService;
    private readonly IUtilizadorService _utilizadorService;
    
    public AuthController(ITokenService tokenService, IUtilizadorService utilizadorService)
    {
        _tokenService = tokenService;
        _utilizadorService = utilizadorService;
    }
    
    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginDto dto)
    {
        // Validar credenciais
        var utilizador = await _utilizadorService.ValidarCredenciais(dto.Email, dto.Password);
        
        if (utilizador == null)
            return Unauthorized(new { message = "Credenciais invalidas" });
        
        // Gerar token
        var token = _tokenService.GerarToken(utilizador);
        
        return Ok(new { token });
    }
}
```

#### 5. Proteger Endpoints

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProdutosController : ControllerBase
{
    // Endpoint publico
    [HttpGet]
    public async Task<IActionResult> ObterTodos()
    {
        // Qualquer pessoa pode aceder
        return Ok(await _service.ObterTodosAsync());
    }
    
    // Requer autenticacao
    [Authorize]
    [HttpPost]
    public async Task<IActionResult> Criar(ProdutoDto dto)
    {
        // So utilizadores autenticados
        return Ok(await _service.CriarAsync(dto));
    }
    
    // Requer role especifica
    [Authorize(Roles = "Admin")]
    [HttpDelete("{id}")]
    public async Task<IActionResult> Remover(int id)
    {
        // So admins
        await _service.RemoverAsync(id);
        return NoContent();
    }
    
    // Requer uma de varias roles
    [Authorize(Roles = "Admin,Manager")]
    [HttpPut("{id}")]
    public async Task<IActionResult> Atualizar(int id, ProdutoDto dto)
    {
        // Admin OU Manager
        return Ok(await _service.AtualizarAsync(id, dto));
    }
}
```

---

## 4. ASP.NET Core Identity

### O que e?

**ASP.NET Core Identity** e um sistema completo para gestao de utilizadores, incluindo:
- Registo e login
- Roles e claims
- Gestao de passwords
- Autenticacao de dois fatores
- Confirmacao de email

### Configuracao

```csharp
// Instalar pacotes
// Microsoft.AspNetCore.Identity.EntityFrameworkCore

// Classe de utilizador personalizada
public class ApplicationUser : IdentityUser
{
    public string NomeCompleto { get; set; }
    public DateTime DataNascimento { get; set; }
}

// DbContext com Identity
public class AppDbContext : IdentityDbContext<ApplicationUser>
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }
}

// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

builder.Services.AddIdentity<ApplicationUser, IdentityRole>(options =>
{
    // Configurar password
    options.Password.RequireDigit = true;
    options.Password.RequiredLength = 8;
    options.Password.RequireUppercase = true;
    
    // Configurar lockout
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    
    // Configurar utilizador
    options.User.RequireUniqueEmail = true;
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();
```

### Usar Identity

```csharp
[ApiController]
[Route("api/[controller]")]
public class ContaController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly ITokenService _tokenService;
    
    public ContaController(
        UserManager<ApplicationUser> userManager,
        SignInManager<ApplicationUser> signInManager,
        ITokenService tokenService)
    {
        _userManager = userManager;
        _signInManager = signInManager;
        _tokenService = tokenService;
    }
    
    [HttpPost("registar")]
    public async Task<IActionResult> Registar([FromBody] RegistoDto dto)
    {
        var utilizador = new ApplicationUser
        {
            UserName = dto.Email,
            Email = dto.Email,
            NomeCompleto = dto.NomeCompleto
        };
        
        var resultado = await _userManager.CreateAsync(utilizador, dto.Password);
        
        if (!resultado.Succeeded)
            return BadRequest(resultado.Errors);
        
        // Atribuir role padrao
        await _userManager.AddToRoleAsync(utilizador, "User");
        
        return Ok(new { message = "Utilizador criado com sucesso" });
    }
    
    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginDto dto)
    {
        var utilizador = await _userManager.FindByEmailAsync(dto.Email);
        
        if (utilizador == null)
            return Unauthorized();
        
        var resultado = await _signInManager.CheckPasswordSignInAsync(
            utilizador, dto.Password, lockoutOnFailure: true);
        
        if (!resultado.Succeeded)
        {
            if (resultado.IsLockedOut)
                return BadRequest(new { message = "Conta bloqueada" });
            
            return Unauthorized();
        }
        
        var roles = await _userManager.GetRolesAsync(utilizador);
        var token = _tokenService.GerarToken(utilizador, roles);
        
        return Ok(new { token });
    }
}
```

### Criar Roles Iniciais

```csharp
// Servico para inicializar dados
public class DataSeeder
{
    private readonly RoleManager<IdentityRole> _roleManager;
    private readonly UserManager<ApplicationUser> _userManager;
    
    public DataSeeder(
        RoleManager<IdentityRole> roleManager,
        UserManager<ApplicationUser> userManager)
    {
        _roleManager = roleManager;
        _userManager = userManager;
    }
    
    public async Task SeedAsync()
    {
        // Criar roles
        string[] roles = { "Admin", "Manager", "User" };
        
        foreach (var role in roles)
        {
            if (!await _roleManager.RoleExistsAsync(role))
            {
                await _roleManager.CreateAsync(new IdentityRole(role));
            }
        }
        
        // Criar admin inicial
        var adminEmail = "admin@exemplo.com";
        var adminUser = await _userManager.FindByEmailAsync(adminEmail);
        
        if (adminUser == null)
        {
            adminUser = new ApplicationUser
            {
                UserName = adminEmail,
                Email = adminEmail,
                NomeCompleto = "Administrador",
                EmailConfirmed = true
            };
            
            await _userManager.CreateAsync(adminUser, "Admin123!");
            await _userManager.AddToRoleAsync(adminUser, "Admin");
        }
    }
}

// Chamar no Program.cs
using (var scope = app.Services.CreateScope())
{
    var seeder = scope.ServiceProvider.GetRequiredService<DataSeeder>();
    await seeder.SeedAsync();
}
```

---

## 5. Boas Praticas de Seguranca

```
+------------------------------------------------------------------+
|                 BOAS PRATICAS DE SEGURANCA                        |
+------------------------------------------------------------------+
|                                                                  |
|  1. PASSWORDS                                                    |
|  +------------------------------------------------------------+  |
|  | - Nunca guardar em texto simples                           |  |
|  | - Usar hashing (bcrypt, Argon2, PBKDF2)                     |  |
|  | - Exigir complexidade minima                                |  |
|  | - Implementar bloqueio apos tentativas falhadas             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  2. TOKENS                                                       |
|  +------------------------------------------------------------+  |
|  | - Usar HTTPS sempre                                         |  |
|  | - Definir expiracao curta                                   |  |
|  | - Implementar refresh tokens                                |  |
|  | - Validar todos os claims                                   |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  3. ARMAZENAMENTO NO CLIENTE                                     |
|  +------------------------------------------------------------+  |
|  | - Preferir HttpOnly cookies                                 |  |
|  | - Evitar localStorage para tokens sensiveis                 |  |
|  | - Implementar CSRF protection                               |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  4. COMUNICACAO                                                  |
|  +------------------------------------------------------------+  |
|  | - Sempre HTTPS                                              |  |
|  | - Headers de seguranca (HSTS, CSP, etc.)                    |  |
|  | - Validar entrada do utilizador                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  5. PRINCIPIO DO MENOR PRIVILEGIO                                |
|  +------------------------------------------------------------+  |
|  | - Dar apenas as permissoes necessarias                      |  |
|  | - Verificar autorizacao em cada pedido                      |  |
|  | - Registar acessos e tentativas                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## Resumo

```
+------------------------------------------------------------------+
|                    RESUMO - SEGURANCA                             |
+------------------------------------------------------------------+
|                                                                  |
|  AUTENTICACAO = Verificar identidade (quem es tu?)               |
|  AUTORIZACAO = Verificar permissoes (o que podes fazer?)         |
|                                                                  |
|  METODOS COMUNS:                                                 |
|  - Cookie (tradicional web)                                      |
|  - JWT (APIs, stateless)                                         |
|  - OAuth (delegacao, login social)                               |
|                                                                  |
|  JWT:                                                            |
|  - Header.Payload.Signature                                      |
|  - Contem claims (informacao do utilizador)                      |
|  - Assinado digitalmente                                         |
|                                                                  |
|  ASP.NET IDENTITY:                                               |
|  - Sistema completo de gestao de utilizadores                    |
|  - UserManager, SignInManager, RoleManager                       |
|  - Integrado com Entity Framework                                |
|                                                                  |
|  PROTEGER ENDPOINTS:                                             |
|  - [Authorize] - requer autenticacao                             |
|  - [Authorize(Roles = "Admin")] - requer role                    |
|                                                                  |
+------------------------------------------------------------------+
```

---

**Proximo ficheiro:** [10_Docker_Containers.md](./10_Docker_Containers.md)
