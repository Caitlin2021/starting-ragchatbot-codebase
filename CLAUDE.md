# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Quick Start
```bash
# Start the application (recommended)
chmod +x run.sh && ./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Package Management
```bash
# Install/sync dependencies
uv sync

# Add new dependency
uv add package-name
```

### Environment Setup
- Create `.env` file in root with: `ANTHROPIC_API_KEY=your_key_here`
- Application runs on http://localhost:8000 (web interface)
- API docs available at http://localhost:8000/docs

## Architecture Overview

This is a **tool-enabled RAG (Retrieval-Augmented Generation) system** for querying course materials. The architecture follows a hub-and-spoke pattern with `RAGSystem` as the central orchestrator.

### Core Flow: User Query → RAG Orchestrator → Claude API (with tools) → Vector Search → Response

**Key Components:**

- **`RAGSystem` (rag_system.py)**: Central coordinator that manages all components and handles the main query flow
- **`AIGenerator` (ai_generator.py)**: Manages Anthropic Claude API calls with tool execution workflow
- **`ToolManager` + `CourseSearchTool` (search_tools.py)**: Implements Claude tool calling interface for semantic search
- **`VectorStore` (vector_store.py)**: ChromaDB wrapper with course name resolution and metadata filtering
- **`DocumentProcessor` (document_processor.py)**: Parses structured course documents and creates contextual chunks
- **`SessionManager` (session_manager.py)**: Maintains conversation history with configurable limits

### Critical Design Decisions

1. **Tool-Based Architecture**: Claude intelligently decides when to search vs. use general knowledge rather than always searching
2. **Two-Phase AI Processing**: Initial Claude call to analyze query, optional tool execution, follow-up call with results
3. **Contextual Chunking**: Document chunks include course title and lesson context for better retrieval
4. **Course Name Resolution**: Fuzzy matching allows queries like "MCP course" to find "MCP: Build Rich-Context AI Apps with Anthropic"
5. **Source Tracking**: Maintains provenance from search through to UI display

### Document Structure Expected
Course documents in `docs/` should follow this format:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [instructor]

Lesson 0: Introduction
Lesson Link: [lesson_url]
[lesson content...]
```

### Configuration (config.py)
- **Chunking**: 800 chars with 100 char overlap for optimal context retention
- **Vector Model**: `all-MiniLM-L6-v2` for embeddings (lightweight, fast)
- **AI Model**: `claude-sonnet-4-20250514` for generation
- **Search Limits**: Max 5 results, 2 conversation history entries
- **Database**: ChromaDB persisted to `./chroma_db`

### Data Flow Architecture
1. `FastAPI` receives query → validates with Pydantic models
2. `RAGSystem.query()` manages session, conversation history
3. `AIGenerator.generate_response()` calls Claude API with available tools
4. If Claude uses tools: `CourseSearchTool.execute()` → `VectorStore.search()`
5. Vector store resolves course names, applies filters, performs semantic search
6. Search results formatted with context, returned to Claude for synthesis
7. Final response includes answer + sources for UI transparency

### Session Management
- Sessions auto-created on first query if not provided
- Conversation history limited to prevent context overflow
- History formatted as "User: [query]\nAssistant: [response]" for Claude context

### Adding New Course Documents
Place `.txt`, `.pdf`, or `.docx` files in `docs/` folder. Application auto-loads on startup and skips duplicates based on course titles.

## Key File Relationships

- `app.py` → `rag_system.py`: API orchestrates RAG system
- `rag_system.py` → coordinates all components (AI, tools, vector store, sessions)
- `ai_generator.py` ↔ `search_tools.py`: Tool execution workflow
- `search_tools.py` → `vector_store.py`: Search tool uses vector store
- `document_processor.py` → `models.py`: Uses structured data models for parsing
- `vector_store.py` uses dual ChromaDB collections: course catalog (metadata) + course content (chunks)

## Important Implementation Notes

- **Error Handling**: Vector search errors return empty results rather than exceptions
- **Performance**: ChromaDB queries are cached; sentence transformers model loaded once
- **Security**: CORS enabled for all origins (development setup)
- **Tool Limits**: AI system prompt enforces "one search per query maximum" to prevent loops
- **Frontend**: Pure HTML/CSS/JS with marked.js for markdown rendering, no build process required
- always use uv to run python files or add any dependencies