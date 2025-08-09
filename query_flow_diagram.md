# RAG System Query Processing Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend<br/>(script.js)
    participant API as FastAPI<br/>(app.py)
    participant RAG as RAG System<br/>(rag_system.py)
    participant AI as AI Generator<br/>(ai_generator.py)
    participant TM as Tool Manager<br/>(search_tools.py)
    participant VS as Vector Store<br/>(vector_store.py)
    participant DB as ChromaDB<br/>(Embeddings)
    participant Claude as Anthropic<br/>Claude API

    U->>F: Types query + clicks Send
    Note over F: Disable input, show loading
    
    F->>API: POST /api/query<br/>{query, session_id}
    
    API->>RAG: rag_system.query(query, session_id)
    Note over RAG: Create session if needed<br/>Get conversation history
    
    RAG->>AI: generate_response(query, history, tools)
    Note over AI: Build system prompt<br/>with conversation context
    
    AI->>Claude: messages.create()<br/>with tools available
    Note over Claude: Analyzes query<br/>Decides if search needed
    
    alt Claude wants to search
        Claude-->>AI: tool_use response
        AI->>TM: execute_tool("search_course_content")
        TM->>VS: search(query, course_name, lesson_num)
        
        Note over VS: 1. Resolve course name<br/>2. Build metadata filters<br/>3. Semantic search
        VS->>DB: query with embeddings
        DB-->>VS: documents + metadata + distances
        VS-->>TM: SearchResults object
        
        TM-->>AI: Formatted search results<br/>+ track sources
        AI->>Claude: Follow-up API call<br/>with search results
    end
    
    Claude-->>AI: Final text response
    AI-->>RAG: Generated answer
    
    Note over RAG: Update conversation<br/>history with Q&A
    RAG->>TM: get_last_sources()
    TM-->>RAG: Source list for UI
    RAG-->>API: (answer, sources)
    
    API-->>F: JSON response<br/>{answer, sources, session_id}
    
    Note over F: Update session ID<br/>Remove loading message
    F->>U: Display answer + sources
    Note over F: Re-enable input
```

## Key Components

### **Frontend (script.js)**
- User interface with chat functionality
- Manages session state and loading states
- Handles API communication and response display

### **FastAPI (app.py)**
- REST API endpoint `/api/query`
- Request/response validation with Pydantic
- Orchestrates RAG system calls

### **RAG System (rag_system.py)**
- Main coordinator for all components
- Manages conversation sessions
- Integrates AI, tools, and vector store

### **AI Generator (ai_generator.py)**
- Interfaces with Anthropic Claude API
- Handles tool execution workflow
- Manages conversation context and system prompts

### **Tool Manager + Search Tool (search_tools.py)**
- Implements course content search capability
- Tracks sources for UI display
- Formats search results with context

### **Vector Store (vector_store.py)**
- Semantic search using ChromaDB
- Course name resolution and filtering
- Embedding-based document retrieval

### **ChromaDB**
- Persistent vector database
- Stores course content as embeddings
- Enables semantic similarity search

## Data Flow Summary

1. **User Input** → Frontend captures and sends to API
2. **API Processing** → FastAPI validates and routes to RAG system  
3. **RAG Orchestration** → Manages session, prepares AI call
4. **AI Decision** → Claude determines if search is needed
5. **Tool Execution** → Search tool queries vector database
6. **Vector Search** → ChromaDB returns relevant course chunks
7. **AI Synthesis** → Claude generates answer from search results
8. **Response Assembly** → RAG system packages answer + sources
9. **Frontend Display** → UI shows formatted response to user

The system uses a **tool-based architecture** where Claude intelligently decides when to search course materials versus using its general knowledge, ensuring accurate and contextual responses about course content.