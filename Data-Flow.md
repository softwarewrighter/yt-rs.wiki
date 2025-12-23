# Data Flow

## Overview

This page describes how data flows through the yt-rs system, from user interactions to backend processing.

## Node Creation Flow

```mermaid
sequenceDiagram
    participant User
    participant Canvas
    participant State as State Reducer
    participant API as API Client
    participant Backend

    User->>Canvas: Drag node from Toolbox
    Canvas->>State: CreateNode action
    State->>State: Create node with UUID
    State->>API: POST /api/v1/projects/:id/nodes
    API->>Backend: HTTP Request
    Backend->>Backend: Validate and persist
    Backend-->>API: Node created response
    API-->>State: Update local state
    State-->>Canvas: Re-render with new node
```

## Connection Flow

```mermaid
sequenceDiagram
    participant User
    participant Canvas
    participant State as State Reducer
    participant API as API Client
    participant Backend

    User->>Canvas: Click output connector
    Canvas->>State: StartConnection action
    State->>State: Create PendingConnection
    User->>Canvas: Drag to input connector
    Canvas->>State: CompleteConnection action
    State->>State: Validate type compatibility
    State->>API: POST /api/v1/connections
    API->>Backend: HTTP Request
    Backend-->>API: Connection created
    API-->>State: Update state
    State-->>Canvas: Render Bezier curve
```

## Video Processing Flow

```mermaid
sequenceDiagram
    participant User
    participant VideoInput as VideoInput Node
    participant API as API Client
    participant Backend
    participant FFmpeg
    participant FileSystem

    User->>VideoInput: Select video file
    VideoInput->>API: POST /api/v1/videos/upload
    API->>Backend: Multipart upload
    Backend->>FileSystem: Save video file
    Backend->>FFmpeg: Extract metadata
    FFmpeg-->>Backend: Duration, dimensions
    Backend-->>API: Video metadata
    API-->>VideoInput: Update node state
```

## Still Extraction Flow

```mermaid
sequenceDiagram
    participant StillSampler as StillSampler Node
    participant API as API Client
    participant Backend
    participant FFmpeg
    participant Cache as Still Cache

    StillSampler->>API: Request stills at interval
    API->>Backend: GET /api/v1/stills/:video_id/:timestamp
    Backend->>Cache: Check cache
    alt Cache hit
        Cache-->>Backend: Return cached still
    else Cache miss
        Backend->>FFmpeg: Extract frame at timestamp
        FFmpeg-->>Backend: PNG image data
        Backend->>Cache: Store in cache
    end
    Backend-->>API: Still image
    API-->>StillSampler: Display thumbnail
```

## Dialog Generation Flow

```mermaid
sequenceDiagram
    participant GenDialog as GenerateDialog Node
    participant API as API Client
    participant Backend
    participant Ollama as Ollama Server
    participant TextView as TextView Node

    GenDialog->>API: POST /api/v1/generate/dialog
    API->>Backend: video_id, timestamps, context

    loop For each timestamp
        Backend->>Backend: Get or create still
        Backend->>Ollama: Analyze image with prompt
        Ollama-->>Backend: Description text
    end

    Backend->>Ollama: Generate prolog
    Ollama-->>Backend: Prolog text
    Backend->>Ollama: Generate epilog
    Ollama-->>Backend: Epilog text
    Backend->>Ollama: Generate YouTube description
    Ollama-->>Backend: Description text

    Backend-->>API: GeneratedDialog
    API-->>GenDialog: Update node state
    GenDialog->>TextView: Pass text via connection
```

## Related Pages

- [[Architecture]] - System design
- [[Nodes]] - Node types and connectors
- [[API-Endpoints]] - REST API reference
- [[Parallel-Processing]] - Parallel execution pipeline
