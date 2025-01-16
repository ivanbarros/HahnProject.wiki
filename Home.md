---

# Hahn Project Wiki

## Table of Contents
1. [[Overview](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#overview)](#overview)  
2. [[Solution Architecture](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#solution-architecture)](#solution-architecture)  
   1. [[Domain Layer](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#domain-layer)](#domain-layer)  
   2. [[Application Layer](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#application-layer)](#application-layer)  
   3. [[Infrastructure Layer](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#infrastructure-layer)](#infrastructure-layer)  
   4. [[Hosts](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hosts)](#hosts)  
3. [[Data Flow](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#data-flow)](#data-flow)  
4. [[Projects in the Repository](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#projects-in-the-repository)](#projects-in-the-repository)  
   1. [[Hahn.Domain](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-domain)](#hahn-domain)  
   2. [[Hahn.Application](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-application)](#hahn-application)  
   3. [[Hahn.Infrastructure](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-infrastructure)](#hahn-infrastructure)  
   4. [[Hahn.Jobs](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-jobs)](#hahn-jobs)  
   5. [[Hahn.WebAPI](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-webapi)](#hahn-webapi)  
   6. [[Hahn.WorkerService](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-workerservice)](#hahn-workerservice)  
   7. [[Hahn.Tests](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-tests)](#hahn-tests)  
   8. [[Hahn.Frontend (Vue.js)](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#hahn-frontend)](#hahn-frontend)  
5. [[How to Build & Run](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#how-to-build--run)](#how-to-build--run)  
6. [[Using the WorkerService / Hangfire](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#using-the-workerservice--hangfire)](#using-the-workerservice--hangfire)  
7. [[Sample Endpoints](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#sample-endpoints)](#sample-endpoints)  
8. [[Extending or Customizing](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#extending-or-customizing)](#extending-or-customizing)  
9. [[Troubleshooting](https://chatgpt.com/c/6787bfbb-a7a0-8008-a786-47fa7338a7c9#troubleshooting)](#troubleshooting)

---

## Overview

The **Hahn** project is a **Food Recipe Search** application demonstrating:

- **Clean Architecture + DDD** patterns  
- **SOLID** principles  
- **MediatR** for CQRS-style request/response  
- **Entity Framework Core** (latest) for data persistence  
- **SQL Server** as the database  
- **Hangfire** for background job scheduling  
- **WorkerService** hosting Hangfire recurring or on-demand jobs  
- **Automapper** for mapping between Domain entities and DTOs  
- **Vue.js** (TypeScript) frontend with a filterable grid  

This wiki provides an overview of how the solution is structured, how to build and run it, and how each component works together.

---

## Solution Architecture

### High-Level Diagram

```
     ┌────────────────┐            ┌────────────────┐
     │ Hahn.WebAPI    │            │ Hahn.WorkerService
     │ (Controllers)  │            │ + Hangfire      │
     └──────┬─────────┘            └──────┬─────────┘
            │                             │
            │ Mediatr Requests            │
            │ & Hangfire Jobs (Enqueued)  │
            │                             │
     ┌──────┴──────────────────────────────┴───────┐
     │           Hahn.Application / Domain         │
     │   (Use cases, DDD Entities, Repositories)   │
     └──────────────────────────────────────────────┘
                              │
                              │ EF Core
                              │
     ┌────────────────────────────────────────────────┐
     │                  Hahn.Infrastructure          │
     │     (EF Core, Repositories, external APIs)    │
     └────────────────────────────────────────────────┘
                              │
                           SQL Server
```

### Domain Layer

- **Holds the core business entities** (e.g., `Recipe`) and rules.  
- **Entities** are self-contained with only minimal external references.  

### Application Layer

- **MediatR** handlers, **DTOs**, **interfaces**, **services**.  
- **Implements** the app logic: create, update, delete, query, etc.  
- **Uses** domain entities but does not rely on external infrastructure details.

### Infrastructure Layer

- **EF Core** DbContext and repository implementations.  
- **Data**: Stores and retrieves domain entities using EF Core with MSSQL.  
- **External**: Integration with external APIs if needed (HTTP clients, etc.).

### Hosts

1. **Hahn.WebAPI**: Exposes REST endpoints, uses Mediator to dispatch commands/queries.  
2. **Hahn.WorkerService**: Hosts **Hangfire** server to handle background jobs (both scheduled and on-demand).  

---

## Data Flow

1. A **frontend user** or **API client** makes requests to **Hahn.WebAPI** (e.g. “Get All Recipes”, “Create Recipe”).  
2. **MediatR** is used to handle commands/queries, which talk to the **Domain** or **Repositories** via the **Application** layer.  
3. **Repositories** in **Hahn.Infrastructure** persist data to **MSSQL** using **EF Core**.  
4. **WorkerService** runs Hangfire, picking up scheduled or enqueued jobs from the same Hangfire DB, performing tasks such as “Upsert external recipes” or “Insert if not exists.”  

---

## Projects in the Repository

### 1. Hahn.Domain
- **Location**: `src/Hahn.Domain/`  
- **Purpose**: Contains **domain** entities (`Recipe`), value objects, domain events, enums.  
- **References**: No external references except for base .NET.  
- **Key Folders**:
  - `Entities`  
  - `ValueObjects` (optional)  
  - `Events` (if you use domain events)

### 2. Hahn.Application
- **Location**: `src/Hahn.Application/`  
- **Purpose**: Defines **use cases**, **commands**, **queries**, **DTOs**, **interfaces**.  
- **Uses**: **MediatR** for request/response patterns; **AutoMapper** for entity↔DTO mapping.  
- **Key Folders**:
  - `Features/Commands/Queries/Handlers` (MediatR)  
  - `DTOs` (Data Transfer Objects)  
  - `Interfaces` (e.g. `IRecipeRepository`, `IGenericRepository<T>`)  

### 3. Hahn.Infrastructure
- **Location**: `src/Hahn.Infrastructure/`  
- **Purpose**: **EF Core** DbContext, repository implementations, data migrations, and external API clients.  
- **References**: **Hahn.Application** (to implement the repository interfaces), **EF Core** packages, **Hangfire** (optional), etc.  
- **Key Files**:
  - `Data/HahnDbContext.cs`  
  - `Repositories/RecipeRepository.cs`  
  - `InfrastructureServiceRegistration.cs`

### 4. Hahn.Jobs
- **Location**: `src/Hahn.Jobs/`  
- **Purpose**: Contains **Hangfire job classes** that perform background tasks (e.g., **RecipeUpsertJob**, **RecipeInsertIfNotExistsJob**).  
- **Used By**: The WorkerService or any Hangfire consumer that calls these jobs.  

### 5. Hahn.WebAPI
- **Location**: `src/Hahn.WebAPI/`  
- **Purpose**: **ASP.NET Core Web API** for user-facing (or external) endpoints.  
- **Startup**: Minimal API style or typical Program/Startup approach.  
- **Swagger**: Usually enabled here for interactive docs.

### 6. Hahn.WorkerService
- **Location**: `src/Hahn.WorkerService/`  
- **Purpose**: Runs as a **Windows Service / Linux daemon** or a console app.  
- **Hosts**: Hangfire server that processes recurring or enqueued background jobs.  
- **References**: Hahn.Infrastructure, Hahn.Jobs, etc.  
- **Key Files**:
  - `Program.cs` (or Worker’s entry point)  
  - `Worker.cs` (the background service logic)  

### 7. Hahn.Tests
- **Location**: `src/Hahn.Tests/`  
- **Purpose**: Contains **unit tests** (and possibly integration tests).  
- **Tools**: xUnit/NUnit, Moq, etc.  
- **Focus**: Tests for commands, queries, domain logic, repository logic, etc.

### 8. Hahn.Frontend (Vue.js)
- **Location**: `src/Hahn.Frontend/`  
- **Purpose**: Showcases a **filterable grid** of recipes with Vue 3 + TypeScript.  
- **Build**: `npm install && npm run build` (or `npm run dev` for local dev).  
- **Key Files**:
  - `src/main.ts`  
  - `src/App.vue`  
  - `src/components/RecipeGrid.vue`

---

## How to Build & Run

### Prerequisites
1. **.NET 8 SDK**  
2. **Node.js** (for the Vue frontend)  
3. **SQL Server** instance (local or remote)  
4. **Optional**: Visual Studio or VS Code

### Steps

1. **Clone** the repository:  
   ```bash
   git clone https://github.com/your-org/hahn-project.git
   cd hahn-project
   ```

2. **Set up DB**:
   - Update `appsettings.json` or `ConnectionStrings` in `Hahn.WebAPI` and `Hahn.WorkerService` to point to your SQL Server.

3. **Apply Migrations** (from root or `Hahn.Infrastructure` folder):  
   ```bash
   dotnet ef migrations add InitialCreate -p Hahn.Infrastructure -s Hahn.WebAPI
   dotnet ef database update -p Hahn.Infrastructure -s Hahn.WebAPI
   ```
   This creates the tables (e.g., `Recipes`, Hangfire’s tables) in your SQL DB.

4. **Start WorkerService**:  
   ```bash
   cd src/Hahn.WorkerService
   dotnet run
   ```
   The WorkerService will connect to Hangfire DB, ready to process background jobs.

5. **Start WebAPI**:
   ```bash
   cd ../Hahn.WebAPI
   dotnet run
   ```
   The API runs on e.g. `https://localhost:5001`.

6. **Start Frontend** (Vue):
   ```bash
   cd ../../Hahn.Frontend
   npm install
   npm run dev
   ```
   The app is served at `http://localhost:3000`.

---

## Using the WorkerService / Hangfire

The **WorkerService** is configured with **Hangfire** to process recurring or on-demand jobs:

- **Recurring**: For example, every hour, `RecipeUpsertJob` fetches external data and upserts into the DB.  
- **Fire-and-forget**: You can **enqueue** a job from the WebAPI (e.g., `BackgroundJob.Enqueue<RecipeInsertIfNotExistsJob>(job => job.RunAsync(...))`) to run immediately.

### Enqueue Example

In the **WebAPI**, you might have:

```csharp
[HttpPost("insert-if-not-exists")]
public IActionResult InsertRecipe([FromBody] InsertRecipeRequest request)
{
    BackgroundJob.Enqueue<RecipeInsertIfNotExistsJob>(
        job => job.RunAsync(
            request.Title, 
            request.Ingredients, 
            request.Instructions)
    );
    return Ok("Job enqueued!");
}
```

**Result**: The WorkerService picks up this job from the Hangfire queue and performs the logic in `RecipeInsertIfNotExistsJob.RunAsync()`.

---

## Sample Endpoints

- **GET** `https://localhost:5001/api/recipes`  
  Returns all recipes.  

- **GET** `https://localhost:5001/api/recipes/{id}`  
  Returns the recipe with matching ID.  

- **POST** `https://localhost:5001/api/recipes`  
  Creates a new recipe (requires JSON body).  

- **PUT** `https://localhost:5001/api/recipes/{id}`  
  Updates an existing recipe.  

- **DELETE** `https://localhost:5001/api/recipes/{id}`  
  Deletes an existing recipe.  

- **POST** `https://localhost:5001/api/job/insert-if-not-exists`  
  Enqueues a Hangfire job that checks for a recipe by title and inserts it if not found.

---

## Extending or Customizing

1. **Domain Events**: Add domain events for key actions (e.g., `RecipeCreatedEvent`).  
2. **Authentication**: Secure your API with JWT or OAuth.  
3. **Logging**: Use **Serilog** or **Microsoft.Extensions.Logging** to log more details.  
4. **Caching**: If large queries slow performance, add a caching layer (e.g., Redis).  
5. **Docker**: Containerize the entire solution (WebAPI, Worker, DB, Frontend) with Docker Compose.

---

## Troubleshooting

- **“Unable to find the required services…”**  
  > Add `services.AddHangfire(...)` and `services.AddHangfireServer()` in the WorkerService (and WebAPI if you enqueue jobs there).  
- **EF Core Migrations** not applying  
  > Check your `Startup Project` is the WebAPI (or the correct host) when running `dotnet ef` commands.  
- **DB connection errors**  
  > Ensure `appsettings.json` or environment variables have the correct **SQL Server** connection.  
- **Worker not processing jobs**  
  > Confirm WorkerService is running and references the same Hangfire DB as your WebAPI.

---