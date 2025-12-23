# Node Types

## Overview

Nodes are the building blocks of video processing workflows. Each node has typed input and output connectors that determine valid connections.

## Implemented Nodes

```mermaid
flowchart LR
    subgraph Implemented
        VI[VideoInput]
        SS[StillSampler]
        V[Viewer]
        Sel[Selector]
        SP[StillPreview]
        GD[GenerateDialog]
        TV[TextView]
    end

    VI -->|video_out| SS
    VI -->|video_out| V
    SS -->|stills_out| Sel
    Sel -->|selected_out| SP
    Sel -->|array_out| GD
    SP -->|still_out| GD
    GD -->|text_out| TV
```

| Node | Purpose | Inputs | Outputs |
|------|---------|--------|---------|
| VideoInput | Upload and store video files | - | video_out |
| StillSampler | Extract stills at configurable intervals | video_in | stills_out |
| Viewer | Play uploaded video with controls | video_in | - |
| Selector | Select one still from array | stills_in | selected_out, array_out |
| StillPreview | Display selected still image | still_in | still_out |
| GenerateDialog | Generate dialog from stills via Ollama | stills_in | text_out |
| TextView | Display generated text | text_in | - |

## Planned Nodes (Phase 9-10)

```mermaid
flowchart LR
    subgraph Phase9["Phase 9: Audio Pipeline"]
        EC[ExtractCommentary]
        ED[EditDialog]
        N[Narration]
    end

    subgraph Phase10["Phase 10: Video Assembly"]
        LS[LipSync]
        TR[Transparency]
        CO[Composite]
        CM[Combine]
    end

    EC -->|transcript_out| ED
    ED -->|text_out| N
    N -->|audio_out| LS
    LS -->|video_out| TR
    TR -->|video_out| CO
    CO -->|video_out| CM
```

| Node | Purpose | Inputs | Outputs | Phase |
|------|---------|--------|---------|-------|
| ExtractCommentary | Whisper STT for audio | video_in | transcript_out | 9 |
| EditDialog | LLM text editing/cleanup | text_in | text_out | 9 |
| Narration | Vibe Voice TTS | text_in | audio_out | 9 |
| LipSync | Muse Talk avatar animation | avatar_in, audio_in | video_out | 10 |
| Transparency | rembg background removal | video_in | video_out | 10 |
| Composite | ffmpeg overlay compositing | base_in, overlay_in | video_out | 10 |
| Combine | Final video assembly | clips_in[] | video_out | 10 |

## Connection Rules

- Outputs can connect to multiple inputs (fan-out)
- Inputs can only have one connection (single source)
- Types must be compatible (video to video, text to text, etc.)
- Cycles are not allowed (DAG only)

## Related Pages

- [[Architecture]] - System design
- [[Data-Flow]] - How data flows through nodes
- [[Parallel-Processing]] - Parallel execution of node operations
