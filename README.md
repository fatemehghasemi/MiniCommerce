# MiniCommerce

An **educational** Microservices project built with C# 11, .NET 8 and ASP.NET Core Web API.

> **Status:** initial repository skeleton only. Everything listed under "Planned architecture" is a plan, not an existing feature. Implementation will happen incrementally.

## Goals

- Learn and demonstrate Microservices architecture step by step.
- Keep the code simple, readable and production-oriented.
- Avoid unnecessary abstractions and premature complexity.

## Technology stack

- C# 11
- .NET 8 / ASP.NET Core Web API
- Swagger/OpenAPI (Swashbuckle)
- xUnit

## Planned architecture

Three business services behind one API gateway:

| Component     | Responsibility (planned)       |
|---------------|--------------------------------|
| Catalog.Api   | Product catalog                |
| Order.Api     | Order management               |
| Inventory.Api | Stock management               |
| ApiGateway    | Single entry point for clients |

Not decided or implemented yet: databases, messaging, inter-service communication, gateway routing, authentication, containerization.

## Repository structure

```text
MiniCommerce/
├── src/
│   ├── Services/
│   │   ├── Catalog/Catalog.Api
│   │   ├── Order/Order.Api
│   │   └── Inventory/Inventory.Api
│   └── ApiGateway/
├── tests/
│   ├── Catalog.Tests/
│   ├── Order.Tests/
│   └── Inventory.Tests/
├── docs/architecture/
├── docker/
├── .github/workflows/
├── Directory.Build.props
└── MiniCommerce.sln
```

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- (Optional) trust the dev HTTPS certificate: `dotnet dev-certs https --trust`

## Build and test

```bash
dotnet build MiniCommerce.sln
dotnet test MiniCommerce.sln
```

## Run

Each project starts independently (Development environment, Swagger at `/swagger`):

| Project       | Command                                                          | URLs                                   |
|---------------|------------------------------------------------------------------|----------------------------------------|
| ApiGateway    | `dotnet run --project src/ApiGateway --launch-profile https`     | http://localhost:5100, https://localhost:7100 |
| Catalog.Api   | `dotnet run --project src/Services/Catalog/Catalog.Api --launch-profile https`     | http://localhost:5101, https://localhost:7101 |
| Order.Api     | `dotnet run --project src/Services/Order/Order.Api --launch-profile https`         | http://localhost:5102, https://localhost:7102 |
| Inventory.Api | `dotnet run --project src/Services/Inventory/Inventory.Api --launch-profile https` | http://localhost:5103, https://localhost:7103 |

Health endpoint: `GET /health` returns `200 Healthy`.

## Current implementation status

- [x] Solution and project skeleton
- [x] Health endpoint and Swagger in every API
- [x] Test projects (no tests yet)
- [ ] Business logic, persistence, messaging
- [ ] API Gateway routing
- [ ] Docker / CI
- [ ] Authentication and authorization
