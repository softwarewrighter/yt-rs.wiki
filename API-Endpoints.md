# API Endpoints

## Overview

The backend exposes a REST API at `/api/v1/` for all operations.

## Endpoints

```mermaid
flowchart TB
    subgraph API["/api/v1"]
        Health["/health"]
        Videos["/videos"]
        Stills["/stills"]
        Generate["/generate"]
        Workspace["/workspace"]
        Shutdown["/shutdown"]
    end

    subgraph VideoOps["Video Operations"]
        Upload["POST /videos/upload"]
        Stream["GET /videos/:id/stream"]
        Thumb["GET /videos/:id/thumbnail"]
    end

    subgraph StillOps["Still Operations"]
        GetStill["GET /stills/:video_id/:timestamp"]
    end

    subgraph GenOps["Generation Operations"]
        Dialog["POST /generate/dialog"]
    end

    subgraph WSOps["Workspace Operations"]
        Save["POST /workspace/save"]
        Restore["GET /workspace/restore"]
    end

    Videos --> VideoOps
    Stills --> StillOps
    Generate --> GenOps
    Workspace --> WSOps
```

## Reference

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/v1/health` | Health check |
| POST | `/api/v1/videos/upload` | Upload video file (max 500MB) |
| GET | `/api/v1/videos/:id/stream` | Stream video file |
| GET | `/api/v1/videos/:id/thumbnail` | Get video thumbnail |
| GET | `/api/v1/stills/:video_id/:timestamp` | Get still at timestamp |
| POST | `/api/v1/generate/dialog` | Generate dialog from stills |
| POST | `/api/v1/workspace/save` | Save current workspace |
| GET | `/api/v1/workspace/restore` | Restore saved workspace |
| POST | `/api/v1/shutdown` | Graceful server shutdown |

## Request/Response Examples

### Upload Video

```bash
curl -X POST http://localhost:1400/api/v1/videos/upload \
  -F "file=@video.mp4"
```

Response:
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "filename": "video.mp4",
  "duration_seconds": 120.5
}
```

### Generate Dialog

```bash
curl -X POST http://localhost:1400/api/v1/generate/dialog \
  -H "Content-Type: application/json" \
  -d '{
    "video_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamps": [10.0, 30.0, 60.0],
    "context": "This is a coding tutorial video"
  }'
```

Response:
```json
{
  "dialog": {
    "prolog": "Welcome to this coding tutorial...",
    "clips": [
      {"timestamp_seconds": 10.0, "dialog_text": "...", "is_interesting": true}
    ],
    "epilog": "Thanks for watching...",
    "youtube_description": "..."
  }
}
```

## Related Pages

- [[Architecture]] - System design
- [[Data-Flow]] - How data flows through the API
