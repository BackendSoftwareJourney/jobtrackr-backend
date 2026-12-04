# JobTrackr Backend

JobTrackr is a learning-focused .NET 8 Web API project built step by step using production-style backend practices.

The project includes users, user-owned tasks and comments, SQL Server persistence, JWT authentication, structured error handling, request logging, health checks, automated service and integration tests, and GitHub Actions CI.

## Backend Software Journey Book

The first 150 days of the JobTrackr backend journey are available as a PDF book:

[Read or download Backend Software Journey](docs/book/backend-software-journey.pdf)

The book follows the project from initial solution setup through SQL Server persistence, authentication, task ownership, querying, pagination, and testing. The 150-day edition adds validation, maintainability reviews, and task comments through the Month 5 review.

## Month 5 Milestone

Days 121-150 improved validation and maintainability and added private comments on owned tasks.

This phase covered:

- consistent DTO mapping and validation for due dates, priorities, email, and passwords
- a review of error responses and controller and service responsibilities
- a SQL Server migration for task comments, with cascade deletion from the parent task
- authenticated comment creation, listing, and deletion restricted to the task owner
- service and HTTP integration tests for comment validation, ordering, deletion, and access restrictions
- README examples for the comment workflow and a focused code cleanup

The project has 63 passing automated test cases: 57 service cases and six API integration tests.

## Current Features

- ASP.NET Core Web API targeting .NET 8
- Api, Application, Domain, and Infrastructure projects
- SQL Server persistence with Entity Framework Core
- EF Core migrations
- User CRUD endpoints
- Task CRUD endpoints
- Task completion and reopen endpoints
- Optional future task due dates
- Low, Medium, and High task priority values
- Task filtering by completion status and title search
- Task pagination with page metadata
- Task sorting by creation date and due date
- Password hashing
- User registration and login
- Authenticated password changes
- JWT token generation
- JWT-protected task endpoints
- Authenticated user profile retrieval and update
- User-owned task creation, listing, retrieval, update, and deletion
- Authenticated task comment creation, listing, and deletion with parent-task ownership checks
- Comment content validation, trimming, and stable oldest-first ordering
- Global exception handling with safe `ProblemDetails` responses
- Structured `ProblemDetails` responses for known API errors
- Request DTO validation with field-level errors
- Basic request logging for method, path, status code, and elapsed time
- Public `GET /health` application health endpoint
- XML endpoint descriptions in Swagger
- Swagger JWT Bearer authorization support
- Environment-specific local configuration
- Optional development-only seed data
- JWT signing key stored outside Git with .NET User Secrets
- Documented local SQL Server, migration, HTTPS, and authentication setup
- xUnit service and API integration tests using EF Core InMemory
- GitHub Actions Release build and automated test execution

## Architecture

```text
JobTrackr.Api
JobTrackr.Application
JobTrackr.Domain
JobTrackr.Infrastructure
JobTrackr.Tests
```

### JobTrackr.Api

Contains API controllers, middleware, authentication configuration, dependency registration, and application startup.

### JobTrackr.Application

Contains request and response DTOs, service interfaces, shared messages, password hashing, and authentication contracts.

### JobTrackr.Domain

Contains the core `User` and `JobTask` entities.

### JobTrackr.Infrastructure

Contains EF Core database access, migrations, SQL Server service implementations, authentication service logic, and JWT token generation.

### JobTrackr.Tests

Contains xUnit service tests and HTTP integration tests using isolated EF Core in-memory databases.

## Current Endpoints

### Health

```http
GET /health
```

The health endpoint is public and returns `200 OK` with `Healthy` while the API is running.

It is mapped directly in `Program.cs`, so it may not appear in Swagger.

### Authentication

```http
POST /api/auth/register
POST /api/auth/login
PUT /api/auth/change-password
```

Registration and login are public. Changing a password requires a valid Bearer token for the authenticated user.

### Tasks

Task endpoints require a valid Bearer token.

```http
GET /api/tasks
GET /api/tasks?isCompleted=true
GET /api/tasks?search=resume
GET /api/tasks?sortBy=createdAt&sortDirection=desc
GET /api/tasks?sortBy=dueDate&sortDirection=asc
GET /api/tasks?pageNumber=1&pageSize=10
GET /api/tasks?isCompleted=false&search=resume&sortBy=dueDate&sortDirection=asc&pageNumber=1&pageSize=10
POST /api/tasks
GET /api/tasks/{id}
PUT /api/tasks/{id}
DELETE /api/tasks/{id}
PATCH /api/tasks/{id}/complete
PATCH /api/tasks/{id}/reopen
```

### Task Comments

All comment endpoints require a valid Bearer token and are restricted to the parent task's owner.

```http
POST /api/tasks/{taskId}/comments
GET /api/tasks/{taskId}/comments
DELETE /api/tasks/{taskId}/comments/{commentId}
```

- Create returns `201 Created` with a comment DTO and a Location header identifying the comment collection.
- List returns `200 OK`, ordered by CreatedAtUtc and then Id, ascending. An owned task with no comments returns `[]`.
- Delete returns `204 No Content` with an empty body.
- Create and list return `404` with `Task not found.` for missing or unowned tasks when request validation succeeds.
- Delete returns `404` with `Comment not found.` for missing, mismatched, or unowned targets.
- Missing or invalid authentication returns `401 Unauthorized`.

### Users

```http
GET /api/users/me
PUT /api/users/me
GET /api/users
POST /api/users
GET /api/users/{id}
GET /api/users/{userId}/tasks
PUT /api/users/{id}
DELETE /api/users/{id}
```

The `/api/users/me` endpoints require a valid Bearer token and use the authenticated user id from JWT claims. The remaining user-id-based CRUD routes are legacy endpoints and are not yet authorization-protected.

## Authentication Behavior

- Registration and legacy user create/update workflows validate email format.
- Email comparison is case-insensitive, and newly saved emails are normalized to lowercase.
- Registration and user creation reject an email that is already in use.
- User updates reject another user's email while allowing the current email.
- Passwords are hashed before they are stored.
- Authentication responses do not expose passwords or password hashes.
- Registration currently returns an empty token.
- Successful login returns a JWT token.
- Invalid login credentials return a safe authentication error.
- Protected endpoints require a valid `Authorization: Bearer TOKEN` header.
- An authenticated user can change their password after providing the correct current password.
- Password confirmation must match, and the new password must differ from the current password.
- Registration and new passwords require at least eight characters, including uppercase,
  lowercase, and numeric characters.
- Existing JWTs remain valid until they expire after a password change; token revocation is not implemented yet.

## Task Ownership Behavior

- Task creation does not accept `UserId` in the request body.
- A new task automatically belongs to the authenticated user.
- `GET /api/tasks` returns only tasks owned by the authenticated user.
- Completion and title filters apply only to the authenticated user's tasks.
- Get By Id returns a task only when the authenticated user owns it.
- Update changes a task only when the authenticated user owns it.
- Delete removes a task only when the authenticated user owns it.
- Complete changes the completion state only when the authenticated user owns the task.
- Reopen changes the completion state only when the authenticated user owns the task.
- Complete and reopen are idempotent: repeating either request returns the same desired completion state.
- Missing tasks and tasks owned by another user return `404 Not Found` for ownership-protected operations.

## Task Comment Behavior

Comments belong to one task, and access is checked through the task owner's authenticated user id.

- The request accepts only Content; taskId comes from the route and user identity comes from the JWT.
- Content must not be empty, whitespace-only, or longer than 1000 characters.
- Length is checked before trimming; saved content has leading and trailing whitespace removed.
- Completed tasks may receive comments.
- Responses contain Id, TaskId, Content, and CreatedAtUtc, without navigation properties.
- Deleting a comment preserves its parent task and user. Repeating deletion returns `404`.
- The migration configures cascade deletion from a task to its comments.
- Comment editing, replies, attachments, and pagination are not implemented.

Example create request for an owned task (replace the ids and token with local values):

```http
POST /api/tasks/12/comments
Authorization: Bearer YOUR_TOKEN
Content-Type: application/json
```

```json
{
  "content": "Waiting for the recruiter to reply."
}
```

Example `201 Created` body; generated values vary:

```json
{
  "id": 3,
  "taskId": 12,
  "content": "Waiting for the recruiter to reply.",
  "createdAtUtc": "2026-11-01T10:00:00Z"
}
```

The Location header identifies `/api/tasks/12/comments`, prefixed by the application's PathBase when configured. GET on that URL returns an array of comment DTOs, or `[]` when the owned task has none.

Delete the comment using:

```http
DELETE /api/tasks/12/comments/3
Authorization: Bearer YOUR_TOKEN
```

Invalid request fields may return automatic `400` validation errors before service ownership checks run. Use a valid body when testing ownership behavior.

## Current Authorization Limitations

- Legacy user CRUD endpoints are not yet protected by authorization.
- `GET /api/users/{userId}/tasks` accepts a user id from the route and is not yet ownership-protected.
- Existing JWTs are not revoked after a password change and remain valid until expiration.

These limitations are planned future improvements and should not be treated as completed security behavior.

## API Reliability Behavior

- Invalid DTOs return `400 Bad Request` with field-level validation errors.
- Known bad requests and missing resources return structured `ProblemDetails` responses.
- Unexpected exceptions return a safe `500 Internal Server Error` response without exposing stack traces.
- Request logs record the HTTP method, path, status code, and elapsed time.
- Request bodies, passwords, JWT tokens, authorization headers, and signing keys are not logged.
- `GET /health` provides a basic public application health check.

## Database

JobTrackr uses SQL Server with Entity Framework Core.

Current database features:

- `AppDbContext`
- EF Core migrations
- `Users` table
- `Tasks` table
- `TaskComments` table with required Content limited to 1000 characters
- `PasswordHash` column on users
- nullable `DueDateUtc` column on tasks
- `Priority` column on tasks
- foreign key from `Tasks.UserId` to `Users.Id`
- cascade delete from a user to that user's tasks
- foreign key and index on `TaskComments.TaskId`, with cascade delete from tasks to comments

## Configuration

- Shared non-secret settings are stored in `appsettings.json`.
- The local SQL Server connection string is stored in `appsettings.Development.json`.
- The local JWT signing key is stored outside the repository with .NET User Secrets.
- HTTPS is the default local launch profile.
- Production secrets must be supplied through environment variables or a secure secret manager in a future deployment.

## Automated Tests

JobTrackr currently has 63 passing xUnit test cases: 57 service cases and six API integration tests. Theory data rows count as separate executed cases.

Current test coverage includes:

- password hashing and verification
- registration and login behavior
- invalid and case-insensitive duplicate email behavior
- valid and invalid password changes
- password length and basic complexity validation
- task creation, retrieval, update, and deletion
- task ownership authorization
- task completion and reopening
- task due-date validation
- task priority validation
- task pagination and page metadata
- created-date and due-date sorting
- combined ownership, filtering, search, sorting, and pagination
- user creation and retrieval
- public health endpoint behavior through the ASP.NET Core HTTP pipeline
- registration and login through HTTP, including matching user identity and a non-empty login token
- authenticated task creation, retrieval, update, and deletion through HTTP
- comment creation, trimmed content persistence, and invalid content rejection
- comment filtering, stable ordering, and empty-list behavior
- comment deletion while preserving the parent task and user
- authenticated comment create/list/delete workflow through HTTP
- other-user and anonymous access restrictions on comment endpoints

Service tests use `Microsoft.EntityFrameworkCore.InMemory`, so they do not connect to SQL Server.

The health, authentication, task, and comment integration tests use `WebApplicationFactory<Program>` to start the API in memory under the Testing environment. They use test-only configuration and do not require a running API, SQL Server, or local User Secrets. Task and comment workflows obtain real login tokens for protected requests.

These tests do not prove SQL Server migration application, foreign-key enforcement, cascade behavior, or SQL translation. Verify those separately against SQL Server.

The current API has also passed a manual regression flow covering health, registration, login, validation, task CRUD and filters, two-user ownership isolation, user CRUD, structured errors, and request logging.

### Run all tests

From the project root:

```powershell
dotnet restore JobTrackr.slnx
dotnet build JobTrackr.slnx --configuration Release --no-restore
dotnet test JobTrackr.slnx --configuration Release --no-build --no-restore
```

Expected result:

```text
Passed: 63
Failed: 0
Skipped: 0
```

## GitHub Actions

The workflow is stored at:

```text
.github/workflows/build.yml
```

On pushes and pull requests to `main`, GitHub Actions:

1. Checks out the repository.
2. Installs the .NET 8 SDK.
3. Restores API dependencies.
4. Restores test dependencies.
5. Builds the API and production projects in Release configuration.
6. Runs all automated tests.

The tests use an in-memory database, so the workflow does not require SQL Server or repository secrets.

## Local Run Options

### Without Docker

Follow Local Environment Setup below to configure your local SQL Server connection, JWT User Secret, and HTTPS certificate. Run from the repository root in a fresh PowerShell window without leftover container connection overrides:

```powershell
dotnet restore JobTrackr.slnx
dotnet ef database update --project src\JobTrackr.Infrastructure --startup-project src\JobTrackr.Api -- --environment Development
dotnet run --project src\JobTrackr.Api --launch-profile https
```

Continue after each command succeeds. Open the HTTPS address printed by the API, normally https://localhost:7024, then /health and /swagger/index.html.

### With Docker Compose

Install Docker Desktop with the Linux engine. The .NET SDK and matching EF CLI are also needed on Windows to apply migrations. This local setup uses SQL Server Developer edition.

Run from the repository root in one dedicated PowerShell window. Enter the password originally used for this Compose database volume, or choose a strong password if it has never been initialized. Avoid double quotes in this connection-string example. Supplying a new environment value does not reset an existing SQL login.

```powershell
$sqlCredential = Get-Credential -UserName 'sa' -Message 'Local Compose SQL password'
if ($null -eq $sqlCredential) { throw 'Password entry cancelled.' }
$env:MSSQL_SA_PASSWORD = $sqlCredential.GetNetworkCredential().Password
Remove-Variable sqlCredential

$keyBytes = New-Object byte[] 32
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try {
    $rng.GetBytes($keyBytes)
    $env:Jwt__Key = [Convert]::ToBase64String($keyBytes)
}
finally {
    $rng.Dispose()
    Remove-Variable keyBytes, rng
}

docker compose config --quiet
if ($LASTEXITCODE -ne 0) { throw 'Compose configuration is invalid.' }
docker compose up -d db
if ($LASTEXITCODE -ne 0) { throw 'Could not start SQL Server.' }
```

Check SQL readiness before continuing:

```powershell
@('SELECT 1 AS Ready;', 'GO') | docker compose exec -T db sh -c 'SQLCMDPASSWORD=$MSSQL_SA_PASSWORD exec /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b'
```

Expect 1. If SQL is still initializing, inspect docker compose logs --tail 50 db and retry. Then apply existing migrations through the Windows host port and start the API:

```powershell
$env:DOTNET_ENVIRONMENT = 'Development'
$env:ASPNETCORE_ENVIRONMENT = 'Development'
$env:SeedData__Enabled = 'false'
$env:ConnectionStrings__DefaultConnection = 'Server=127.0.0.1,14333;Database=JobTrackrCompose;User ID=sa;Password="{0}";Encrypt=True;TrustServerCertificate=True' -f $env:MSSQL_SA_PASSWORD

dotnet ef database update --project src\JobTrackr.Infrastructure --startup-project src\JobTrackr.Api -- --environment Development
if ($LASTEXITCODE -ne 0) { throw 'Migration failed.' }
docker compose up -d --build api
if ($LASTEXITCODE -ne 0) { throw 'Could not start API.' }
docker compose ps
docker compose logs --tail 50 api
curl.exe --noproxy '*' --max-time 10 -i http://127.0.0.1:8156/health
```

Expect 200 with Healthy. Open http://127.0.0.1:8156/swagger/index.html. If the first request arrives before startup completes, check logs and retry once the API is listening.

| Client | Destination |
|---|---|
| Windows browser / HTTP client | http://127.0.0.1:8156 |
| API container listener | Port 8080 |
| Windows SSMS / EF CLI | 127.0.0.1,14333 |
| API connection to SQL Server | db,1433 |

The Windows environment connection is for EF CLI; Compose explicitly gives the API its separate db,1433 connection to JobTrackrCompose. Ports are loopback-only. Development enables Swagger and seeding is disabled. The HTTP-only exercise may log an HTTPS redirect-port warning. This is local development configuration, not public deployment configuration.

Health is a basic application check. Verify database-backed behavior separately by registering, logging in, creating a task, and retrieving it after an API restart.

### Stop and Preserve SQL Data

```powershell
docker compose down
if ($LASTEXITCODE -ne 0) { throw 'Shutdown failed.' }
Remove-Item Env:Jwt__Key, Env:MSSQL_SA_PASSWORD, Env:ConnectionStrings__DefaultConnection -ErrorAction SilentlyContinue
```

Close the dedicated PowerShell window afterward. Keep the named sql_data volume and use the same Compose project directory on later runs. Do not add -v to down unless you intend to delete the database.

Keep the SQL password securely for subsequent sessions. Recreating the API with a new JWT signing key invalidates earlier tokens. Do not commit passwords, keys, credential exports, or resolved Compose configuration. Plain docker compose config can display resolved secrets; use --quiet for validation. People with Docker access can inspect container environment values.

## Local Environment Setup

### Prerequisites

Install or provide:

- .NET 8 SDK
- SQL Server
- SQL Server Management Studio or another SQL client
- EF Core command-line tools 8.x
- Git

Confirm the .NET SDK:

```powershell
dotnet --version
```

The installed SDK must support projects targeting `net8.0`.

Confirm the EF Core tools:

```powershell
dotnet ef --version
```

If `dotnet ef` is not installed, install the .NET 8 version:

```powershell
dotnet tool install --global dotnet-ef --version 8.0.27
```

### Restore Dependencies

From the repository root:

```powershell
cd C:\path\to\JobTrackr
dotnet restore JobTrackr.slnx
```

Replace `C:\path\to\JobTrackr` with the actual repository location.

### Configure SQL Server

The Development environment reads its local connection string from:

```text
src\JobTrackr.Api\appsettings.Development.json
```

The default local configuration is:

```text
Server=localhost;Database=JobTrackrDb;Trusted_Connection=True;TrustServerCertificate=True
```

Requirements:

- SQL Server must be running locally.
- Windows authentication must be available for the current Windows user.
- The current user must be allowed to create or update `JobTrackrDb`.

If the SQL Server instance name differs, update only the appropriate local development configuration. Never commit a database password.

Apply the existing EF Core migrations:

```powershell
dotnet ef database update --project src\JobTrackr.Infrastructure --startup-project src\JobTrackr.Api
```

This creates or updates `JobTrackrDb` using the migrations stored in the Infrastructure project.

### Configure The JWT Signing Key

The repository does not contain a JWT signing key.

Generate and store a local key with .NET User Secrets:

```powershell
$jwtKey = [Guid]::NewGuid().ToString("N") + [Guid]::NewGuid().ToString("N")
dotnet user-secrets set "Jwt:Key" "$jwtKey" --project src\JobTrackr.Api
Remove-Variable jwtKey
```

The `UserSecretsId` is tracked in the API project file, but the secret value is stored outside the repository in the current Windows user profile.

Do not add the JWT key to `appsettings.json`, `appsettings.Development.json`, source code, documentation, or Git.

### Optional Development Seed Data

Development seeding is disabled by default. Apply the existing EF Core migrations first, then enable seeding locally without changing tracked configuration:

```powershell
dotnet user-secrets set "SeedData:Enabled" "true" --project src\JobTrackr.Api
dotnet run --project src\JobTrackr.Api --launch-profile https
```

When the API starts in Development, it creates one sample user and three sample tasks if the seed user does not already exist:

```text
Email: developer@jobtrackr.local
Password: Development123!
```

These credentials are for local development only. Do not reuse them for a real account or production environment. The password is hashed before it is stored in SQL Server.

The seeder checks the dedicated email before inserting data, so restarting the API does not create duplicate sample rows. It runs only when the environment is Development and `SeedData:Enabled` is true. It does not apply migrations or reset the database.

Disable the local override with:

```powershell
dotnet user-secrets remove "SeedData:Enabled" --project src\JobTrackr.Api
```

Removing the setting prevents future seed runs but does not delete rows already added to the local database.

### Reset The Local Development Database

> **Warning:** This permanently deletes every user and task in the local `JobTrackrDb` database. Use it only for disposable local development data. Never run these commands against a shared or production database.

Stop the running API before resetting the database. Back up any local data you need to keep.

From the repository root, disable optional seed data:

```powershell
cd C:\path\to\JobTrackr
dotnet user-secrets remove "SeedData:Enabled" --project .\src\JobTrackr.Api\JobTrackr.Api.csproj
```

Inspect and validate the tracked Development connection string:

```powershell
$settings = Get-Content .\src\JobTrackr.Api\appsettings.Development.json | ConvertFrom-Json
$connectionString = $settings.ConnectionStrings.DefaultConnection
$connectionString

$isLocalServer = $connectionString -match '(?i)(?:^|;)\s*(?:Server|Data Source)\s*=\s*localhost\s*(?:;|$)'
$isJobTrackrDatabase = $connectionString -match '(?i)(?:^|;)\s*(?:Database|Initial Catalog)\s*=\s*JobTrackrDb\s*(?:;|$)'

if (!$isLocalServer -or !$isJobTrackrDatabase)
{
    throw "Reset stopped: expected the local JobTrackrDb connection string."
}
```

The displayed connection string must contain `Server=localhost` and `Database=JobTrackrDb`.

Preview the target using EF Core's interactive confirmation:

```powershell
dotnet ef database drop --project .\src\JobTrackr.Infrastructure\JobTrackr.Infrastructure.csproj --startup-project .\src\JobTrackr.Api\JobTrackr.Api.csproj
```

EF Core displays the database and server it is about to delete. Confirm that the prompt names `JobTrackrDb` on `localhost`, then type `N` and press Enter to cancel this first check safely.

When you intentionally want to reset the confirmed local database, run the same command again:

```powershell
dotnet ef database drop --project .\src\JobTrackr.Infrastructure\JobTrackr.Infrastructure.csproj --startup-project .\src\JobTrackr.Api\JobTrackr.Api.csproj
```

Type `Y` only when the prompt identifies `JobTrackrDb` on `localhost`. Otherwise, type `N`.

Recreate the empty database by applying all migrations:

```powershell
dotnet ef database update --project .\src\JobTrackr.Infrastructure\JobTrackr.Infrastructure.csproj --startup-project .\src\JobTrackr.Api\JobTrackr.Api.csproj
```

Refresh SQL Server Management Studio and confirm `JobTrackrDb` contains:

```text
dbo.Users
dbo.Tasks
dbo.__EFMigrationsHistory
```

The `Users` and `Tasks` tables should be empty. The migration-history table should contain all five migrations. Development seeding remains disabled unless it is explicitly enabled again through User Secrets.

### Trust The Development HTTPS Certificate

Run once on the development machine:

```powershell
dotnet dev-certs https --trust
```

Accept the Windows trust prompt if it appears.

### Build And Test

```powershell
dotnet build JobTrackr.slnx --configuration Release
dotnet test JobTrackr.slnx --configuration Release --no-build
```

Expected test result:

```text
Passed: 63
Failed: 0
Skipped: 0
```

The automated tests use EF Core InMemory and do not connect to SQL Server.

### Run The API

```powershell
dotnet run --project src\JobTrackr.Api --launch-profile https
```

Default local addresses:

```text
https://localhost:7024
http://localhost:5123
```

Open Swagger:

```text
https://localhost:7024/swagger
```

Check API health:

```text
https://localhost:7024/health
```

Expected health response:

```text
Healthy
```

### Test Authentication

1. Call `POST /api/auth/register` to create a user if needed.
2. Call `POST /api/auth/login` with the registered email and password.
3. Copy only the JWT value returned in the `token` property.
4. Select **Authorize** at the top of Swagger UI.
5. Paste only the JWT token; Swagger adds the `Bearer` prefix automatically.
6. Select **Authorize** and close the dialog.
7. Call `GET /api/tasks` or another protected endpoint.

With a valid token, the request succeeds for the authenticated user. After using **Logout** in the Authorize dialog, protected requests return `401 Unauthorized`.

PowerShell can also register a unique test user, log in, and prepare the authorization header used by protected endpoints:

```powershell
$baseUrl = "https://localhost:7024"
$email = "readme-$([Guid]::NewGuid().ToString('N'))@example.com"
$password = "ReadmeTest123!"

$registerBody = @{
    fullName = "README Test User"
    email = $email
    password = $password
} | ConvertTo-Json

$registeredUser = Invoke-RestMethod `
    -Uri "$baseUrl/api/auth/register" `
    -Method Post `
    -ContentType "application/json" `
    -Body $registerBody

$loginBody = @{
    email = $email
    password = $password
} | ConvertTo-Json

$authenticatedUser = Invoke-RestMethod `
    -Uri "$baseUrl/api/auth/login" `
    -Method Post `
    -ContentType "application/json" `
    -Body $loginBody

$headers = @{
    Authorization = "Bearer $($authenticatedUser.token)"
}

$authenticatedUser | Select-Object userId, fullName, email
```

The GUID creates a different email each time, preventing duplicate-email errors during repeated testing. The password is example-only local test data, not an application signing key or production credential.

The login response contains the authenticated user's id, name, email, and JWT. `$headers` stores that JWT in the format required by protected endpoints.

### Test Task Queries

The following examples reuse `$baseUrl` and `$headers` from the authentication example.

Get the first page using the default created-date descending order:

```powershell
$tasks = Invoke-RestMethod `
    -Uri "$baseUrl/api/tasks?pageNumber=1&pageSize=10" `
    -Method Get `
    -Headers $headers
```

Filter incomplete tasks, search titles, sort by due date ascending, and request the first page:

```powershell
$tasks = Invoke-RestMethod `
    -Uri "$baseUrl/api/tasks?isCompleted=false&search=resume&sortBy=dueDate&sortDirection=asc&pageNumber=1&pageSize=10" `
    -Method Get `
    -Headers $headers
```

Display pagination metadata:

```powershell
$tasks | Select-Object pageNumber, pageSize, totalCount, totalPages
```

Display the returned task items:

```powershell
$tasks.items | Select-Object id, title, isCompleted, priority, dueDateUtc
```

An empty page is valid. When no owned task matches the filters, `items` is empty and `totalCount` is `0`.

Query rules:

- `pageNumber` must be at least `1`.
- `pageSize` must be between `1` and `100`.
- `sortBy` accepts `createdAt` or `dueDate`.
- `sortDirection` accepts `asc` or `desc`.
- Tasks without a due date appear last when sorting by due date.
- Every result is restricted to the authenticated user.

### Test Task Comments

Run the authentication example first so `$baseUrl` and `$headers` are available. Keep the API running with the AddTaskComments migration applied. This example creates a disposable task and comment, then deletes only that comment.

```powershell
$commentTask = Invoke-RestMethod `
    -Uri "$baseUrl/api/tasks" `
    -Method Post `
    -Headers $headers `
    -ContentType "application/json" `
    -Body (@{
        title = "README comment example"
        priority = "Medium"
    } | ConvertTo-Json)

$commentsUrl = "$baseUrl/api/tasks/$($commentTask.id)/comments"

$createdComment = Invoke-RestMethod `
    -Uri $commentsUrl `
    -Method Post `
    -Headers $headers `
    -ContentType "application/json" `
    -Body (@{ content = "Testing task comments." } | ConvertTo-Json)

$createdComment | Select-Object id, taskId, content, createdAtUtc

Invoke-RestMethod -Uri $commentsUrl -Headers $headers |
    Select-Object id, content, createdAtUtc

Invoke-RestMethod `
    -Uri "$commentsUrl/$($createdComment.id)" `
    -Method Delete `
    -Headers $headers

# Show the empty JSON array explicitly after deletion.
$afterDelete = Invoke-WebRequest -Uri $commentsUrl -Headers $headers -UseBasicParsing
$afterDelete.StatusCode
$afterDelete.Content
```

The final request should show `200` and `[]`. An empty PowerShell table can display no rows, so inspect the raw body to confirm the empty list. The example task remains; delete it separately if no longer needed.

Remove the temporary authentication values from the PowerShell session when testing is complete:

```powershell
Remove-Variable registeredUser, authenticatedUser, headers, registerBody, loginBody, password, email
```

Without a valid token, protected task endpoints return:

```text
401 Unauthorized
```

With a valid Bearer token, the authenticated user can access their task endpoints.

### Local Configuration Safety

Never commit:

- JWT signing keys
- database passwords
- access tokens
- user passwords
- production connection strings

For local development, use User Secrets for secret values. A future deployment must provide secrets through environment variables or a secure secret manager.

## Learning Goal

This project is part of a long-term backend engineering journey focused on:

- C#
- ASP.NET Core Web API
- SQL Server
- backend architecture
- authentication and authorization
- automated testing
- continuous integration
- deployment
- interview communication

## Next Steps

Planned work includes:

- stronger authorization for user endpoints
- broader controller and integration test coverage
- database-aware health checks when operationally useful
- deployment fundamentals
