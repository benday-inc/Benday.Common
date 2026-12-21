# Benday.Common.Interfaces

Shared interfaces for entity identity, multi-tenancy, repositories and service layers. The Benday data access libraries ([Benday.CosmosDb](https://www.nuget.org/packages/Benday.CosmosDb/), [Benday.EfCore](https://www.nuget.org/packages/Benday.EfCore/), [Benday.AzureStorage](https://www.nuget.org/packages/Benday.AzureStorage/)) build on these, so code written against them does not depend on a particular storage technology.

The package has no dependencies and targets .NET Standard 2.1.

## Installation

```bash
dotnet add package Benday.Common.Interfaces
```

## What's in it

All types are in the `Benday.Common.Interfaces` namespace.

### Entities

| Interface | Purpose |
|-----------|---------|
| `IEntityIdentity<TKey>` | An entity with an `Id` of type `TKey`. Cosmos DB and Table Storage entities use `string`; SQL Server entities typically use `int`. |
| `ITenantItem<TKey>` | An entity that belongs to a tenant. Adds a string `TenantId`. |
| `IParentedItem<TKey>` | A tenant entity that has a parent. Adds a string `ParentId`. |
| `IDeleteable` | An entity that can be marked for deletion with `IsMarkedForDelete`. |
| `IBlobOwner` | An entity with blob attachments. `GetBlobPrefix()` returns the prefix its blobs are stored under. |

### Repositories

| Interface | Purpose |
|-----------|---------|
| `IAsyncRepository<T, TKey>` | Write operations: `SaveAsync` and `DeleteAsync`. |
| `IAsyncReadableRepository<T, TKey>` | Adds `GetByIdAsync(id)` and `GetAllAsync()`. |
| `IAsyncTenantRepository<T, TKey>` | Adds tenant-scoped reads: `GetByIdAsync(tenantId, id)` and `GetByTenantAsync(tenantId)`. |

### Service layer

| Interface | Purpose |
|-----------|---------|
| `IAsyncService<T, TKey>` | `SaveAsync`, `DeleteAsync` and `GetByIdAsync(id)`. |
| `IAsyncTenantService<T, TKey>` | Adds `GetByIdAsync(tenantId, id)` and `GetByTenantAsync(tenantId)`. |

## Example

```csharp
using Benday.Common.Interfaces;

public class Order : ITenantItem<string>
{
    public string Id { get; set; } = string.Empty;
    public string TenantId { get; set; } = string.Empty;
    public decimal Total { get; set; }
}

public class OrderService
{
    private readonly IAsyncTenantRepository<Order, string> _repository;

    public OrderService(IAsyncTenantRepository<Order, string> repository)
    {
        _repository = repository;
    }

    public Task<IList<Order>> GetOrdersAsync(string tenantId)
    {
        return _repository.GetByTenantAsync(tenantId);
    }
}
```

## About

Written by Benjamin Day  
Pluralsight Author | Microsoft MVP  
https://www.benday.com  
https://www.honestcheetah.com  
info@benday.com  
YouTube: https://www.youtube.com/@_benday  

Source code and issues: https://github.com/benday-inc/Benday.Common
