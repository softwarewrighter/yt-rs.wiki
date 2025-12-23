# yt-rs Wiki

A web-based node editor for video processing workflows, built with Rust.

## Overview

yt-rs provides a visual programming interface for building video processing pipelines. Users connect nodes on a canvas to define workflows that can:

- Upload and preview videos
- Extract still frames at configurable intervals
- Analyze images with AI vision models
- Generate text content (prolog, clips, epilog, YouTube descriptions)

## Pages

- [[Architecture]] - System design and component overview
- [[Nodes]] - Available node types and their connectors
- [[API-Endpoints]] - REST API reference
- [[Data-Flow]] - How data flows through the system
- [[Parallel-Processing]] - Planned parallel execution pipeline

## Quick Links

- [Main Repository](https://github.com/softwarewrighter/yt-rs)
- [PRD](https://github.com/softwarewrighter/yt-rs/blob/main/docs/PRD.md)
- [Adding Nodes Guide](https://github.com/softwarewrighter/yt-rs/blob/main/docs/adding-nodes-guidelines.md)

## Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | Yew 0.21 (Rust WASM) |
| Backend | Axum 0.7 |
| AI Integration | Ollama (llama3.2-vision) |
| Video Processing | FFmpeg |
| Build Tool | Trunk (WASM), Cargo (Rust) |
