# Regras de Negocio em .NET

## 1. O que sao Regras de Negocio?

### Definicao

**Regras de negocio** sao condicoes e logicas que definem como os dados podem ser processados, validados e transformados dentro de um sistema. Representam os requisitos e restricoes do dominio do negocio.

```
+------------------------------------------------------------------+
|                 O QUE SAO REGRAS DE NEGOCIO?                      |
+------------------------------------------------------------------+
|                                                                  |
|  Exemplos do mundo real:                                         |
|                                                                  |
|  LOJA ONLINE                                                     |
|  +------------------------------------------------------------+  |
|  | - Cliente so pode comprar se tiver conta verificada        |  |
|  | - Desconto de 10% para compras acima de 100 EUR            |  |
|  | - Stock deve ser atualizado apos cada venda                |  |
|  | - Pedido so pode ser cancelado ate 24h apos compra         |  |
|  | - Cliente VIP tem frete gratis                             |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  BANCO                                                           |
|  +------------------------------------------------------------+  |
|  | - Saldo nao pode ficar negativo (sem descoberto)           |  |
|  | - Transferencia maxima de 10.000 EUR por dia               |  |
|  | - Conta inativa apos 12 meses sem movimentos               |  |
|  | - Juros de 2% para saldo acima de 5.000 EUR                |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  RECURSOS HUMANOS                                                |
|  +------------------------------------------------------------+  |
|  | - Funcionario so pode tirar ferias apos 6 meses            |  |
|  | - Maximo de 22 dias de ferias por ano                      |  |
|  | - Hora extra paga 50% a mais                               |  |
|  | - Promocao requer avaliacao minima de 4/5                  |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

### Porque sao Importantes?

```
+------------------------------------------------------------------+
|            IMPORTANCIA DAS REGRAS DE NEGOCIO                      |
+------------------------------------------------------------------+
|                                                                  |
|  1. INTEGRIDADE DOS DADOS                                        |
|     Garantem que os dados sao validos e consistentes             |
|                                                                  |
|  2. LOGICA CENTRALIZADA                                          |
|     Evitam duplicacao de codigo e inconsistencias                |
|                                                                  |
|  3. MANUTENCAO FACILITADA                                        |
|     Alteracoes num so lugar afetam todo o sistema                |
|                                                                  |
|  4. TESTABILIDADE                                                |
|     Regras isoladas sao faceis de testar                         |
|                                                                  |
|  5. DOCUMENTACAO VIVA                                            |
|     Codigo expressa claramente as regras do negocio              |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 2. Onde Implementar Regras de Negocio?

### Arquitetura em Camadas

```
+------------------------------------------------------------------+
|          ONDE COLOCAR AS REGRAS DE NEGOCIO?                       |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------------------------------------------------+  |
|  |              PRESENTATION LAYER (UI)                       |  |
|  |                                                            |  |
|  |  [!] NAO colocar regras de negocio aqui!                   |  |
|  |  [x] Apenas validacoes de UI (campo obrigatorio, formato)  |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  +------------------------------------------------------------+  |
|  |              BUSINESS LOGIC LAYER                          |  |
|  |                                                            |  |
|  |  [OK] AQUI e o lugar certo para regras de negocio!         |  |
|  |                                                            |  |
|  |  - Services (PedidoService, ClienteService)                |  |
|  |  - Domain Models (Entidades ricas)                         |  |
|  |  - Validators (FluentValidation)                           |  |
|  |  - Specifications (padrao Specification)                   |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  +------------------------------------------------------------+  |
|  |              DATA ACCESS LAYER                             |  |
|  |                                                            |  |
|  |  [!] NAO colocar regras de negocio aqui!                   |  |
|  |  [x] Apenas acesso a dados (CRUD)                          |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 3. Padroes para Implementar Regras

### 3.1 Services (Mais Comum)

```csharp
// Interface do servico
public interface IPedidoService
{
    Task<ResultadoOperacao> CriarPedidoAsync(CriarPedidoDto dto);
    Task<ResultadoOperacao> CancelarPedidoAsync(int pedidoId);
}

// Implementacao com regras de negocio
public class PedidoService : IPedidoService
{
    private readonly IPedidoRepository _pedidoRepository;
    private readonly IClienteRepository _clienteRepository;
    private readonly IProdutoRepository _produtoRepository;
    
    public PedidoService(
        IPedidoRepository pedidoRepository,
        IClienteRepository clienteRepository,
        IProdutoRepository produtoRepository)
    {
        _pedidoRepository = pedidoRepository;
        _clienteRepository = clienteRepository;
        _produtoRepository = produtoRepository;
    }
    
    public async Task<ResultadoOperacao> CriarPedidoAsync(CriarPedidoDto dto)
    {
        // REGRA 1: Cliente deve existir e estar ativo
        var cliente = await _clienteRepository.ObterPorIdAsync(dto.ClienteId);
        if (cliente == null)
            return ResultadoOperacao.Falha("Cliente nao encontrado");
        
        if (!cliente.Ativo)
            return ResultadoOperacao.Falha("Cliente inativo nao pode fazer pedidos");
        
        // REGRA 2: Verificar stock de todos os produtos
        foreach (var item in dto.Itens)
        {
            var produto = await _produtoRepository.ObterPorIdAsync(item.ProdutoId);
            if (produto == null)
                return ResultadoOperacao.Falha($"Produto {item.ProdutoId} nao encontrado");
            
            if (produto.Stock < item.Quantidade)
                return ResultadoOperacao.Falha($"Stock insuficiente para {produto.Nome}");
        }
        
        // REGRA 3: Calcular total com descontos
        decimal total = CalcularTotal(dto.Itens);
        
        // REGRA 4: Desconto de 10% para compras acima de 100 EUR
        if (total > 100)
        {
            total *= 0.9m; // 10% desconto
        }
        
        // REGRA 5: Cliente VIP tem frete gratis
        decimal frete = cliente.TipoCliente == TipoCliente.VIP ? 0 : 5.99m;
        
        // Criar pedido
        var pedido = new Pedido
        {
            ClienteId = dto.ClienteId,
            Data = DateTime.UtcNow,
            Total = total + frete,
            Frete = frete,
            Status = StatusPedido.Pendente
        };
        
        await _pedidoRepository.AdicionarAsync(pedido);
        
        // REGRA 6: Atualizar stock
        foreach (var item in dto.Itens)
        {
            await _produtoRepository.DiminuirStockAsync(item.ProdutoId, item.Quantidade);
        }
        
        return ResultadoOperacao.Sucesso(pedido.Id);
    }
    
    public async Task<ResultadoOperacao> CancelarPedidoAsync(int pedidoId)
    {
        var pedido = await _pedidoRepository.ObterPorIdAsync(pedidoId);
        
        if (pedido == null)
            return ResultadoOperacao.Falha("Pedido nao encontrado");
        
        // REGRA 7: So pode cancelar ate 24h apos a compra
        var horasDesdeCompra = (DateTime.UtcNow - pedido.Data).TotalHours;
        if (horasDesdeCompra > 24)
            return ResultadoOperacao.Falha("Pedido so pode ser cancelado ate 24 horas apos a compra");
        
        // REGRA 8: Nao pode cancelar pedido ja enviado
        if (pedido.Status == StatusPedido.Enviado)
            return ResultadoOperacao.Falha("Pedido ja foi enviado e nao pode ser cancelado");
        
        pedido.Status = StatusPedido.Cancelado;
        await _pedidoRepository.AtualizarAsync(pedido);
        
        // REGRA 9: Repor stock
        foreach (var item in pedido.Itens)
        {
            await _produtoRepository.AumentarStockAsync(item.ProdutoId, item.Quantidade);
        }
        
        return ResultadoOperacao.Sucesso();
    }
    
    private decimal CalcularTotal(List<ItemPedidoDto> itens)
    {
        // Logica de calculo...
        return itens.Sum(i => i.Preco * i.Quantidade);
    }
}

// Classe auxiliar para resultados
public class ResultadoOperacao
{
    public bool Sucedeu { get; private set; }
    public string Mensagem { get; private set; }
    public object Dados { get; private set; }
    
    public static ResultadoOperacao Sucesso(object dados = null) 
        => new ResultadoOperacao { Sucedeu = true, Dados = dados };
    
    public static ResultadoOperacao Falha(string mensagem) 
        => new ResultadoOperacao { Sucedeu = false, Mensagem = mensagem };
}
```

### 3.2 Domain Models (Entidades Ricas)

```csharp
// Entidade com logica de negocio DENTRO dela
public class ContaBancaria
{
    public int Id { get; private set; }
    public string Numero { get; private set; }
    public decimal Saldo { get; private set; }
    public bool Ativa { get; private set; }
    public DateTime UltimoMovimento { get; private set; }
    
    // Construtor privado - forca uso de metodo de fabrica
    private ContaBancaria() { }
    
    // Metodo de fabrica com validacao
    public static ContaBancaria Criar(string numero)
    {
        if (string.IsNullOrEmpty(numero))
            throw new DomainException("Numero da conta e obrigatorio");
        
        if (numero.Length != 10)
            throw new DomainException("Numero da conta deve ter 10 digitos");
        
        return new ContaBancaria
        {
            Numero = numero,
            Saldo = 0,
            Ativa = true,
            UltimoMovimento = DateTime.UtcNow
        };
    }
    
    // REGRA: Deposito deve ser positivo
    public void Depositar(decimal valor)
    {
        if (!Ativa)
            throw new DomainException("Conta inativa");
        
        if (valor <= 0)
            throw new DomainException("Valor de deposito deve ser positivo");
        
        Saldo += valor;
        UltimoMovimento = DateTime.UtcNow;
    }
    
    // REGRA: Nao pode ficar com saldo negativo
    public void Levantar(decimal valor)
    {
        if (!Ativa)
            throw new DomainException("Conta inativa");
        
        if (valor <= 0)
            throw new DomainException("Valor de levantamento deve ser positivo");
        
        if (valor > Saldo)
            throw new DomainException("Saldo insuficiente");
        
        // REGRA: Limite diario de 1000 EUR (simplificado)
        if (valor > 1000)
            throw new DomainException("Limite diario de levantamento excedido");
        
        Saldo -= valor;
        UltimoMovimento = DateTime.UtcNow;
    }
    
    // REGRA: Conta inativa apos 12 meses sem movimento
    public void VerificarInatividade()
    {
        var mesesSemMovimento = (DateTime.UtcNow - UltimoMovimento).TotalDays / 30;
        if (mesesSemMovimento >= 12)
        {
            Ativa = false;
        }
    }
    
    // REGRA: Transferencia entre contas
    public void TransferirPara(ContaBancaria destino, decimal valor)
    {
        if (destino == null)
            throw new DomainException("Conta de destino invalida");
        
        if (destino.Id == this.Id)
            throw new DomainException("Nao pode transferir para a mesma conta");
        
        this.Levantar(valor);
        destino.Depositar(valor);
    }
}

// Excecao de dominio personalizada
public class DomainException : Exception
{
    public DomainException(string message) : base(message) { }
}
```

### 3.3 Validators (FluentValidation)

```csharp
// Instalar: dotnet add package FluentValidation

using FluentValidation;

// DTO de entrada
public class CriarClienteDto
{
    public string Nome { get; set; }
    public string Email { get; set; }
    public string NIF { get; set; }
    public DateTime DataNascimento { get; set; }
    public string Telefone { get; set; }
}

// Validador com regras
public class CriarClienteValidator : AbstractValidator<CriarClienteDto>
{
    public CriarClienteValidator()
    {
        // REGRA: Nome obrigatorio, 3-100 caracteres
        RuleFor(x => x.Nome)
            .NotEmpty().WithMessage("Nome e obrigatorio")
            .MinimumLength(3).WithMessage("Nome deve ter pelo menos 3 caracteres")
            .MaximumLength(100).WithMessage("Nome deve ter no maximo 100 caracteres");
        
        // REGRA: Email valido e obrigatorio
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email e obrigatorio")
            .EmailAddress().WithMessage("Email invalido");
        
        // REGRA: NIF com 9 digitos
        RuleFor(x => x.NIF)
            .NotEmpty().WithMessage("NIF e obrigatorio")
            .Matches(@"^\d{9}$").WithMessage("NIF deve ter 9 digitos");
        
        // REGRA: Cliente deve ser maior de 18 anos
        RuleFor(x => x.DataNascimento)
            .Must(BeAtLeast18YearsOld).WithMessage("Cliente deve ter pelo menos 18 anos");
        
        // REGRA: Telefone portugues (opcional)
        RuleFor(x => x.Telefone)
            .Matches(@"^(\+351)?9\d{8}$")
            .When(x => !string.IsNullOrEmpty(x.Telefone))
            .WithMessage("Telefone portugues invalido");
    }
    
    private bool BeAtLeast18YearsOld(DateTime dataNascimento)
    {
        var hoje = DateTime.Today;
        var idade = hoje.Year - dataNascimento.Year;
        
        if (dataNascimento.Date > hoje.AddYears(-idade))
            idade--;
        
        return idade >= 18;
    }
}

// Usar no controller
[ApiController]
[Route("api/[controller]")]
public class ClientesController : ControllerBase
{
    private readonly IValidator<CriarClienteDto> _validator;
    private readonly IClienteService _service;
    
    public ClientesController(
        IValidator<CriarClienteDto> validator, 
        IClienteService service)
    {
        _validator = validator;
        _service = service;
    }
    
    [HttpPost]
    public async Task<IActionResult> Criar(CriarClienteDto dto)
    {
        // Validar
        var resultado = await _validator.ValidateAsync(dto);
        
        if (!resultado.IsValid)
        {
            return BadRequest(resultado.Errors.Select(e => e.ErrorMessage));
        }
        
        // Criar cliente
        var cliente = await _service.CriarAsync(dto);
        return CreatedAtAction(nameof(ObterPorId), new { id = cliente.Id }, cliente);
    }
}

// Registar no Program.cs
builder.Services.AddScoped<IValidator<CriarClienteDto>, CriarClienteValidator>();
```

### 3.4 Specification Pattern

```csharp
// Interface base para especificacoes
public interface ISpecification<T>
{
    bool IsSatisfiedBy(T entity);
    Expression<Func<T, bool>> ToExpression();
}

// Classe base
public abstract class Specification<T> : ISpecification<T>
{
    public abstract Expression<Func<T, bool>> ToExpression();
    
    public bool IsSatisfiedBy(T entity)
    {
        return ToExpression().Compile()(entity);
    }
    
    // Combinar especificacoes
    public Specification<T> And(Specification<T> other)
    {
        return new AndSpecification<T>(this, other);
    }
    
    public Specification<T> Or(Specification<T> other)
    {
        return new OrSpecification<T>(this, other);
    }
}

// Especificacoes concretas
public class ClienteAtivoSpec : Specification<Cliente>
{
    public override Expression<Func<Cliente, bool>> ToExpression()
    {
        return cliente => cliente.Ativo;
    }
}

public class ClienteVIPSpec : Specification<Cliente>
{
    public override Expression<Func<Cliente, bool>> ToExpression()
    {
        return cliente => cliente.TipoCliente == TipoCliente.VIP;
    }
}

public class ClienteComComprasRecentesSpec : Specification<Cliente>
{
    private readonly int _dias;
    
    public ClienteComComprasRecentesSpec(int dias)
    {
        _dias = dias;
    }
    
    public override Expression<Func<Cliente, bool>> ToExpression()
    {
        var dataLimite = DateTime.UtcNow.AddDays(-_dias);
        return cliente => cliente.UltimaCompra >= dataLimite;
    }
}

// Uso
var clienteAtivoEVIP = new ClienteAtivoSpec().And(new ClienteVIPSpec());
var clientesElegiveis = _context.Clientes.Where(clienteAtivoEVIP.ToExpression());
```

---

## 4. Validacao em Diferentes Camadas

```
+------------------------------------------------------------------+
|            VALIDACAO EM CAMADAS                                   |
+------------------------------------------------------------------+
|                                                                  |
|  UI/FRONTEND                                                     |
|  +------------------------------------------------------------+  |
|  | - Campo obrigatorio                                        |  |
|  | - Formato de email                                         |  |
|  | - Tamanho minimo/maximo                                    |  |
|  | - Feedback imediato ao utilizador                          |  |
|  |                                                            |  |
|  | <input required minlength="3" type="email" />              |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  API/CONTROLLER                                                  |
|  +------------------------------------------------------------+  |
|  | - Validar DTOs de entrada                                  |  |
|  | - Data Annotations / FluentValidation                      |  |
|  | - Retornar 400 Bad Request se invalido                     |  |
|  |                                                            |  |
|  | [Required] public string Nome { get; set; }                |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  BUSINESS LAYER (Service)                                        |
|  +------------------------------------------------------------+  |
|  | - Regras de negocio                                        |  |
|  | - Validacoes que dependem do estado atual                  |  |
|  | - Validacoes que precisam de dados da BD                   |  |
|  |                                                            |  |
|  | if (cliente.Saldo < valor) throw ...                       |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  DOMAIN LAYER (Entidade)                                         |
|  +------------------------------------------------------------+  |
|  | - Invariantes da entidade                                  |  |
|  | - Regras que SEMPRE devem ser verdade                      |  |
|  |                                                            |  |
|  | private set para propriedades                              |  |
|  | Validacao no construtor                                    |  |
|  +------------------------------------------------------------+  |
|                              |                                   |
|                              v                                   |
|  DATABASE                                                        |
|  +------------------------------------------------------------+  |
|  | - Constraints (NOT NULL, UNIQUE, CHECK)                    |  |
|  | - Foreign Keys                                             |  |
|  | - Ultima linha de defesa                                   |  |
|  +------------------------------------------------------------+  |
|                                                                  |
+------------------------------------------------------------------+
```

---

## 5. Exemplo Completo: Sistema de Ferias

```csharp
// ENTIDADE
public class Funcionario
{
    public int Id { get; private set; }
    public string Nome { get; private set; }
    public DateTime DataAdmissao { get; private set; }
    public int DiasDeFerias { get; private set; }
    
    private readonly List<PedidoFerias> _pedidosFerias = new();
    public IReadOnlyCollection<PedidoFerias> PedidosFerias => _pedidosFerias;
    
    public int MesesDeEmpresa => 
        (DateTime.Today.Year - DataAdmissao.Year) * 12 + 
        DateTime.Today.Month - DataAdmissao.Month;
    
    public int DiasUsadosNoAno(int ano) =>
        _pedidosFerias
            .Where(p => p.DataInicio.Year == ano && p.Status == StatusPedido.Aprovado)
            .Sum(p => p.NumeroDias);
    
    // REGRA: Maximo 22 dias por ano
    public int DiasDisponiveis(int ano) => 22 - DiasUsadosNoAno(ano);
}

public class PedidoFerias
{
    public int Id { get; private set; }
    public int FuncionarioId { get; private set; }
    public DateTime DataInicio { get; private set; }
    public DateTime DataFim { get; private set; }
    public StatusPedido Status { get; private set; }
    
    public int NumeroDias => (DataFim - DataInicio).Days + 1;
}

public enum StatusPedido { Pendente, Aprovado, Rejeitado }

// SERVICE COM REGRAS
public class FeriasService : IFeriasService
{
    private readonly IFuncionarioRepository _funcionarioRepo;
    private readonly IPedidoFeriasRepository _pedidoRepo;
    
    public async Task<ResultadoOperacao> SolicitarFeriasAsync(SolicitarFeriasDto dto)
    {
        var funcionario = await _funcionarioRepo.ObterComFeriasAsync(dto.FuncionarioId);
        
        if (funcionario == null)
            return ResultadoOperacao.Falha("Funcionario nao encontrado");
        
        // REGRA 1: Minimo 6 meses de empresa para tirar ferias
        if (funcionario.MesesDeEmpresa < 6)
            return ResultadoOperacao.Falha(
                "Funcionario deve ter pelo menos 6 meses de empresa para tirar ferias");
        
        // REGRA 2: Data inicio deve ser futura
        if (dto.DataInicio <= DateTime.Today)
            return ResultadoOperacao.Falha("Data de inicio deve ser futura");
        
        // REGRA 3: Data fim deve ser posterior a data inicio
        if (dto.DataFim < dto.DataInicio)
            return ResultadoOperacao.Falha("Data de fim deve ser posterior a data de inicio");
        
        var diasSolicitados = (dto.DataFim - dto.DataInicio).Days + 1;
        
        // REGRA 4: Minimo 5 dias, maximo 22 dias por pedido
        if (diasSolicitados < 5)
            return ResultadoOperacao.Falha("Minimo de 5 dias por pedido de ferias");
        
        if (diasSolicitados > 22)
            return ResultadoOperacao.Falha("Maximo de 22 dias por pedido de ferias");
        
        // REGRA 5: Nao pode exceder dias disponiveis no ano
        var anoFerias = dto.DataInicio.Year;
        var diasDisponiveis = funcionario.DiasDisponiveis(anoFerias);
        
        if (diasSolicitados > diasDisponiveis)
            return ResultadoOperacao.Falha(
                $"Dias insuficientes. Disponiveis: {diasDisponiveis}, Solicitados: {diasSolicitados}");
        
        // REGRA 6: Nao pode sobrepor com outras ferias aprovadas
        var temSobreposicao = funcionario.PedidosFerias
            .Where(p => p.Status == StatusPedido.Aprovado)
            .Any(p => dto.DataInicio <= p.DataFim && dto.DataFim >= p.DataInicio);
        
        if (temSobreposicao)
            return ResultadoOperacao.Falha("Ja existe um pedido de ferias aprovado neste periodo");
        
        // REGRA 7: Deve solicitar com pelo menos 15 dias de antecedencia
        var diasAteInicio = (dto.DataInicio - DateTime.Today).Days;
        if (diasAteInicio < 15)
            return ResultadoOperacao.Falha("Deve solicitar ferias com pelo menos 15 dias de antecedencia");
        
        // Todas as regras passaram - criar pedido
        var pedido = new PedidoFerias
        {
            FuncionarioId = dto.FuncionarioId,
            DataInicio = dto.DataInicio,
            DataFim = dto.DataFim,
            Status = StatusPedido.Pendente
        };
        
        await _pedidoRepo.AdicionarAsync(pedido);
        
        return ResultadoOperacao.Sucesso(pedido.Id);
    }
}
```

---

## Resumo

```
+------------------------------------------------------------------+
|                RESUMO - REGRAS DE NEGOCIO                         |
+------------------------------------------------------------------+
|                                                                  |
|  REGRAS DE NEGOCIO = Logica que define como o sistema funciona   |
|                                                                  |
|  ONDE IMPLEMENTAR:                                               |
|  - Services (mais comum)                                         |
|  - Domain Models (entidades ricas)                               |
|  - Validators (FluentValidation)                                 |
|  - Specifications (consultas complexas)                          |
|                                                                  |
|  BOAS PRATICAS:                                                  |
|  - Centralizar regras na camada de negocio                       |
|  - Validar em multiplas camadas (defesa em profundidade)         |
|  - Retornar mensagens claras de erro                             |
|  - Testar cada regra isoladamente                                |
|  - Documentar regras complexas                                   |
|                                                                  |
+------------------------------------------------------------------+
```
