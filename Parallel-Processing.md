# Parallel Processing

## Overview

The planned video processing pipeline is designed for maximum parallelism while respecting GPU VRAM constraints on remote servers.

## Pipeline Architecture

```mermaid
flowchart TB
    subgraph Input["Input Stage"]
        V1[Video 1]
        V2[Video 2]
        V3[Video 3]
    end

    subgraph STT["Speech-to-Text (Whisper)"]
        W1[Whisper Job 1]
        W2[Whisper Job 2]
        W3[Whisper Job 3]
    end

    subgraph LLM["LLM Processing"]
        L1[Edit Dialog 1]
        L2[Edit Dialog 2]
        L3[Edit Dialog 3]
    end

    subgraph TTS["Text-to-Speech (Vibe Voice)"]
        T1[TTS Job 1]
        T2[TTS Job 2]
        T3[TTS Job 3]
    end

    subgraph LipSync["Lip Sync (Muse Talk)"]
        M1[LipSync Job 1]
        M2[LipSync Job 2]
        M3[LipSync Job 3]
    end

    subgraph Post["Post-Processing"]
        R1[Remove BG 1]
        R2[Remove BG 2]
        R3[Remove BG 3]
        C1[Composite 1]
        C2[Composite 2]
        C3[Composite 3]
    end

    V1 --> W1
    V2 --> W2
    V3 --> W3

    W1 --> L1
    W2 --> L2
    W3 --> L3

    L1 --> T1
    L2 --> T2
    L3 --> T3

    T1 --> M1
    T2 --> M2
    T3 --> M3

    M1 --> R1
    M2 --> R2
    M3 --> R3

    R1 --> C1
    R2 --> C2
    R3 --> C3
```

## Queue System

To prevent GPU VRAM exhaustion on remote servers, a per-server queue system manages concurrent requests.

```mermaid
flowchart LR
    subgraph Coordinator["yt-rs Coordinator"]
        Scheduler[Request Scheduler]
        Q1[Whisper Queue]
        Q2[TTS Queue]
        Q3[LipSync Queue]
    end

    subgraph Servers["Remote Servers"]
        Whisper["Whisper Server
        (max 2 concurrent)"]
        TTS["TTS Server
        (max 4 concurrent)"]
        LipSync["Muse Talk Server
        (max 1 concurrent)"]
    end

    Scheduler --> Q1
    Scheduler --> Q2
    Scheduler --> Q3

    Q1 --> Whisper
    Q2 --> TTS
    Q3 --> LipSync
```

## Queue Configuration

Each remote server has configurable limits:

| Server | Max Concurrent | VRAM Usage | Typical Duration |
|--------|---------------|------------|------------------|
| Whisper (STT) | 2 | 4GB | 10-30s per minute of audio |
| Ollama (Vision) | 1 | 8GB | 5-15s per image |
| Vibe Voice (TTS) | 4 | 2GB | 2-5s per sentence |
| Muse Talk (LipSync) | 1 | 12GB | 30-60s per clip |
| rembg | 2 | 1GB | 5-10s per frame |

## Multi-Project Support

The queue system enables working on multiple video projects simultaneously:

```mermaid
flowchart TB
    subgraph Projects
        P1[Project A]
        P2[Project B]
        P3[Project C]
    end

    subgraph Scheduler
        PQ[Priority Queue]
        RS[Resource Scheduler]
    end

    subgraph Execution
        W[Whisper Pool]
        T[TTS Pool]
        L[LipSync Pool]
    end

    P1 --> PQ
    P2 --> PQ
    P3 --> PQ

    PQ --> RS
    RS --> W
    RS --> T
    RS --> L
```

## Parallelization Strategy

1. **Within a single video**: Clips can be processed in parallel (STT, TTS, LipSync per clip)
2. **Across videos**: Multiple videos can progress through different pipeline stages
3. **Backpressure**: When queues fill, new work is queued rather than overwhelming servers
4. **Priority**: User-initiated operations get priority over background processing

## Resource Monitoring

Planned metrics to track:

- Queue depth per server
- Average wait time
- GPU VRAM utilization
- Throughput (clips/hour)
- Error rates

## Related Pages

- [[Architecture]] - System design
- [[Nodes]] - Node types including planned processing nodes
- [[Data-Flow]] - Data flow through the system
