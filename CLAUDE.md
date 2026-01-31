# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Run Commands

```bash
# Install dependencies
uv sync

# Run the application (from project root)
./run.sh
# OR manually:
cd backend && uv run uvicorn app:app --reload --port 8000

# Access points
# Web UI: http://localhost:8000
# API docs: http://localhost:8000/docs
```

## Environment Setup

Copy `.env.example` to `.env` and add your Anthropic API key:
```
ANTHROPIC_API_KEY=your_key_here
```

## Architecture Overview

This is a RAG (Retrieval-Augmented Generation) system for querying course materials.

### Request Flow

```
Frontend (script.js)
    → POST /api/query
    → FastAPI (app.py)
    → RAGSystem (rag_system.py) - orchestrator
    → AIGenerator (ai_generator.py) - calls Claude API with tools
    → Claude decides to use search_course_content tool
    → ToolManager executes CourseSearchTool (search_tools.py)
    → VectorStore (vector_store.py) queries ChromaDB
    → Results return to Claude for final answer generation
    → Response with sources back to frontend
```

### Key Components

- **RAGSystem** (`rag_system.py`): Main orchestrator that coordinates all components
- **AIGenerator** (`ai_generator.py`): Wraps Claude API with tool support. Uses a two-call pattern: first call may return tool_use, then executes tool and makes second call with results
- **VectorStore** (`vector_store.py`): ChromaDB wrapper with two collections:
  - `course_catalog`: Course metadata for semantic name matching
  - `course_content`: Chunked lesson content for search
- **CourseSearchTool** (`search_tools.py`): Tool that Claude can invoke. Implements the `Tool` abstract base class
- **DocumentProcessor** (`document_processor.py`): Parses course documents and chunks text with sentence-based splitting

### Course Document Format

Documents in `/docs` follow this structure:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [instructor]

Lesson 0: [lesson title]
Lesson Link: [url]
[content...]

Lesson 1: [lesson title]
...
```

### Configuration

All settings are in `backend/config.py`:
- `ANTHROPIC_MODEL`: Claude model (claude-sonnet-4-20250514)
- `EMBEDDING_MODEL`: all-MiniLM-L6-v2
- `CHUNK_SIZE`: 800 characters per chunk
- `CHUNK_OVERLAP`: 100 characters overlap
- `MAX_RESULTS`: 5 search results
- `MAX_HISTORY`: 2 conversation exchanges remembered

### Data Storage

- ChromaDB persists to `./chroma_db` directory
- Documents auto-load from `/docs` on startup (skips already-loaded courses)

### Frontend Features

**Word Filter** (`script.js`):
- Blocks queries containing "god" before sending to server
- Returns "I do not deal with GOD" message client-side

**Status Bar** (header):
- Real-time clock updating every second
- Server health indicator pinging `/api/courses` every 5 seconds
- Green dot = online, Red dot = offline
