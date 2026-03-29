# Code Review Report: Asp.Net-Core-Base

**Repository:** `escolaparaprogramadores/Asp.Net-Core-Base`  
**Reviewer:** Devin (Senior Software Engineer & Architecture Reviewer)  
**Date:** 2026-03-29  

---

## Project Overview

ASP.NET Core 2.1 Web API project with a user registration/authentication system (SignUp, SignIn, Profile). The solution is organized into three main projects:

- **Domain** - Entities, DTOs, security, token generation, middleware
- **Infra** - EF Core repositories, ADO.NET repositories, DB context, mappings
- **webapi** - Controllers, Startup/DI configuration
- **Desafio.Teste** - Test project (empty)

---

## Issues Found

---

### 1. Exposed Credentials in `appsettings.json`

- **Severity:** CRITICAL
- **Location:** `webapi/appsettings.json` (lines 2-4)
- **Problem:** Production database credentials and Azure Storage connection strings with account keys are committed to version control in plain text:
  ```json
  "StorageConnectionString": "...AccountKey=oDzsUoYVSie7iyYXw0qFb+HXinlUWGFB/jv8Y0je6d78Y8J1xWwu/3chDpj8AUZCHdZaZv1JfHRWuK1Cus2MKA==..."
  "ConnectionString": "Server=den1.mssql8.gear.host,1433;Database=quadri2;User ID=quadri2;Password=qwe,1324"
  ```
- **Suggestion:** Immediately rotate these credentials. Use `appsettings.Development.json` (gitignored), User Secrets, or environment variables. Never commit secrets to source control.
- **Refactored Example:**
  ```json
  {
    "ConnectionStrings": {
      "ConnectionString": ""
    },
    "StorageConnectionString": ""
  }
  ```
  Use `dotnet user-secrets set "ConnectionStrings:ConnectionString" "Server=..."` for local development.

---

### 2. Controllers Depend on Concrete Implementations Instead of Interfaces (SOLID/DIP Violation)

- **Severity:** CRITICAL
- **Location:** `SingInController`, `SingUpController`, `ProfileController`
- **Problem:** All controllers inject `UsuarioRepository` (concrete class) and `UsuarioRepositoryADO` (concrete class) directly instead of interfaces. This violates the **Dependency Inversion Principle** (DIP) and makes unit testing impossible without hitting the database.
  ```csharp
  // SingInController.cs:16
  private readonly UsuarioRepository _usuarioRepository;
  
  // SingUpController.cs:15-16
  private readonly UsuarioRepository _usuarioRepository;
  private readonly UsuarioRepositoryADO _usuarioRepositoryADO;
  ```
- **Suggestion:** Inject `IUsuarioRepository` instead. Create an interface for the ADO repository as well. Register interfaces in DI container.
- **Refactored Example:**
  ```csharp
  public class SingInController : Controller
  {
      private readonly IUsuarioRepository _usuarioRepository;
      public SingInController(IUsuarioRepository usuarioRepository) 
          => _usuarioRepository = usuarioRepository;
  }
  ```
  ```csharp
  // Startup.cs
  services.AddTransient<IUsuarioRepository, UsuarioRepository>();
  ```

---

### 3. Business Logic in Controllers (Clean Architecture / DDD Violation)

- **Severity:** CRITICAL
- **Location:** `SingInController.Post()`, `SingUpController.Post()`, `SingUpController.PostADO()`, `ProfileController.Get()`
- **Problem:** Controllers contain business rules that should live in Domain Services or Use Cases:
  - **SingInController.Post()**: Password hashing, email/password validation, token generation, last login update - all in a single controller method.
  - **SingUpController.Post()**: Email validation, user creation with password hashing and token generation, phone association loop.
  - **ProfileController.Get()**: Manual token comparison for authorization, session timeout calculation (30-minute hardcoded).
- **Suggestion:** Create domain services (e.g., `AuthenticationService`, `UserRegistrationService`, `SessionValidationService`) to encapsulate these business rules. Controllers should only orchestrate.
- **Refactored Example:**
  ```csharp
  // Domain/Services/AuthenticationService.cs
  public class AuthenticationService
  {
      private readonly IUsuarioRepository _repository;
      private readonly Hash _hash;

      public AuthenticationService(IUsuarioRepository repository, Hash hash)
      {
          _repository = repository;
          _hash = hash;
      }

      public AuthResult Authenticate(string email, string password)
      {
          if (string.IsNullOrEmpty(email) || string.IsNullOrEmpty(password))
              return AuthResult.Fail("Credentials required");

          var encryptedPassword = _hash.CriptografarSenha(password);
          var user = _repository.GetUserByEmail(email);

          if (user == null || encryptedPassword != user.Senha)
              return AuthResult.Fail("Unauthorized");

          return AuthResult.Success(user);
      }
  }
  ```
  ```csharp
  // Controller becomes thin:
  [HttpPost]
  public IActionResult Post([FromBody] LoginRequest request)
  {
      var result = _authService.Authenticate(request.Email, request.Senha);
      if (!result.IsSuccess)
          return Unauthorized(new { message = result.ErrorMessage });

      return Ok(result.User);
  }
  ```

---

### 4. Missing Application/Use Case Layer

- **Severity:** HIGH
- **Location:** Project architecture (entire solution)
- **Problem:** There is no Application layer. The architecture jumps directly from Presentation (Controllers) to Infrastructure (Repositories). Clean Architecture requires:
  - **Domain**: Entities, Domain Services, Value Objects
  - **Application**: Use Cases, DTOs, Application Services
  - **Infrastructure**: Repositories, External Services
  - **Presentation**: Controllers, ViewModels
  
  Currently, DTOs are in the Domain project (and excluded via `.csproj`), business logic lives in controllers, and there's no orchestration layer.
- **Suggestion:** Create an `Application` project containing Use Cases (e.g., `SignInUseCase`, `SignUpUseCase`, `GetProfileUseCase`). Move DTOs there. Repository interfaces should be defined in the Domain layer, not Infra.

---

### 5. Repository Interfaces in Infrastructure Layer (Clean Architecture Violation)

- **Severity:** HIGH
- **Location:** `Infra/Interfaces/Repository/IUsuarioRepository.cs`, `Infra/Interfaces/RepositoryBase/IRepositoryBase.cs`
- **Problem:** Repository interfaces are defined in the `Infra` project. According to Clean Architecture, interfaces (abstractions) must be defined in the Domain or Application layer. The Infrastructure layer should only contain implementations.
- **Suggestion:** Move `IUsuarioRepository` and `IRepositoryBase<T>` to the `Domain` project under a `Domain.Interfaces` namespace.

---

### 6. `UsuarioRepository` Methods Not Declared in Interface

- **Severity:** HIGH
- **Location:** `Infra/Repositories/UsuarioRepository.cs`
- **Problem:** `UsuarioRepository` has methods `GetUserByEmail()`, `GetUserById()`, `GetAllUsers()`, and `ValidarEmail()` that are NOT declared in `IUsuarioRepository`. The interface is empty (inherits only `IRepositoryBase<Usuario>` with generic CRUD). Controllers use these methods but depend on the concrete class to access them.
  ```csharp
  // IUsuarioRepository.cs - EMPTY interface
  public interface IUsuarioRepository : IRepositoryBase<Usuario>
  {
  }
  ```
- **Suggestion:** Add all custom methods to the interface:
  ```csharp
  public interface IUsuarioRepository : IRepositoryBase<Usuario>
  {
      Usuario GetUserByEmail(string email);
      Usuario GetUserById(Guid id);
      List<Usuario> GetAllUsers();
      bool ValidarEmail(string email);
  }
  ```

---

### 7. `TokenGenerator.GetToken()` Uses `dynamic` Parameter

- **Severity:** HIGH
- **Location:** `Domain/TokenGenerator/TokenGenerator.cs:12`
- **Problem:** The `signingConfigurations` parameter is typed as `dynamic`, which bypasses compile-time type checking and can cause runtime failures:
  ```csharp
  public static string GetToken(Usuario usuario, TokenConfiguration tokenConfigurations, dynamic signingConfigurations)
  ```
  There is also a `SigningConfigurations` class in the Domain project and a different one in webapi with different properties - this `dynamic` usage hides a type mismatch.
- **Suggestion:** Use the proper type. Unify or properly reference the signing configuration class:
  ```csharp
  public static string GetToken(Usuario usuario, TokenConfiguration tokenConfigurations, SigningConfigurations signingConfigurations)
  ```

---

### 8. Duplicate `SigningConfigurations` Class

- **Severity:** HIGH
- **Location:** `Domain/TokenGenerator/SigningConfigurations.cs` and `webapi/SigningConfigurations.cs`
- **Problem:** Two completely different `SigningConfigurations` classes exist in different namespaces:
  - **Domain version**: Only has `SigningCredentials` property (no key generation)
  - **webapi version**: Has `Key` and `SigningCredentials` properties (generates RSA key in constructor)
  
  The `dynamic` parameter in `TokenGenerator.GetToken()` hides this inconsistency. The Startup injects the webapi version, but the Domain knows about its own version.
- **Suggestion:** Keep only ONE `SigningConfigurations` class in the Domain layer. Move the key generation logic there. Remove the webapi duplicate.

---

### 9. Anemic Domain Model

- **Severity:** HIGH
- **Location:** `Domain/Models/Entities/Usuario.cs`, `Telefone.cs`, `UsuarioTelefone.cs`
- **Problem:** Entities are essentially data bags with public getters/setters and no encapsulation. All properties are `{ get; set; }` with no validation, no invariants, no domain behavior. The `Usuario` constructor does too much (creates IDs, handles dates, builds child collections) but the entity itself has no business methods like `ChangePassword()`, `ValidateCredentials()`, `IsSessionExpired()`, etc.
- **Suggestion:** Introduce proper encapsulation:
  ```csharp
  public class Usuario
  {
      public Guid Id { get; private set; }
      public string Nome { get; private set; }
      public string Email { get; private set; }
      public string Senha { get; private set; }
      // ...

      public bool IsSessionExpired(int timeoutMinutes = 30)
          => (DateTime.UtcNow - DataUltimoLogin).TotalMinutes > timeoutMinutes;

      public void UpdateLastLogin()
          => DataUltimoLogin = DateTime.UtcNow;

      public bool ValidatePassword(string hashedPassword)
          => Senha == hashedPassword;
  }
  ```

---

### 10. Middleware in Domain Layer with Wrong Namespace

- **Severity:** HIGH
- **Location:** `Domain/Middleware/Middleware.cs`
- **Problem:** Multiple violations:
  1. **Wrong layer**: Middleware is HTTP infrastructure - it should NOT be in the Domain project.
  2. **Wrong namespace**: The file is in the Domain project but declares `namespace webapi`.
  3. **Multiple classes in one file**: `Middleware`, `MiddlewareExtensions`, and `TokenCapture` are all in the same file, with `MiddlewareExtensions` and `TokenCapture` outside any namespace.
  4. **`TokenCapture` class**: Iterates all headers to find Authorization instead of using `httpContext.Request.Headers["Authorization"]`.
- **Suggestion:** Move to the webapi project. Split into separate files. Fix the token capture:
  ```csharp
  public static string CapturarToken(HttpContext httpContext)
  {
      var authHeader = httpContext.Request.Headers["Authorization"].FirstOrDefault();
      return authHeader?.Replace("Bearer ", "").Trim() ?? string.Empty;
  }
  ```

---

### 11. `NoAuthorize` Returns `object` Instead of `IActionResult`

- **Severity:** MEDIUM
- **Location:** `Domain/Authorize/NoAuthorize.cs`
- **Problem:** HTTP response construction lives in the Domain layer, which violates Clean Architecture. The Domain should not know about `Microsoft.AspNetCore.Mvc.ObjectResult`. Methods return `object` instead of proper `IActionResult`, losing type safety.
- **Suggestion:** Remove this class from Domain. Use standard ASP.NET Core `Unauthorized()` results in controllers. If you need custom error responses, create a response factory in the webapi project.

---

### 12. `RepositoryBase` Calls `SaveChanges()` Per Operation (Unit of Work Violation)

- **Severity:** HIGH
- **Location:** `Infra/Repositories/RepositoryBase.cs:15-20, 31-35, 40-44`
- **Problem:** Each repository method (`Add`, `Remove`, `Update`) calls `SaveChanges()` independently. This breaks the Unit of Work pattern - if you need to add a user AND their phones in one transaction, each `SaveChanges()` creates a separate transaction.
  ```csharp
  public TEntity Add(TEntity obj)
  {
      _contex.Add(obj);
      _contex.SaveChanges(); // Immediate save - no transaction control
      return obj;
  }
  ```
- **Suggestion:** Implement the Unit of Work pattern. Let `SaveChanges()` be called once at the end of the use case:
  ```csharp
  public interface IUnitOfWork
  {
      Task<int> CommitAsync();
  }
  
  // Repository only stages changes:
  public TEntity Add(TEntity obj)
  {
      _context.Add(obj);
      return obj;
  }
  
  // Use Case commits:
  public async Task Execute(...)
  {
      _repository.Add(user);
      _repository.Add(phone);
      await _unitOfWork.CommitAsync(); // Single transaction
  }
  ```

---

### 13. `AdoConexao` - Static Connection, Swallowed Exceptions, Broken Dispose

- **Severity:** CRITICAL
- **Location:** `Infra/RepositoriesADO/AdoConexao.cs`
- **Problem:** Multiple severe issues:
  1. **Static `SqlConnection`** (line 10): `private static SqlConnection conn = null;` - Shared across all instances/threads. Causes race conditions and connection corruption in a web application.
  2. **`throw e;`** (lines 29, 64, 86, 109): Loses the original stack trace. Should be `throw;`.
  3. **Broken `Dispose()`** (line 113-116): Calls `GC.SuppressFinalize` but does NOT close/dispose the connection. Implements `IDisposable` incorrectly.
  4. **Connection not closed on error in `ExecutarConsulta`** (line 68-88): If the query fails, `FecharConexao()` is never called.
  5. **`ExecutarConsulta` returns open `SqlDataReader`** but the connection is left open.
- **Refactored Example:**
  ```csharp
  public class AdoConexao : IDisposable
  {
      private SqlConnection _conn;
      private readonly string _connectionString;

      public AdoConexao(string connectionString)
      {
          _connectionString = connectionString;
          _conn = new SqlConnection(_connectionString);
          _conn.Open();
      }

      public void Dispose()
      {
          _conn?.Close();
          _conn?.Dispose();
          _conn = null;
      }
  }
  ```

---

### 14. `AdoRepository` - Silent Exception Swallowing, Dead Code

- **Severity:** CRITICAL
- **Location:** `Infra/RepositoriesADO/AdoRepository.cs`
- **Problem:**
  1. **Silent catch** (line 94-97): `DeleteGradeoperacao` catches all exceptions and silently swallows them - data corruption goes unnoticed:
     ```csharp
     catch(Exception ex)
     {
         // EMPTY - errors are silently ignored!
     }
     ```
  2. **Dead code**: `var teste = "";` (line 35) is unused.
  3. **Deprecated API**: `ConfigurationSettings.AppSettings.Get()` (line 12) is obsolete.
  4. **No transactions**: Two deletes on related tables (`Ope_GradeOperacaoOnibus` and `Ope_GradeOperacao`) happen without a transaction - partial deletes are possible.
  5. **Different namespace**: `NewsGPS.Repository.ADO` - appears to be copy-pasted from another project.
- **Suggestion:** Delete this file if it's not used in the current project. If needed, wrap in a transaction, handle exceptions properly, remove dead code.

---

### 15. `UsuarioRepositoryADO` - Empty Catch Blocks, No Transactions

- **Severity:** HIGH
- **Location:** `Infra/RepositoriesADO/UsuarioRepositoryADO.cs`
- **Problem:**
  1. **Empty catch blocks** (lines 54-57, 87-90, 118-120): All ADO operations silently swallow exceptions. If the insert fails, the method returns as if it succeeded.
  2. **No transaction across `AddUsuario` + `AddTelefone` + `AddTelefoneUsuario`**: In `SingUpController.PostADO()`, these are called separately. If `AddTelefone` fails, the user is created without phones - data inconsistency.
  3. **New connection per operation**: Each method creates its own `AdoConexao`, opening a new database connection. The signup flow opens 1 + N*2 connections (1 for user, N for phones, N for user-phone relations).
  4. **Unused variable** (line 145): `var teste = result.HasRows;`
- **Suggestion:** Use a single connection with explicit transaction for the entire signup:
  ```csharp
  using (var conn = new SqlConnection(connectionString))
  using (var transaction = conn.BeginTransaction())
  {
      try
      {
          // All inserts here with same connection + transaction
          transaction.Commit();
      }
      catch
      {
          transaction.Rollback();
          throw;
      }
  }
  ```

---

### 16. `BaseAdoRepository` - Throws `NotImplementedException`

- **Severity:** MEDIUM
- **Location:** `Infra/RepositoriesADO/BaseAdoRepository.cs`
- **Problem:** Virtual methods throw `NotImplementedException`. This is a code smell - if subclasses forget to override, they get runtime exceptions. This is not a proper abstract base class pattern.
- **Suggestion:** Make the class and methods `abstract`:
  ```csharp
  public abstract class BaseAdoRepository<T> : IDisposable where T : class
  {
      protected abstract void Inserir(T objeto);
      protected abstract void Alterar(T objeto);
      // ...
  }
  ```

---

### 17. `Hash` Class - Weak Hashing, Code Duplication

- **Severity:** HIGH
- **Location:** `Domain/SecurityHash/Hash.cs`
- **Problem:**
  1. **No salt**: Passwords are hashed with SHA-512 without salt. This is vulnerable to rainbow table attacks. SHA-512 alone is NOT suitable for password hashing.
  2. **Duplicated code**: `CriptografarSenha()` and `VerificarSenha()` contain identical hashing logic (lines 12-22 and 28-34). The verification method re-implements hashing instead of calling `CriptografarSenha()`.
  3. **`SHA512Managed` is obsolete** in newer .NET versions.
- **Suggestion:** Use `BCrypt` or `PBKDF2` (via `Rfc2898DeriveBytes`) for password hashing. At minimum, eliminate the duplication:
  ```csharp
  public bool VerificarSenha(string senhaDigitada, string senhaCadastrada)
  {
      return CriptografarSenha(senhaDigitada) == senhaCadastrada;
  }
  ```
  Better: Use BCrypt.NET:
  ```csharp
  public string CriptografarSenha(string senha) => BCrypt.Net.BCrypt.HashPassword(senha);
  public bool VerificarSenha(string senha, string hash) => BCrypt.Net.BCrypt.Verify(senha, hash);
  ```

---

### 18. Manual Token-Based Session Management in `ProfileController`

- **Severity:** HIGH
- **Location:** `webapi/Controllers/ProfileController.cs:17-38`
- **Problem:** Despite configuring JWT authentication in Startup.cs, `ProfileController` implements manual token comparison and session timeout:
  ```csharp
  var tokenCapturado = TokenCapture.CapturarToken(HttpContext);
  if (tokenCapturado != usuario.Token || string.IsNullOrEmpty(tokenCapturado))
      return NoAuthorize.DenyAccess();
  if (sessaosUario > 30) // Hardcoded 30 minutes
      return NoAuthorize.LogOut();
  ```
  This bypasses the built-in JWT middleware and `[Authorize]` attribute. The 30-minute timeout is hardcoded. Also, the JWT already has an expiration (`tokenConfigurations.Seconds = 1200000`), making this redundant and inconsistent.
- **Suggestion:** Use `[Authorize]` attribute and let the JWT middleware handle token validation. Remove manual token checking. If session timeout is needed, configure it via JWT expiration.

---

### 19. `Usuario` Entity Constructor Has Too Many Responsibilities

- **Severity:** MEDIUM
- **Location:** `Domain/Models/Entities/Usuario.cs:14-26`
- **Problem:** The constructor handles: ID generation, property assignment, date assignment (3 separate calls), and phone collection building. The `AdicionarUsuarioTelefone` method modifies `Telefones` as a side effect while returning `UsuarioTelefones`.
- **Suggestion:** Split into a factory method or builder. Date methods (`AddDataCriacao`, `AddDataAtualizacao`, `AddDataUltimoLogin`) all do the same thing - just use `DateTime.Now.ToLocalTime()` directly. These public methods also expose mutation that shouldn't be public.

---

### 20. DI Registration Issues in `Startup.cs`

- **Severity:** HIGH
- **Location:** `webapi/Startup.cs:28-36`
- **Problem:**
  1. **Redundant DbContext registration** (line 33): `services.AddScoped<ApplicationDbContext, ApplicationDbContext>()` is redundant after `services.AddDbContext<>()`.
  2. **Entity registered in DI** (line 35): `services.AddTransient<Usuario, Usuario>()` - Registering an entity in the DI container is incorrect. Entities are not services.
  3. **Concrete types in DI** (line 34, 36): `services.AddTransient<UsuarioRepository, UsuarioRepository>()` and `services.AddTransient<UsuarioRepositoryADO, UsuarioRepositoryADO>()` - should map interfaces to implementations.
  4. **Wrong lifetime**: Repositories should be `Scoped` (same as DbContext), not `Transient`. Each transient repository gets its own DbContext instance, breaking UoW.
- **Refactored Example:**
  ```csharp
  services.AddDbContext<ApplicationDbContext>(options =>
      options.UseSqlServer(Configuration.GetConnectionString("ConnectionString")));

  services.AddScoped<IUsuarioRepository, UsuarioRepository>();
  // Remove: services.AddTransient<Usuario, Usuario>();
  // Remove: services.AddScoped<ApplicationDbContext, ApplicationDbContext>();
  ```

---

### 21. CORS Allows Everything

- **Severity:** MEDIUM
- **Location:** `webapi/Startup.cs:99-103`
- **Problem:** CORS allows any origin, any method, any header, and credentials:
  ```csharp
  app.UseCors(builder => builder
      .AllowAnyOrigin()
      .AllowAnyMethod()
      .AllowAnyHeader()
      .AllowCredentials());
  ```
  `AllowAnyOrigin()` with `AllowCredentials()` is actually invalid in newer versions and is a security risk.
- **Suggestion:** Configure specific allowed origins for production.

---

### 22. Spelling Error: "SingIn" / "SingUp" Should Be "SignIn" / "SignUp"

- **Severity:** LOW
- **Location:** `SingInController.cs`, `SingUpController.cs`, `SingInTeste.cs`
- **Problem:** "Sing" means "to sing (a song)". The correct English is "Sign In" / "Sign Up". This affects API route paths (`/api/v1/SingIn`, `/api/v1/SingUp`).
- **Suggestion:** Rename to `SignInController` and `SignUpController`. Since this is a public API, this is a branding/professionalism issue.

---

### 23. `UsuarioDTO` Exists But Is Not Used (Dead Code)

- **Severity:** MEDIUM
- **Location:** `Domain/DTO/UsuarioDTO.cs` + `Domain.csproj` lines 6-8
- **Problem:** The DTO class exists but the entire `DTO` folder is excluded from compilation in `Domain.csproj`:
  ```xml
  <Compile Remove="DTO\**" />
  <EmbeddedResource Remove="DTO\**" />
  <None Remove="DTO\**" />
  ```
  Controllers accept `Usuario` entity directly as `[FromBody]`, exposing internal domain structure to API consumers.
- **Suggestion:** Use proper DTOs/Request models. Never expose domain entities directly in API contracts:
  ```csharp
  public class SignUpRequest
  {
      public string Nome { get; set; }
      public string Email { get; set; }
      public string Senha { get; set; }
      public List<TelefoneRequest> Telefones { get; set; }
  }
  ```

---

### 24. Entirely Commented-Out Files

- **Severity:** MEDIUM
- **Location:** `Infra/EntityConfiguration/IdentityInitializer.cs`, `Infra/EntityConfiguration/Mapping/ApplicationUserMap.cs`
- **Problem:** These files are 100% commented out code. They reference classes (`ApplicationUser`, `Roles`) that don't exist in the current codebase. This is dead code that adds noise and confusion.
- **Suggestion:** Delete these files. Use version control history if you need them back.

---

### 25. Empty Test Class

- **Severity:** MEDIUM
- **Location:** `Desafio.Teste/SingInTeste.cs`
- **Problem:** The test class is completely empty AND inherits from `Controller` (an MVC base class), which makes no sense for a test class:
  ```csharp
  public class SingInTeste : Controller
  {
      // Nothing here
  }
  ```
- **Suggestion:** Write actual unit tests. Remove the `Controller` base class. Test the business logic (authentication, registration, password hashing).

---

### 26. Domain and Infra Projects Have `Program.cs` with `Main` Entry Point

- **Severity:** MEDIUM
- **Location:** `Domain/Program.cs`, `Infra/Program.cs`
- **Problem:** Both Domain and Infra are class libraries but are configured as `<OutputType>Exe</OutputType>` in their `.csproj` files and have `Program.cs` with `Console.WriteLine("Hello World!")`. These are remnants of the project template and serve no purpose.
- **Suggestion:** Remove `Program.cs` from both projects. Change `<OutputType>Exe</OutputType>` to `<OutputType>Library</OutputType>` or remove it entirely.

---

### 27. `UsuarioRepository` Query Complexity

- **Severity:** LOW
- **Location:** `Infra/Repositories/UsuarioRepository.cs:18-35`
- **Problem:** Queries use an unnecessarily complex pattern with anonymous types:
  ```csharp
  public Usuario GetUserByEmail(string email)
      => (from u in _contex.Usuario
          .Include(u => u.Telefones)
          select new { u }).Where(x => x.u.Email == email).Select(x => x.u).FirstOrDefault();
  ```
  The `select new { u }` wrapping and unwrapping is unnecessary overhead.
- **Refactored Example:**
  ```csharp
  public Usuario GetUserByEmail(string email)
      => _contex.Usuario
          .Include(u => u.Telefones)
          .FirstOrDefault(u => u.Email == email);
  ```

---

### 28. `DateTime.Now.ToLocalTime()` Used Everywhere Instead of UTC

- **Severity:** MEDIUM
- **Location:** `Domain/Models/Entities/Usuario.cs:28-32`, `SingInController.cs:44`
- **Problem:** Using `DateTime.Now.ToLocalTime()` is problematic:
  1. Server timezone may differ from user timezone
  2. Daylight saving time can cause issues
  3. Inconsistent behavior across environments
- **Suggestion:** Use `DateTime.UtcNow` consistently. Convert to local time only for display purposes.

---

### 29. `FabricaRepository` - Unused Factory

- **Severity:** LOW
- **Location:** `Infra/RepositoriesADO/FabricaRepository.cs`
- **Problem:** The class reads a connection string but exposes no methods. It's instantiated in `BaseAdoRepository` but never used functionally. Uses deprecated `ConfigurationManager` API.
- **Suggestion:** Delete if unused. If needed, implement the factory pattern properly with methods to create repository instances.

---

### 30. Wrong Namespace in ADO Repositories

- **Severity:** LOW
- **Location:** `Infra/RepositoriesADO/AdoConexao.cs`, `AdoRepository.cs`, `BaseAdoRepository.cs`, `FabricaRepository.cs`
- **Problem:** These files use `namespace NewsGPS.Repository.ADO` - a namespace from a completely different project. This indicates copy-pasted code.
- **Suggestion:** Rename to `Infra.RepositoriesADO` for consistency.

---

### 31. `UsuarioMap` in Wrong Namespace

- **Severity:** LOW
- **Location:** `Infra/EntityConfiguration/Mapping/UsuarioMap.cs`
- **Problem:** The mapping file is in the Infra project but uses `namespace Domain.EntityConfiguration.Mapping`. All other mappings use `Infra.EntityConfiguration.Mapping`.
- **Suggestion:** Change to `namespace Infra.EntityConfiguration.Mapping` for consistency.

---

## Final Summary

### Overall Code Quality Score: **2/10**

### Top 3 Critical Issues

1. **Exposed credentials in `appsettings.json`** - Database password and Azure Storage key are committed to version control. This is a security emergency.
2. **No separation of concerns** - Business logic lives in controllers with no Use Case/Application layer. Controllers depend on concrete repository implementations. The architecture is effectively a 2-tier application disguised as 3-tier.
3. **Severe resource management issues in ADO layer** - Static shared SQL connections, empty catch blocks swallowing all exceptions, broken `IDisposable`, no transactions for multi-table operations. This will cause data corruption and connection pool exhaustion under load.

### Architecture Issues Summary

| Layer | Expected | Actual |
|-------|----------|--------|
| Domain | Rich entities, domain services, value objects | Anemic entities, HTTP concerns (Middleware, NoAuthorize) |
| Application | Use cases, DTOs, interfaces | Does not exist |
| Infrastructure | Repository implementations only | Contains interfaces + implementations + ADO legacy code |
| Presentation | Thin controllers | Fat controllers with all business logic |

### General Recommendation: **Request Changes**

This codebase requires significant architectural refactoring before it can be considered production-ready. The immediate priorities are:

1. **Rotate all exposed credentials immediately**
2. **Extract business logic from controllers into domain services**
3. **Fix the ADO connection management (static connection, missing dispose, empty catches)**
4. **Implement dependency injection with interfaces, not concrete types**
5. **Create an Application layer with proper Use Cases**
6. **Add unit tests (currently 0% coverage)**
7. **Remove all dead/commented code**
8. **Use proper password hashing (BCrypt/PBKDF2 instead of unsalted SHA-512)**
