# Architecture

## Design Principles

1. **Clear frontend/backend separation** - Directory structure reflects execution context
2. **Thin CLI** - Just args parsing, delegates to server/stop commands
3. **Loose coupling** - Components interact via interfaces, not implementations
4. **Builders pattern** - Builders wire up components, know dependencies
5. **Adapters/facades** - Between high-level and low-level code

## System Overview

```mermaid
flowchart TB
    subgraph Browser
        subgraph Frontend["Yew/WASM Frontend"]
            Canvas["Canvas (SVG)"]
            Toolbox
            State["State Manager"]
            Nodes
            Connections["Connections (Bezier)"]
            APIClient["API Client (gloo-net)"]
        end
    end

    subgraph Backend["Axum Backend"]
        Routes["/api/v1/*"]
        Handlers
        StaticFiles["Static Files (WASM)"]
        AppState["App State"]
        subgraph Services
            VideoService["Video Service (ffmpeg)"]
            StorageService["Storage Service"]
            OllamaClient["Ollama Client"]
        end
    end

    subgraph FileSystem["File System"]
        Videos["Videos (uploads)"]
        Stills["Stills (extracted)"]
        Projects["Projects (JSON)"]
    end

    Frontend -->|HTTP/REST| Backend
    Backend --> FileSystem
    OllamaClient -->|HTTP| Ollama["Ollama Server"]
```

## Project Structure

```mermaid
flowchart TB
    subgraph Root["yt-rs/"]
        subgraph FE["frontend/"]
            YewApp["components/yew/ - Yew WASM app"]
        end

        subgraph BE["backend/"]
            CLI["components/cli/ - Thin CLI"]
            Server["components/server/ - Axum HTTP"]
            Rest["components/rest/ - Route handlers"]
            Crud["components/crud/ - Persistence"]
            Agent["components/agent/ - Ollama"]
            Utils["components/utilities/ - FFmpeg"]
        end

        subgraph Shared["shared/"]
            Models["components/models/ - Data types"]
            SharedLib["components/shared/ - Re-exports"]
        end

        Scripts["scripts/ - Build tools"]
        Data["data/ - Runtime (gitignored)"]
        Docs["docs/ - Documentation"]
    end
```

## Component Responsibilities

### CLI (Thin Shell)
- Parse args, delegate to run/stop
- Does NOT know about routes, handlers, state internals
- Depends on: config, server

### Config
- Load and validate configuration
- Provides ConfigBuilder for constructing config
- Used by CLI, Server, Stop commands

### Server
- Wire up and run the HTTP server
- Provides ServerBuilder that accepts config
- Depends on: routes, state, config

### Routes (REST Layer)
- HTTP request/response handling
- Route registration, request validation, response formatting
- Depends on: crud, shared models

### CRUD
- Data persistence operations
- Repository pattern for projects, videos, stills
- Does NOT know about HTTP or routes

## Related Pages

- [[Nodes]] - Node types and connectors
- [[API-Endpoints]] - REST API reference
- [[Data-Flow]] - Data flow through the system
