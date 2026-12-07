# Daniel Andrade

**Engenheiro de Software Sênior | PHP & Laravel**

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)

Olá! Sou Daniel Andrade, Engenheiro de Software Sênior com mais de 10 anos de experiência em PHP e Laravel, construindo APIs escaláveis, microsserviços e sistemas financeiros.

## 💻 O que eu faço

- Arquitetura de software e APIs REST escaláveis
- Microsserviços, filas e processamento assíncrono (Redis, SQS)
- Sistemas financeiros e integração com meios de pagamento (webhooks)
- Clean Architecture, padrões Service/Repository e SOLID
- Testes automatizados e CI/CD

## 🏛️ Como eu arquiteto sistemas

Em sistemas financeiros, um erro de arquitetura vira prejuízo — por isso organizo cada aplicação em camadas com responsabilidades claras. Este é o fluxo que uso como padrão nos projetos em que atuo como Senior Developer e Tech Lead:

```mermaid
flowchart LR
    HTTP[Cliente HTTP] --> Controller[Controller<br/>Recebe e responde]
    Controller --> Service[Application Service<br/>Orquestra o caso de uso]
    Service --> Domain[Domain<br/>Regras e invariantes]
    Domain --> Ports[Repository / Ports<br/>Contratos de acesso a dados]
    Ports --> Infra[Infraestrutura<br/>MySQL · Redis · SQS · AWS]
    Service --> Queue[Fila SQS<br/>Trabalho assíncrono]
    Queue --> Worker[Worker<br/>Processa em segundo plano]
    Worker --> Infra
```

### Responsabilidade de cada camada

| Camada | Responsabilidade | Não deve |
| --- | --- | --- |
| **Controller** | Receber a requisição HTTP, validar a entrada (via Form Request) e devolver a resposta | Conter regra de negócio ou acesso direto ao banco |
| **Application Service** | Orquestrar o caso de uso: chamar o domínio, os repositórios, as filas e os eventos | Conhecer detalhes de SQL, de HTTP ou do provedor de fila |
| **Domain** | Guardar as regras e invariantes do negócio (entidades, value objects, eventos de domínio) | Depender de framework, banco ou serviços externos |
| **Repository / Ports** | Definir contratos (interfaces) de persistência e de serviços externos | Implementar a tecnologia concreta |
| **Infraestrutura** | Implementar os contratos: Eloquent, MySQL, Redis, SQS, AWS, webhooks | Decidir regras de negócio |

Tudo o que pode demorar ou falhar — envio de webhook, conciliação, notificações — sai do caminho síncrono da requisição e vai para filas (SQS/Redis), processado por workers. A API responde rápido e o trabalho pesado acontece de forma assíncrona e com retry.

## 🧭 Princípios que sigo

### 1. SRP — uma classe, uma responsabilidade

❌ **Ruim:** controller que valida, calcula e persiste:

```php
class ChargeController extends Controller
{
    public function store(Request $request)
    {
        $charge = new Charge();
        $charge->amount = $request->amount;
        $charge->fee = $request->amount * 0.029 + 0.49; // regra de negócio no controller
        $charge->status = 'pending';
        $charge->save();

        return response()->json($charge, 201);
    }
}
```

✅ **Bom:** controller magro, delegando para um service:

```php
class ChargeController extends Controller
{
    public function store(StoreChargeRequest $request, CreateChargeService $service)
    {
        return response()->json($service->execute($request->validated()), 201);
    }
}
```

### 2. Regra de negócio em Service, nunca no controller

❌ **Ruim:** a confirmação de um pagamento espalhada no controller do webhook:

```php
public function webhook(Request $request)
{
    $charge = Charge::find($request->charge_id);
    $charge->status = 'paid'; // decisão de negócio fora do domínio
    $charge->paid_at = now();
    $charge->save();
}
```

✅ **Bom:** o service concentra a decisão e garante consistência:

```php
class ConfirmChargePaymentService
{
    public function execute(Charge $charge): void
    {
        $charge->confirmPayment(); // invariante no domínio
        $this->charges->save($charge);
        $this->events->dispatch(new ChargePaid($charge));
    }
}
```

### 3. Validação em Form Request

❌ **Ruim:** validação inline, misturada com o fluxo do controller:

```php
public function store(Request $request)
{
    $request->validate([
        'amount' => 'required|numeric|min:0.01',
        'customer_id' => 'required|exists:customers,id',
    ]);
    // ...
}
```

✅ **Bom:** a regra de entrada vive num Form Request reutilizável:

```php
class StoreChargeRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'amount' => ['required', 'numeric', 'min:0.01'],
            'customer_id' => ['required', 'exists:customers,id'],
        ];
    }
}
```

### 4. N+1 — eager loading sempre que houver relacionamento em lista

❌ **Ruim:** uma query por cliente ao listar cobranças:

```php
$customers = Customer::all();

foreach ($customers as $customer) {
    echo $customer->charges->count(); // +1 query por cliente
}
```

✅ **Bom:** carregar o relacionamento de uma só vez:

```php
$customers = Customer::with('charges')->paginate(20);

foreach ($customers as $customer) {
    echo $customer->charges->count(); // nenhuma query extra
}
```

### 5. IoC container — depender de abstrações, não de implementações

❌ **Ruim:** o service instancia a implementação concreta:

```php
class CreateChargeService
{
    public function execute(array $data): Charge
    {
        $repository = new EloquentChargeRepository(); // acoplado ao Eloquent
        return $repository->create($data);
    }
}
```

✅ **Bom:** a dependência entra pelo construtor e o container resolve:

```php
class CreateChargeService
{
    public function __construct(
        private ChargeRepositoryInterface $charges,
    ) {}

    public function execute(array $data): Charge
    {
        return $this->charges->create($data);
    }
}

// AppServiceProvider
$this->app->bind(ChargeRepositoryInterface::class, EloquentChargeRepository::class);
```

Trocar o banco, ou o repositório por um fake nos testes, passa a ser uma linha no provider — não uma refatoração.

## 🛠️ Stack principal

- **Backend:** PHP, Laravel, Symfony, Yii
- **Frontend:** ReactJS, Next.js, Vue.js
- **Dados:** MySQL, PostgreSQL, SQL Server, Redis, SQS
- **Infraestrutura:** AWS (EC2, S3, SQS), Docker, GitHub, CI/CD

## 💼 Experiência

- **Senior Developer — SyncPay** (mai/2025 – nov/2026)
- **Tech Lead — Dubpay** (mai/2024 – jun/2025)
- Também atuei em: Proesc, Trade Up, Opah IT, Magna Sistemas, Acordo Online e Liderança Cobranças

## 📫 Contato

- **E-mail:** andradedaniel467@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/profissional-daniel-andradeti
