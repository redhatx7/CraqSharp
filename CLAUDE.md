# CLAUDE.md

This document provides guidance for AI assistants working with the CraqSharp codebase.

## Project Overview

CraqSharp is a C# implementation of CRAQ (Chain Replication with Apportioned Queries), a distributed replication protocol that maintains data consistency across multiple nodes in a chain topology. The system uses gRPC for inter-node communication and provides strongly consistent read/write operations.

## Architecture

### CRAQ Protocol Summary
- **Chain Topology**: Linear chain of nodes (head -> middle nodes -> tail)
- **Write Path**: Writes go to chain HEAD, propagate through chain to tail
- **Read Path**: Reads can be served from any node (apportioned queries)
- **Consistency**: Versioned data with commit semantics ensures strong consistency

### Solution Structure

```
CraqSharp.sln
├── CraqSharp.Core/          # Core interfaces and abstractions
├── CraqSharp.Storage/       # In-memory key-value storage implementation
├── CraqSharp.Grpc/          # Protocol Buffer definitions and generated code
├── CraqSharp.Coordinator/   # Chain management service
└── CraqSharp.Node/          # Data replication node service
```

### Dependency Graph

```
CraqSharp.Core (no dependencies)
       │
       ▼
CraqSharp.Grpc (+ Google.Protobuf, Grpc.Core)
       │
       ▼
CraqSharp.Storage (+ CraqSharp.Core)
       │
       ├──────────────────┐
       ▼                  ▼
CraqSharp.Coordinator    CraqSharp.Node
```

## Project Details

### CraqSharp.Core
- **Purpose**: Core interfaces (`INode<T>`)
- **Key File**: `INode.cs` - Generic node abstraction

### CraqSharp.Storage
- **Purpose**: Versioned key-value storage with commit semantics
- **Key Files**:
  - `IStorage.cs` - Storage interface with Read/Write/Commit operations
  - `IItem.cs`, `Item.cs` - Data item with version and commit state
  - `InMemoryKv.cs` - Thread-safe in-memory implementation

### CraqSharp.Grpc
- **Purpose**: gRPC service definitions
- **Proto Files** (`Protos/`):
  - `shared.proto` - Common message types (NodeData)
  - `coordinator.proto` - Coordinator service (AddNode, RemoveNode, Write)
  - `node.proto` - Node service (Connect, Ping, Read, Commit, Update)
- **Generated Namespace**: `CraqSharp.Grpc.Services`

### CraqSharp.Coordinator
- **Purpose**: Manages chain topology and orchestrates writes
- **Key Files**:
  - `Coordinator.cs` - Chain management, health monitoring, topology updates
  - `Node.cs` - Node representation from coordinator's perspective
  - `Services/CoordinatorService.cs` - gRPC service implementation
  - `Exceptions/` - `EmptyChainException`, `NodeNotFoundException`
- **Default Ports**: HTTP 5170, HTTPS 7159

### CraqSharp.Node
- **Purpose**: Data storage and replication participant
- **Key Files**:
  - `Node.cs` - Local storage, coordinator connection, chain position
  - `Services/NodeService.cs` - gRPC service implementation
- **Default Ports**: HTTP 5056, HTTPS 7059
- **CLI Args**: `--id <id> --port <port> --public-address <addr>`

## Build Commands

```bash
# Restore dependencies
dotnet restore

# Build entire solution
dotnet build

# Build specific project
dotnet build CraqSharp.Coordinator/CraqSharp.Coordinator.csproj

# Run Coordinator
dotnet run --project CraqSharp.Coordinator

# Run Node with arguments
dotnet run --project CraqSharp.Node -- --id 2030 --port 8080 --public-address 192.168.1.1

# Build Docker images
docker build -t craqsharp-coordinator -f CraqSharp.Coordinator/Dockerfile .
docker build -t craqsharp-node -f CraqSharp.Node/Dockerfile .
```

## Technology Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| .NET | 8.0 | Runtime framework |
| ASP.NET Core | 8.0 | Web hosting for gRPC |
| gRPC | 2.57.0+ | RPC framework |
| Protocol Buffers | 3.25.1 | Message serialization |
| C# | 12 | Primary language |

## Code Conventions

### General
- **Target Framework**: net8.0
- **Nullable Reference Types**: Enabled
- **Implicit Usings**: Enabled
- **Async Pattern**: All I/O operations use `async Task`

### Naming Conventions
- **Namespaces**: Match folder structure (e.g., `CraqSharp.Coordinator.Services`)
- **Interfaces**: Prefixed with `I` (e.g., `INode`, `IStorage`)
- **Private Fields**: Prefixed with `_` (e.g., `_replicas`, `_semaphore`)

### Thread Safety
- Use `SemaphoreSlim` for coordinating access to shared state
- All storage operations are thread-safe
- Coordinator operations use semaphore for chain modifications

### gRPC Services
- Inherit from generated `*Base` classes
- Use constructor injection for dependencies
- Register as singletons or scoped services in DI

### Error Handling
- Custom exceptions in `Exceptions/` directory
- gRPC status codes for service errors

## Key Patterns

### Service Registration (Program.cs)
```csharp
builder.Services.AddGrpc();
builder.Services.AddSingleton<Coordinator>();
app.MapGrpcService<CoordinatorService>();
```

### gRPC Configuration (appsettings.json)
```json
{
  "Kestrel": {
    "EndpointDefaults": {
      "Protocols": "Http2"
    }
  }
}
```

### Storage Operations
```csharp
// Write with version
await storage.Write(key, value, version);

// Commit a version
await storage.Commit(key, version);

// Read latest committed
var item = await storage.Read(key);
```

## Implementation Status

### Completed
- Project structure and layering
- gRPC service definitions (protos)
- In-memory storage with versioning
- Coordinator chain management (AddNode, RemoveNode)
- Health monitoring (ping mechanism)
- Topology propagation to nodes

### In Progress / Stub Implementations
- Write propagation through chain (`Node.Write()`)
- Node update handling (`Node.Update()`)
- Read operations on nodes (`NodeService.Read()`)
- Commit propagation (`NodeService.Commit()`)

Look for `throw new NotImplementedException()` to find incomplete features.

## Testing

No test projects exist yet. When adding tests:
- Create `CraqSharp.Tests/` project
- Use xUnit or NUnit
- Mock gRPC clients for unit tests
- Integration tests should spin up actual services

## Docker

Both services have multi-stage Dockerfiles:
- Build stage: `mcr.microsoft.com/dotnet/sdk:8.0`
- Runtime stage: `mcr.microsoft.com/dotnet/aspnet:8.0`

## File Locations Quick Reference

| Component | Path |
|-----------|------|
| Solution | `CraqSharp.sln` |
| Core interfaces | `CraqSharp.Core/INode.cs` |
| Storage interface | `CraqSharp.Storage/IStorage.cs` |
| Storage impl | `CraqSharp.Storage/InMemoryKv.cs` |
| Proto definitions | `CraqSharp.Grpc/Protos/*.proto` |
| Coordinator logic | `CraqSharp.Coordinator/Coordinator.cs` |
| Coordinator service | `CraqSharp.Coordinator/Services/CoordinatorService.cs` |
| Node logic | `CraqSharp.Node/Node.cs` |
| Node service | `CraqSharp.Node/Services/NodeService.cs` |
