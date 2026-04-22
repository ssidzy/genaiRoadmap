# 🚀 Complete Agentic AI Engineer Guide

> **From Zero to Production-Ready AI Agent Developer**

This comprehensive guide will take you from a complete beginner to building production-grade autonomous AI agents. Every concept is explained with detailed tutorials and visual Mermaid diagrams.

---

# 📍 SECTION 1: THE COMPLETE ROADMAP

## 🎯 Overview

Becoming an Agentic AI Engineer is a journey that typically spans **8-12 months** of dedicated learning. This roadmap breaks down the path into manageable phases, each building upon the previous one.

## 🗺️ The Complete Learning Roadmap

```mermaid
flowchart TB
    subgraph Phase1["📚 PHASE 1: FOUNDATIONS (Months 1-3)"]
        direction TB
        P1A[🐍 Python Mastery] --> P1B[⚡ Async Programming]
        P1B --> P1C[📝 Type Hints & Pydantic]
        P1C --> P1D[🎨 Decorators & Context Managers]
    end

    subgraph Phase2["🏗️ PHASE 2: BACKEND & AI BASICS (Months 3-5)"]
        direction TB
        P2A[🚀 FastAPI Framework] --> P2B[🔐 JWT Authentication]
        P2B --> P2C[🌐 CORS & Middleware]
        P2C --> P2D[⏳ Background Jobs - Redis/Celery]
        P2D --> P2E[🤖 LLM API Integration]
    end

    subgraph Phase3["🧠 PHASE 3: AGENTIC CORE (Months 5-8)"]
        direction TB
        P3A[🔗 LangChain Fundamentals] --> P3B[📊 LangGraph Workflows]
        P3B --> P3C[🔍 LangSmith Observability]
        P3C --> P3D[📚 RAG Pipelines]
        P3D --> P3E[🗄️ Vector Databases]
    end

    subgraph Phase4["🔧 PHASE 4: ADVANCED (Months 8-10)"]
        direction TB
        P4A[🔌 Model Context Protocol] --> P4B[💭 ReAct Pattern]
        P4B --> P4C[🪞 Self-Reflection]
        P4C --> P4D[📋 Plan-and-Execute]
        P4D --> P4E[👥 Multi-Agent Systems]
    end

    subgraph Phase5["🎯 PHASE 5: PRODUCTION (Months 10-12)"]
        direction TB
        P5A[📦 Portfolio Projects] --> P5B[🚀 Deployment & Scaling]
        P5B --> P5C[📊 Monitoring & Evals]
        P5C --> P5D[💼 Job Preparation]
    end

    Phase1 --> Phase2
    Phase2 --> Phase3
    Phase3 --> Phase4
    Phase4 --> Phase5

    style Phase1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Phase2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Phase3 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Phase4 fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style Phase5 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

---

## 📋 Detailed Phase Breakdown

### 🟢 Phase 1: Python Foundations (Months 1-3)

```mermaid
flowchart LR
    subgraph Skills["Core Python Skills"]
        A[Basic Python] --> B[OOP Concepts]
        B --> C[asyncio & await]
        C --> D[Type Hints]
        D --> E[Pydantic Models]
        E --> F[Decorators]
        F --> G[Context Managers]
    end
    
    subgraph Tools["Environment Tools"]
        H[venv/conda] --> I[pip/poetry]
        I --> J[Jupyter Notebooks]
        J --> K[VS Code Setup]
    end
    
    Skills --> Tools
    
    style A fill:#c8e6c9
    style G fill:#a5d6a7
```

| Week | Focus Area | Key Deliverable |
|------|-----------|-----------------|
| 1-2 | Python Basics & OOP | CLI calculator with classes |
| 3-4 | Asynchronous Programming | Async web scraper |
| 5-6 | Type Hints & Pydantic | Data validation library |
| 7-8 | Decorators & Context Managers | Custom logging framework |
| 9-10 | Environment Management | Reproducible project template |
| 11-12 | Integration Project | Async API client with full typing |

---

### 🔵 Phase 2: Backend & AI Basics (Months 3-5)

```mermaid
flowchart TB
    subgraph Backend["Backend Architecture"]
        A[FastAPI Setup] --> B[REST Endpoints]
        B --> C[Request/Response Models]
        C --> D[Dependency Injection]
    end
    
    subgraph Security["Security Layer"]
        E[JWT Tokens] --> F[Authentication]
        F --> G[Authorization RBAC]
        G --> H[CORS Config]
    end
    
    subgraph Async["Async Operations"]
        I[Redis Queue] --> J[Celery Workers]
        J --> K[Background Tasks]
        K --> L[Webhooks]
    end
    
    subgraph AI["AI Integration"]
        M[OpenAI API] --> N[Anthropic API]
        N --> O[Prompt Templates]
        O --> P[Streaming Responses]
    end
    
    Backend --> Security
    Security --> Async
    Async --> AI
    
    style Backend fill:#bbdefb
    style Security fill:#c5cae9
    style Async fill:#b2dfdb
    style AI fill:#ffe0b2
```

| Week | Focus Area | Key Deliverable |
|------|-----------|-----------------|
| 1-2 | FastAPI Fundamentals | CRUD API with validation |
| 3-4 | JWT & Security | Authenticated user system |
| 5-6 | Background Processing | Task queue implementation |
| 7-8 | LLM API Integration | Chat endpoint with streaming |

---

### 🟠 Phase 3: Agentic Core (Months 5-8)

```mermaid
flowchart TB
    subgraph LangChain["LangChain Mastery"]
        A[Models & Prompts] --> B[Chains - LCEL]
        B --> C[Memory Systems]
        C --> D[Output Parsers]
    end
    
    subgraph LangGraph["LangGraph Workflows"]
        E[State Management] --> F[Node Functions]
        F --> G[Conditional Edges]
        G --> H[Cycles & Loops]
        H --> I[Human-in-Loop]
    end
    
    subgraph RAG["RAG Pipeline"]
        J[Document Loading] --> K[Text Splitting]
        K --> L[Embeddings]
        L --> M[Vector Store]
        M --> N[Retrieval]
        N --> O[Generation]
    end
    
    subgraph Observability["LangSmith"]
        P[Tracing] --> Q[Debugging]
        Q --> R[Evaluations]
        R --> S[Benchmarks]
    end
    
    LangChain --> LangGraph
    LangGraph --> RAG
    RAG --> Observability
    
    style LangChain fill:#fff9c4
    style LangGraph fill:#ffecb3
    style RAG fill:#ffe0b2
    style Observability fill:#ffccbc
```

| Week | Focus Area | Key Deliverable |
|------|-----------|-----------------|
| 1-2 | LangChain Fundamentals | Q&A chain with memory |
| 3-4 | LCEL & Composition | Multi-step reasoning chain |
| 5-6 | LangGraph Basics | Simple agent with tools |
| 7-8 | Stateful Workflows | Multi-turn conversation agent |
| 9-10 | RAG Implementation | Document Q&A system |
| 11-12 | LangSmith Integration | Traced & evaluated agent |

---

### 🔴 Phase 4: Advanced Patterns (Months 8-10)

```mermaid
flowchart TB
    subgraph MCP["Model Context Protocol"]
        A[MCP Architecture] --> B[Host/Client/Server]
        B --> C[Tool Discovery]
        C --> D[Custom MCP Servers]
    end
    
    subgraph Reasoning["Reasoning Patterns"]
        E[ReAct Pattern] --> F[Think-Act-Observe]
        F --> G[Self-Reflection]
        G --> H[Plan-and-Execute]
        H --> I[ReWOO]
    end
    
    subgraph MultiAgent["Multi-Agent Systems"]
        J[Agent Roles] --> K[Communication]
        K --> L[Coordination]
        L --> M[Consensus]
    end
    
    MCP --> Reasoning
    Reasoning --> MultiAgent
    
    style MCP fill:#f8bbd9
    style Reasoning fill:#e1bee7
    style MultiAgent fill:#d1c4e9
```

| Week | Focus Area | Key Deliverable |
|------|-----------|-----------------|
| 1-2 | MCP Protocol | Database MCP server |
| 3-4 | ReAct Implementation | Research agent with tools |
| 5-6 | Self-Reflection | Self-correcting code agent |
| 7-8 | Multi-Agent Systems | Collaborative research team |

---

### 🟣 Phase 5: Production & Career (Months 10-12)

```mermaid
flowchart TB
    subgraph Portfolio["Portfolio Projects"]
        A[RAG Chatbot] --> B[Research Agent]
        B --> C[Code Assistant]
        C --> D[Multi-Agent System]
    end
    
    subgraph Production["Production Skills"]
        E[Docker/K8s] --> F[CI/CD Pipelines]
        F --> G[Monitoring]
        G --> H[Cost Optimization]
    end
    
    subgraph Career["Career Preparation"]
        I[GitHub Portfolio] --> J[Technical Blog]
        J --> K[Mock Interviews]
        K --> L[Networking]
    end
    
    Portfolio --> Production
    Production --> Career
    
    style Portfolio fill:#e1bee7
    style Production fill:#d1c4e9
    style Career fill:#c5cae9
```

| Week | Focus Area | Key Deliverable |
|------|-----------|-----------------|
| 1-2 | Portfolio Project 1 | Production RAG chatbot |
| 3-4 | Portfolio Project 2 | Autonomous research agent |
| 5-6 | Deployment & DevOps | Dockerized, monitored deployment |
| 7-8 | Interview Preparation | Technical blog + mock interviews |

---

## 🎯 Quick Reference: Skills Matrix

```mermaid
mindmap
  root((Agentic AI Engineer))
    Python
      asyncio
      Type Hints
      Pydantic
      Decorators
    Backend
      FastAPI
      JWT/Auth
      Redis/Celery
      CORS
    LangChain Ecosystem
      LangChain
      LangGraph
      LangSmith
    RAG
      Embeddings
      Vector DBs
      Retrievers
    Advanced
      MCP Protocol
      ReAct
      Multi-Agent
      Plan-Execute
```

---

## 📚 Learning Resources

### Free Courses & Documentation
| Resource | Focus Area | Link |
|----------|-----------|------|
| LangChain Documentation | Full ecosystem | langchain.com |
| DeepLearning.AI Short Courses | LangGraph, Agents | deeplearning.ai |
| FastAPI Documentation | Backend | fastapi.tiangolo.com |
| Anthropic MCP Docs | Protocol | modelcontextprotocol.io |

### YouTube Channels
- **Sam Witteveen** - LangChain tutorials
- **James Briggs** - RAG & vector databases
- **AI Jason** - Agentic AI patterns

---

## ✅ Roadmap Checklist

Use this checklist to track your progress:

- [ ] **Phase 1**: Python mastery including async programming
- [ ] **Phase 2**: FastAPI backend with JWT authentication
- [ ] **Phase 3**: LangChain + LangGraph + RAG implementation
- [ ] **Phase 4**: MCP, ReAct, and multi-agent systems
- [ ] **Phase 5**: Portfolio projects and job preparation

---

---

# 📍 SECTION 2: PYTHON FOUNDATIONS TUTORIAL

## 🐍 Why Python Mastery Matters for Agentic AI

Python isn't just "a language you need to know" – it's the **backbone** of the entire AI ecosystem. For Agentic AI specifically, you need to go beyond basics because:

1. **Agents make thousands of API calls** → Need async programming
2. **Data flows through complex structures** → Need type hints & validation
3. **Tools must be standardized** → Need decorators
4. **Resources must be managed safely** → Need context managers

```mermaid
flowchart TB
    subgraph Why["Why Production Python?"]
        A[Basic Python] -->|Not Enough| B[Production Python]
    end
    
    subgraph Problems["Agent Challenges"]
        C[Slow Sequential API Calls]
        D[Data Schema Errors]
        E[Resource Leaks]
        F[Inconsistent Tool Registration]
    end
    
    subgraph Solutions["Python Solutions"]
        G[asyncio - Concurrent Calls]
        H[Type Hints + Pydantic]
        I[Context Managers]
        J[Decorators]
    end
    
    C --> G
    D --> H
    E --> I
    F --> J
    
    style Why fill:#ffebee
    style Problems fill:#ffcdd2
    style Solutions fill:#c8e6c9
```

---

## ⚡ TOPIC 1: Asynchronous Programming (asyncio)

### 🤔 What is Asynchronous Programming?

Imagine you're a chef in a restaurant:
- **Synchronous**: Cook one dish completely, then start the next (slow!)
- **Asynchronous**: Start boiling pasta, while it boils start chopping vegetables, while waiting check another dish (efficient!)

```mermaid
sequenceDiagram
    participant Chef as Your Program
    participant Pasta as API Call 1
    participant Salad as API Call 2
    participant Steak as API Call 3
    
    Note over Chef: SYNCHRONOUS (Slow)
    Chef->>Pasta: Start cooking
    Pasta-->>Chef: Done (3 min)
    Chef->>Salad: Start preparing
    Salad-->>Chef: Done (2 min)
    Chef->>Steak: Start grilling
    Steak-->>Chef: Done (5 min)
    Note over Chef: Total: 10 minutes
    
    Note over Chef: ASYNCHRONOUS (Fast)
    Chef->>Pasta: Start cooking
    Chef->>Salad: Start preparing
    Chef->>Steak: Start grilling
    Pasta-->>Chef: Done
    Salad-->>Chef: Done
    Steak-->>Chef: Done
    Note over Chef: Total: 5 minutes (parallel!)
```

### 🧠 How asyncio Works

```mermaid
flowchart TB
    subgraph EventLoop["🔄 Event Loop (The Brain)"]
        direction TB
        A[Check Task Queue] --> B{Any Task Ready?}
        B -->|Yes| C[Execute Task]
        B -->|No| D[Wait for I/O]
        C --> E{Task Waiting?}
        E -->|Yes, await| F[Pause Task, Add to Wait List]
        E -->|No, Done| G[Mark Complete]
        F --> A
        G --> A
        D --> A
    end
    
    subgraph Tasks["📋 Task Queue"]
        T1[Task 1: API Call]
        T2[Task 2: DB Query]
        T3[Task 3: File Read]
    end
    
    Tasks --> EventLoop
    
    style EventLoop fill:#e3f2fd
    style Tasks fill:#fff3e0
```

### 📝 Basic Syntax Explained

```python
# The 'async' keyword makes a function a "coroutine"
# Think of it as saying: "This function CAN pause and resume"

async def fetch_data():
    # 'await' is where the function PAUSES
    # It says: "I'm waiting for this, do other work meanwhile"
    result = await some_api_call()
    return result
```

```mermaid
flowchart LR
    subgraph Keywords["Keywords Explained"]
        A["async def"] -->|Creates| B[Coroutine Function]
        C["await"] -->|Pauses at| D[I/O Operation]
        E["asyncio.run()"] -->|Starts| F[Event Loop]
        G["asyncio.gather()"] -->|Runs| H[Multiple Tasks Together]
    end
    
    style A fill:#bbdefb
    style C fill:#c8e6c9
    style E fill:#fff9c4
    style G fill:#ffccbc
```

### 🔰 Example 1: Your First Async Function

```python
import asyncio

# Regular function (synchronous)
def greet_sync(name):
    return f"Hello, {name}!"

# Async function (can pause and resume)
async def greet_async(name):
    # Simulate waiting (like waiting for API response)
    await asyncio.sleep(1)  # Pause for 1 second
    return f"Hello, {name}!"

# Running async functions
async def main():
    result = await greet_async("AI Agent")
    print(result)

# This starts the event loop
asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph Execution["Execution Flow"]
        A[asyncio.run main] --> B[Call greet_async]
        B --> C[Hit await asyncio.sleep]
        C --> D[Pause - Event loop free]
        D --> E[1 second passes]
        E --> F[Resume greet_async]
        F --> G[Return result]
        G --> H[Print Hello, AI Agent!]
    end
    
    style C fill:#fff9c4
    style D fill:#c8e6c9
```

### 🔰 Example 2: Running Multiple Tasks in Parallel

```python
import asyncio
import time

async def call_llm_api(prompt: str, delay: int) -> str:
    """Simulate an LLM API call with variable response time"""
    print(f"📤 Sending: {prompt}")
    await asyncio.sleep(delay)  # Simulates network delay
    print(f"📥 Received response for: {prompt}")
    return f"Response to: {prompt}"

async def main():
    start = time.time()
    
    # ❌ SLOW WAY: Sequential (one after another)
    # result1 = await call_llm_api("Question 1", 2)
    # result2 = await call_llm_api("Question 2", 2)
    # result3 = await call_llm_api("Question 3", 2)
    # Total time: 6 seconds!
    
    # ✅ FAST WAY: Parallel (all at once)
    results = await asyncio.gather(
        call_llm_api("Question 1", 2),
        call_llm_api("Question 2", 2),
        call_llm_api("Question 3", 2)
    )
    # Total time: 2 seconds!
    
    end = time.time()
    print(f"⏱️ Total time: {end - start:.2f} seconds")
    print(f"📊 Results: {results}")

asyncio.run(main())
```

```mermaid
gantt
    title Sequential vs Parallel Execution
    dateFormat ss
    axisFormat %S
    
    section Sequential
    API Call 1    :seq1, 00, 2s
    API Call 2    :seq2, after seq1, 2s
    API Call 3    :seq3, after seq2, 2s
    
    section Parallel
    API Call 1    :par1, 00, 2s
    API Call 2    :par2, 00, 2s
    API Call 3    :par3, 00, 2s
```

### 🔰 Example 3: Real Agent Pattern - Parallel Tool Calls

```python
import asyncio
from typing import List, Dict

async def search_web(query: str) -> Dict:
    """Simulate web search tool"""
    await asyncio.sleep(1.5)
    return {"tool": "web_search", "query": query, "results": ["result1", "result2"]}

async def query_database(sql: str) -> Dict:
    """Simulate database query tool"""
    await asyncio.sleep(1.0)
    return {"tool": "database", "query": sql, "data": [{"id": 1}, {"id": 2}]}

async def call_calculator(expression: str) -> Dict:
    """Simulate calculator tool"""
    await asyncio.sleep(0.5)
    return {"tool": "calculator", "expression": expression, "result": eval(expression)}

async def agent_execute_tools(tool_calls: List[Dict]) -> List[Dict]:
    """
    An agent might need to call multiple tools.
    This executes them all in parallel!
    """
    tasks = []
    
    for call in tool_calls:
        if call["tool"] == "web_search":
            tasks.append(search_web(call["query"]))
        elif call["tool"] == "database":
            tasks.append(query_database(call["query"]))
        elif call["tool"] == "calculator":
            tasks.append(call_calculator(call["expression"]))
    
    # Execute all tools in parallel
    results = await asyncio.gather(*tasks)
    return results

# Agent receives these tool calls from LLM
async def main():
    tool_calls = [
        {"tool": "web_search", "query": "latest AI news"},
        {"tool": "database", "query": "SELECT * FROM users"},
        {"tool": "calculator", "expression": "100 * 0.15"}
    ]
    
    print("🤖 Agent executing tools in parallel...")
    results = await agent_execute_tools(tool_calls)
    
    for result in results:
        print(f"✅ {result}")

asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph Agent["🤖 AI Agent"]
        A[Receive LLM Response] --> B[Parse Tool Calls]
        B --> C[Execute in Parallel]
    end
    
    subgraph Parallel["⚡ Parallel Execution"]
        C --> D[Web Search - 1.5s]
        C --> E[Database Query - 1.0s]
        C --> F[Calculator - 0.5s]
    end
    
    subgraph Gather["📊 Gather Results"]
        D --> G[Combine All Results]
        E --> G
        F --> G
    end
    
    G --> H[Send Back to LLM]
    
    style Agent fill:#e3f2fd
    style Parallel fill:#c8e6c9
    style Gather fill:#fff9c4
```

### ⚠️ Common Mistakes & Solutions

```mermaid
flowchart TB
    subgraph Mistakes["❌ Common Mistakes"]
        M1["Forgetting await"] --> E1["Coroutine never executed!"]
        M2["Using time.sleep()"] --> E2["Blocks entire event loop!"]
        M3["Running async in sync"] --> E3["RuntimeError!"]
    end
    
    subgraph Solutions["✅ Solutions"]
        S1["Always await coroutines"]
        S2["Use asyncio.sleep() instead"]
        S3["Use asyncio.run() or await"]
    end
    
    E1 --> S1
    E2 --> S2
    E3 --> S3
    
    style Mistakes fill:#ffcdd2
    style Solutions fill:#c8e6c9
```

```python
# ❌ MISTAKE 1: Forgetting await
async def bad_example():
    fetch_data()  # This returns a coroutine object, doesn't execute!
    
# ✅ CORRECT
async def good_example():
    await fetch_data()  # Now it actually runs!

# ❌ MISTAKE 2: Using time.sleep (BLOCKS everything!)
async def bad_sleep():
    time.sleep(5)  # BLOCKS the entire event loop!
    
# ✅ CORRECT
async def good_sleep():
    await asyncio.sleep(5)  # Allows other tasks to run

# ❌ MISTAKE 3: Calling async function from regular function
def regular_function():
    result = some_async_function()  # Returns coroutine, not result!
    
# ✅ CORRECT
def regular_function():
    result = asyncio.run(some_async_function())  # Properly executes
```

---

## 📝 TOPIC 2: Type Hints and Pydantic

### 🤔 What are Type Hints?

Type hints tell Python (and developers) what types of data your functions expect and return. **Python doesn't enforce them**, but tools like `mypy` can check them.

```mermaid
flowchart LR
    subgraph Without["Without Type Hints 😕"]
        A["def process(data):"] --> B["What is data? List? Dict? String?"]
    end
    
    subgraph With["With Type Hints 😊"]
        C["def process(data: List[str]) -> Dict:"] --> D["Clear! Takes list of strings, returns dict"]
    end
    
    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

### 🧠 Why Type Hints Matter for AI Agents

```mermaid
flowchart TB
    subgraph Problem["The Problem in Agentic AI"]
        A[LLM generates JSON] --> B[Parse to Python object]
        B --> C{Schema correct?}
        C -->|No| D[💥 Agent crashes!]
        C -->|Yes| E[✅ Continue]
    end
    
    subgraph Solution["The Solution"]
        F[Define expected types] --> G[Pydantic validates]
        G --> H{Valid?}
        H -->|No| I[Clear error message]
        H -->|Yes| J[✅ Safe to proceed]
    end
    
    style D fill:#ffcdd2
    style E fill:#c8e6c9
    style I fill:#fff9c4
    style J fill:#c8e6c9
```

### 📝 Basic Type Hints

```python
from typing import List, Dict, Optional, Union, Tuple, Any

# Basic types
name: str = "Agent"
age: int = 1
is_active: bool = True
temperature: float = 0.7

# Function with type hints
def greet(name: str) -> str:
    return f"Hello, {name}!"

# Collections
def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}

# Optional (can be None)
def find_user(user_id: int) -> Optional[str]:
    """Returns username or None if not found"""
    users = {1: "Alice", 2: "Bob"}
    return users.get(user_id)

# Union (multiple possible types)
def process_input(data: Union[str, List[str]]) -> List[str]:
    if isinstance(data, str):
        return [data]
    return data

# Tuple with specific types
def get_coordinates() -> Tuple[float, float]:
    return (40.7128, -74.0060)
```

```mermaid
flowchart TB
    subgraph Basic["Basic Types"]
        A[str] --> A1["'hello'"]
        B[int] --> B1["42"]
        C[float] --> C1["3.14"]
        D[bool] --> D1["True/False"]
    end
    
    subgraph Collections["Collection Types"]
        E["List[str]"] --> E1["['a', 'b', 'c']"]
        F["Dict[str, int]"] --> F1["{'a': 1, 'b': 2}"]
        G["Tuple[int, str]"] --> G1["(1, 'hello')"]
        H["Set[int]"] --> H1["{1, 2, 3}"]
    end
    
    subgraph Special["Special Types"]
        I["Optional[str]"] --> I1["str or None"]
        J["Union[str, int]"] --> J1["str or int"]
        K["Any"] --> K1["Anything"]
    end
    
    style Basic fill:#e3f2fd
    style Collections fill:#fff9c4
    style Special fill:#f3e5f5
```

### 🔰 Pydantic: Data Validation Made Easy

Pydantic is a library that uses type hints to **validate data at runtime**. It's essential for agentic AI because LLMs return unpredictable outputs.

```mermaid
flowchart LR
    A[Raw JSON from LLM] --> B[Pydantic Model]
    B --> C{Validation}
    C -->|Pass| D[✅ Clean Python Object]
    C -->|Fail| E[❌ ValidationError with details]
    
    style D fill:#c8e6c9
    style E fill:#ffcdd2
```

### 🔰 Example 1: Basic Pydantic Model

```python
from pydantic import BaseModel, Field
from typing import List, Optional

# Define a model
class User(BaseModel):
    name: str
    email: str
    age: int
    tags: List[str] = []  # Default empty list

# Create instance - validation happens automatically!
user = User(
    name="Alice",
    email="alice@example.com",
    age=25,
    tags=["admin", "active"]
)

print(user.name)  # "Alice"
print(user.model_dump())  # Convert to dictionary

# ❌ This would raise ValidationError
# bad_user = User(name="Bob", email="bob@test.com", age="not a number")
# pydantic_core._pydantic_core.ValidationError: 1 validation error for User
# age
#   Input should be a valid integer, unable to parse string as an integer
```

```mermaid
flowchart TB
    subgraph Input["Input Data"]
        A["{'name': 'Alice', 'email': '...', 'age': 25}"]
    end
    
    subgraph Model["Pydantic Model"]
        B[class User] --> C[name: str]
        B --> D[email: str]
        B --> E[age: int]
        B --> F["tags: List[str] = []"]
    end
    
    subgraph Validation["Validation Process"]
        G{Type Check}
        G -->|name is str?| H[✅ Yes]
        G -->|email is str?| I[✅ Yes]
        G -->|age is int?| J[✅ Yes]
    end
    
    subgraph Output["Output"]
        K[User Object with .name, .email, .age]
    end
    
    Input --> Validation
    Validation --> Output
    
    style Input fill:#e3f2fd
    style Model fill:#fff9c4
    style Output fill:#c8e6c9
```

### 🔰 Example 2: Agent Tool Input/Output Validation

```python
from pydantic import BaseModel, Field, validator
from typing import List, Optional, Literal
from enum import Enum

class SearchType(str, Enum):
    WEB = "web"
    IMAGES = "images"
    NEWS = "news"

class SearchToolInput(BaseModel):
    """Validates input from LLM for search tool"""
    query: str = Field(..., min_length=1, max_length=500, description="Search query")
    search_type: SearchType = Field(default=SearchType.WEB)
    max_results: int = Field(default=10, ge=1, le=100)
    
    @validator('query')
    def clean_query(cls, v):
        return v.strip()

class SearchResult(BaseModel):
    """Structure for each search result"""
    title: str
    url: str
    snippet: str
    relevance_score: float = Field(ge=0.0, le=1.0)

class SearchToolOutput(BaseModel):
    """Validates output from search tool"""
    query: str
    results: List[SearchResult]
    total_found: int
    search_time_ms: float

# Usage in an agent
def execute_search_tool(raw_input: dict) -> SearchToolOutput:
    # Validate input from LLM
    try:
        validated_input = SearchToolInput(**raw_input)
    except Exception as e:
        raise ValueError(f"Invalid tool input: {e}")
    
    # Perform search (simplified)
    results = [
        SearchResult(
            title="AI Agents Guide",
            url="https://example.com/ai-agents",
            snippet="Learn about AI agents...",
            relevance_score=0.95
        )
    ]
    
    # Return validated output
    return SearchToolOutput(
        query=validated_input.query,
        results=results,
        total_found=1,
        search_time_ms=150.5
    )
```

```mermaid
flowchart TB
    subgraph LLM["🤖 LLM Output"]
        A["{'query': 'AI news', 'max_results': 5}"]
    end
    
    subgraph Validation["🔍 Input Validation"]
        B[SearchToolInput Model]
        C{Valid?}
        D[query: min 1, max 500 chars]
        E[search_type: web/images/news]
        F[max_results: 1-100]
    end
    
    subgraph Tool["🔧 Tool Execution"]
        G[Execute Search]
    end
    
    subgraph OutputVal["📤 Output Validation"]
        H[SearchToolOutput Model]
        I["Structured, typed results"]
    end
    
    LLM --> Validation
    B --> D
    B --> E
    B --> F
    D --> C
    E --> C
    F --> C
    C -->|Yes| Tool
    C -->|No| J[❌ ValidationError]
    Tool --> OutputVal
    
    style LLM fill:#e3f2fd
    style Validation fill:#fff9c4
    style Tool fill:#c8e6c9
    style OutputVal fill:#f3e5f5
```

### 🔰 Example 3: Complex Nested Models for Agent State

```python
from pydantic import BaseModel, Field
from typing import List, Optional, Dict, Any
from datetime import datetime
from enum import Enum

class MessageRole(str, Enum):
    USER = "user"
    ASSISTANT = "assistant"
    SYSTEM = "system"
    TOOL = "tool"

class Message(BaseModel):
    role: MessageRole
    content: str
    timestamp: datetime = Field(default_factory=datetime.now)
    metadata: Dict[str, Any] = {}

class ToolCall(BaseModel):
    tool_name: str
    arguments: Dict[str, Any]
    result: Optional[str] = None
    success: bool = True

class AgentState(BaseModel):
    """Complete state of an AI agent - validated!"""
    agent_id: str
    conversation_id: str
    messages: List[Message] = []
    tool_calls: List[ToolCall] = []
    current_goal: Optional[str] = None
    iteration_count: int = 0
    max_iterations: int = Field(default=10, ge=1, le=100)
    
    def add_message(self, role: MessageRole, content: str):
        self.messages.append(Message(role=role, content=content))
    
    def is_complete(self) -> bool:
        return self.iteration_count >= self.max_iterations

# Usage
state = AgentState(
    agent_id="agent-001",
    conversation_id="conv-123",
    current_goal="Research AI trends"
)

state.add_message(MessageRole.USER, "What are the latest AI trends?")
state.add_message(MessageRole.ASSISTANT, "Let me search for that...")

print(state.model_dump_json(indent=2))
```

```mermaid
classDiagram
    class AgentState {
        +str agent_id
        +str conversation_id
        +List~Message~ messages
        +List~ToolCall~ tool_calls
        +Optional~str~ current_goal
        +int iteration_count
        +int max_iterations
        +add_message()
        +is_complete()
    }
    
    class Message {
        +MessageRole role
        +str content
        +datetime timestamp
        +Dict metadata
    }
    
    class ToolCall {
        +str tool_name
        +Dict arguments
        +Optional~str~ result
        +bool success
    }
    
    class MessageRole {
        <<enumeration>>
        USER
        ASSISTANT
        SYSTEM
        TOOL
    }
    
    AgentState "1" --> "*" Message
    AgentState "1" --> "*" ToolCall
    Message --> MessageRole
```

---

## 🎨 TOPIC 3: Decorators

### 🤔 What is a Decorator?

A decorator is a function that **wraps another function** to extend its behavior without modifying its code. Think of it as a gift wrapper around a present.

```mermaid
flowchart LR
    subgraph Before["Before Decoration"]
        A[Original Function]
    end
    
    subgraph Decorator["Decorator Wraps It"]
        B[Decorator Function]
        C[Original Function]
        B --> C
    end
    
    subgraph After["After Decoration"]
        D["Enhanced Function<br>(Same name, extra features)"]
    end
    
    Before --> Decorator --> After
    
    style Before fill:#e3f2fd
    style Decorator fill:#fff9c4
    style After fill:#c8e6c9
```

### 🧠 Why Decorators Matter for AI Agents

```mermaid
flowchart TB
    subgraph Uses["Decorator Use Cases in Agents"]
        A[🔧 Tool Registration] --> A1["@tool decorator marks functions as tools"]
        B[📊 Logging & Tracing] --> B1["Automatically log all tool calls"]
        C[🔄 Retry Logic] --> C1["Retry failed API calls"]
        D[⏱️ Timing] --> D1["Measure execution time"]
        E[✅ Validation] --> E1["Validate inputs/outputs"]
    end
    
    style A fill:#e3f2fd
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffccbc
    style E fill:#e1bee7
```

### 🔰 Example 1: Basic Decorator (Step by Step)

```python
# Step 1: A decorator is just a function that takes a function
def my_decorator(func):
    # Step 2: It defines a wrapper function inside
    def wrapper(*args, **kwargs):
        print("🚀 Before the function runs")
        result = func(*args, **kwargs)  # Call original function
        print("✅ After the function runs")
        return result
    return wrapper  # Return the wrapper

# Step 3: Apply decorator with @ syntax
@my_decorator
def say_hello(name):
    print(f"Hello, {name}!")

# When you call say_hello, it actually calls wrapper
say_hello("World")

# Output:
# 🚀 Before the function runs
# Hello, World!
# ✅ After the function runs
```

```mermaid
sequenceDiagram
    participant User
    participant Wrapper as wrapper()
    participant Original as say_hello()
    
    User->>Wrapper: say_hello("World")
    Wrapper->>Wrapper: print("🚀 Before...")
    Wrapper->>Original: call original func
    Original->>Original: print("Hello, World!")
    Original-->>Wrapper: return
    Wrapper->>Wrapper: print("✅ After...")
    Wrapper-->>User: return result
```

### 🔰 Example 2: Timing Decorator (Practical)

```python
import time
from functools import wraps

def timer(func):
    """Decorator that measures function execution time"""
    @wraps(func)  # Preserves original function's name and docstring
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"⏱️ {func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_operation():
    """This function is slow"""
    time.sleep(2)
    return "Done!"

result = slow_operation()
# Output: ⏱️ slow_operation took 2.0012 seconds
```

```mermaid
flowchart TB
    subgraph Timer["Timer Decorator Flow"]
        A[Start Timer] --> B[Call Original Function]
        B --> C[Wait for completion]
        C --> D[Stop Timer]
        D --> E[Print Duration]
        E --> F[Return Result]
    end
    
    style A fill:#fff9c4
    style D fill:#fff9c4
    style E fill:#c8e6c9
```

### 🔰 Example 3: Retry Decorator (Essential for API Calls)

```python
import time
from functools import wraps
from typing import Type
import random

def retry(max_attempts: int = 3, delay: float = 1.0, exceptions: tuple = (Exception,)):
    """
    Decorator that retries a function if it fails.
    Essential for unreliable API calls!
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    print(f"⚠️ Attempt {attempt}/{max_attempts} failed: {e}")
                    
                    if attempt < max_attempts:
                        print(f"🔄 Retrying in {delay} seconds...")
                        time.sleep(delay)
            
            raise last_exception
        return wrapper
    return decorator

# Usage
@retry(max_attempts=3, delay=1.0)
def call_unreliable_api():
    """Simulates an API that sometimes fails"""
    if random.random() < 0.7:  # 70% chance of failure
        raise ConnectionError("API is down!")
    return {"status": "success"}

# Will automatically retry up to 3 times!
try:
    result = call_unreliable_api()
    print(f"✅ Got result: {result}")
except ConnectionError:
    print("❌ All retries failed")
```

```mermaid
flowchart TB
    A[Call Function] --> B{Success?}
    B -->|Yes| C[✅ Return Result]
    B -->|No| D{Attempts Left?}
    D -->|Yes| E[Wait delay seconds]
    E --> A
    D -->|No| F[❌ Raise Exception]
    
    style C fill:#c8e6c9
    style F fill:#ffcdd2
    style E fill:#fff9c4
```

### 🔰 Example 4: Tool Registration Decorator (Agent Pattern)

```python
from functools import wraps
from typing import Callable, Dict, Any, List
from pydantic import BaseModel

# Global registry of tools
TOOL_REGISTRY: Dict[str, Dict[str, Any]] = {}

def tool(name: str = None, description: str = ""):
    """
    Decorator to register a function as an agent tool.
    This is how LangChain's @tool decorator works!
    """
    def decorator(func: Callable):
        tool_name = name or func.__name__
        
        @wraps(func)
        def wrapper(*args, **kwargs):
            print(f"🔧 Executing tool: {tool_name}")
            result = func(*args, **kwargs)
            print(f"✅ Tool {tool_name} completed")
            return result
        
        # Register the tool
        TOOL_REGISTRY[tool_name] = {
            "function": wrapper,
            "description": description or func.__doc__ or "",
            "name": tool_name
        }
        
        return wrapper
    return decorator

# Register tools using the decorator
@tool(name="web_search", description="Search the web for information")
def search_web(query: str) -> List[str]:
    """Searches the web and returns results"""
    return [f"Result 1 for {query}", f"Result 2 for {query}"]

@tool(name="calculator", description="Perform mathematical calculations")
def calculate(expression: str) -> float:
    """Evaluates a math expression"""
    return eval(expression)

# Now the agent can discover and use these tools!
def agent_get_available_tools():
    """Agent can list all registered tools"""
    return list(TOOL_REGISTRY.keys())

def agent_execute_tool(tool_name: str, **kwargs):
    """Agent can execute any registered tool"""
    if tool_name not in TOOL_REGISTRY:
        raise ValueError(f"Unknown tool: {tool_name}")
    
    tool_info = TOOL_REGISTRY[tool_name]
    return tool_info["function"](**kwargs)

# Example usage
print("Available tools:", agent_get_available_tools())
# Output: Available tools: ['web_search', 'calculator']

result = agent_execute_tool("calculator", expression="10 * 5 + 3")
# Output: 🔧 Executing tool: calculator
#         ✅ Tool calculator completed
print(f"Result: {result}")  # Result: 53
```

```mermaid
flowchart TB
    subgraph Registration["Tool Registration"]
        A["@tool decorator"] --> B[Wraps Function]
        B --> C[Adds to TOOL_REGISTRY]
    end
    
    subgraph Registry["TOOL_REGISTRY (Global)"]
        D["web_search: {func, desc}"]
        E["calculator: {func, desc}"]
    end
    
    subgraph Agent["Agent Runtime"]
        F[List Available Tools] --> G[TOOL_REGISTRY.keys]
        H[Execute Tool] --> I[TOOL_REGISTRY lookup]
        I --> J[Call registered function]
    end
    
    Registration --> Registry
    Registry --> Agent
    
    style Registration fill:#e3f2fd
    style Registry fill:#fff9c4
    style Agent fill:#c8e6c9
```

---

## 🔒 TOPIC 4: Context Managers

### 🤔 What is a Context Manager?

A context manager ensures resources are properly **acquired and released**, even if errors occur. The `with` statement is how you use them.

```mermaid
flowchart TB
    subgraph Problem["Without Context Manager ❌"]
        A[Open File] --> B[Process Data]
        B --> C{Error?}
        C -->|Yes| D[File stays open! 💀]
        C -->|No| E[Close File manually]
    end
    
    subgraph Solution["With Context Manager ✅"]
        F["with open() as f:"] --> G[Process Data]
        G --> H{Error?}
        H -->|Yes| I[File auto-closed ✓]
        H -->|No| J[File auto-closed ✓]
    end
    
    style D fill:#ffcdd2
    style I fill:#c8e6c9
    style J fill:#c8e6c9
```

### 🧠 Why Context Managers Matter for AI Agents

```mermaid
flowchart TB
    subgraph Resources["Resources Agents Manage"]
        A[📄 File Handles]
        B[🔗 API Connections]
        C[🗃️ Database Sessions]
        D[🔐 Authentication Tokens]
        E[📡 Websocket Connections]
    end
    
    subgraph Benefits["Context Manager Benefits"]
        F[Auto-cleanup on error]
        G[No resource leaks]
        H[Clean, readable code]
        I[Transaction safety]
    end
    
    Resources --> Benefits
    
    style Resources fill:#e3f2fd
    style Benefits fill:#c8e6c9
```

### 🔰 Example 1: Basic Usage (Files)

```python
# ❌ Bad: Manual resource management
file = open("data.txt", "r")
try:
    content = file.read()
finally:
    file.close()  # Must remember to close!

# ✅ Good: Context manager handles it
with open("data.txt", "r") as file:
    content = file.read()
# File is automatically closed here, even if error occurs!
```

### 🔰 Example 2: Creating Custom Context Manager (Class-based)

```python
class DatabaseConnection:
    """Context manager for database connections"""
    
    def __init__(self, connection_string: str):
        self.connection_string = connection_string
        self.connection = None
    
    def __enter__(self):
        """Called when entering 'with' block"""
        print(f"🔗 Connecting to database...")
        self.connection = f"Connection to {self.connection_string}"
        return self.connection
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        """Called when exiting 'with' block (always!)"""
        print(f"🔌 Closing database connection...")
        self.connection = None
        
        # If there was an error, exc_type is not None
        if exc_type:
            print(f"⚠️ Error occurred: {exc_val}")
        
        # Return False to propagate exceptions, True to suppress
        return False

# Usage
with DatabaseConnection("postgresql://localhost/mydb") as conn:
    print(f"Using connection: {conn}")
    # Do database operations here
    
# Output:
# 🔗 Connecting to database...
# Using connection: Connection to postgresql://localhost/mydb
# 🔌 Closing database connection...
```

```mermaid
sequenceDiagram
    participant Code as Your Code
    participant CM as Context Manager
    participant Resource as Resource
    
    Code->>CM: with DatabaseConnection() as conn:
    CM->>CM: __enter__()
    CM->>Resource: Open connection
    Resource-->>CM: Connection object
    CM-->>Code: conn = connection
    
    Note over Code: Execute code block
    
    Code->>CM: Exit 'with' block
    CM->>CM: __exit__()
    CM->>Resource: Close connection
    
    Note over CM: Cleanup happens even if error occurred!
```

### 🔰 Example 3: Creating Context Manager (Decorator-based)

```python
from contextlib import contextmanager
import time

@contextmanager
def timer(label: str):
    """Context manager to time a block of code"""
    start = time.time()
    print(f"⏱️ Starting: {label}")
    
    try:
        yield  # This is where the 'with' block code runs
    finally:
        # This always runs, even on error
        elapsed = time.time() - start
        print(f"⏱️ {label} took {elapsed:.4f} seconds")

# Usage
with timer("LLM API Call"):
    time.sleep(1.5)  # Simulated API call
    print("Processing...")

# Output:
# ⏱️ Starting: LLM API Call
# Processing...
# ⏱️ LLM API Call took 1.5012 seconds
```

```mermaid
flowchart TB
    subgraph ContextManager["@contextmanager Decorator"]
        A[Code before yield] --> B["yield (pause)"]
        B --> C["with block runs here"]
        C --> D["finally block"]
    end
    
    subgraph Flow["Execution Flow"]
        E["with timer('label'):"] --> F["print('Starting')"]
        F --> G["yield - pause here"]
        G --> H["User's code runs"]
        H --> I["Return to timer"]
        I --> J["print elapsed time"]
    end
    
    ContextManager --> Flow
    
    style B fill:#fff9c4
    style G fill:#fff9c4
```

### 🔰 Example 4: Real Agent Pattern - LLM Session Manager

```python
from contextlib import contextmanager
from typing import Generator, Optional
import time

class LLMSession:
    """Manages an LLM session with proper resource handling"""
    
    def __init__(self, model: str, api_key: str):
        self.model = model
        self.api_key = api_key
        self.session_id: Optional[str] = None
        self.tokens_used = 0
        self.start_time: Optional[float] = None
    
    def connect(self):
        print(f"🤖 Initializing {self.model} session...")
        self.session_id = f"session_{int(time.time())}"
        self.start_time = time.time()
        return self
    
    def generate(self, prompt: str) -> str:
        # Simulated generation
        self.tokens_used += len(prompt.split()) * 2
        return f"Response to: {prompt}"
    
    def disconnect(self):
        duration = time.time() - self.start_time if self.start_time else 0
        print(f"📊 Session stats: {self.tokens_used} tokens, {duration:.2f}s")
        print(f"🔌 Closing session {self.session_id}")
        self.session_id = None

@contextmanager
def llm_session(model: str = "gpt-4", api_key: str = "...") -> Generator[LLMSession, None, None]:
    """
    Context manager for LLM sessions.
    Ensures proper cleanup even if errors occur.
    """
    session = LLMSession(model, api_key)
    
    try:
        session.connect()
        yield session
    except Exception as e:
        print(f"❌ Error during LLM session: {e}")
        raise
    finally:
        session.disconnect()

# Usage in an agent
def research_agent(topic: str):
    with llm_session(model="gpt-4") as llm:
        # First query
        plan = llm.generate(f"Create a research plan for: {topic}")
        print(f"Plan: {plan}")
        
        # Second query
        summary = llm.generate(f"Summarize findings about: {topic}")
        print(f"Summary: {summary}")
        
        # Session automatically closes, stats printed

research_agent("Agentic AI trends in 2026")

# Output:
# 🤖 Initializing gpt-4 session...
# Plan: Response to: Create a research plan for: Agentic AI trends in 2026
# Summary: Response to: Summarize findings about: Agentic AI trends in 2026
# 📊 Session stats: 24 tokens, 0.00s
# 🔌 Closing session session_1713794400
```

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting: with llm_session()
    Connecting --> Connected: __enter__() / connect()
    Connected --> Processing: generate()
    Processing --> Connected: return response
    Connected --> Disconnecting: exit with block
    Disconnecting --> Disconnected: __exit__() / disconnect()
    
    Connected --> Error: Exception raised
    Error --> Disconnecting: finally block
    
    note right of Connected: Session active<br>Tokens tracked
    note right of Disconnecting: Stats printed<br>Resources freed
```

---

## 🎯 Summary: Python Foundations

```mermaid
mindmap
  root((Python for Agentic AI))
    asyncio
      Event Loop
      async/await
      gather for parallel
      Concurrent I/O
    Type Hints
      Basic types
      Collections
      Optional/Union
      Pydantic validation
    Decorators
      Function wrapping
      @tool registration
      @retry logic
      @timer profiling
    Context Managers
      with statement
      __enter__/__exit__
      @contextmanager
      Resource safety
```

### ✅ Key Takeaways

| Topic | Why It Matters | Key Pattern |
|-------|---------------|-------------|
| **asyncio** | Agents make many parallel API calls | `await asyncio.gather(*tasks)` |
| **Type Hints** | LLM outputs need validation | `Pydantic BaseModel` |
| **Decorators** | Tools need standardized registration | `@tool` decorator pattern |
| **Context Managers** | Resources must be cleaned up safely | `with` statement |

---

> **Next Section**: Backend Development with FastAPI - Authentication, CORS, and Background Jobs

---

# 📍 SECTION 3: BACKEND DEVELOPMENT WITH FASTAPI

## 🏗️ Why Backend Skills Matter for AI Engineers

An AI agent doesn't exist in isolation—it needs a **robust backend infrastructure** to:
- Receive requests from users/frontend
- Authenticate and authorize users
- Execute agent logic safely
- Handle long-running tasks without blocking
- Store and retrieve data
- Scale to handle multiple users

```mermaid
flowchart TB
    subgraph Frontend["🖥️ Frontend/Client"]
        A[Web App]
        B[Mobile App]
        C[API Consumer]
    end
    
    subgraph Backend["🏗️ Backend Layer"]
        D[FastAPI Server]
        E[Authentication]
        F[Rate Limiting]
        G[Request Validation]
    end
    
    subgraph Agent["🤖 Agent Layer"]
        H[LangGraph Workflows]
        I[Tool Execution]
        J[Memory Management]
    end
    
    subgraph Data["🗄️ Data Layer"]
        K[PostgreSQL]
        L[Redis Cache]
        M[Vector DB]
    end
    
    subgraph Async["⚡ Async Processing"]
        N[Task Queue]
        O[Background Workers]
    end
    
    Frontend --> Backend
    Backend --> Agent
    Backend --> Data
    Backend --> Async
    Agent --> Data
    
    style Backend fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Agent fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Data fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

---

## 🚀 TOPIC 1: FastAPI Fundamentals

### 🤔 What is FastAPI?

FastAPI is a modern, high-performance Python web framework built on:
- **Starlette** - For the web parts (routing, middleware)
- **Pydantic** - For data validation (you already know this!)
- **Uvicorn** - ASGI server to run the app

```mermaid
flowchart LR
    subgraph FastAPI["FastAPI Framework"]
        A[Starlette<br>Web Framework] --> B[FastAPI]
        C[Pydantic<br>Validation] --> B
        D[OpenAPI<br>Auto Docs] --> B
    end
    
    subgraph Server["ASGI Server"]
        E[Uvicorn]
    end
    
    B --> E
    E --> F[Your API]
    
    style FastAPI fill:#009688,color:#fff
    style Server fill:#4caf50,color:#fff
```

### 🔰 Example 1: Your First FastAPI App

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel

# Create the app instance
app = FastAPI(
    title="AI Agent API",
    description="Backend for autonomous AI agents",
    version="1.0.0"
)

# Pydantic models for request/response
class ChatRequest(BaseModel):
    message: str
    session_id: str | None = None

class ChatResponse(BaseModel):
    response: str
    session_id: str
    tokens_used: int

# Basic endpoint
@app.get("/")
async def root():
    return {"message": "AI Agent API is running!"}

# Health check endpoint
@app.get("/health")
async def health_check():
    return {"status": "healthy"}

# Chat endpoint with validation
@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    # In real app, this would call your agent
    return ChatResponse(
        response=f"You said: {request.message}",
        session_id=request.session_id or "new-session",
        tokens_used=len(request.message.split()) * 2
    )

# Run with: uvicorn main:app --reload
```

```mermaid
sequenceDiagram
    participant Client
    participant FastAPI
    participant Pydantic
    participant Handler
    
    Client->>FastAPI: POST /chat {"message": "Hello"}
    FastAPI->>Pydantic: Validate ChatRequest
    Pydantic-->>FastAPI: ✅ Valid
    FastAPI->>Handler: Call chat() function
    Handler-->>FastAPI: ChatResponse object
    FastAPI->>Pydantic: Validate response
    Pydantic-->>FastAPI: ✅ Valid JSON
    FastAPI-->>Client: 200 OK + JSON response
```

### 🔰 Example 2: Path Parameters and Query Parameters

```python
from fastapi import FastAPI, Query, Path
from typing import Optional
from enum import Enum

app = FastAPI()

class AgentType(str, Enum):
    RESEARCH = "research"
    CODING = "coding"
    GENERAL = "general"

# Path parameter: /agents/research
@app.get("/agents/{agent_type}")
async def get_agent_info(
    agent_type: AgentType = Path(..., description="Type of agent")
):
    agents = {
        AgentType.RESEARCH: {"name": "Research Bot", "tools": ["web_search", "arxiv"]},
        AgentType.CODING: {"name": "Code Assistant", "tools": ["code_exec", "github"]},
        AgentType.GENERAL: {"name": "General Agent", "tools": ["calculator", "weather"]}
    }
    return agents[agent_type]

# Query parameters: /search?query=AI&limit=10
@app.get("/search")
async def search(
    query: str = Query(..., min_length=1, max_length=100, description="Search query"),
    limit: int = Query(default=10, ge=1, le=100, description="Max results"),
    include_sources: bool = Query(default=True, description="Include source URLs")
):
    return {
        "query": query,
        "limit": limit,
        "include_sources": include_sources,
        "results": [f"Result {i} for '{query}'" for i in range(limit)]
    }

# Combining path and query params
@app.get("/agents/{agent_id}/history")
async def get_agent_history(
    agent_id: str = Path(..., description="Agent identifier"),
    skip: int = Query(default=0, ge=0),
    limit: int = Query(default=20, ge=1, le=100)
):
    return {
        "agent_id": agent_id,
        "history": [{"message": f"Message {i}"} for i in range(skip, skip + limit)]
    }
```

```mermaid
flowchart TB
    subgraph URL["URL Structure"]
        A["/agents/{agent_type}"] --> B["Path Parameter"]
        C["/search?query=AI&limit=10"] --> D["Query Parameters"]
    end
    
    subgraph Validation["Automatic Validation"]
        E["agent_type must be enum value"]
        F["query: 1-100 chars"]
        G["limit: 1-100 integer"]
    end
    
    B --> E
    D --> F
    D --> G
    
    style URL fill:#e3f2fd
    style Validation fill:#c8e6c9
```

### 🔰 Example 3: Request Body with Complex Models

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field
from typing import List, Optional, Dict, Any
from datetime import datetime

app = FastAPI()

# Nested models for complex requests
class ToolCall(BaseModel):
    name: str = Field(..., description="Tool name")
    arguments: Dict[str, Any] = Field(default_factory=dict)

class AgentConfig(BaseModel):
    model: str = Field(default="gpt-4", description="LLM model to use")
    temperature: float = Field(default=0.7, ge=0.0, le=2.0)
    max_tokens: int = Field(default=1000, ge=1, le=4000)
    tools_enabled: List[str] = Field(default_factory=list)

class AgentRequest(BaseModel):
    """Complete request to run an agent"""
    task: str = Field(..., min_length=1, description="Task for the agent")
    context: Optional[str] = Field(None, description="Additional context")
    config: AgentConfig = Field(default_factory=AgentConfig)
    previous_tool_results: List[Dict[str, Any]] = Field(default_factory=list)
    
    class Config:
        json_schema_extra = {
            "example": {
                "task": "Research latest AI papers on agents",
                "context": "Focus on papers from 2024-2025",
                "config": {
                    "model": "gpt-4",
                    "temperature": 0.7,
                    "tools_enabled": ["arxiv_search", "web_search"]
                }
            }
        }

class AgentResponse(BaseModel):
    task_id: str
    status: str
    result: Optional[str] = None
    tool_calls: List[ToolCall] = Field(default_factory=list)
    tokens_used: int
    execution_time_ms: float
    created_at: datetime = Field(default_factory=datetime.now)

@app.post("/agent/run", response_model=AgentResponse)
async def run_agent(request: AgentRequest):
    """Execute an agent task"""
    import time
    start = time.time()
    
    # Simulate agent execution
    tool_calls = []
    if "arxiv_search" in request.config.tools_enabled:
        tool_calls.append(ToolCall(name="arxiv_search", arguments={"query": request.task}))
    
    execution_time = (time.time() - start) * 1000
    
    return AgentResponse(
        task_id="task_abc123",
        status="completed",
        result=f"Processed: {request.task}",
        tool_calls=tool_calls,
        tokens_used=150,
        execution_time_ms=execution_time
    )
```

```mermaid
classDiagram
    class AgentRequest {
        +str task
        +Optional~str~ context
        +AgentConfig config
        +List~Dict~ previous_tool_results
    }
    
    class AgentConfig {
        +str model
        +float temperature
        +int max_tokens
        +List~str~ tools_enabled
    }
    
    class AgentResponse {
        +str task_id
        +str status
        +Optional~str~ result
        +List~ToolCall~ tool_calls
        +int tokens_used
        +float execution_time_ms
        +datetime created_at
    }
    
    class ToolCall {
        +str name
        +Dict arguments
    }
    
    AgentRequest --> AgentConfig
    AgentResponse --> ToolCall
```

---

## 🔐 TOPIC 2: JWT Authentication & Authorization

### 🤔 What is JWT?

JSON Web Token (JWT) is a compact, self-contained way to transmit information between parties as a JSON object. It's the standard for **stateless authentication** in APIs.

```mermaid
flowchart LR
    subgraph JWT["JWT Structure"]
        A[Header] --> D["eyJhbGciOiJI..."]
        B[Payload] --> E["eyJzdWIiOiIx..."]
        C[Signature] --> F["SflKxwRJSMe..."]
    end
    
    D --> G["header.payload.signature"]
    E --> G
    F --> G
    
    style A fill:#ffcdd2
    style B fill:#c8e6c9
    style C fill:#bbdefb
```

```mermaid
sequenceDiagram
    participant User
    participant Backend
    participant Database
    
    Note over User,Database: LOGIN FLOW
    User->>Backend: POST /login {email, password}
    Backend->>Database: Verify credentials
    Database-->>Backend: User found ✓
    Backend->>Backend: Generate JWT
    Backend-->>User: {access_token: "eyJ..."}
    
    Note over User,Database: AUTHENTICATED REQUEST
    User->>Backend: GET /protected<br>Authorization: Bearer eyJ...
    Backend->>Backend: Verify JWT signature
    Backend->>Backend: Check expiration
    Backend-->>User: Protected data ✓
```

### 🔰 Example 1: Complete JWT Authentication System

```python
from fastapi import FastAPI, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from pydantic import BaseModel, EmailStr
from datetime import datetime, timedelta
from typing import Optional
from jose import JWTError, jwt
from passlib.context import CryptContext

# Configuration
SECRET_KEY = "your-secret-key-keep-it-safe"  # In production, use env variable!
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

app = FastAPI()

# Password hashing
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# OAuth2 scheme - tells FastAPI where to find the token
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# Models
class User(BaseModel):
    username: str
    email: EmailStr
    full_name: Optional[str] = None
    disabled: bool = False

class UserInDB(User):
    hashed_password: str

class Token(BaseModel):
    access_token: str
    token_type: str

class TokenData(BaseModel):
    username: Optional[str] = None

# Fake database (use real DB in production!)
fake_users_db = {
    "johndoe": {
        "username": "johndoe",
        "email": "john@example.com",
        "full_name": "John Doe",
        "hashed_password": pwd_context.hash("secretpassword"),
        "disabled": False,
    }
}

# Helper functions
def verify_password(plain_password: str, hashed_password: str) -> bool:
    return pwd_context.verify(plain_password, hashed_password)

def get_password_hash(password: str) -> str:
    return pwd_context.hash(password)

def get_user(db: dict, username: str) -> Optional[UserInDB]:
    if username in db:
        user_dict = db[username]
        return UserInDB(**user_dict)
    return None

def authenticate_user(db: dict, username: str, password: str) -> Optional[UserInDB]:
    user = get_user(db, username)
    if not user or not verify_password(password, user.hashed_password):
        return None
    return user

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=15))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

# Dependency to get current user from token
async def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username: str = payload.get("sub")
        if username is None:
            raise credentials_exception
        token_data = TokenData(username=username)
    except JWTError:
        raise credentials_exception
    
    user = get_user(fake_users_db, username=token_data.username)
    if user is None:
        raise credentials_exception
    return user

async def get_current_active_user(current_user: User = Depends(get_current_user)) -> User:
    if current_user.disabled:
        raise HTTPException(status_code=400, detail="Inactive user")
    return current_user

# Endpoints
@app.post("/token", response_model=Token)
async def login(form_data: OAuth2PasswordRequestForm = Depends()):
    """Login endpoint - returns JWT token"""
    user = authenticate_user(fake_users_db, form_data.username, form_data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Incorrect username or password",
            headers={"WWW-Authenticate": "Bearer"},
        )
    access_token = create_access_token(
        data={"sub": user.username},
        expires_delta=timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    )
    return Token(access_token=access_token, token_type="bearer")

@app.get("/users/me", response_model=User)
async def read_users_me(current_user: User = Depends(get_current_active_user)):
    """Protected endpoint - requires valid JWT"""
    return current_user

@app.get("/agent/private")
async def private_agent_endpoint(current_user: User = Depends(get_current_active_user)):
    """Example protected agent endpoint"""
    return {
        "message": f"Hello {current_user.full_name}! You can use the AI agent.",
        "user": current_user.username
    }
```

```mermaid
flowchart TB
    subgraph Login["🔐 Login Flow"]
        A[POST /token] --> B[Validate Credentials]
        B --> C{Valid?}
        C -->|Yes| D[Create JWT]
        D --> E[Return Token]
        C -->|No| F[401 Unauthorized]
    end
    
    subgraph Protected["🛡️ Protected Access"]
        G["GET /users/me<br>+ Bearer Token"] --> H[Extract Token]
        H --> I[Decode JWT]
        I --> J{Valid & Not Expired?}
        J -->|Yes| K[Load User]
        K --> L[Return Data]
        J -->|No| M[401 Unauthorized]
    end
    
    style D fill:#c8e6c9
    style F fill:#ffcdd2
    style L fill:#c8e6c9
    style M fill:#ffcdd2
```

### 🔰 Example 2: Role-Based Access Control (RBAC)

```python
from fastapi import FastAPI, Depends, HTTPException, status
from enum import Enum
from typing import List
from functools import wraps

app = FastAPI()

class Role(str, Enum):
    ADMIN = "admin"
    USER = "user"
    AGENT_MANAGER = "agent_manager"
    VIEWER = "viewer"

class UserWithRoles(BaseModel):
    username: str
    email: str
    roles: List[Role]

# Permission definitions
PERMISSIONS = {
    "create_agent": [Role.ADMIN, Role.AGENT_MANAGER],
    "delete_agent": [Role.ADMIN],
    "run_agent": [Role.ADMIN, Role.AGENT_MANAGER, Role.USER],
    "view_logs": [Role.ADMIN, Role.AGENT_MANAGER, Role.VIEWER],
    "manage_users": [Role.ADMIN],
}

def require_roles(allowed_roles: List[Role]):
    """Dependency factory for role-based access control"""
    async def role_checker(current_user: UserWithRoles = Depends(get_current_active_user)):
        # Check if user has any of the allowed roles
        user_roles = set(current_user.roles)
        allowed = set(allowed_roles)
        
        if not user_roles.intersection(allowed):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied. Required roles: {[r.value for r in allowed_roles]}"
            )
        return current_user
    return role_checker

def require_permission(permission: str):
    """Check if user has permission based on their roles"""
    allowed_roles = PERMISSIONS.get(permission, [])
    return require_roles(allowed_roles)

# Protected endpoints with different role requirements
@app.post("/agents")
async def create_agent(
    name: str,
    user: UserWithRoles = Depends(require_permission("create_agent"))
):
    """Create a new agent - Admins and Agent Managers only"""
    return {"message": f"Agent '{name}' created by {user.username}"}

@app.delete("/agents/{agent_id}")
async def delete_agent(
    agent_id: str,
    user: UserWithRoles = Depends(require_permission("delete_agent"))
):
    """Delete an agent - Admins only"""
    return {"message": f"Agent {agent_id} deleted by admin {user.username}"}

@app.post("/agents/{agent_id}/run")
async def run_agent(
    agent_id: str,
    user: UserWithRoles = Depends(require_permission("run_agent"))
):
    """Run an agent - Admins, Managers, and Users"""
    return {"message": f"Agent {agent_id} running for {user.username}"}

@app.get("/agents/logs")
async def view_logs(
    user: UserWithRoles = Depends(require_permission("view_logs"))
):
    """View agent logs - Admins, Managers, and Viewers"""
    return {"logs": ["log1", "log2", "log3"]}
```

```mermaid
flowchart TB
    subgraph Roles["👥 Role Hierarchy"]
        A[ADMIN] --> B[All Permissions]
        C[AGENT_MANAGER] --> D[Create, Run, View]
        E[USER] --> F[Run Only]
        G[VIEWER] --> H[View Only]
    end
    
    subgraph Endpoints["🔌 Protected Endpoints"]
        I["POST /agents"] --> J["create_agent"]
        K["DELETE /agents/:id"] --> L["delete_agent"]
        M["POST /agents/:id/run"] --> N["run_agent"]
        O["GET /agents/logs"] --> P["view_logs"]
    end
    
    subgraph Check["✅ Permission Check"]
        Q{User roles ∩ Required roles}
        Q -->|Non-empty| R[✅ Allow]
        Q -->|Empty| S[❌ 403 Forbidden]
    end
    
    style A fill:#e1bee7
    style C fill:#c8e6c9
    style E fill:#bbdefb
    style G fill:#fff9c4
```

---

## 🌐 TOPIC 3: CORS and Middleware

### 🤔 What is CORS?

Cross-Origin Resource Sharing (CORS) is a security mechanism that restricts web pages from making requests to domains different from their origin.

```mermaid
sequenceDiagram
    participant Browser
    participant Frontend as Frontend<br>localhost:3000
    participant Backend as Backend<br>localhost:8000
    
    Note over Browser,Backend: WITHOUT CORS CONFIG
    Browser->>Frontend: Load page
    Frontend->>Backend: GET /api/data
    Backend-->>Browser: ❌ BLOCKED by browser<br>(No CORS headers)
    
    Note over Browser,Backend: WITH CORS CONFIG
    Browser->>Frontend: Load page
    Frontend->>Backend: OPTIONS /api/data (preflight)
    Backend-->>Browser: Access-Control-Allow-Origin: *
    Frontend->>Backend: GET /api/data
    Backend-->>Browser: ✅ Data returned
```

### 🔰 Example 1: CORS Configuration

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# CORS configuration
origins = [
    "http://localhost:3000",      # React dev server
    "http://localhost:5173",      # Vite dev server
    "https://myapp.com",          # Production frontend
    "https://www.myapp.com",
]

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,         # Which origins can access
    allow_credentials=True,        # Allow cookies
    allow_methods=["*"],           # Allow all HTTP methods
    allow_headers=["*"],           # Allow all headers
    expose_headers=["X-Request-ID"],  # Headers accessible to frontend
    max_age=600,                   # Cache preflight for 10 minutes
)

@app.get("/api/data")
async def get_data():
    return {"message": "This endpoint is accessible from allowed origins"}
```

```mermaid
flowchart TB
    subgraph Config["CORS Configuration"]
        A[allow_origins] --> A1["Which domains can access?"]
        B[allow_methods] --> B1["GET, POST, PUT, DELETE?"]
        C[allow_headers] --> C1["Which headers allowed?"]
        D[allow_credentials] --> D1["Cookies allowed?"]
    end
    
    subgraph Flow["Request Flow"]
        E[Browser Request] --> F{Preflight needed?}
        F -->|Yes| G[OPTIONS request]
        G --> H{Origin allowed?}
        H -->|Yes| I[Return CORS headers]
        I --> J[Actual request proceeds]
        H -->|No| K[❌ Request blocked]
        F -->|No| J
    end
    
    style Config fill:#e3f2fd
    style Flow fill:#fff9c4
```

### 🔰 Example 2: Custom Middleware

```python
from fastapi import FastAPI, Request, Response
from fastapi.middleware.base import BaseHTTPMiddleware
from starlette.middleware.base import RequestResponseEndpoint
import time
import uuid
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI()

class RequestLoggingMiddleware(BaseHTTPMiddleware):
    """Log every request with timing and unique ID"""
    
    async def dispatch(
        self, request: Request, call_next: RequestResponseEndpoint
    ) -> Response:
        # Generate unique request ID
        request_id = str(uuid.uuid4())[:8]
        
        # Start timer
        start_time = time.time()
        
        # Log incoming request
        logger.info(f"[{request_id}] ➡️  {request.method} {request.url.path}")
        
        # Process request
        response = await call_next(request)
        
        # Calculate duration
        duration_ms = (time.time() - start_time) * 1000
        
        # Log response
        logger.info(
            f"[{request_id}] ⬅️  {response.status_code} "
            f"({duration_ms:.2f}ms)"
        )
        
        # Add request ID to response headers
        response.headers["X-Request-ID"] = request_id
        response.headers["X-Response-Time"] = f"{duration_ms:.2f}ms"
        
        return response

class RateLimitMiddleware(BaseHTTPMiddleware):
    """Simple in-memory rate limiting"""
    
    def __init__(self, app, requests_per_minute: int = 60):
        super().__init__(app)
        self.requests_per_minute = requests_per_minute
        self.request_counts: dict = {}  # IP -> [(timestamp, count)]
    
    async def dispatch(
        self, request: Request, call_next: RequestResponseEndpoint
    ) -> Response:
        client_ip = request.client.host
        current_time = time.time()
        
        # Clean old entries (older than 1 minute)
        if client_ip in self.request_counts:
            self.request_counts[client_ip] = [
                (ts, count) for ts, count in self.request_counts[client_ip]
                if current_time - ts < 60
            ]
        
        # Count requests in last minute
        if client_ip not in self.request_counts:
            self.request_counts[client_ip] = []
        
        total_requests = sum(count for _, count in self.request_counts[client_ip])
        
        if total_requests >= self.requests_per_minute:
            return Response(
                content='{"detail": "Rate limit exceeded"}',
                status_code=429,
                media_type="application/json"
            )
        
        # Add current request
        self.request_counts[client_ip].append((current_time, 1))
        
        return await call_next(request)

# Add middleware (order matters - first added = outermost)
app.add_middleware(RequestLoggingMiddleware)
app.add_middleware(RateLimitMiddleware, requests_per_minute=100)

@app.get("/")
async def root():
    return {"message": "Hello World"}
```

```mermaid
flowchart TB
    subgraph Request["📥 Incoming Request"]
        A[Client Request]
    end
    
    subgraph Middleware["⚙️ Middleware Stack"]
        B[Rate Limit Check] --> C{Under Limit?}
        C -->|No| D[429 Too Many Requests]
        C -->|Yes| E[Request Logging Start]
        E --> F[CORS Check]
        F --> G[Authentication]
    end
    
    subgraph Handler["🎯 Route Handler"]
        H[Your Endpoint]
    end
    
    subgraph Response["📤 Response"]
        I[Add Headers]
        J[Log Completion]
        K[Return to Client]
    end
    
    A --> Middleware
    G --> Handler
    Handler --> Response
    I --> J --> K
    
    style Middleware fill:#fff9c4
    style Handler fill:#c8e6c9
```

---

## ⚡ TOPIC 4: Dependency Injection

### 🤔 What is Dependency Injection?

FastAPI's dependency injection system lets you declare what your endpoint **needs**, and FastAPI will provide it. This promotes reusable, testable code.

```mermaid
flowchart LR
    subgraph Without["Without DI ❌"]
        A[Endpoint] --> B[Create DB connection]
        A --> C[Create Logger]
        A --> D[Validate User]
        A --> E[Business Logic]
    end
    
    subgraph With["With DI ✅"]
        F["Depends(get_db)"] --> G[DB Connection]
        H["Depends(get_logger)"] --> I[Logger]
        J["Depends(get_user)"] --> K[User]
        G --> L[Endpoint]
        I --> L
        K --> L
        L --> M[Business Logic only!]
    end
    
    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

### 🔰 Example 1: Basic Dependencies

```python
from fastapi import FastAPI, Depends, Query
from typing import Optional

app = FastAPI()

# Simple dependency
def get_db():
    """Simulated database connection"""
    db = {"connection": "PostgreSQL"}
    try:
        yield db  # Provide the dependency
    finally:
        # Cleanup happens here (close connection, etc.)
        print("Closing database connection")

# Dependency with parameters
def pagination(
    skip: int = Query(default=0, ge=0, description="Items to skip"),
    limit: int = Query(default=10, ge=1, le=100, description="Items to return")
) -> dict:
    return {"skip": skip, "limit": limit}

# Dependency that depends on another dependency
def get_query_params(
    page: pagination = Depends(pagination),
    search: Optional[str] = Query(None)
) -> dict:
    return {**page, "search": search}

@app.get("/items")
async def get_items(
    db: dict = Depends(get_db),
    params: dict = Depends(get_query_params)
):
    return {
        "db_status": db["connection"],
        "pagination": params,
        "items": [f"Item {i}" for i in range(params["skip"], params["skip"] + params["limit"])]
    }
```

```mermaid
flowchart TB
    subgraph Dependencies["Dependency Tree"]
        A["pagination()"] --> B["skip, limit"]
        C["get_query_params()"] --> D["Depends(pagination)"]
        D --> A
        C --> E["search param"]
        F["get_items()"] --> G["Depends(get_db)"]
        F --> H["Depends(get_query_params)"]
        H --> C
    end
    
    subgraph Resolution["FastAPI Resolves"]
        I[1. get_db] --> J[2. pagination]
        J --> K[3. get_query_params]
        K --> L[4. get_items executes]
    end
    
    style Dependencies fill:#e3f2fd
    style Resolution fill:#c8e6c9
```

### 🔰 Example 2: Class-Based Dependencies (Services)

```python
from fastapi import FastAPI, Depends
from typing import List, Optional
from pydantic import BaseModel

app = FastAPI()

class Agent(BaseModel):
    id: str
    name: str
    type: str

class AgentService:
    """Service class for agent operations - easily testable!"""
    
    def __init__(self):
        # In real app, inject database here
        self.agents: dict = {}
    
    def create(self, name: str, agent_type: str) -> Agent:
        agent_id = f"agent_{len(self.agents) + 1}"
        agent = Agent(id=agent_id, name=name, type=agent_type)
        self.agents[agent_id] = agent
        return agent
    
    def get(self, agent_id: str) -> Optional[Agent]:
        return self.agents.get(agent_id)
    
    def list_all(self) -> List[Agent]:
        return list(self.agents.values())
    
    def delete(self, agent_id: str) -> bool:
        if agent_id in self.agents:
            del self.agents[agent_id]
            return True
        return False

# Dependency to provide the service
def get_agent_service() -> AgentService:
    # In real app, you might use a singleton or get from app state
    return AgentService()

@app.post("/agents", response_model=Agent)
async def create_agent(
    name: str,
    agent_type: str,
    service: AgentService = Depends(get_agent_service)
):
    return service.create(name, agent_type)

@app.get("/agents", response_model=List[Agent])
async def list_agents(service: AgentService = Depends(get_agent_service)):
    return service.list_all()

@app.get("/agents/{agent_id}", response_model=Agent)
async def get_agent(
    agent_id: str,
    service: AgentService = Depends(get_agent_service)
):
    agent = service.get(agent_id)
    if not agent:
        raise HTTPException(status_code=404, detail="Agent not found")
    return agent
```

```mermaid
classDiagram
    class AgentService {
        -dict agents
        +create(name, type) Agent
        +get(agent_id) Agent
        +list_all() List~Agent~
        +delete(agent_id) bool
    }
    
    class Endpoint {
        +create_agent()
        +list_agents()
        +get_agent()
    }
    
    class Depends {
        +get_agent_service()
    }
    
    Endpoint --> Depends : uses
    Depends --> AgentService : provides
```

---

## ⏳ TOPIC 5: Background Tasks and Job Queues

### 🤔 Why Background Processing?

AI agent operations can take 30+ seconds. You can't make users wait that long!

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Queue
    participant Worker
    participant Agent
    
    Note over User,Agent: WITHOUT Background Jobs ❌
    User->>API: Run agent task
    API->>Agent: Execute (30+ seconds)
    Note over User: User waiting... 😫
    Agent-->>API: Result
    API-->>User: Response (30s later)
    
    Note over User,Agent: WITH Background Jobs ✅
    User->>API: Run agent task
    API->>Queue: Add task
    API-->>User: Task ID (instant!)
    Queue->>Worker: Process task
    Worker->>Agent: Execute
    Agent-->>Worker: Result
    Worker->>API: Store result
    User->>API: Check status (poll/webhook)
    API-->>User: Final result
```

### 🔰 Example 1: FastAPI Background Tasks (Simple)

```python
from fastapi import FastAPI, BackgroundTasks
from pydantic import BaseModel
import asyncio
import time
from typing import Dict
from datetime import datetime

app = FastAPI()

# In-memory task storage (use Redis in production)
tasks: Dict[str, dict] = {}

class TaskRequest(BaseModel):
    prompt: str
    model: str = "gpt-4"

class TaskResponse(BaseModel):
    task_id: str
    status: str
    message: str

async def process_agent_task(task_id: str, prompt: str, model: str):
    """Background task that runs the agent"""
    tasks[task_id]["status"] = "processing"
    tasks[task_id]["started_at"] = datetime.now().isoformat()
    
    try:
        # Simulate long-running agent work
        await asyncio.sleep(5)  # Replace with actual agent call
        
        result = f"Processed '{prompt}' with {model}"
        
        tasks[task_id]["status"] = "completed"
        tasks[task_id]["result"] = result
        tasks[task_id]["completed_at"] = datetime.now().isoformat()
        
    except Exception as e:
        tasks[task_id]["status"] = "failed"
        tasks[task_id]["error"] = str(e)

@app.post("/agent/run", response_model=TaskResponse)
async def run_agent(
    request: TaskRequest,
    background_tasks: BackgroundTasks
):
    """Start an agent task - returns immediately"""
    task_id = f"task_{int(time.time() * 1000)}"
    
    # Initialize task
    tasks[task_id] = {
        "status": "queued",
        "prompt": request.prompt,
        "model": request.model,
        "created_at": datetime.now().isoformat()
    }
    
    # Add to background queue
    background_tasks.add_task(
        process_agent_task,
        task_id,
        request.prompt,
        request.model
    )
    
    return TaskResponse(
        task_id=task_id,
        status="queued",
        message="Task submitted. Poll /agent/status/{task_id} for results."
    )

@app.get("/agent/status/{task_id}")
async def get_task_status(task_id: str):
    """Check task status"""
    if task_id not in tasks:
        raise HTTPException(status_code=404, detail="Task not found")
    return tasks[task_id]
```

```mermaid
stateDiagram-v2
    [*] --> Queued: POST /agent/run
    Queued --> Processing: Worker picks up
    Processing --> Completed: Success
    Processing --> Failed: Error
    Completed --> [*]
    Failed --> [*]
    
    note right of Queued: Immediate response to user
    note right of Processing: Background execution
```

### 🔰 Example 2: Redis + Celery (Production Pattern)

```python
# tasks.py - Celery task definitions
from celery import Celery
from typing import Dict, Any
import time

# Configure Celery with Redis
celery_app = Celery(
    "agent_tasks",
    broker="redis://localhost:6379/0",      # Task queue
    backend="redis://localhost:6379/1"       # Result storage
)

celery_app.conf.update(
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    result_expires=3600,  # Results expire after 1 hour
)

@celery_app.task(bind=True, max_retries=3)
def run_agent_task(self, task_data: Dict[str, Any]) -> Dict[str, Any]:
    """
    Celery task that runs an AI agent.
    Runs in a separate worker process.
    """
    try:
        # Update task state
        self.update_state(state="PROCESSING", meta={"step": "initializing"})
        
        prompt = task_data["prompt"]
        model = task_data["model"]
        
        # Simulate agent work (replace with real agent)
        self.update_state(state="PROCESSING", meta={"step": "running_agent"})
        time.sleep(10)  # Simulated work
        
        result = {
            "success": True,
            "response": f"Processed: {prompt}",
            "model_used": model,
            "tokens": 150
        }
        
        return result
        
    except Exception as e:
        # Retry on failure
        raise self.retry(exc=e, countdown=5)  # Retry after 5 seconds

# main.py - FastAPI application
from fastapi import FastAPI, HTTPException
from celery.result import AsyncResult
from tasks import celery_app, run_agent_task

app = FastAPI()

@app.post("/agent/run")
async def run_agent(prompt: str, model: str = "gpt-4"):
    """Submit agent task to Celery queue"""
    task = run_agent_task.delay({
        "prompt": prompt,
        "model": model
    })
    return {
        "task_id": task.id,
        "status": "PENDING",
        "message": "Task submitted to queue"
    }

@app.get("/agent/status/{task_id}")
async def get_status(task_id: str):
    """Check Celery task status"""
    result = AsyncResult(task_id, app=celery_app)
    
    response = {
        "task_id": task_id,
        "status": result.status,
    }
    
    if result.status == "PENDING":
        response["message"] = "Task is waiting in queue"
    elif result.status == "PROCESSING":
        response["progress"] = result.info  # Custom metadata
    elif result.status == "SUCCESS":
        response["result"] = result.result
    elif result.status == "FAILURE":
        response["error"] = str(result.result)
    
    return response

@app.delete("/agent/cancel/{task_id}")
async def cancel_task(task_id: str):
    """Cancel a pending/running task"""
    celery_app.control.revoke(task_id, terminate=True)
    return {"message": f"Task {task_id} cancellation requested"}
```

```mermaid
flowchart TB
    subgraph API["FastAPI Server"]
        A[POST /agent/run] --> B[Create Task]
        B --> C[Push to Redis Queue]
        C --> D[Return task_id immediately]
    end
    
    subgraph Queue["Redis (Broker)"]
        E[(Task Queue)]
    end
    
    subgraph Workers["Celery Workers"]
        F[Worker 1]
        G[Worker 2]
        H[Worker 3]
    end
    
    subgraph Results["Redis (Backend)"]
        I[(Result Storage)]
    end
    
    C --> E
    E --> F
    E --> G
    E --> H
    F --> I
    G --> I
    H --> I
    
    J[GET /agent/status] --> I
    
    style Queue fill:#ffcdd2
    style Workers fill:#c8e6c9
    style Results fill:#bbdefb
```

---

## 🗄️ TOPIC 6: Database Integration

### 🤔 Database Options for AI Applications

| Database Type | Examples | Best For |
|--------------|----------|----------|
| **Relational** | PostgreSQL, MySQL | User data, transactions, structured data |
| **Vector** | Pinecone, Qdrant, Milvus | Embeddings, similarity search, RAG |
| **Document** | MongoDB | Flexible schemas, conversation logs |
| **Cache** | Redis | Sessions, rate limiting, quick lookups |

```mermaid
flowchart TB
    subgraph App["AI Agent Application"]
        A[FastAPI Backend]
    end
    
    subgraph Databases["Database Layer"]
        B[(PostgreSQL<br>Users, Config)]
        C[(Pinecone<br>Embeddings)]
        D[(Redis<br>Cache, Queue)]
        E[(MongoDB<br>Conversations)]
    end
    
    A --> B
    A --> C
    A --> D
    A --> E
    
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#ffcdd2
    style E fill:#fff9c4
```

### 🔰 Example 1: SQLAlchemy with FastAPI (Async)

```python
# database.py
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker, declarative_base
from sqlalchemy import Column, String, Integer, DateTime, Text, JSON
from datetime import datetime

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost/agents_db"

engine = create_async_engine(DATABASE_URL, echo=True)
async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
Base = declarative_base()

# Models
class AgentModel(Base):
    __tablename__ = "agents"
    
    id = Column(String, primary_key=True)
    name = Column(String(100), nullable=False)
    type = Column(String(50), nullable=False)
    config = Column(JSON, default={})
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

class ConversationModel(Base):
    __tablename__ = "conversations"
    
    id = Column(String, primary_key=True)
    agent_id = Column(String, nullable=False)
    user_id = Column(String, nullable=False)
    messages = Column(JSON, default=[])
    created_at = Column(DateTime, default=datetime.utcnow)

# Dependency
async def get_db():
    async with async_session() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
        finally:
            await session.close()

# main.py
from fastapi import FastAPI, Depends, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy import select
from database import get_db, AgentModel, engine, Base
import uuid

app = FastAPI()

@app.on_event("startup")
async def startup():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

@app.post("/agents")
async def create_agent(
    name: str,
    agent_type: str,
    db: AsyncSession = Depends(get_db)
):
    agent = AgentModel(
        id=str(uuid.uuid4()),
        name=name,
        type=agent_type
    )
    db.add(agent)
    await db.commit()
    await db.refresh(agent)
    return {"id": agent.id, "name": agent.name, "type": agent.type}

@app.get("/agents")
async def list_agents(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(AgentModel))
    agents = result.scalars().all()
    return [{"id": a.id, "name": a.name, "type": a.type} for a in agents]

@app.get("/agents/{agent_id}")
async def get_agent(agent_id: str, db: AsyncSession = Depends(get_db)):
    result = await db.execute(
        select(AgentModel).where(AgentModel.id == agent_id)
    )
    agent = result.scalar_one_or_none()
    if not agent:
        raise HTTPException(status_code=404, detail="Agent not found")
    return {"id": agent.id, "name": agent.name, "type": agent.type}
```

```mermaid
erDiagram
    AGENTS {
        string id PK
        string name
        string type
        json config
        datetime created_at
        datetime updated_at
    }
    
    CONVERSATIONS {
        string id PK
        string agent_id FK
        string user_id FK
        json messages
        datetime created_at
    }
    
    USERS {
        string id PK
        string email
        string password_hash
        json roles
    }
    
    AGENTS ||--o{ CONVERSATIONS : has
    USERS ||--o{ CONVERSATIONS : participates
```

---

## 🔔 TOPIC 7: WebSockets for Real-Time Communication

### 🤔 When to Use WebSockets?

- **Streaming LLM responses** (token by token)
- **Real-time agent status updates**
- **Live collaboration features**
- **Chat interfaces**

```mermaid
sequenceDiagram
    participant Client
    participant WebSocket
    participant Agent
    
    Client->>WebSocket: Connect
    WebSocket-->>Client: Connected ✓
    
    Client->>WebSocket: Send message
    WebSocket->>Agent: Process
    
    loop Streaming Response
        Agent-->>WebSocket: Token 1
        WebSocket-->>Client: Token 1
        Agent-->>WebSocket: Token 2
        WebSocket-->>Client: Token 2
        Agent-->>WebSocket: Token N
        WebSocket-->>Client: Token N
    end
    
    Agent-->>WebSocket: [DONE]
    WebSocket-->>Client: Stream complete
```

### 🔰 Example: Streaming Agent Responses

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from typing import List
import asyncio
import json

app = FastAPI()

class ConnectionManager:
    """Manages WebSocket connections"""
    
    def __init__(self):
        self.active_connections: List[WebSocket] = []
    
    async def connect(self, websocket: WebSocket):
        await websocket.accept()
        self.active_connections.append(websocket)
    
    def disconnect(self, websocket: WebSocket):
        self.active_connections.remove(websocket)
    
    async def send_personal(self, message: str, websocket: WebSocket):
        await websocket.send_text(message)
    
    async def broadcast(self, message: str):
        for connection in self.active_connections:
            await connection.send_text(message)

manager = ConnectionManager()

async def simulate_agent_stream(prompt: str):
    """Simulates streaming response from an agent"""
    words = f"I received your message: {prompt}. Here is my detailed response about that topic.".split()
    
    for word in words:
        yield word + " "
        await asyncio.sleep(0.1)  # Simulate token generation delay

@app.websocket("/ws/chat/{session_id}")
async def websocket_endpoint(websocket: WebSocket, session_id: str):
    await manager.connect(websocket)
    
    try:
        # Send welcome message
        await websocket.send_json({
            "type": "connected",
            "session_id": session_id
        })
        
        while True:
            # Receive message from client
            data = await websocket.receive_text()
            message = json.loads(data)
            
            # Acknowledge receipt
            await websocket.send_json({
                "type": "received",
                "message_id": message.get("id")
            })
            
            # Stream response
            await websocket.send_json({"type": "stream_start"})
            
            full_response = ""
            async for token in simulate_agent_stream(message["content"]):
                full_response += token
                await websocket.send_json({
                    "type": "stream_token",
                    "token": token
                })
            
            # Send completion
            await websocket.send_json({
                "type": "stream_end",
                "full_response": full_response
            })
            
    except WebSocketDisconnect:
        manager.disconnect(websocket)
        print(f"Session {session_id} disconnected")
```

```mermaid
flowchart TB
    subgraph Client["🖥️ Client Side"]
        A[Connect to WebSocket]
        B[Send Message]
        C[Receive Tokens]
        D[Build Response]
    end
    
    subgraph Server["🖧 Server Side"]
        E[Accept Connection]
        F[Parse Message]
        G[Run Agent]
        H[Stream Tokens]
    end
    
    A --> E
    B --> F
    F --> G
    G --> H
    H --> C
    C --> D
    
    style Client fill:#e3f2fd
    style Server fill:#c8e6c9
```

---

## 🛡️ TOPIC 8: Error Handling and Logging

### 🔰 Example: Comprehensive Error Handling

```python
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from pydantic import BaseModel
import logging
import traceback
from typing import Optional

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

app = FastAPI()

# Custom exception classes
class AgentException(Exception):
    """Base exception for agent errors"""
    def __init__(self, message: str, code: str, status_code: int = 500):
        self.message = message
        self.code = code
        self.status_code = status_code
        super().__init__(message)

class AgentTimeoutError(AgentException):
    def __init__(self, message: str = "Agent execution timed out"):
        super().__init__(message, "AGENT_TIMEOUT", 504)

class ToolExecutionError(AgentException):
    def __init__(self, tool_name: str, reason: str):
        super().__init__(
            f"Tool '{tool_name}' failed: {reason}",
            "TOOL_EXECUTION_FAILED",
            500
        )

class RateLimitExceeded(AgentException):
    def __init__(self):
        super().__init__(
            "Rate limit exceeded. Please try again later.",
            "RATE_LIMIT_EXCEEDED",
            429
        )

# Error response model
class ErrorResponse(BaseModel):
    error: str
    code: str
    detail: Optional[str] = None
    request_id: Optional[str] = None

# Exception handlers
@app.exception_handler(AgentException)
async def agent_exception_handler(request: Request, exc: AgentException):
    logger.error(f"AgentException: {exc.code} - {exc.message}")
    return JSONResponse(
        status_code=exc.status_code,
        content={
            "error": exc.message,
            "code": exc.code
        }
    )

@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    logger.warning(f"Validation error: {exc.errors()}")
    return JSONResponse(
        status_code=422,
        content={
            "error": "Validation failed",
            "code": "VALIDATION_ERROR",
            "detail": exc.errors()
        }
    )

@app.exception_handler(Exception)
async def general_exception_handler(request: Request, exc: Exception):
    # Log the full traceback for debugging
    logger.error(f"Unhandled exception: {traceback.format_exc()}")
    
    # Return generic error to client (don't expose internal details)
    return JSONResponse(
        status_code=500,
        content={
            "error": "An internal error occurred",
            "code": "INTERNAL_ERROR"
        }
    )

# Example endpoints that might raise errors
@app.post("/agent/run")
async def run_agent(prompt: str):
    if len(prompt) > 10000:
        raise HTTPException(status_code=400, detail="Prompt too long")
    
    # Simulate various errors
    if "timeout" in prompt.lower():
        raise AgentTimeoutError()
    
    if "tool_error" in prompt.lower():
        raise ToolExecutionError("web_search", "Connection failed")
    
    return {"response": f"Processed: {prompt}"}
```

```mermaid
flowchart TB
    subgraph Errors["Error Types"]
        A[AgentException] --> A1[AgentTimeoutError]
        A --> A2[ToolExecutionError]
        A --> A3[RateLimitExceeded]
        B[RequestValidationError]
        C[HTTPException]
        D[Unhandled Exception]
    end
    
    subgraph Handlers["Exception Handlers"]
        E["@app.exception_handler"]
        F[Log Error]
        G[Return JSON Response]
    end
    
    A1 --> E
    A2 --> E
    A3 --> E
    B --> E
    C --> E
    D --> E
    E --> F
    F --> G
    
    style Errors fill:#ffcdd2
    style Handlers fill:#c8e6c9
```

---

## 📊 TOPIC 9: API Documentation and Testing

### 🔰 Example: OpenAPI Documentation

```python
from fastapi import FastAPI, Query, Path, Body
from pydantic import BaseModel, Field
from typing import List, Optional
from enum import Enum

app = FastAPI(
    title="AI Agent API",
    description="""
    ## AI Agent Backend API
    
    This API provides endpoints for:
    * 🤖 Creating and managing AI agents
    * 💬 Running conversations
    * 🔧 Executing tools
    * 📊 Monitoring agent performance
    
    ### Authentication
    All endpoints require a valid JWT token in the Authorization header.
    """,
    version="2.0.0",
    contact={
        "name": "AI Team",
        "email": "ai-team@company.com"
    },
    license_info={
        "name": "MIT",
    }
)

class AgentType(str, Enum):
    research = "research"
    coding = "coding"
    general = "general"

class AgentCreate(BaseModel):
    """Schema for creating a new agent"""
    name: str = Field(..., min_length=1, max_length=100, example="Research Bot")
    type: AgentType = Field(..., example=AgentType.research)
    description: Optional[str] = Field(None, max_length=500)
    
    class Config:
        json_schema_extra = {
            "example": {
                "name": "My Research Agent",
                "type": "research",
                "description": "An agent that searches academic papers"
            }
        }

class AgentResponse(BaseModel):
    id: str = Field(..., example="agent_abc123")
    name: str
    type: AgentType
    status: str = Field(..., example="active")

@app.post(
    "/agents",
    response_model=AgentResponse,
    summary="Create a new agent",
    description="Creates a new AI agent with the specified configuration.",
    response_description="The created agent",
    tags=["Agents"]
)
async def create_agent(
    agent: AgentCreate = Body(..., description="Agent configuration")
):
    """
    Create a new AI agent.
    
    - **name**: Unique name for the agent
    - **type**: Type of agent (research, coding, general)
    - **description**: Optional description of the agent's purpose
    """
    return AgentResponse(
        id="agent_abc123",
        name=agent.name,
        type=agent.type,
        status="active"
    )

@app.get(
    "/agents",
    response_model=List[AgentResponse],
    summary="List all agents",
    tags=["Agents"]
)
async def list_agents(
    type: Optional[AgentType] = Query(None, description="Filter by agent type"),
    limit: int = Query(10, ge=1, le=100, description="Max number of agents to return"),
    offset: int = Query(0, ge=0, description="Number of agents to skip")
):
    """
    Retrieve a list of all agents.
    
    Supports filtering by type and pagination.
    """
    return []

# Visit /docs for interactive Swagger UI
# Visit /redoc for ReDoc documentation
```

```mermaid
flowchart LR
    subgraph Docs["Auto-Generated Docs"]
        A["/docs"] --> B[Swagger UI]
        C["/redoc"] --> D[ReDoc]
        E["/openapi.json"] --> F[OpenAPI Spec]
    end
    
    subgraph Features["Documentation Features"]
        G[Interactive Testing]
        H[Schema Validation]
        I[Code Examples]
        J[Authentication]
    end
    
    B --> Features
    D --> Features
    
    style Docs fill:#e3f2fd
    style Features fill:#c8e6c9
```

---

## 🚀 TOPIC 10: Deployment Considerations

### Production Checklist

```mermaid
mindmap
  root((Production Deployment))
    Security
      HTTPS/TLS
      Environment Variables
      Rate Limiting
      Input Validation
      CORS Configuration
    Performance
      Async Handlers
      Connection Pooling
      Caching Redis
      Load Balancing
    Observability
      Structured Logging
      Metrics Prometheus
      Tracing
      Health Checks
    Infrastructure
      Docker
      Kubernetes
      CI/CD Pipeline
      Auto-scaling
```

### 🔰 Example: Production-Ready Configuration

```python
# config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    """Application settings loaded from environment"""
    
    # App
    app_name: str = "AI Agent API"
    debug: bool = False
    
    # Database
    database_url: str
    db_pool_size: int = 5
    
    # Redis
    redis_url: str = "redis://localhost:6379"
    
    # Authentication
    secret_key: str
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 30
    
    # LLM
    openai_api_key: str
    anthropic_api_key: str | None = None
    
    # Rate Limiting
    rate_limit_per_minute: int = 60
    
    class Config:
        env_file = ".env"

@lru_cache
def get_settings() -> Settings:
    return Settings()

# main.py
from fastapi import FastAPI, Depends
from config import get_settings, Settings
import uvicorn

def create_app() -> FastAPI:
    settings = get_settings()
    
    app = FastAPI(
        title=settings.app_name,
        debug=settings.debug,
        docs_url="/docs" if settings.debug else None,  # Disable in prod
        redoc_url="/redoc" if settings.debug else None
    )
    
    # Add middleware, routes, etc.
    
    return app

app = create_app()

@app.get("/health")
async def health(settings: Settings = Depends(get_settings)):
    return {
        "status": "healthy",
        "app": settings.app_name,
        "debug": settings.debug
    }

if __name__ == "__main__":
    uvicorn.run(
        "main:app",
        host="0.0.0.0",
        port=8000,
        workers=4,  # Multiple workers for production
        log_level="info"
    )
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/agents
      - REDIS_URL=redis://redis:6379
      - SECRET_KEY=${SECRET_KEY}
    depends_on:
      - db
      - redis
    restart: unless-stopped
    
  db:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=pass
      - POSTGRES_DB=agents
      
  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
      
  worker:
    build: .
    command: celery -A tasks worker --loglevel=info
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis

volumes:
  postgres_data:
  redis_data:
```

```mermaid
flowchart TB
    subgraph LoadBalancer["⚖️ Load Balancer"]
        LB[Nginx/Traefik]
    end
    
    subgraph API["🚀 API Servers"]
        A1[FastAPI Instance 1]
        A2[FastAPI Instance 2]
        A3[FastAPI Instance 3]
    end
    
    subgraph Workers["⚙️ Background Workers"]
        W1[Celery Worker 1]
        W2[Celery Worker 2]
    end
    
    subgraph Data["🗄️ Data Stores"]
        DB[(PostgreSQL)]
        RD[(Redis)]
        VDB[(Vector DB)]
    end
    
    LB --> A1
    LB --> A2
    LB --> A3
    
    A1 --> DB
    A2 --> DB
    A3 --> DB
    
    A1 --> RD
    A2 --> RD
    A3 --> RD
    
    RD --> W1
    RD --> W2
    
    W1 --> DB
    W2 --> DB
    
    style LoadBalancer fill:#e1bee7
    style API fill:#c8e6c9
    style Workers fill:#fff9c4
    style Data fill:#bbdefb
```

---

## 🎯 Backend Summary

```mermaid
mindmap
  root((Backend for AI Agents))
    FastAPI
      Routing
      Pydantic Models
      Dependency Injection
      Async Support
    Authentication
      JWT Tokens
      Password Hashing
      RBAC
      OAuth2
    Middleware
      CORS
      Logging
      Rate Limiting
      Error Handling
    Background Jobs
      FastAPI Background
      Celery + Redis
      Task Queues
    Databases
      PostgreSQL
      Redis Cache
      Vector DBs
    WebSockets
      Real-time
      Streaming
    Deployment
      Docker
      Environment Config
      Health Checks
```

### ✅ Key Takeaways

| Topic | Why It Matters | Key Tool/Pattern |
|-------|---------------|------------------|
| **FastAPI** | Modern, async, auto-docs | Pydantic models + ASGI |
| **JWT Auth** | Stateless authentication | `python-jose` + `passlib` |
| **CORS** | Allow frontend access | `CORSMiddleware` |
| **Background Tasks** | Handle slow operations | Celery + Redis |
| **Database** | Persistent storage | SQLAlchemy async |
| **WebSockets** | Real-time streaming | Native FastAPI support |
| **Error Handling** | Graceful failures | Custom exception handlers |

---

> **Next Section**: GenAI vs Agentic AI - Understanding the Paradigm Shift

---

# 📍 SECTION 4: GENAI VS AGENTIC AI - THE PARADIGM SHIFT

## 🤔 Understanding the Fundamental Difference

This is one of the most important concepts to grasp. Let's break it down with clear analogies and diagrams.

```mermaid
flowchart LR
    subgraph GenAI["🎨 Generative AI"]
        A[Human Prompt] --> B[AI Model]
        B --> C[Generated Content]
        C --> D[Human Reviews]
        D --> E{Satisfied?}
        E -->|No| A
        E -->|Yes| F[Done]
    end
    
    subgraph AgenticAI["🤖 Agentic AI"]
        G[Goal Given] --> H[Agent Plans]
        H --> I[Agent Acts]
        I --> J[Observes Result]
        J --> K{Goal Achieved?}
        K -->|No| H
        K -->|Yes| L[Done]
    end
    
    style GenAI fill:#e3f2fd
    style AgenticAI fill:#c8e6c9
```

### 🎯 The Key Insight

| Aspect | Generative AI | Agentic AI |
|--------|--------------|------------|
| **Analogy** | A skilled translator | An autonomous research assistant |
| **Mode** | Reactive (waits for prompts) | Proactive (pursues goals) |
| **Output** | Content (text, images, code) | Completed tasks & actions |
| **Control** | Human-in-the-loop always | Variable autonomy levels |
| **Execution** | Single pass | Iterative loops |

---

## 📊 Visual Comparison

### Generative AI Flow

```mermaid
sequenceDiagram
    participant Human
    participant GenAI as Generative AI
    
    Human->>GenAI: Write me a poem about AI
    GenAI-->>Human: Here's your poem...
    
    Human->>GenAI: Now make it shorter
    GenAI-->>Human: Here's the shorter version...
    
    Human->>GenAI: Translate to Spanish
    GenAI-->>Human: Aquí está el poema...
    
    Note over Human,GenAI: Human drives EVERY step
```

### Agentic AI Flow

```mermaid
sequenceDiagram
    participant Human
    participant Agent as AI Agent
    participant Web as Web Search
    participant DB as Database
    participant Code as Code Executor
    
    Human->>Agent: Research AI trends and create a report
    
    Note over Agent: Agent takes control
    
    Agent->>Agent: Plan: 1) Search web 2) Analyze 3) Write report
    
    Agent->>Web: Search "AI trends 2026"
    Web-->>Agent: Results...
    
    Agent->>Agent: Hmm, need more specific data
    
    Agent->>DB: Query industry reports
    DB-->>Agent: Data...
    
    Agent->>Agent: Analyze and synthesize
    
    Agent->>Code: Generate charts from data
    Code-->>Agent: Charts created
    
    Agent->>Agent: Compile final report
    
    Agent-->>Human: Here's your complete report with charts!
    
    Note over Human,Agent: Human only gave the goal
```

---

## 🧠 Core Components of an Autonomous Agent

An AI agent mirrors human cognitive functions through four primary modules:

```mermaid
flowchart TB
    subgraph Agent["🤖 Autonomous AI Agent"]
        direction TB
        
        subgraph Perception["👁️ PERCEPTION MODULE"]
            P1[Sensors/Inputs]
            P2[Data Processing]
            P3[Context Understanding]
        end
        
        subgraph Brain["🧠 REASONING MODULE (LLM)"]
            B1[Understanding]
            B2[Planning]
            B3[Decision Making]
            B4[Problem Solving]
        end
        
        subgraph Action["🦾 ACTION MODULE"]
            A1[Tool Execution]
            A2[API Calls]
            A3[Code Execution]
            A4[Output Generation]
        end
        
        subgraph Memory["💾 MEMORY MODULE"]
            M1[Short-term<br>Conversation]
            M2[Long-term<br>Vector DB]
            M3[Episodic<br>Past Actions]
        end
    end
    
    Perception --> Brain
    Brain --> Action
    Action --> Perception
    Memory <--> Brain
    
    style Perception fill:#bbdefb
    style Brain fill:#fff9c4
    style Action fill:#c8e6c9
    style Memory fill:#e1bee7
```

### 🔍 Module 1: Perception (Understanding the World)

```mermaid
flowchart LR
    subgraph Inputs["📥 Inputs"]
        A[Text Messages]
        B[Documents]
        C[Images]
        D[API Responses]
        E[Database Results]
        F[Sensor Data]
    end
    
    subgraph Processing["⚙️ Processing"]
        G[Parse & Clean]
        H[Extract Entities]
        I[Understand Intent]
        J[Build Context]
    end
    
    subgraph Output["📤 Structured Understanding"]
        K["{ intent: 'research',
             topic: 'AI trends',
             constraints: [...],
             context: {...} }"]
    end
    
    Inputs --> Processing --> Output
    
    style Inputs fill:#e3f2fd
    style Processing fill:#fff9c4
    style Output fill:#c8e6c9
```

```python
from pydantic import BaseModel
from typing import List, Optional, Dict, Any
from enum import Enum

class Intent(str, Enum):
    RESEARCH = "research"
    CREATE = "create"
    ANALYZE = "analyze"
    MODIFY = "modify"
    ANSWER = "answer"

class PerceivedInput(BaseModel):
    """What the agent understands from user input"""
    raw_input: str
    intent: Intent
    entities: Dict[str, Any]  # Extracted entities (names, dates, etc.)
    constraints: List[str]    # Any limitations mentioned
    context: Dict[str, Any]   # Relevant background info
    confidence: float         # How confident in understanding

class PerceptionModule:
    """Processes raw inputs into structured understanding"""
    
    async def perceive(self, raw_input: str, context: Dict = None) -> PerceivedInput:
        # In practice, this would use an LLM to parse the input
        # Here's a simplified version
        
        # Detect intent
        intent = self._classify_intent(raw_input)
        
        # Extract entities
        entities = self._extract_entities(raw_input)
        
        # Identify constraints
        constraints = self._find_constraints(raw_input)
        
        return PerceivedInput(
            raw_input=raw_input,
            intent=intent,
            entities=entities,
            constraints=constraints,
            context=context or {},
            confidence=0.85
        )
    
    def _classify_intent(self, text: str) -> Intent:
        # Simplified intent detection
        text_lower = text.lower()
        if any(w in text_lower for w in ["research", "find", "search", "look up"]):
            return Intent.RESEARCH
        elif any(w in text_lower for w in ["create", "write", "generate", "make"]):
            return Intent.CREATE
        elif any(w in text_lower for w in ["analyze", "examine", "evaluate"]):
            return Intent.ANALYZE
        return Intent.ANSWER
    
    def _extract_entities(self, text: str) -> Dict[str, Any]:
        # Would use NER in production
        return {"raw_text": text}
    
    def _find_constraints(self, text: str) -> List[str]:
        constraints = []
        if "within" in text.lower() or "limit" in text.lower():
            constraints.append("time_constraint")
        if "only" in text.lower() or "must" in text.lower():
            constraints.append("hard_requirement")
        return constraints
```

### 🧠 Module 2: Reasoning (The Brain - Powered by LLM)

```mermaid
flowchart TB
    subgraph Reasoning["🧠 Reasoning Module"]
        A[Perceived Input] --> B{What type of task?}
        
        B -->|Simple| C[Direct Answer]
        B -->|Complex| D[Create Plan]
        
        D --> E[Break into Steps]
        E --> F[Identify Tools Needed]
        F --> G[Order by Dependencies]
        G --> H[Execution Strategy]
        
        subgraph Planning["📋 Planning Process"]
            I[Decomposition]
            J[Tool Selection]
            K[Sequencing]
            L[Fallback Plans]
        end
    end
    
    style Reasoning fill:#fff9c4
    style Planning fill:#ffe0b2
```

```python
from typing import List, Optional
from pydantic import BaseModel

class Step(BaseModel):
    """A single step in the agent's plan"""
    id: int
    description: str
    tool_required: Optional[str] = None
    dependencies: List[int] = []  # IDs of steps that must complete first
    expected_output: str
    fallback: Optional[str] = None

class Plan(BaseModel):
    """Complete plan created by reasoning module"""
    goal: str
    steps: List[Step]
    estimated_time: str
    confidence: float

class ReasoningModule:
    """The brain of the agent - uses LLM for reasoning"""
    
    def __init__(self, llm_client):
        self.llm = llm_client
    
    async def create_plan(self, perceived_input: PerceivedInput, available_tools: List[str]) -> Plan:
        """Create a plan to achieve the goal"""
        
        # Construct prompt for planning
        prompt = f"""
        Goal: {perceived_input.raw_input}
        Intent: {perceived_input.intent}
        Available Tools: {', '.join(available_tools)}
        
        Create a step-by-step plan to achieve this goal.
        For each step, specify:
        1. What to do
        2. Which tool to use (if any)
        3. What output to expect
        
        Return as JSON.
        """
        
        # Call LLM
        response = await self.llm.generate(prompt)
        
        # Parse response into Plan
        return self._parse_plan(response, perceived_input.raw_input)
    
    async def reason_about_observation(
        self, 
        observation: str, 
        current_plan: Plan,
        step_index: int
    ) -> dict:
        """Reason about what was observed and decide next action"""
        
        prompt = f"""
        Current Goal: {current_plan.goal}
        Current Step: {current_plan.steps[step_index].description}
        Observation: {observation}
        
        Analyze this observation:
        1. Was the step successful?
        2. Do we need to adjust the plan?
        3. What should we do next?
        
        Return as JSON with keys: success, adjustment_needed, next_action, reasoning
        """
        
        response = await self.llm.generate(prompt)
        return self._parse_reasoning(response)
    
    async def handle_error(self, error: str, current_step: Step) -> str:
        """Decide how to handle an error"""
        
        if current_step.fallback:
            return current_step.fallback
        
        prompt = f"""
        Error occurred: {error}
        During step: {current_step.description}
        
        Suggest a recovery action.
        """
        
        return await self.llm.generate(prompt)
```

### 🦾 Module 3: Action (Tools and Execution)

```mermaid
flowchart TB
    subgraph Action["🦾 Action Module"]
        A[Receive Command] --> B{Tool Type}
        
        B -->|Search| C[🔍 Web Search]
        B -->|Data| D[🗃️ Database Query]
        B -->|Code| E[💻 Code Execution]
        B -->|API| F[🌐 External API]
        B -->|File| G[📄 File Operations]
        
        C --> H[Execute Tool]
        D --> H
        E --> H
        F --> H
        G --> H
        
        H --> I{Success?}
        I -->|Yes| J[Return Result]
        I -->|No| K[Return Error]
    end
    
    style Action fill:#c8e6c9
```

```python
from abc import ABC, abstractmethod
from typing import Any, Dict, List
from pydantic import BaseModel

class ToolResult(BaseModel):
    """Result from tool execution"""
    success: bool
    output: Any
    error: Optional[str] = None
    execution_time_ms: float

class Tool(ABC):
    """Base class for all agent tools"""
    
    name: str
    description: str
    
    @abstractmethod
    async def execute(self, **kwargs) -> ToolResult:
        pass
    
    @abstractmethod
    def get_schema(self) -> Dict:
        """Return JSON schema for tool parameters"""
        pass

class WebSearchTool(Tool):
    name = "web_search"
    description = "Search the web for information"
    
    async def execute(self, query: str, max_results: int = 5) -> ToolResult:
        import time
        start = time.time()
        
        try:
            # Simulated search (use real API in production)
            results = [
                {"title": f"Result {i} for {query}", "url": f"https://example.com/{i}"}
                for i in range(max_results)
            ]
            
            return ToolResult(
                success=True,
                output=results,
                execution_time_ms=(time.time() - start) * 1000
            )
        except Exception as e:
            return ToolResult(
                success=False,
                output=None,
                error=str(e),
                execution_time_ms=(time.time() - start) * 1000
            )
    
    def get_schema(self) -> Dict:
        return {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Search query"},
                "max_results": {"type": "integer", "default": 5}
            },
            "required": ["query"]
        }

class CodeExecutionTool(Tool):
    name = "code_executor"
    description = "Execute Python code safely"
    
    async def execute(self, code: str) -> ToolResult:
        import time
        start = time.time()
        
        try:
            # WARNING: In production, use sandboxed execution!
            local_vars = {}
            exec(code, {"__builtins__": {}}, local_vars)
            
            return ToolResult(
                success=True,
                output=local_vars.get("result", "Code executed"),
                execution_time_ms=(time.time() - start) * 1000
            )
        except Exception as e:
            return ToolResult(
                success=False,
                output=None,
                error=str(e),
                execution_time_ms=(time.time() - start) * 1000
            )
    
    def get_schema(self) -> Dict:
        return {
            "type": "object",
            "properties": {
                "code": {"type": "string", "description": "Python code to execute"}
            },
            "required": ["code"]
        }

class ActionModule:
    """Executes tools and actions"""
    
    def __init__(self):
        self.tools: Dict[str, Tool] = {}
    
    def register_tool(self, tool: Tool):
        self.tools[tool.name] = tool
    
    def get_available_tools(self) -> List[Dict]:
        return [
            {"name": t.name, "description": t.description, "schema": t.get_schema()}
            for t in self.tools.values()
        ]
    
    async def execute(self, tool_name: str, **kwargs) -> ToolResult:
        if tool_name not in self.tools:
            return ToolResult(
                success=False,
                output=None,
                error=f"Unknown tool: {tool_name}",
                execution_time_ms=0
            )
        
        return await self.tools[tool_name].execute(**kwargs)
```

### 💾 Module 4: Memory (Short-term, Long-term, Episodic)

```mermaid
flowchart TB
    subgraph Memory["💾 Memory Module"]
        subgraph ShortTerm["📝 Short-Term Memory"]
            S1[Current Conversation]
            S2[Working Context]
            S3[Recent Tool Results]
        end
        
        subgraph LongTerm["📚 Long-Term Memory"]
            L1[Vector Database]
            L2[User Preferences]
            L3[Domain Knowledge]
        end
        
        subgraph Episodic["🎬 Episodic Memory"]
            E1[Past Conversations]
            E2[Successful Strategies]
            E3[Error Patterns]
        end
    end
    
    Agent[🤖 Agent] <--> ShortTerm
    Agent <--> LongTerm
    Agent <--> Episodic
    
    style ShortTerm fill:#bbdefb
    style LongTerm fill:#c8e6c9
    style Episodic fill:#fff9c4
```

```python
from typing import List, Dict, Any, Optional
from datetime import datetime
from pydantic import BaseModel
import json

class Message(BaseModel):
    role: str  # user, assistant, tool
    content: str
    timestamp: datetime = None
    metadata: Dict[str, Any] = {}

class MemoryModule:
    """Manages all types of agent memory"""
    
    def __init__(self, vector_store=None):
        # Short-term memory (conversation buffer)
        self.conversation_history: List[Message] = []
        self.working_context: Dict[str, Any] = {}
        self.recent_tool_results: List[Dict] = []
        
        # Long-term memory (vector store)
        self.vector_store = vector_store
        
        # Episodic memory (past experiences)
        self.episodes: List[Dict] = []
        
        # Configuration
        self.max_short_term = 20  # Messages to keep
        self.max_tool_results = 10
    
    # === Short-Term Memory ===
    
    def add_message(self, role: str, content: str, metadata: Dict = None):
        """Add message to conversation history"""
        self.conversation_history.append(Message(
            role=role,
            content=content,
            timestamp=datetime.now(),
            metadata=metadata or {}
        ))
        
        # Trim if too long
        if len(self.conversation_history) > self.max_short_term:
            self.conversation_history = self.conversation_history[-self.max_short_term:]
    
    def get_conversation_context(self, last_n: int = 10) -> str:
        """Get recent conversation as string"""
        messages = self.conversation_history[-last_n:]
        return "\n".join([f"{m.role}: {m.content}" for m in messages])
    
    def add_tool_result(self, tool_name: str, result: Any):
        """Store recent tool result"""
        self.recent_tool_results.append({
            "tool": tool_name,
            "result": result,
            "timestamp": datetime.now().isoformat()
        })
        
        if len(self.recent_tool_results) > self.max_tool_results:
            self.recent_tool_results = self.recent_tool_results[-self.max_tool_results:]
    
    def update_context(self, key: str, value: Any):
        """Update working context"""
        self.working_context[key] = value
    
    # === Long-Term Memory ===
    
    async def store_knowledge(self, text: str, metadata: Dict = None):
        """Store information in long-term memory (vector DB)"""
        if self.vector_store:
            await self.vector_store.add(
                text=text,
                metadata=metadata or {}
            )
    
    async def recall_knowledge(self, query: str, top_k: int = 5) -> List[Dict]:
        """Retrieve relevant information from long-term memory"""
        if self.vector_store:
            return await self.vector_store.search(query, top_k=top_k)
        return []
    
    # === Episodic Memory ===
    
    def save_episode(self, episode: Dict):
        """Save a completed interaction as an episode"""
        episode["timestamp"] = datetime.now().isoformat()
        self.episodes.append(episode)
    
    def recall_similar_episodes(self, situation: str, top_k: int = 3) -> List[Dict]:
        """Find similar past experiences"""
        # In production, use embeddings for similarity
        # Simplified version here
        return self.episodes[-top_k:]
    
    def get_successful_strategies(self, task_type: str) -> List[str]:
        """Get strategies that worked for similar tasks"""
        strategies = []
        for episode in self.episodes:
            if episode.get("task_type") == task_type and episode.get("success"):
                strategies.append(episode.get("strategy", ""))
        return strategies
```

---

## 🔄 The Agent Loop: Putting It All Together

```mermaid
flowchart TB
    subgraph Loop["🔄 Agent Execution Loop"]
        A[📥 Receive Goal] --> B[👁️ Perceive Input]
        B --> C[🧠 Create Plan]
        C --> D[🦾 Execute Step]
        D --> E[👀 Observe Result]
        E --> F{Goal Achieved?}
        F -->|No| G[🧠 Re-evaluate]
        G --> H{Plan Valid?}
        H -->|Yes| D
        H -->|No| C
        F -->|Yes| I[✅ Return Result]
        
        J[💾 Memory] <--> B
        J <--> C
        J <--> E
        J <--> G
    end
    
    style A fill:#bbdefb
    style B fill:#bbdefb
    style C fill:#fff9c4
    style D fill:#c8e6c9
    style E fill:#ffccbc
    style G fill:#fff9c4
    style I fill:#a5d6a7
    style J fill:#e1bee7
```

### 🔰 Complete Agent Implementation

```python
from typing import Optional
import asyncio

class Agent:
    """Complete autonomous AI agent"""
    
    def __init__(self, llm_client, tools: List[Tool] = None):
        self.perception = PerceptionModule()
        self.reasoning = ReasoningModule(llm_client)
        self.action = ActionModule()
        self.memory = MemoryModule()
        
        # Register tools
        if tools:
            for tool in tools:
                self.action.register_tool(tool)
        
        self.max_iterations = 10
    
    async def run(self, goal: str) -> str:
        """Execute the agent loop to achieve a goal"""
        
        # Store goal in memory
        self.memory.add_message("user", goal)
        
        # Step 1: Perceive
        perceived = await self.perception.perceive(
            goal,
            context=self.memory.working_context
        )
        
        # Step 2: Plan
        available_tools = [t["name"] for t in self.action.get_available_tools()]
        plan = await self.reasoning.create_plan(perceived, available_tools)
        
        self.memory.update_context("current_plan", plan.dict())
        
        # Step 3: Execute loop
        results = []
        iteration = 0
        
        for step in plan.steps:
            if iteration >= self.max_iterations:
                break
            
            iteration += 1
            
            # Execute the step
            if step.tool_required:
                # Parse arguments (simplified)
                result = await self.action.execute(
                    step.tool_required,
                    **{"query": step.description}  # Simplified
                )
                
                # Store result
                self.memory.add_tool_result(step.tool_required, result.output)
                
                # Observe and reason
                reasoning = await self.reasoning.reason_about_observation(
                    str(result.output),
                    plan,
                    step.id - 1
                )
                
                if not reasoning.get("success"):
                    # Handle failure
                    recovery = await self.reasoning.handle_error(
                        result.error or "Step failed",
                        step
                    )
                    results.append(f"Recovery: {recovery}")
                else:
                    results.append(result.output)
            else:
                # Pure reasoning step
                results.append(f"Completed: {step.description}")
        
        # Compile final result
        final_result = self._compile_results(results, plan.goal)
        
        # Save episode
        self.memory.save_episode({
            "goal": goal,
            "plan": plan.dict(),
            "results": results,
            "success": True,
            "iterations": iteration
        })
        
        self.memory.add_message("assistant", final_result)
        
        return final_result
    
    def _compile_results(self, results: List, goal: str) -> str:
        """Compile all results into final response"""
        return f"Goal: {goal}\n\nResults:\n" + "\n".join([str(r) for r in results])

# Usage
async def main():
    # Initialize with LLM client and tools
    agent = Agent(
        llm_client=FakeLLM(),  # Replace with real LLM
        tools=[WebSearchTool(), CodeExecutionTool()]
    )
    
    result = await agent.run("Research the latest AI agent frameworks and summarize them")
    print(result)

# asyncio.run(main())
```

---

## 🎭 Autonomy Levels

Not all agents need full autonomy. Understanding the spectrum is crucial:

```mermaid
flowchart LR
    subgraph Levels["Autonomy Spectrum"]
        A["Level 0<br>🔧 Tool"] --> B["Level 1<br>🤖 Assistant"]
        B --> C["Level 2<br>🧠 Co-pilot"]
        C --> D["Level 3<br>🚀 Autonomous"]
        D --> E["Level 4<br>🌐 Fully Independent"]
    end
    
    style A fill:#ffcdd2
    style B fill:#ffe0b2
    style C fill:#fff9c4
    style D fill:#c8e6c9
    style E fill:#bbdefb
```

| Level | Name | Human Involvement | Example |
|-------|------|-------------------|---------|
| **0** | Tool | Every action | ChatGPT basic |
| **1** | Assistant | Approves each step | GitHub Copilot |
| **2** | Co-pilot | Reviews key decisions | Cursor AI |
| **3** | Autonomous | Sets goal, reviews result | Research agents |
| **4** | Independent | Minimal oversight | Future AI systems |

```mermaid
flowchart TB
    subgraph Level0["Level 0: Tool"]
        A0[Human] -->|prompt| B0[AI]
        B0 -->|response| A0
    end
    
    subgraph Level1["Level 1: Assistant"]
        A1[Human] -->|task| B1[AI]
        B1 -->|suggestion| A1
        A1 -->|approve| B1
        B1 -->|execute| C1[Result]
    end
    
    subgraph Level2["Level 2: Co-pilot"]
        A2[Human] -->|goal| B2[AI]
        B2 -->|plan| A2
        A2 -->|go ahead| B2
        B2 --> C2[Execute]
        C2 --> D2[Review]
        D2 --> A2
    end
    
    subgraph Level3["Level 3: Autonomous"]
        A3[Human] -->|goal| B3[Agent]
        B3 --> C3[Plan]
        C3 --> D3[Execute]
        D3 --> E3[Monitor]
        E3 --> F3{Done?}
        F3 -->|No| C3
        F3 -->|Yes| A3
    end
    
    style Level0 fill:#ffcdd2
    style Level1 fill:#ffe0b2
    style Level2 fill:#fff9c4
    style Level3 fill:#c8e6c9
```

---

## 🆚 Side-by-Side Comparison Examples

### Example 1: "Summarize this document"

```mermaid
flowchart TB
    subgraph GenAI["Generative AI Approach"]
        G1[User: Summarize this doc] --> G2[AI reads document]
        G2 --> G3[AI generates summary]
        G3 --> G4[Returns summary]
        G4 --> G5[User: Make it shorter]
        G5 --> G6[AI regenerates]
    end
    
    subgraph AgenticAI["Agentic AI Approach"]
        A1[User: Summarize this doc] --> A2[Agent: Analyze doc length/type]
        A2 --> A3{Long document?}
        A3 -->|Yes| A4[Split into sections]
        A4 --> A5[Summarize each section]
        A5 --> A6[Combine summaries]
        A3 -->|No| A7[Direct summary]
        A6 --> A8[Verify key points covered]
        A7 --> A8
        A8 --> A9{Quality check pass?}
        A9 -->|No| A10[Refine]
        A10 --> A8
        A9 -->|Yes| A11[Return final summary]
    end
    
    style GenAI fill:#e3f2fd
    style AgenticAI fill:#c8e6c9
```

### Example 2: "Book me a flight to NYC"

```mermaid
flowchart TB
    subgraph GenAI["Generative AI"]
        G1[User: Book flight to NYC] --> G2[AI: I can't book flights.<br>Here are some websites...]
    end
    
    subgraph AgenticAI["Agentic AI"]
        A1[User: Book flight to NYC] --> A2[Agent: When? Budget?]
        A2 --> A3[Search flight APIs]
        A3 --> A4[Compare options]
        A4 --> A5[Present top 3 choices]
        A5 --> A6[User selects]
        A6 --> A7[Agent completes booking]
        A7 --> A8[Sends confirmation]
    end
    
    style GenAI fill:#ffcdd2
    style AgenticAI fill:#c8e6c9
```

---

## 🎯 When to Use Each Approach

```mermaid
quadrantChart
    title Task Complexity vs Autonomy Needed
    x-axis Low Autonomy --> High Autonomy
    y-axis Simple Task --> Complex Task
    
    quadrant-1 Agentic AI
    quadrant-2 Multi-Agent Systems
    quadrant-3 Basic GenAI
    quadrant-4 GenAI + Tools
    
    "Chatbot": [0.2, 0.2]
    "Code completion": [0.3, 0.3]
    "Document Q&A": [0.4, 0.4]
    "Research assistant": [0.7, 0.6]
    "Automated workflows": [0.8, 0.5]
    "Code review agent": [0.6, 0.7]
    "Multi-step analysis": [0.75, 0.8]
    "Autonomous researcher": [0.9, 0.9]
```

| Task | Best Approach | Why |
|------|---------------|-----|
| Answer quick questions | GenAI | Single response sufficient |
| Write a blog post | GenAI | Content generation |
| Research + report | Agentic | Multiple steps, tools needed |
| Code review | Agentic | Needs file access, context |
| Data analysis | Agentic | Tools, iteration, verification |
| Translation | GenAI | Single transformation |
| Trip planning | Agentic | APIs, preferences, booking |

---

## 🎯 Summary: The Paradigm Shift

```mermaid
mindmap
  root((GenAI vs Agentic))
    Generative AI
      Reactive
      Single Pass
      Content Output
      Human Driven
      Prompt→Response
    Agentic AI
      Proactive
      Iterative Loop
      Task Completion
      Goal Driven
      Perceive→Reason→Act
    Agent Components
      Perception
      Reasoning LLM
      Action Tools
      Memory
    Autonomy Levels
      Level 0 Tool
      Level 1 Assistant
      Level 2 Co-pilot
      Level 3 Autonomous
```

### ✅ Key Takeaways

| Concept | Key Point |
|---------|-----------|
| **GenAI** | Great for content generation, single-turn tasks |
| **Agentic AI** | Required for multi-step, tool-using, autonomous tasks |
| **The Loop** | Perceive → Reason → Act → Observe → Repeat |
| **Memory** | Short-term (conversation), Long-term (vectors), Episodic (experiences) |
| **Autonomy** | Spectrum from tool to fully independent |

---

> **Next Section**: LangChain, LangGraph, and LangSmith - The Orchestration Stack

---

# 📍 SECTION 5: THE LANGCHAIN ECOSYSTEM

## 🌟 Overview: Why This Ecosystem Matters

The LangChain ecosystem is the **most critical technical skill** for AI Engineers in 2026. It provides everything needed to build production-grade agents.

```mermaid
flowchart TB
    subgraph Ecosystem["🔗 LangChain Ecosystem"]
        direction TB
        
        subgraph LC["LangChain"]
            LC1[Models]
            LC2[Prompts]
            LC3[Chains]
            LC4[Memory]
            LC5[Retrievers]
        end
        
        subgraph LG["LangGraph"]
            LG1[State Management]
            LG2[Nodes & Edges]
            LG3[Cycles & Loops]
            LG4[Human-in-Loop]
            LG5[Multi-Agent]
        end
        
        subgraph LS["LangSmith"]
            LS1[Tracing]
            LS2[Debugging]
            LS3[Evaluations]
            LS4[Monitoring]
            LS5[Datasets]
        end
    end
    
    LC --> LG
    LG --> LS
    
    style LC fill:#bbdefb
    style LG fill:#c8e6c9
    style LS fill:#fff9c4
```

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| **LangChain** | Building blocks (models, prompts, chains) | Always - foundation |
| **LangGraph** | Complex workflows with state | Agents needing loops, multi-step |
| **LangSmith** | Observability and testing | Production, debugging, evals |

---

# 🔗 PART 1: LANGCHAIN FUNDAMENTALS

## 🤔 What is LangChain?

LangChain is a framework that simplifies building applications with LLMs by providing:
- **Abstractions** for models, prompts, and memory
- **Composability** via chains (LCEL)
- **Integrations** with 100+ tools and data sources

```mermaid
flowchart LR
    subgraph LangChain["LangChain Architecture"]
        A[Your Code] --> B[LangChain]
        B --> C[OpenAI]
        B --> D[Anthropic]
        B --> E[Local LLMs]
        B --> F[Vector DBs]
        B --> G[Tools]
    end
    
    style LangChain fill:#e3f2fd
```

---

## 📦 TOPIC 1: Models (LLMs and Chat Models)

### 🔰 Understanding Model Types

```mermaid
flowchart TB
    subgraph Models["LangChain Model Types"]
        A[LLM Models] --> A1["Text in → Text out<br>GPT-3 style"]
        B[Chat Models] --> B1["Messages in → Message out<br>GPT-4, Claude style"]
        C[Embedding Models] --> C1["Text → Vector<br>For RAG"]
    end
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
```

### 🔰 Example 1: Basic Model Usage

```python
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage

# Initialize models
openai_model = ChatOpenAI(
    model="gpt-4-turbo",
    temperature=0.7,
    max_tokens=1000
)

anthropic_model = ChatAnthropic(
    model="claude-3-opus-20240229",
    temperature=0.7
)

# Simple invocation
response = openai_model.invoke("What is an AI agent?")
print(response.content)

# With message types
messages = [
    SystemMessage(content="You are a helpful AI assistant specialized in AI engineering."),
    HumanMessage(content="Explain LangChain in 3 sentences.")
]

response = openai_model.invoke(messages)
print(response.content)

# Streaming responses
for chunk in openai_model.stream("Tell me about agents"):
    print(chunk.content, end="", flush=True)
```

```mermaid
sequenceDiagram
    participant Code as Your Code
    participant LC as LangChain
    participant API as OpenAI API
    
    Code->>LC: model.invoke(messages)
    LC->>LC: Format request
    LC->>API: POST /chat/completions
    API-->>LC: Stream chunks
    LC-->>Code: AIMessage
```

### 🔰 Example 2: Model Configuration Options

```python
from langchain_openai import ChatOpenAI
from langchain_core.callbacks import StreamingStdOutCallbackHandler

# Fully configured model
model = ChatOpenAI(
    model="gpt-4-turbo",
    temperature=0.7,           # Creativity (0=deterministic, 2=random)
    max_tokens=2000,           # Max response length
    timeout=30,                # Request timeout
    max_retries=2,             # Retry on failure
    api_key="...",             # Or use env OPENAI_API_KEY
    streaming=True,            # Enable streaming
    callbacks=[StreamingStdOutCallbackHandler()]  # Stream to stdout
)

# Model with specific use case
coding_model = ChatOpenAI(
    model="gpt-4-turbo",
    temperature=0.0,           # Deterministic for code
    model_kwargs={
        "response_format": {"type": "json_object"}  # Force JSON output
    }
)

# Bind default arguments
model_with_defaults = model.bind(
    stop=["\n\n"],             # Stop sequences
    presence_penalty=0.5       # Reduce repetition
)
```

```mermaid
flowchart TB
    subgraph Config["Model Configuration"]
        A[temperature] --> A1["0 = Focused<br>1 = Balanced<br>2 = Creative"]
        B[max_tokens] --> B1["Response length limit"]
        C[streaming] --> C1["Token-by-token output"]
        D[callbacks] --> D1["Hooks for logging, streaming"]
        E[model_kwargs] --> E1["Provider-specific options"]
    end
    
    style Config fill:#e3f2fd
```

---

## 📝 TOPIC 2: Prompts and Prompt Templates

### 🤔 Why Use Templates?

Prompt templates let you create **reusable, parameterized prompts** instead of hardcoding strings.

```mermaid
flowchart LR
    subgraph Without["Without Templates ❌"]
        A["f'Translate {text} to {lang}'"]
        B["Hardcoded strings"]
        C["No validation"]
    end
    
    subgraph With["With Templates ✅"]
        D[PromptTemplate]
        E["Variables defined"]
        F["Validation included"]
        G["Reusable"]
    end
    
    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

### 🔰 Example 1: Basic Prompt Templates

```python
from langchain_core.prompts import (
    PromptTemplate,
    ChatPromptTemplate,
    SystemMessagePromptTemplate,
    HumanMessagePromptTemplate,
    MessagesPlaceholder
)

# Simple template
simple_template = PromptTemplate(
    input_variables=["topic"],
    template="Explain {topic} in simple terms."
)

# Format the prompt
prompt = simple_template.format(topic="machine learning")
print(prompt)  # "Explain machine learning in simple terms."

# Chat prompt template (for chat models)
chat_template = ChatPromptTemplate.from_messages([
    ("system", "You are a {role} expert. Be concise and clear."),
    ("human", "{question}")
])

# Format messages
messages = chat_template.format_messages(
    role="Python",
    question="How does async/await work?"
)

# Invoke directly with model
from langchain_openai import ChatOpenAI
model = ChatOpenAI()
response = (chat_template | model).invoke({
    "role": "Python",
    "question": "How does async/await work?"
})
```

```mermaid
flowchart TB
    subgraph Template["ChatPromptTemplate"]
        A["System: You are a {role} expert"]
        B["Human: {question}"]
    end
    
    subgraph Variables["Input Variables"]
        C["role = 'Python'"]
        D["question = 'How does async work?'"]
    end
    
    subgraph Output["Formatted Messages"]
        E["SystemMessage: You are a Python expert"]
        F["HumanMessage: How does async work?"]
    end
    
    Template --> Variables --> Output
    
    style Template fill:#e3f2fd
    style Variables fill:#fff9c4
    style Output fill:#c8e6c9
```

### 🔰 Example 2: Advanced Prompt Patterns

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import AIMessage, HumanMessage

# Template with conversation history
conversation_template = ChatPromptTemplate.from_messages([
    ("system", """You are an AI assistant helping with {task}.
    Always be helpful and concise."""),
    MessagesPlaceholder(variable_name="history"),  # Dynamic messages
    ("human", "{input}")
])

# Use with history
history = [
    HumanMessage(content="What is Python?"),
    AIMessage(content="Python is a programming language...")
]

messages = conversation_template.format_messages(
    task="programming questions",
    history=history,
    input="What about its async features?"
)

# Few-shot prompting template
few_shot_template = ChatPromptTemplate.from_messages([
    ("system", "You classify text sentiment as positive, negative, or neutral."),
    ("human", "I love this product!"),
    ("ai", "positive"),
    ("human", "This is terrible."),
    ("ai", "negative"),
    ("human", "It's okay I guess."),
    ("ai", "neutral"),
    ("human", "{text}")
])

# Agent-style template with tools
agent_template = ChatPromptTemplate.from_messages([
    ("system", """You are an AI agent with access to these tools:
{tools}

To use a tool, respond with:
Action: tool_name
Action Input: input for the tool

When you have the final answer:
Final Answer: your response"""),
    MessagesPlaceholder(variable_name="agent_scratchpad"),
    ("human", "{input}")
])
```

```mermaid
flowchart TB
    subgraph Patterns["Prompt Patterns"]
        A[Simple Template] --> A1["Single variable substitution"]
        B[Chat Template] --> B1["System + Human messages"]
        C[Few-Shot] --> C1["Examples in prompt"]
        D[Conversation] --> D1["MessagesPlaceholder for history"]
        E[Agent] --> E1["Tools + Scratchpad"]
    end
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffccbc
    style E fill:#e1bee7
```

---

## ⛓️ TOPIC 3: Chains and LCEL (LangChain Expression Language)

### 🤔 What is LCEL?

LCEL is a **declarative way to compose chains** using the pipe (`|`) operator. It's like Unix pipes for AI!

```mermaid
flowchart LR
    A[Prompt] -->|pipe| B[Model]
    B -->|pipe| C[Output Parser]
    
    D["prompt | model | parser"] --> E[Complete Chain]
    
    style E fill:#c8e6c9
```

### 🔰 Example 1: Basic Chain with LCEL

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Components
prompt = ChatPromptTemplate.from_template(
    "Tell me a short joke about {topic}"
)
model = ChatOpenAI(model="gpt-4")
parser = StrOutputParser()  # Extracts string from AIMessage

# Chain them with pipe operator
chain = prompt | model | parser

# Invoke the chain
result = chain.invoke({"topic": "programming"})
print(result)

# Stream the chain
for chunk in chain.stream({"topic": "AI agents"}):
    print(chunk, end="", flush=True)

# Batch processing
topics = [{"topic": "Python"}, {"topic": "JavaScript"}, {"topic": "Rust"}]
results = chain.batch(topics)
```

```mermaid
flowchart LR
    subgraph Chain["LCEL Chain"]
        A["{'topic': 'AI'}"] --> B[PromptTemplate]
        B --> C["Messages"]
        C --> D[ChatOpenAI]
        D --> E[AIMessage]
        E --> F[StrOutputParser]
        F --> G["'Why did the AI...'"]
    end
    
    style Chain fill:#e3f2fd
```

### 🔰 Example 2: Structured Output with Pydantic

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field
from typing import List

# Define output structure
class AgentAnalysis(BaseModel):
    """Analysis of an AI agent"""
    name: str = Field(description="Name of the agent")
    capabilities: List[str] = Field(description="List of capabilities")
    limitations: List[str] = Field(description="Known limitations")
    use_cases: List[str] = Field(description="Best use cases")
    rating: int = Field(ge=1, le=10, description="Overall rating 1-10")

# Create parser
parser = PydanticOutputParser(pydantic_object=AgentAnalysis)

# Create prompt with format instructions
prompt = ChatPromptTemplate.from_messages([
    ("system", "You analyze AI agents and provide structured analysis."),
    ("human", """Analyze this AI agent: {agent_description}
    
{format_instructions}""")
])

# Chain with structured output
chain = prompt | ChatOpenAI(model="gpt-4") | parser

# Invoke
result = chain.invoke({
    "agent_description": "A research agent that can search the web and summarize papers",
    "format_instructions": parser.get_format_instructions()
})

print(f"Name: {result.name}")
print(f"Capabilities: {result.capabilities}")
print(f"Rating: {result.rating}/10")
```

```mermaid
flowchart TB
    subgraph Input["Input"]
        A["agent_description"]
    end
    
    subgraph Chain["Chain"]
        B[Prompt with format instructions]
        C[ChatOpenAI]
        D[PydanticOutputParser]
    end
    
    subgraph Output["Structured Output"]
        E["AgentAnalysis(
          name='Research Agent',
          capabilities=[...],
          rating=8
        )"]
    end
    
    Input --> Chain --> Output
    
    style Output fill:#c8e6c9
```

### 🔰 Example 3: Complex Chains with RunnableParallel

```python
from langchain_core.runnables import RunnableParallel, RunnablePassthrough
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

model = ChatOpenAI()

# Multiple prompts for different aspects
summary_prompt = ChatPromptTemplate.from_template(
    "Summarize this in 2 sentences: {text}"
)

keywords_prompt = ChatPromptTemplate.from_template(
    "Extract 5 keywords from this text: {text}"
)

sentiment_prompt = ChatPromptTemplate.from_template(
    "What is the sentiment of this text? Reply: positive/negative/neutral\n{text}"
)

# Parallel execution
analysis_chain = RunnableParallel(
    summary=summary_prompt | model | StrOutputParser(),
    keywords=keywords_prompt | model | StrOutputParser(),
    sentiment=sentiment_prompt | model | StrOutputParser(),
    original=RunnablePassthrough()  # Pass through original input
)

# Single input, multiple outputs
result = analysis_chain.invoke({
    "text": "AI agents are revolutionizing software development. They can write code, debug issues, and even design architectures. The future looks exciting!"
})

print(f"Summary: {result['summary']}")
print(f"Keywords: {result['keywords']}")
print(f"Sentiment: {result['sentiment']}")
```

```mermaid
flowchart TB
    A[Input Text] --> B[RunnableParallel]
    
    B --> C[Summary Chain]
    B --> D[Keywords Chain]
    B --> E[Sentiment Chain]
    B --> F[Passthrough]
    
    C --> G["{'summary': '...', 'keywords': '...', 'sentiment': '...', 'original': '...'}"]
    D --> G
    E --> G
    F --> G
    
    style B fill:#fff9c4
    style G fill:#c8e6c9
```

### 🔰 Example 4: Chains with Branching Logic

```python
from langchain_core.runnables import RunnableBranch, RunnableLambda
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

model = ChatOpenAI()

# Different prompts for different intents
code_prompt = ChatPromptTemplate.from_template(
    "You are a coding expert. Help with: {input}"
)
research_prompt = ChatPromptTemplate.from_template(
    "You are a research expert. Help with: {input}"
)
general_prompt = ChatPromptTemplate.from_template(
    "You are a helpful assistant. Help with: {input}"
)

# Classification function
def classify_intent(input_dict):
    text = input_dict["input"].lower()
    if any(word in text for word in ["code", "program", "function", "bug"]):
        return "code"
    elif any(word in text for word in ["research", "paper", "study", "find"]):
        return "research"
    return "general"

# Branching chain
branch_chain = RunnableBranch(
    # (condition, chain) pairs
    (lambda x: classify_intent(x) == "code", code_prompt | model | StrOutputParser()),
    (lambda x: classify_intent(x) == "research", research_prompt | model | StrOutputParser()),
    # Default
    general_prompt | model | StrOutputParser()
)

# Test
print(branch_chain.invoke({"input": "Help me fix this Python bug"}))
print(branch_chain.invoke({"input": "Research papers on AI agents"}))
print(branch_chain.invoke({"input": "What's the weather like?"}))
```

```mermaid
flowchart TB
    A[Input] --> B{Classify Intent}
    
    B -->|code| C[Code Prompt + Model]
    B -->|research| D[Research Prompt + Model]
    B -->|general| E[General Prompt + Model]
    
    C --> F[Output]
    D --> F
    E --> F
    
    style B fill:#fff9c4
    style F fill:#c8e6c9
```

---

## 🔧 TOPIC 4: Tools and Tool Calling

### 🤔 What are Tools?

Tools give LLMs the ability to **take actions** in the real world — search the web, query databases, execute code, etc.

```mermaid
flowchart TB
    subgraph LLM["LLM Brain"]
        A[Reasoning]
        B[Decides to use tool]
    end
    
    subgraph Tools["Available Tools"]
        C[🔍 Web Search]
        D[🗃️ Database]
        E[💻 Code Executor]
        F[🧮 Calculator]
        G[📧 Email]
    end
    
    LLM -->|calls| Tools
    Tools -->|returns result| LLM
    
    style LLM fill:#fff9c4
    style Tools fill:#c8e6c9
```

### 🔰 Example 1: Defining Tools

```python
from langchain_core.tools import tool, StructuredTool
from langchain_core.pydantic_v1 import BaseModel, Field
from typing import List, Optional

# Simple tool with decorator
@tool
def search_web(query: str) -> str:
    """Search the web for information. Use this when you need current information."""
    # In production, call actual search API
    return f"Search results for '{query}': [Result 1, Result 2, Result 3]"

@tool
def calculate(expression: str) -> str:
    """Calculate a mathematical expression. Input should be a valid math expression."""
    try:
        result = eval(expression)  # Use safe eval in production!
        return str(result)
    except Exception as e:
        return f"Error: {e}"

@tool
def get_current_weather(location: str, unit: str = "celsius") -> str:
    """Get the current weather for a location."""
    # Mock response
    return f"Weather in {location}: 22°{unit[0].upper()}, sunny"

# Tool with complex input schema
class DatabaseQueryInput(BaseModel):
    """Input for database query tool"""
    table: str = Field(description="Name of the table to query")
    columns: List[str] = Field(description="Columns to select")
    where: Optional[str] = Field(None, description="WHERE clause condition")
    limit: int = Field(10, description="Maximum rows to return")

@tool(args_schema=DatabaseQueryInput)
def query_database(table: str, columns: List[str], where: Optional[str] = None, limit: int = 10) -> str:
    """Query the database. Use this to retrieve structured data."""
    cols = ", ".join(columns)
    query = f"SELECT {cols} FROM {table}"
    if where:
        query += f" WHERE {where}"
    query += f" LIMIT {limit}"
    return f"Query executed: {query}\nResults: [row1, row2, ...]"

# Check tool attributes
print(f"Tool name: {search_web.name}")
print(f"Tool description: {search_web.description}")
print(f"Tool schema: {search_web.args_schema.schema()}")
```

```mermaid
classDiagram
    class Tool {
        +name: str
        +description: str
        +args_schema: BaseModel
        +invoke(input)
    }
    
    class search_web {
        +name = "search_web"
        +description = "Search the web..."
    }
    
    class calculate {
        +name = "calculate"
        +description = "Calculate..."
    }
    
    class query_database {
        +name = "query_database"
        +args_schema = DatabaseQueryInput
    }
    
    Tool <|-- search_web
    Tool <|-- calculate
    Tool <|-- query_database
```

### 🔰 Example 2: Tool Calling with Models

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, ToolMessage

# Create model with tools bound
model = ChatOpenAI(model="gpt-4-turbo")
model_with_tools = model.bind_tools([search_web, calculate, get_current_weather])

# Invoke - model decides whether to use tools
response = model_with_tools.invoke("What's the weather in Tokyo?")

# Check if model wants to use tools
if response.tool_calls:
    print("Model wants to use tools:")
    for tool_call in response.tool_calls:
        print(f"  - {tool_call['name']}: {tool_call['args']}")
        
    # Execute the tool
    tool_call = response.tool_calls[0]
    if tool_call['name'] == 'get_current_weather':
        result = get_current_weather.invoke(tool_call['args'])
        print(f"Tool result: {result}")
        
        # Send result back to model
        messages = [
            HumanMessage(content="What's the weather in Tokyo?"),
            response,
            ToolMessage(content=result, tool_call_id=tool_call['id'])
        ]
        final_response = model_with_tools.invoke(messages)
        print(f"Final answer: {final_response.content}")
else:
    print(f"Direct answer: {response.content}")
```

```mermaid
sequenceDiagram
    participant User
    participant Model as LLM
    participant Tool as Weather Tool
    
    User->>Model: What's the weather in Tokyo?
    Model->>Model: Decide: Need weather tool
    Model-->>User: tool_calls: [get_current_weather(Tokyo)]
    
    User->>Tool: Execute tool
    Tool-->>User: "22°C, sunny"
    
    User->>Model: ToolMessage with result
    Model-->>User: "The weather in Tokyo is 22°C and sunny!"
```

### 🔰 Example 3: Automatic Tool Execution Chain

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from typing import List

# Tools
tools = [search_web, calculate, get_current_weather]

# Model with tools
model = ChatOpenAI(model="gpt-4-turbo").bind_tools(tools)

def execute_tools(ai_message):
    """Execute all tool calls and return results"""
    tool_map = {t.name: t for t in tools}
    results = []
    
    for tool_call in ai_message.tool_calls:
        tool = tool_map[tool_call['name']]
        result = tool.invoke(tool_call['args'])
        results.append(ToolMessage(
            content=str(result),
            tool_call_id=tool_call['id']
        ))
    
    return results

def agent_loop(user_input: str, max_iterations: int = 5):
    """Simple agent loop that handles tool calls"""
    messages = [HumanMessage(content=user_input)]
    
    for i in range(max_iterations):
        # Get model response
        response = model.invoke(messages)
        messages.append(response)
        
        # Check if done (no tool calls)
        if not response.tool_calls:
            return response.content
        
        # Execute tools and add results
        tool_results = execute_tools(response)
        messages.extend(tool_results)
    
    return "Max iterations reached"

# Test
result = agent_loop("What's 15 * 7, and what's the weather in Paris?")
print(result)
```

```mermaid
flowchart TB
    A[User Input] --> B[Send to Model]
    B --> C{Tool Calls?}
    C -->|Yes| D[Execute Tools]
    D --> E[Add Results to Messages]
    E --> B
    C -->|No| F[Return Response]
    
    style C fill:#fff9c4
    style F fill:#c8e6c9
```

---

## 💾 TOPIC 5: Memory Systems

### 🤔 Why Memory Matters

Without memory, every LLM call is independent. Memory enables:
- **Conversations** that span multiple turns
- **Context** from previous interactions
- **Personalization** based on history

```mermaid
flowchart TB
    subgraph NoMemory["Without Memory ❌"]
        A1[Turn 1: My name is Alice] --> B1[Nice to meet you, Alice!]
        A2[Turn 2: What's my name?] --> B2[I don't know your name]
    end
    
    subgraph WithMemory["With Memory ✅"]
        C1[Turn 1: My name is Alice] --> D1[Nice to meet you, Alice!]
        D1 --> M[(Memory)]
        C2[Turn 2: What's my name?] --> M
        M --> D2[Your name is Alice!]
    end
    
    style NoMemory fill:#ffcdd2
    style WithMemory fill:#c8e6c9
```

### 🔰 Example 1: Conversation Buffer Memory

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage
from langchain_core.chat_history import BaseChatMessageHistory, InMemoryChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# Simple in-memory store
message_store = {}

def get_session_history(session_id: str) -> BaseChatMessageHistory:
    if session_id not in message_store:
        message_store[session_id] = InMemoryChatMessageHistory()
    return message_store[session_id]

# Create chain with memory
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

model = ChatOpenAI()
chain = prompt | model

# Wrap with message history
chain_with_history = RunnableWithMessageHistory(
    chain,
    get_session_history,
    input_messages_key="input",
    history_messages_key="history"
)

# Use with session
config = {"configurable": {"session_id": "user-123"}}

response1 = chain_with_history.invoke(
    {"input": "Hi! My name is Bob."},
    config=config
)
print(f"Response 1: {response1.content}")

response2 = chain_with_history.invoke(
    {"input": "What's my name?"},
    config=config
)
print(f"Response 2: {response2.content}")  # Should remember "Bob"

# Check stored history
history = get_session_history("user-123")
print(f"Messages in history: {len(history.messages)}")
```

```mermaid
flowchart TB
    subgraph Memory["Memory System"]
        A[Session ID: user-123]
        B[(InMemoryChatMessageHistory)]
        A --> B
    end
    
    subgraph History["Stored Messages"]
        C[Human: My name is Bob]
        D[AI: Nice to meet you, Bob!]
        E[Human: What's my name?]
        F[AI: Your name is Bob!]
    end
    
    B --> History
    
    style Memory fill:#e3f2fd
    style History fill:#c8e6c9
```

### 🔰 Example 2: Different Memory Strategies

```python
from langchain_core.messages import HumanMessage, AIMessage, SystemMessage
from typing import List

class ConversationMemory:
    """Flexible memory with different strategies"""
    
    def __init__(self, strategy: str = "buffer", max_messages: int = 20, max_tokens: int = 2000):
        self.messages: List = []
        self.strategy = strategy
        self.max_messages = max_messages
        self.max_tokens = max_tokens
    
    def add_message(self, message):
        self.messages.append(message)
        self._trim()
    
    def _trim(self):
        """Apply memory strategy"""
        if self.strategy == "buffer":
            # Keep last N messages
            if len(self.messages) > self.max_messages:
                self.messages = self.messages[-self.max_messages:]
        
        elif self.strategy == "buffer_window":
            # Keep last N message pairs (human + AI)
            if len(self.messages) > self.max_messages:
                # Keep pairs intact
                self.messages = self.messages[-(self.max_messages // 2 * 2):]
        
        elif self.strategy == "summary":
            # Summarize older messages (simplified)
            if len(self.messages) > self.max_messages:
                old_messages = self.messages[:-10]
                summary = f"Previous conversation summary: {len(old_messages)} messages about various topics."
                self.messages = [SystemMessage(content=summary)] + self.messages[-10:]
    
    def get_messages(self) -> List:
        return self.messages.copy()
    
    def clear(self):
        self.messages = []

# Usage
memory = ConversationMemory(strategy="buffer", max_messages=10)

memory.add_message(HumanMessage(content="Hello!"))
memory.add_message(AIMessage(content="Hi there!"))
memory.add_message(HumanMessage(content="Tell me about AI"))
memory.add_message(AIMessage(content="AI is..."))

print(f"Messages in memory: {len(memory.get_messages())}")
```

```mermaid
flowchart TB
    subgraph Strategies["Memory Strategies"]
        A[Buffer] --> A1["Keep last N messages<br>Simple but may lose context"]
        B[Buffer Window] --> B1["Keep last N conversation turns<br>Maintains dialogue structure"]
        C[Summary] --> C1["Summarize old messages<br>Preserves context, saves tokens"]
        D[Token Buffer] --> D1["Keep messages within token limit<br>Precise cost control"]
    end
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffccbc
```

---

# 📊 PART 2: LANGGRAPH - STATEFUL WORKFLOWS

## 🤔 Why LangGraph?

LangChain chains are **linear** — data flows in one direction. But agents need:
- **Cycles** — Try again if something fails
- **Branching** — Take different paths based on conditions
- **State** — Remember what happened across steps
- **Human-in-Loop** — Pause for human approval

```mermaid
flowchart TB
    subgraph LangChain["LangChain (Linear)"]
        LC1[Input] --> LC2[Step 1] --> LC3[Step 2] --> LC4[Output]
    end
    
    subgraph LangGraph["LangGraph (Graphs)"]
        LG1[Input] --> LG2[Step 1]
        LG2 --> LG3{Decision}
        LG3 -->|Path A| LG4[Step 2A]
        LG3 -->|Path B| LG5[Step 2B]
        LG4 --> LG6{Check}
        LG6 -->|Retry| LG2
        LG6 -->|Done| LG7[Output]
        LG5 --> LG7
    end
    
    style LangChain fill:#ffcdd2
    style LangGraph fill:#c8e6c9
```

---

## 📦 TOPIC 1: LangGraph Fundamentals

### 🔰 Core Concepts

```mermaid
flowchart TB
    subgraph Concepts["LangGraph Core Concepts"]
        A[State] --> A1["Data that flows through graph<br>TypedDict or Pydantic model"]
        B[Nodes] --> B1["Functions that transform state<br>Can call LLM, tools, etc."]
        C[Edges] --> C1["Connections between nodes<br>Can be conditional"]
        D[Graph] --> D1["Collection of nodes + edges<br>Compiled into runnable"]
    end
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#e1bee7
```

### 🔰 Example 1: Your First LangGraph

```python
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END

# Step 1: Define State
class AgentState(TypedDict):
    """State that flows through the graph"""
    input: str
    analysis: str
    result: str

# Step 2: Define Nodes (functions that transform state)
def analyze_input(state: AgentState) -> AgentState:
    """First step: analyze the input"""
    input_text = state["input"]
    analysis = f"Analysis: The input '{input_text}' has {len(input_text)} characters"
    return {"analysis": analysis}

def generate_result(state: AgentState) -> AgentState:
    """Second step: generate result based on analysis"""
    analysis = state["analysis"]
    result = f"Based on {analysis}, here's your result!"
    return {"result": result}

# Step 3: Build Graph
workflow = StateGraph(AgentState)

# Add nodes
workflow.add_node("analyze", analyze_input)
workflow.add_node("generate", generate_result)

# Add edges
workflow.set_entry_point("analyze")  # Start here
workflow.add_edge("analyze", "generate")  # analyze -> generate
workflow.add_edge("generate", END)  # generate -> end

# Step 4: Compile
app = workflow.compile()

# Step 5: Run
result = app.invoke({"input": "Hello, LangGraph!"})
print(result)
# {'input': 'Hello, LangGraph!', 'analysis': 'Analysis: The input...', 'result': 'Based on...'}
```

```mermaid
flowchart LR
    A[START] --> B[analyze_input]
    B --> C[generate_result]
    C --> D[END]
    
    E["State: {input, analysis, result}"]
    
    style B fill:#bbdefb
    style C fill:#c8e6c9
```

### 🔰 Example 2: Conditional Edges (Branching)

```python
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, END

class RouterState(TypedDict):
    query: str
    category: str
    response: str

def classify_query(state: RouterState) -> RouterState:
    """Classify the query type"""
    query = state["query"].lower()
    
    if any(word in query for word in ["code", "program", "function"]):
        category = "coding"
    elif any(word in query for word in ["weather", "temperature"]):
        category = "weather"
    else:
        category = "general"
    
    return {"category": category}

def handle_coding(state: RouterState) -> RouterState:
    return {"response": f"[Coding Expert] Here's help with: {state['query']}"}

def handle_weather(state: RouterState) -> RouterState:
    return {"response": f"[Weather Service] Checking weather for: {state['query']}"}

def handle_general(state: RouterState) -> RouterState:
    return {"response": f"[General Assistant] About: {state['query']}"}

# Router function - decides next node
def route_query(state: RouterState) -> Literal["coding", "weather", "general"]:
    return state["category"]

# Build graph
workflow = StateGraph(RouterState)

# Add nodes
workflow.add_node("classify", classify_query)
workflow.add_node("coding", handle_coding)
workflow.add_node("weather", handle_weather)
workflow.add_node("general", handle_general)

# Set entry and conditional edges
workflow.set_entry_point("classify")
workflow.add_conditional_edges(
    "classify",  # From this node
    route_query,  # Use this function to decide
    {  # Mapping of return values to nodes
        "coding": "coding",
        "weather": "weather",
        "general": "general"
    }
)

# All handlers go to END
workflow.add_edge("coding", END)
workflow.add_edge("weather", END)
workflow.add_edge("general", END)

# Compile and run
app = workflow.compile()

print(app.invoke({"query": "Help me write Python code"}))
print(app.invoke({"query": "What's the weather in Tokyo?"}))
print(app.invoke({"query": "Tell me about history"}))
```

```mermaid
flowchart TB
    A[START] --> B[classify_query]
    B --> C{route_query}
    C -->|coding| D[handle_coding]
    C -->|weather| E[handle_weather]
    C -->|general| F[handle_general]
    D --> G[END]
    E --> G
    F --> G
    
    style C fill:#fff9c4
```

### 🔰 Example 3: Cycles and Loops (ReAct Agent)

```python
from typing import TypedDict, Annotated, Sequence
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
import operator

class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    iteration: int

def should_continue(state: AgentState) -> str:
    """Decide whether to continue or end"""
    messages = state["messages"]
    last_message = messages[-1]
    
    # Check if we should use a tool (simplified)
    if hasattr(last_message, 'tool_calls') and last_message.tool_calls:
        return "tools"
    
    # Check iteration limit
    if state["iteration"] >= 5:
        return "end"
    
    return "end"

def call_model(state: AgentState) -> AgentState:
    """Call the LLM"""
    # In real implementation, call actual LLM with tools
    messages = state["messages"]
    
    # Simulate LLM response
    response = AIMessage(content=f"Processed: {messages[-1].content}")
    
    return {
        "messages": [response],
        "iteration": state["iteration"] + 1
    }

def execute_tools(state: AgentState) -> AgentState:
    """Execute any tool calls"""
    # In real implementation, execute actual tools
    tool_results = [AIMessage(content="Tool executed successfully")]
    
    return {"messages": tool_results}

# Build ReAct-style graph
workflow = StateGraph(AgentState)

workflow.add_node("agent", call_model)
workflow.add_node("tools", execute_tools)

workflow.set_entry_point("agent")

workflow.add_conditional_edges(
    "agent",
    should_continue,
    {
        "tools": "tools",
        "end": END
    }
)

# Loop back from tools to agent
workflow.add_edge("tools", "agent")

app = workflow.compile()

# Test
result = app.invoke({
    "messages": [HumanMessage(content="Search for AI news")],
    "iteration": 0
})
```

```mermaid
flowchart TB
    A[START] --> B[agent]
    B --> C{should_continue}
    C -->|tools| D[execute_tools]
    D --> B
    C -->|end| E[END]
    
    style D fill:#c8e6c9
    style C fill:#fff9c4
```

---

## 🔧 TOPIC 2: Building a Complete ReAct Agent

### 🔰 Full Implementation

```python
from typing import TypedDict, Annotated, Sequence, List
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage, ToolMessage
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode

# Define tools
@tool
def search(query: str) -> str:
    """Search the web for information."""
    return f"Search results for '{query}': Latest news about {query}..."

@tool
def calculator(expression: str) -> str:
    """Calculate a mathematical expression."""
    try:
        return str(eval(expression))
    except:
        return "Error in calculation"

tools = [search, calculator]

# State
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]

# Model with tools
model = ChatOpenAI(model="gpt-4-turbo").bind_tools(tools)

# Nodes
def call_model(state: AgentState):
    """Call the LLM with current messages"""
    messages = state["messages"]
    response = model.invoke(messages)
    return {"messages": [response]}

def should_continue(state: AgentState):
    """Check if we should continue to tools or end"""
    last_message = state["messages"][-1]
    
    if last_message.tool_calls:
        return "tools"
    return "end"

# Build graph
workflow = StateGraph(AgentState)

# Add nodes
workflow.add_node("agent", call_model)
workflow.add_node("tools", ToolNode(tools))  # Prebuilt tool executor

# Set flow
workflow.set_entry_point("agent")

workflow.add_conditional_edges(
    "agent",
    should_continue,
    {"tools": "tools", "end": END}
)

workflow.add_edge("tools", "agent")

# Compile
agent = workflow.compile()

# Use
def chat(message: str):
    """Chat with the agent"""
    result = agent.invoke({
        "messages": [HumanMessage(content=message)]
    })
    return result["messages"][-1].content

# Test
print(chat("What is 25 * 4?"))
print(chat("Search for latest AI news"))
print(chat("Calculate 100/5 and then search for Python tutorials"))
```

```mermaid
flowchart TB
    subgraph ReActAgent["ReAct Agent"]
        A[User Message] --> B[Agent Node]
        B --> C{Has Tool Calls?}
        C -->|Yes| D[Tool Node]
        D --> B
        C -->|No| E[Return Response]
    end
    
    subgraph Tools["Available Tools"]
        F[🔍 search]
        G[🧮 calculator]
    end
    
    D --> Tools
    
    style ReActAgent fill:#e3f2fd
    style Tools fill:#c8e6c9
```

---

## 👥 TOPIC 3: Multi-Agent Systems

### 🤔 When to Use Multi-Agent

- **Specialized roles** — Each agent handles specific tasks
- **Collaboration** — Agents work together on complex problems
- **Scalability** — Add more agents as needed

```mermaid
flowchart TB
    subgraph MultiAgent["Multi-Agent System"]
        A[Supervisor] --> B[Researcher]
        A --> C[Writer]
        A --> D[Reviewer]
        B --> A
        C --> A
        D --> A
    end
    
    E[User Request] --> A
    A --> F[Final Output]
    
    style A fill:#e1bee7
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#ffccbc
```

### 🔰 Example: Supervisor-Worker Pattern

```python
from typing import TypedDict, Literal, Annotated, Sequence
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages

# State
class MultiAgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]
    next_agent: str
    task_complete: bool

# Agents (simplified - use actual LLM in production)
def supervisor_agent(state: MultiAgentState):
    """Supervisor decides which worker to call"""
    messages = state["messages"]
    last_message = messages[-1].content.lower()
    
    # Decide next agent
    if "research" in last_message or "find" in last_message:
        next_agent = "researcher"
    elif "write" in last_message or "create" in last_message:
        next_agent = "writer"
    elif "review" in last_message or "check" in last_message:
        next_agent = "reviewer"
    else:
        # Task seems complete
        return {
            "messages": [AIMessage(content="Task completed! Here's the summary...")],
            "task_complete": True
        }
    
    return {
        "messages": [AIMessage(content=f"Delegating to {next_agent}...")],
        "next_agent": next_agent
    }

def researcher_agent(state: MultiAgentState):
    """Research agent - gathers information"""
    return {
        "messages": [AIMessage(content="[Researcher] I found relevant information: ...")],
        "next_agent": "supervisor"
    }

def writer_agent(state: MultiAgentState):
    """Writer agent - creates content"""
    return {
        "messages": [AIMessage(content="[Writer] I've written the content: ...")],
        "next_agent": "supervisor"
    }

def reviewer_agent(state: MultiAgentState):
    """Reviewer agent - checks quality"""
    return {
        "messages": [AIMessage(content="[Reviewer] Quality check passed: ...")],
        "next_agent": "supervisor"
    }

def route_to_agent(state: MultiAgentState) -> Literal["supervisor", "researcher", "writer", "reviewer", "end"]:
    """Route to next agent"""
    if state.get("task_complete"):
        return "end"
    return state.get("next_agent", "supervisor")

# Build multi-agent graph
workflow = StateGraph(MultiAgentState)

# Add agent nodes
workflow.add_node("supervisor", supervisor_agent)
workflow.add_node("researcher", researcher_agent)
workflow.add_node("writer", writer_agent)
workflow.add_node("reviewer", reviewer_agent)

# Entry point
workflow.set_entry_point("supervisor")

# Conditional routing from supervisor
workflow.add_conditional_edges(
    "supervisor",
    route_to_agent,
    {
        "researcher": "researcher",
        "writer": "writer",
        "reviewer": "reviewer",
        "end": END
    }
)

# Workers return to supervisor
workflow.add_edge("researcher", "supervisor")
workflow.add_edge("writer", "supervisor")
workflow.add_edge("reviewer", "supervisor")

# Compile
multi_agent = workflow.compile()

# Test
result = multi_agent.invoke({
    "messages": [HumanMessage(content="Research AI trends, write a summary, and review it")],
    "next_agent": "supervisor",
    "task_complete": False
})

for msg in result["messages"]:
    print(f"{msg.content}\n")
```

```mermaid
sequenceDiagram
    participant User
    participant Supervisor
    participant Researcher
    participant Writer
    participant Reviewer
    
    User->>Supervisor: Research AI trends, write & review
    Supervisor->>Researcher: Delegate research
    Researcher-->>Supervisor: Research done
    Supervisor->>Writer: Delegate writing
    Writer-->>Supervisor: Writing done
    Supervisor->>Reviewer: Delegate review
    Reviewer-->>Supervisor: Review done
    Supervisor-->>User: Task completed!
```

---

## ⏸️ TOPIC 4: Human-in-the-Loop

### 🔰 Example: Approval Workflow

```python
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, END
from langgraph.checkpoint.memory import MemorySaver

class ApprovalState(TypedDict):
    task: str
    plan: str
    approved: bool
    result: str

def create_plan(state: ApprovalState):
    """Create a plan for the task"""
    task = state["task"]
    plan = f"Plan for '{task}':\n1. Step one\n2. Step two\n3. Step three"
    return {"plan": plan}

def check_approval(state: ApprovalState) -> Literal["execute", "revise"]:
    """Check if plan is approved"""
    if state.get("approved"):
        return "execute"
    return "revise"

def execute_plan(state: ApprovalState):
    """Execute the approved plan"""
    return {"result": f"Executed successfully based on plan: {state['plan'][:50]}..."}

def revise_plan(state: ApprovalState):
    """Revise the plan based on feedback"""
    return {"plan": f"REVISED: {state['plan']}"}

# Build graph
workflow = StateGraph(ApprovalState)

workflow.add_node("create_plan", create_plan)
workflow.add_node("execute", execute_plan)
workflow.add_node("revise", revise_plan)

workflow.set_entry_point("create_plan")

# Add interrupt before execution for human approval
workflow.add_conditional_edges(
    "create_plan",
    check_approval,
    {"execute": "execute", "revise": "revise"}
)

workflow.add_edge("revise", "create_plan")  # After revision, create new plan
workflow.add_edge("execute", END)

# Compile with checkpointer for state persistence
memory = MemorySaver()
app = workflow.compile(checkpointer=memory, interrupt_before=["execute"])

# Usage with interrupts
config = {"configurable": {"thread_id": "workflow-1"}}

# Start workflow
result = app.invoke(
    {"task": "Deploy new feature", "approved": False},
    config=config
)
print(f"Plan created: {result['plan']}")
print("Waiting for approval...")

# Human reviews and approves
# In real app, this would be a UI interaction
result = app.invoke(
    {"approved": True},  # Human approves
    config=config
)
print(f"Result: {result.get('result')}")
```

```mermaid
flowchart TB
    A[Start] --> B[create_plan]
    B --> C{Human Approval}
    C -->|Approved| D[execute]
    C -->|Rejected| E[revise]
    E --> B
    D --> F[End]
    
    style C fill:#fff9c4
    note["⏸️ Workflow pauses here<br>for human input"]
    C --- note
```

---

# 🔍 PART 3: LANGSMITH - OBSERVABILITY

## 🤔 Why LangSmith?

In production, agents are unpredictable. LangSmith provides:
- **Tracing** — See every step of agent execution
- **Debugging** — Find where things went wrong
- **Evaluations** — Test agent performance systematically
- **Monitoring** — Track costs, latency, errors

```mermaid
flowchart TB
    subgraph Application["Your Agent"]
        A[User Request] --> B[Agent Processing]
        B --> C[Tool Calls]
        C --> D[Response]
    end
    
    subgraph LangSmith["LangSmith"]
        E[Trace Collection]
        F[Cost Tracking]
        G[Latency Metrics]
        H[Error Detection]
        I[Evaluations]
    end
    
    Application --> LangSmith
    
    style LangSmith fill:#fff9c4
```

---

## 📦 TOPIC 1: Setting Up Tracing

### 🔰 Example: Enable LangSmith Tracing

```python
import os
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# Set up LangSmith (get API key from smith.langchain.com)
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-langsmith-api-key"
os.environ["LANGCHAIN_PROJECT"] = "my-agent-project"  # Project name in LangSmith

# Now all LangChain operations are automatically traced!
model = ChatOpenAI()
prompt = ChatPromptTemplate.from_template("Tell me about {topic}")

chain = prompt | model

# This invocation is traced
result = chain.invoke({"topic": "AI agents"})

# You can add custom metadata
from langchain_core.runnables import RunnableConfig

result = chain.invoke(
    {"topic": "LangSmith"},
    config=RunnableConfig(
        tags=["production", "user-query"],
        metadata={
            "user_id": "user-123",
            "session_id": "session-456"
        }
    )
)
```

```mermaid
flowchart TB
    subgraph YourCode["Your Code"]
        A[chain.invoke]
    end
    
    subgraph LangSmith["LangSmith Dashboard"]
        B[Trace View]
        C[Input: topic='AI agents']
        D[Prompt Formatted]
        E[LLM Call]
        F[Output: response]
        G[Latency: 1.2s]
        H[Tokens: 150]
        I[Cost: $0.003]
    end
    
    YourCode --> LangSmith
    
    style LangSmith fill:#e3f2fd
```

### 🔰 Example: Custom Tracing with Decorators

```python
from langsmith import traceable
from langchain_openai import ChatOpenAI

model = ChatOpenAI()

@traceable(name="research_agent")
def research_topic(topic: str) -> dict:
    """Research a topic - traced as single unit"""
    
    # Sub-operations are nested in trace
    plan = create_plan(topic)
    results = execute_research(plan)
    summary = synthesize(results)
    
    return {
        "topic": topic,
        "plan": plan,
        "results": results,
        "summary": summary
    }

@traceable(name="create_plan")
def create_plan(topic: str) -> str:
    response = model.invoke(f"Create a research plan for: {topic}")
    return response.content

@traceable(name="execute_research")
def execute_research(plan: str) -> list:
    # Simulated research
    return ["finding 1", "finding 2", "finding 3"]

@traceable(name="synthesize")
def synthesize(results: list) -> str:
    response = model.invoke(f"Synthesize these findings: {results}")
    return response.content

# Run - creates nested trace
result = research_topic("AI agent architectures")
```

```mermaid
flowchart TB
    subgraph Trace["Trace: research_agent"]
        A[research_topic] --> B[create_plan]
        A --> C[execute_research]
        A --> D[synthesize]
        
        B --> B1[LLM Call]
        D --> D1[LLM Call]
    end
    
    style Trace fill:#e3f2fd
```

---

## 📊 TOPIC 2: Evaluations (Evals)

### 🤔 Why Evaluations Matter

Before deploying, you need to know:
- Does the agent answer correctly?
- Is it consistent?
- Does a change improve or degrade quality?

```mermaid
flowchart LR
    A[Dataset] --> B[Run Agent]
    B --> C[Collect Outputs]
    C --> D[Evaluate]
    D --> E[Scores & Metrics]
    
    style E fill:#c8e6c9
```

### 🔰 Example: Creating and Running Evaluations

```python
from langsmith import Client
from langsmith.evaluation import evaluate, LangChainStringEvaluator
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

client = Client()

# Step 1: Create a dataset
dataset_name = "qa-test-dataset"

# Create dataset if it doesn't exist
try:
    dataset = client.create_dataset(dataset_name)
except:
    dataset = client.read_dataset(dataset_name=dataset_name)

# Add examples
examples = [
    {
        "input": {"question": "What is the capital of France?"},
        "output": {"answer": "Paris"}
    },
    {
        "input": {"question": "What is 2 + 2?"},
        "output": {"answer": "4"}
    },
    {
        "input": {"question": "Who wrote Romeo and Juliet?"},
        "output": {"answer": "William Shakespeare"}
    }
]

for example in examples:
    client.create_example(
        inputs=example["input"],
        outputs=example["output"],
        dataset_id=dataset.id
    )

# Step 2: Define the system to evaluate
model = ChatOpenAI()
prompt = ChatPromptTemplate.from_template("Answer this question: {question}")
chain = prompt | model

def predict(inputs: dict) -> dict:
    """Function that takes dataset inputs and returns prediction"""
    result = chain.invoke(inputs)
    return {"answer": result.content}

# Step 3: Run evaluation
results = evaluate(
    predict,
    data=dataset_name,
    evaluators=[
        LangChainStringEvaluator("correctness"),  # Is the answer correct?
        LangChainStringEvaluator("helpfulness"),  # Is it helpful?
    ],
    experiment_prefix="qa-test-v1"
)

print(f"Results: {results}")
```

```mermaid
flowchart TB
    subgraph Dataset["Dataset"]
        A1["Q: Capital of France?<br>A: Paris"]
        A2["Q: 2 + 2?<br>A: 4"]
        A3["Q: Romeo & Juliet author?<br>A: Shakespeare"]
    end
    
    subgraph Evaluation["Evaluation Run"]
        B[Run chain on each input]
        C[Compare to expected output]
        D[Score with evaluators]
    end
    
    subgraph Results["Results"]
        E["Correctness: 95%"]
        F["Helpfulness: 88%"]
    end
    
    Dataset --> Evaluation --> Results
    
    style Results fill:#c8e6c9
```

### 🔰 Example: Custom Evaluator

```python
from langsmith.evaluation import RunEvaluator
from langsmith.schemas import Example, Run

class ToolUsageEvaluator(RunEvaluator):
    """Custom evaluator for checking tool usage"""
    
    def evaluate_run(self, run: Run, example: Example) -> dict:
        # Check if the run used the expected tools
        expected_tools = example.outputs.get("expected_tools", [])
        
        # Get tools actually used from trace
        used_tools = []
        for child_run in run.child_runs or []:
            if child_run.run_type == "tool":
                used_tools.append(child_run.name)
        
        # Calculate score
        if not expected_tools:
            score = 1.0
        else:
            correct = len(set(expected_tools) & set(used_tools))
            score = correct / len(expected_tools)
        
        return {
            "key": "tool_usage",
            "score": score,
            "comment": f"Used tools: {used_tools}, Expected: {expected_tools}"
        }

# Use in evaluation
results = evaluate(
    predict,
    data=dataset_name,
    evaluators=[ToolUsageEvaluator()],
    experiment_prefix="tool-usage-test"
)
```

---

## 📈 TOPIC 3: Monitoring in Production

### 🔰 Key Metrics to Track

```mermaid
mindmap
  root((Production Metrics))
    Performance
      Latency p50 p99
      Throughput
      Error Rate
    Cost
      Tokens per request
      Cost per request
      Monthly spend
    Quality
      User feedback
      Eval scores
      Hallucination rate
    Usage
      Requests per day
      Active users
      Popular queries
```

### 🔰 Example: Production Monitoring Setup

```python
import os
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableConfig
from langsmith import Client
from datetime import datetime

# Configure for production
os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_PROJECT"] = "production-agent"

client = Client()

class MonitoredAgent:
    """Agent with built-in monitoring"""
    
    def __init__(self):
        self.model = ChatOpenAI(model="gpt-4-turbo")
        self.prompt = ChatPromptTemplate.from_messages([
            ("system", "You are a helpful assistant."),
            ("human", "{input}")
        ])
        self.chain = self.prompt | self.model
    
    def invoke(self, user_input: str, user_id: str = None, session_id: str = None):
        """Invoke with full monitoring"""
        
        config = RunnableConfig(
            tags=["production"],
            metadata={
                "user_id": user_id,
                "session_id": session_id,
                "timestamp": datetime.now().isoformat(),
                "environment": "production"
            }
        )
        
        try:
            result = self.chain.invoke(
                {"input": user_input},
                config=config
            )
            
            # Log success
            return {
                "success": True,
                "response": result.content
            }
            
        except Exception as e:
            # Log error
            return {
                "success": False,
                "error": str(e)
            }
    
    def get_metrics(self, days: int = 7):
        """Get recent metrics from LangSmith"""
        runs = client.list_runs(
            project_name="production-agent",
            filter=f"gte(start_time, datetime({datetime.now().isoformat()}))"
        )
        
        metrics = {
            "total_runs": 0,
            "errors": 0,
            "avg_latency": 0,
            "total_tokens": 0
        }
        
        latencies = []
        for run in runs:
            metrics["total_runs"] += 1
            if run.error:
                metrics["errors"] += 1
            if run.end_time and run.start_time:
                latency = (run.end_time - run.start_time).total_seconds()
                latencies.append(latency)
            if run.total_tokens:
                metrics["total_tokens"] += run.total_tokens
        
        if latencies:
            metrics["avg_latency"] = sum(latencies) / len(latencies)
        
        return metrics

# Usage
agent = MonitoredAgent()
result = agent.invoke("What is AI?", user_id="user-123", session_id="sess-456")
print(result)
```

---

## 🎯 LangChain Ecosystem Summary

```mermaid
mindmap
  root((LangChain Ecosystem))
    LangChain
      Models
        OpenAI
        Anthropic
        Local
      Prompts
        Templates
        Few-shot
        Dynamic
      Chains LCEL
        Pipe operator
        Parallel
        Branching
      Tools
        Built-in
        Custom
        Tool calling
      Memory
        Buffer
        Summary
        Persistence
    LangGraph
      State
        TypedDict
        Pydantic
      Nodes
        Functions
        LLM calls
      Edges
        Normal
        Conditional
      Patterns
        ReAct
        Multi-agent
        Human-in-loop
    LangSmith
      Tracing
        Automatic
        Custom
      Debugging
        Step-by-step
        Replay
      Evaluations
        Datasets
        Evaluators
        Experiments
      Monitoring
        Metrics
        Alerts
```

### ✅ Key Takeaways

| Component | When to Use | Key Feature |
|-----------|-------------|-------------|
| **LangChain** | Always - foundation | LCEL pipe syntax |
| **LangGraph** | Complex workflows, agents | Cycles and state |
| **LangSmith** | Production, debugging | Full observability |

---

> **Next Section**: Retrieval-Augmented Generation (RAG) - Grounding Agents with Data

---

# 📍 SECTION 6: RETRIEVAL-AUGMENTED GENERATION (RAG)

## 🤔 What is RAG and Why Does It Matter?

LLMs have a knowledge cutoff and can hallucinate. RAG solves this by:
- **Grounding** responses in your actual data
- **Providing** up-to-date information
- **Reducing** hallucinations with source citations
- **Enabling** domain-specific knowledge

```mermaid
flowchart TB
    subgraph Without["Without RAG ❌"]
        A1[User: What's in our Q3 report?]
        B1[LLM: I don't have access to your reports...]
    end
    
    subgraph With["With RAG ✅"]
        A2[User: What's in our Q3 report?]
        B2[Retrieve relevant chunks from Q3 report]
        C2[LLM + Context: Based on your Q3 report, revenue was...]
    end
    
    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

---

## 📊 The Complete RAG Pipeline

```mermaid
flowchart TB
    subgraph Ingestion["📥 INGESTION PIPELINE (Offline)"]
        direction TB
        A[Documents] --> B[Load]
        B --> C[Split into Chunks]
        C --> D[Generate Embeddings]
        D --> E[(Vector Database)]
    end
    
    subgraph Retrieval["🔍 RETRIEVAL PIPELINE (Online)"]
        direction TB
        F[User Query] --> G[Generate Query Embedding]
        G --> H[Similarity Search]
        E --> H
        H --> I[Retrieved Chunks]
    end
    
    subgraph Generation["✨ GENERATION PIPELINE"]
        direction TB
        I --> J[Construct Prompt with Context]
        J --> K[LLM Generates Response]
        K --> L[Response with Citations]
    end
    
    style Ingestion fill:#e3f2fd
    style Retrieval fill:#fff9c4
    style Generation fill:#c8e6c9
```

---

## 📄 TOPIC 1: Document Loading

### 🤔 Document Loaders Overview

LangChain provides 100+ loaders for different file types and sources.

```mermaid
flowchart TB
    subgraph Sources["Document Sources"]
        A[📄 Files]
        B[🌐 Web]
        C[🗃️ Databases]
        D[☁️ Cloud Storage]
    end
    
    subgraph FileTypes["File Types"]
        E[PDF]
        F[Word/DOCX]
        G[HTML]
        H[Markdown]
        I[CSV/Excel]
        J[JSON]
        K[Text]
    end
    
    A --> FileTypes
    
    style Sources fill:#e3f2fd
    style FileTypes fill:#c8e6c9
```

### 🔰 Example 1: Loading Different Document Types

```python
from langchain_community.document_loaders import (
    TextLoader,
    PyPDFLoader,
    UnstructuredWordDocumentLoader,
    CSVLoader,
    JSONLoader,
    WebBaseLoader,
    GitHubIssuesLoader,
    NotionDBLoader
)

# Plain text
text_loader = TextLoader("document.txt", encoding="utf-8")
text_docs = text_loader.load()
print(f"Loaded {len(text_docs)} text documents")

# PDF (page by page)
pdf_loader = PyPDFLoader("report.pdf")
pdf_docs = pdf_loader.load()
print(f"Loaded {len(pdf_docs)} PDF pages")

# PDF with better extraction
from langchain_community.document_loaders import PyMuPDFLoader
pdf_loader = PyMuPDFLoader("report.pdf")
pdf_docs = pdf_loader.load()

# Word documents
word_loader = UnstructuredWordDocumentLoader("document.docx")
word_docs = word_loader.load()

# CSV (each row = one document)
csv_loader = CSVLoader(
    file_path="data.csv",
    csv_args={"delimiter": ","},
    source_column="id"  # Column to use as source metadata
)
csv_docs = csv_loader.load()

# JSON with jq-style extraction
json_loader = JSONLoader(
    file_path="data.json",
    jq_schema=".data[].content",  # Extract specific fields
    text_content=False
)
json_docs = json_loader.load()

# Web pages
web_loader = WebBaseLoader(
    web_paths=["https://example.com/page1", "https://example.com/page2"],
    bs_kwargs={"parse_only": ["article", "main"]}  # BeautifulSoup filters
)
web_docs = web_loader.load()

# GitHub Issues
github_loader = GitHubIssuesLoader(
    repo="langchain-ai/langchain",
    access_token="ghp_...",
    include_prs=False
)
issues = github_loader.load()
```

```mermaid
flowchart LR
    subgraph Loaders["Document Loaders"]
        A[PyPDFLoader] --> D[Document Objects]
        B[TextLoader] --> D
        C[WebBaseLoader] --> D
    end
    
    subgraph Document["Document Structure"]
        E["page_content: str"]
        F["metadata: dict"]
    end
    
    D --> Document
    
    style Document fill:#c8e6c9
```

### 🔰 Example 2: Document Structure and Metadata

```python
from langchain_core.documents import Document

# Document structure
doc = Document(
    page_content="This is the actual text content of the document...",
    metadata={
        "source": "report.pdf",
        "page": 1,
        "author": "John Doe",
        "created_date": "2024-01-15",
        "category": "financial"
    }
)

print(f"Content: {doc.page_content[:100]}...")
print(f"Metadata: {doc.metadata}")

# Adding metadata to loaded documents
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("quarterly_report.pdf")
docs = loader.load()

# Enrich metadata
for doc in docs:
    doc.metadata["document_type"] = "quarterly_report"
    doc.metadata["company"] = "Acme Corp"
    doc.metadata["quarter"] = "Q3 2024"

# Directory loader for multiple files
from langchain_community.document_loaders import DirectoryLoader

loader = DirectoryLoader(
    path="./documents/",
    glob="**/*.pdf",  # All PDFs recursively
    loader_cls=PyPDFLoader,
    show_progress=True,
    use_multithreading=True
)
all_docs = loader.load()
print(f"Loaded {len(all_docs)} documents from directory")
```

```mermaid
classDiagram
    class Document {
        +str page_content
        +dict metadata
    }
    
    class Metadata {
        +str source
        +int page
        +str author
        +str created_date
        +str category
    }
    
    Document --> Metadata
```

---

## ✂️ TOPIC 2: Text Splitting (Chunking)

### 🤔 Why Chunking Matters

LLMs have context limits. We need to:
- Split documents into smaller, meaningful chunks
- Preserve semantic meaning within chunks
- Maintain overlap for context continuity

```mermaid
flowchart TB
    subgraph Problem["The Problem"]
        A["📄 Large Document<br>10,000 tokens"]
        B["🤖 LLM Context Limit<br>4,000 tokens"]
        A -->|Won't fit!| B
    end
    
    subgraph Solution["The Solution"]
        C["📄 Large Document"]
        D["✂️ Split into Chunks"]
        E["📝 Chunk 1 (500 tokens)"]
        F["📝 Chunk 2 (500 tokens)"]
        G["📝 Chunk N (500 tokens)"]
        C --> D
        D --> E
        D --> F
        D --> G
    end
    
    style Problem fill:#ffcdd2
    style Solution fill:#c8e6c9
```

### 🔰 Chunking Strategies Comparison

```mermaid
flowchart TB
    subgraph Strategies["Chunking Strategies"]
        A[Character Splitter] --> A1["Split by character count<br>Simple but ignores structure"]
        B[Recursive Character] --> B1["Try multiple separators<br>Respects paragraphs"]
        C[Token Splitter] --> C1["Split by token count<br>Precise for LLM limits"]
        D[Semantic Splitter] --> D1["Split by meaning<br>Best quality, slower"]
        E[Code Splitter] --> E1["Split by syntax<br>For source code"]
    end
    
    style B fill:#c8e6c9
    style D fill:#c8e6c9
```

### 🔰 Example 1: Basic Text Splitters

```python
from langchain_text_splitters import (
    CharacterTextSplitter,
    RecursiveCharacterTextSplitter,
    TokenTextSplitter
)

sample_text = """
# Introduction to AI Agents

Artificial Intelligence agents are autonomous systems that can perceive their environment,
make decisions, and take actions to achieve specific goals. They represent a significant
advancement in AI technology.

## Key Components

1. Perception Module: Processes inputs from the environment
2. Reasoning Engine: Makes decisions based on available information
3. Action Module: Executes chosen actions
4. Memory System: Stores and retrieves relevant information

## Applications

AI agents are being used in various domains:
- Customer service automation
- Research assistance
- Code generation and review
- Data analysis and reporting
"""

# Character splitter (simple but often breaks mid-sentence)
char_splitter = CharacterTextSplitter(
    separator="\n",
    chunk_size=200,
    chunk_overlap=20
)
char_chunks = char_splitter.split_text(sample_text)

# Recursive character splitter (RECOMMENDED for most cases)
recursive_splitter = RecursiveCharacterTextSplitter(
    chunk_size=200,           # Max chunk size in characters
    chunk_overlap=50,         # Overlap between chunks
    length_function=len,
    separators=["\n\n", "\n", ".", " "]  # Try each separator in order
)
recursive_chunks = recursive_splitter.split_text(sample_text)

# Token-based splitter (precise for LLM token limits)
token_splitter = TokenTextSplitter(
    encoding_name="cl100k_base",  # GPT-4 encoding
    chunk_size=100,                # Tokens per chunk
    chunk_overlap=20
)
token_chunks = token_splitter.split_text(sample_text)

# Print results
print("Recursive Chunks:")
for i, chunk in enumerate(recursive_chunks):
    print(f"\n--- Chunk {i+1} ({len(chunk)} chars) ---")
    print(chunk[:100] + "..." if len(chunk) > 100 else chunk)
```

```mermaid
flowchart TB
    subgraph Text["Original Text"]
        A["Paragraph 1...<br>Paragraph 2...<br>Paragraph 3..."]
    end
    
    subgraph Recursive["RecursiveCharacterTextSplitter"]
        B["Try split by \\n\\n"]
        C["If too big, try \\n"]
        D["If still big, try ."]
        E["Last resort: space"]
    end
    
    subgraph Chunks["Output Chunks"]
        F["Chunk 1 + overlap"]
        G["Chunk 2 + overlap"]
        H["Chunk 3 + overlap"]
    end
    
    Text --> Recursive --> Chunks
    
    style Recursive fill:#fff9c4
```

### 🔰 Example 2: Semantic Chunking

```python
from langchain_experimental.text_splitter import SemanticChunker
from langchain_openai import OpenAIEmbeddings

# Semantic chunker - groups by meaning
embeddings = OpenAIEmbeddings()

semantic_splitter = SemanticChunker(
    embeddings=embeddings,
    breakpoint_threshold_type="percentile",  # or "standard_deviation", "interquartile"
    breakpoint_threshold_amount=95  # Higher = fewer splits
)

semantic_chunks = semantic_splitter.split_text(sample_text)

# This groups semantically related sentences together!
for i, chunk in enumerate(semantic_chunks):
    print(f"\n--- Semantic Chunk {i+1} ---")
    print(chunk)
```

```mermaid
flowchart TB
    subgraph Semantic["Semantic Chunking"]
        A[Sentence 1] --> B[Embedding 1]
        C[Sentence 2] --> D[Embedding 2]
        E[Sentence 3] --> F[Embedding 3]
        
        B --> G{Similar?}
        D --> G
        G -->|Yes| H[Same Chunk]
        G -->|No| I[New Chunk]
        
        F --> J{Similar to above?}
        J -->|Yes| H
        J -->|No| I
    end
    
    style Semantic fill:#e3f2fd
```

### 🔰 Example 3: Code Splitting

```python
from langchain_text_splitters import (
    Language,
    RecursiveCharacterTextSplitter
)

python_code = '''
import asyncio
from typing import List

class DataProcessor:
    """Processes data asynchronously."""
    
    def __init__(self, config: dict):
        self.config = config
        self.results = []
    
    async def process(self, data: List[str]) -> List[str]:
        """Process a list of data items."""
        tasks = [self._process_item(item) for item in data]
        self.results = await asyncio.gather(*tasks)
        return self.results
    
    async def _process_item(self, item: str) -> str:
        """Process a single item."""
        await asyncio.sleep(0.1)
        return item.upper()

def main():
    processor = DataProcessor({"mode": "fast"})
    result = asyncio.run(processor.process(["a", "b", "c"]))
    print(result)

if __name__ == "__main__":
    main()
'''

# Code-aware splitter
python_splitter = RecursiveCharacterTextSplitter.from_language(
    language=Language.PYTHON,
    chunk_size=200,
    chunk_overlap=50
)

code_chunks = python_splitter.split_text(python_code)

# Keeps functions and classes intact when possible
for i, chunk in enumerate(code_chunks):
    print(f"\n--- Code Chunk {i+1} ---")
    print(chunk)

# Supported languages
print("\nSupported languages:")
print([lang.value for lang in Language])
# ['cpp', 'go', 'java', 'kotlin', 'js', 'ts', 'php', 'proto', 'python', 'rst', 'ruby', 'rust', 'scala', 'swift', 'markdown', 'latex', 'html', 'sol', 'csharp']
```

```mermaid
flowchart TB
    subgraph CodeSplitter["Code-Aware Splitting"]
        A[Python Code] --> B{Language.PYTHON}
        B --> C["Separators:<br>class, def, \\n\\n, \\n"]
        C --> D["Chunk 1: Class definition"]
        C --> E["Chunk 2: Methods"]
        C --> F["Chunk 3: main()"]
    end
    
    style CodeSplitter fill:#c8e6c9
```

### 🔰 Example 4: Choosing Chunk Size

```python
# Rule of thumb for chunk sizes

"""
CHUNK SIZE GUIDELINES:

Small chunks (100-200 tokens):
✅ More precise retrieval
✅ Better for specific Q&A
❌ May lose context
❌ More chunks to process

Large chunks (500-1000 tokens):
✅ More context preserved
✅ Better for summarization
❌ May include irrelevant info
❌ Fewer chunks fit in context

RECOMMENDED STARTING POINTS:
- Q&A systems: 200-500 tokens
- Summarization: 500-1000 tokens
- Code: 300-600 tokens
- Conversations: 500-1000 tokens

OVERLAP GUIDELINES:
- Usually 10-20% of chunk size
- Higher for conversational context
- Lower for structured documents
"""

# Production chunking setup
from langchain_text_splitters import RecursiveCharacterTextSplitter
import tiktoken

# Token-aware chunking
def create_production_splitter(
    target_chunk_tokens: int = 400,
    overlap_tokens: int = 50,
    model: str = "gpt-4"
) -> RecursiveCharacterTextSplitter:
    """Create a production-ready splitter with token limits."""
    
    # Get tokenizer for accurate counting
    encoding = tiktoken.encoding_for_model(model)
    
    def token_length(text: str) -> int:
        return len(encoding.encode(text))
    
    # Approximate chars per token (varies by content)
    chars_per_token = 4  # Conservative estimate
    
    return RecursiveCharacterTextSplitter(
        chunk_size=target_chunk_tokens * chars_per_token,
        chunk_overlap=overlap_tokens * chars_per_token,
        length_function=token_length,  # Use actual token count
        separators=["\n\n", "\n", ". ", " ", ""]
    )

splitter = create_production_splitter(target_chunk_tokens=400)
```

```mermaid
quadrantChart
    title Chunk Size Trade-offs
    x-axis Small Chunks --> Large Chunks
    y-axis Less Context --> More Context
    quadrant-1 Risk: Irrelevant info
    quadrant-2 Optimal for summarization
    quadrant-3 Optimal for precise Q&A
    quadrant-4 Risk: Lost context
    "Q&A (200-500)": [0.35, 0.4]
    "Summarization (500-1000)": [0.7, 0.7]
    "Code (300-600)": [0.45, 0.5]
```

---

## 🔢 TOPIC 3: Embeddings

### 🤔 What are Embeddings?

Embeddings convert text into numerical vectors that capture semantic meaning. Similar texts have similar vectors.

```mermaid
flowchart LR
    subgraph Text["Text"]
        A["'AI agents are cool'"]
        B["'Autonomous AI systems'"]
        C["'I like pizza'"]
    end
    
    subgraph Vectors["Embedding Vectors"]
        D["[0.2, 0.8, 0.3, ...]"]
        E["[0.25, 0.75, 0.28, ...]"]
        F["[0.9, 0.1, 0.7, ...]"]
    end
    
    subgraph Similarity["Similarity"]
        G["A ≈ B (similar meaning)"]
        H["A ≠ C (different meaning)"]
    end
    
    A --> D --> G
    B --> E --> G
    C --> F --> H
    
    style D fill:#c8e6c9
    style E fill:#c8e6c9
    style F fill:#ffcdd2
```

### 🔰 Example 1: Using Embedding Models

```python
from langchain_openai import OpenAIEmbeddings
from langchain_community.embeddings import HuggingFaceEmbeddings
import numpy as np

# OpenAI Embeddings (cloud, high quality)
openai_embeddings = OpenAIEmbeddings(
    model="text-embedding-3-large",  # or "text-embedding-3-small"
    dimensions=1536  # Can reduce dimensions for efficiency
)

# Embed single text
text = "AI agents can autonomously complete tasks"
embedding = openai_embeddings.embed_query(text)
print(f"Embedding dimension: {len(embedding)}")
print(f"First 5 values: {embedding[:5]}")

# Embed multiple texts (batch)
texts = [
    "Machine learning models learn from data",
    "AI agents can complete tasks autonomously",
    "I enjoy eating pizza on weekends"
]
embeddings = openai_embeddings.embed_documents(texts)
print(f"Embedded {len(embeddings)} texts")

# Calculate similarity
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

sim_0_1 = cosine_similarity(embeddings[0], embeddings[1])
sim_0_2 = cosine_similarity(embeddings[0], embeddings[2])

print(f"Similarity (ML ↔ AI Agents): {sim_0_1:.4f}")  # High - both about AI
print(f"Similarity (ML ↔ Pizza): {sim_0_2:.4f}")      # Low - different topics

# HuggingFace Embeddings (local, free)
hf_embeddings = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2",
    model_kwargs={"device": "cpu"},
    encode_kwargs={"normalize_embeddings": True}
)

local_embedding = hf_embeddings.embed_query("Local embedding example")
print(f"Local embedding dimension: {len(local_embedding)}")
```

```mermaid
flowchart TB
    subgraph Models["Embedding Models"]
        A["OpenAI text-embedding-3-large"]
        B["OpenAI text-embedding-3-small"]
        C["all-MiniLM-L6-v2 (local)"]
        D["all-mpnet-base-v2 (local)"]
    end
    
    subgraph Tradeoffs["Trade-offs"]
        E["Cloud: High quality, costs money"]
        F["Local: Free, requires compute"]
    end
    
    A --> E
    B --> E
    C --> F
    D --> F
    
    style A fill:#c8e6c9
    style C fill:#bbdefb
```

### 🔰 Example 2: Embedding Model Comparison

```python
"""
EMBEDDING MODEL COMPARISON

Model                          | Dims  | Quality | Speed | Cost
-------------------------------|-------|---------|-------|------
OpenAI text-embedding-3-large  | 3072  | ⭐⭐⭐⭐⭐ | ⭐⭐⭐  | $$
OpenAI text-embedding-3-small  | 1536  | ⭐⭐⭐⭐  | ⭐⭐⭐⭐ | $
all-MiniLM-L6-v2 (local)       | 384   | ⭐⭐⭐   | ⭐⭐⭐⭐⭐| Free
all-mpnet-base-v2 (local)      | 768   | ⭐⭐⭐⭐  | ⭐⭐⭐⭐ | Free
Cohere embed-english-v3        | 1024  | ⭐⭐⭐⭐⭐ | ⭐⭐⭐  | $$
"""

# Caching embeddings for production
from langchain.embeddings import CacheBackedEmbeddings
from langchain.storage import LocalFileStore

# Create a file-based cache
store = LocalFileStore("./embedding_cache/")

embeddings = OpenAIEmbeddings()

# Wrap with cache - same text won't be re-embedded
cached_embeddings = CacheBackedEmbeddings.from_bytes_store(
    underlying_embeddings=embeddings,
    document_embedding_cache=store,
    namespace="openai-embeddings"  # Prefix for cache keys
)

# First call - generates embedding and caches
texts = ["Hello world", "AI is amazing"]
embeddings1 = cached_embeddings.embed_documents(texts)

# Second call - retrieves from cache (instant, free!)
embeddings2 = cached_embeddings.embed_documents(texts)
```

```mermaid
flowchart TB
    subgraph Caching["Embedding Cache"]
        A[Text to embed] --> B{In cache?}
        B -->|Yes| C[Return cached embedding]
        B -->|No| D[Generate embedding]
        D --> E[Store in cache]
        E --> C
    end
    
    style C fill:#c8e6c9
```

---

## 🗄️ TOPIC 4: Vector Databases

### 🤔 What is a Vector Database?

A specialized database optimized for storing and searching high-dimensional vectors using similarity algorithms.

```mermaid
flowchart TB
    subgraph VectorDB["Vector Database"]
        A[(Vectors + Metadata)]
        B[Indexing Algorithm]
        C[Similarity Search]
    end
    
    subgraph Operations["Operations"]
        D["Add vectors"]
        E["Search by similarity"]
        F["Filter by metadata"]
        G["Delete/Update"]
    end
    
    Operations --> VectorDB
    
    style VectorDB fill:#e3f2fd
```

### 🔰 Vector Database Options

```mermaid
flowchart TB
    subgraph Cloud["☁️ Cloud/Managed"]
        A[Pinecone]
        B[Weaviate Cloud]
        C[Qdrant Cloud]
    end
    
    subgraph SelfHosted["🖥️ Self-Hosted"]
        D[Milvus]
        E[Qdrant]
        F[Weaviate]
        G[Chroma]
    end
    
    subgraph InProcess["⚡ In-Process/Local"]
        H[Chroma]
        I[FAISS]
        J[LanceDB]
    end
    
    subgraph Postgres["🐘 PostgreSQL + pgvector"]
        K[pgvector extension]
    end
    
    style Cloud fill:#e3f2fd
    style SelfHosted fill:#c8e6c9
    style InProcess fill:#fff9c4
    style Postgres fill:#ffccbc
```

| Database | Type | Best For | Trade-off |
|----------|------|----------|-----------|
| **Pinecone** | Cloud | Production, zero-ops | Vendor lock-in, cost |
| **Qdrant** | Self-hosted/Cloud | High performance, filtering | Infrastructure management |
| **Chroma** | In-process | Prototyping, small datasets | Not for high concurrency |
| **FAISS** | In-process | Pure speed, large datasets | No persistence by default |
| **pgvector** | PostgreSQL | Existing Postgres users | May need tuning at scale |

### 🔰 Example 1: Chroma (Local Development)

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_core.documents import Document

# Initialize embeddings
embeddings = OpenAIEmbeddings()

# Create documents
documents = [
    Document(
        page_content="AI agents can autonomously complete complex tasks.",
        metadata={"source": "ai_guide.pdf", "page": 1, "category": "ai"}
    ),
    Document(
        page_content="LangChain provides tools for building LLM applications.",
        metadata={"source": "langchain_docs.pdf", "page": 1, "category": "tools"}
    ),
    Document(
        page_content="Vector databases store embeddings for similarity search.",
        metadata={"source": "rag_guide.pdf", "page": 5, "category": "databases"}
    ),
    Document(
        page_content="RAG combines retrieval with generation for better answers.",
        metadata={"source": "rag_guide.pdf", "page": 1, "category": "rag"}
    )
]

# Create vector store (in-memory)
vectorstore = Chroma.from_documents(
    documents=documents,
    embedding=embeddings,
    collection_name="my_collection"
)

# Persistence to disk
persistent_vectorstore = Chroma.from_documents(
    documents=documents,
    embedding=embeddings,
    persist_directory="./chroma_db",  # Save to disk
    collection_name="persistent_collection"
)

# Basic similarity search
query = "How do AI agents work?"
results = vectorstore.similarity_search(query, k=2)

print("Top 2 results:")
for doc in results:
    print(f"- {doc.page_content[:50]}... (source: {doc.metadata['source']})")

# Similarity search with scores
results_with_scores = vectorstore.similarity_search_with_score(query, k=2)
for doc, score in results_with_scores:
    print(f"Score: {score:.4f} - {doc.page_content[:50]}...")

# Search with metadata filter
filtered_results = vectorstore.similarity_search(
    query,
    k=2,
    filter={"category": "rag"}  # Only search in RAG category
)
```

```mermaid
flowchart TB
    subgraph Chroma["Chroma Vector Store"]
        A[Documents] --> B[Embed with OpenAI]
        B --> C[Store vectors + metadata]
        
        D[Query] --> E[Embed query]
        E --> F[Similarity search]
        C --> F
        F --> G[Top K results]
    end
    
    style Chroma fill:#e3f2fd
```

### 🔰 Example 2: Pinecone (Production)

```python
from langchain_pinecone import PineconeVectorStore
from langchain_openai import OpenAIEmbeddings
from pinecone import Pinecone, ServerlessSpec
import os

# Initialize Pinecone
pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])

# Create index if doesn't exist
index_name = "my-rag-index"
if index_name not in pc.list_indexes().names():
    pc.create_index(
        name=index_name,
        dimension=1536,  # OpenAI embedding dimension
        metric="cosine",
        spec=ServerlessSpec(
            cloud="aws",
            region="us-east-1"
        )
    )

# Initialize embeddings
embeddings = OpenAIEmbeddings()

# Create vector store
vectorstore = PineconeVectorStore(
    index_name=index_name,
    embedding=embeddings,
    namespace="production"  # Organize data in namespaces
)

# Add documents
from langchain_core.documents import Document

docs = [
    Document(page_content="AI agents are autonomous...", metadata={"source": "doc1"}),
    Document(page_content="RAG improves accuracy...", metadata={"source": "doc2"})
]

vectorstore.add_documents(docs, ids=["id1", "id2"])

# Search with namespace
results = vectorstore.similarity_search(
    "How do agents work?",
    k=3,
    namespace="production"
)

# Delete by IDs
vectorstore.delete(ids=["id1"])
```

```mermaid
flowchart TB
    subgraph Pinecone["Pinecone Architecture"]
        A[Index: my-rag-index]
        B[Namespace: production]
        C[Namespace: staging]
        D[Namespace: testing]
        
        A --> B
        A --> C
        A --> D
        
        B --> E[Vectors + Metadata]
    end
    
    style Pinecone fill:#c8e6c9
```

### 🔰 Example 3: PostgreSQL with pgvector

```python
from langchain_postgres import PGVector
from langchain_openai import OpenAIEmbeddings

# Connection string
connection = "postgresql://user:password@localhost:5432/vectordb"

# Initialize
embeddings = OpenAIEmbeddings()

vectorstore = PGVector(
    embeddings=embeddings,
    collection_name="documents",
    connection=connection,
    use_jsonb=True  # Store metadata as JSONB
)

# Add documents
docs = [
    Document(page_content="Content...", metadata={"type": "report"})
]
vectorstore.add_documents(docs)

# Search with SQL-like filtering
results = vectorstore.similarity_search(
    query="AI agents",
    k=5,
    filter={"type": {"$eq": "report"}}  # Filter syntax
)

# Benefits of pgvector:
# - Use existing PostgreSQL infrastructure
# - Full SQL capabilities for complex queries
# - ACID transactions
# - Join with other tables
```

---

## 🔍 TOPIC 5: Retrieval Strategies

### 🤔 Beyond Basic Similarity Search

Basic semantic search isn't always enough. Advanced strategies improve retrieval quality.

```mermaid
flowchart TB
    subgraph Strategies["Retrieval Strategies"]
        A[Basic Similarity] --> A1["Simple vector search"]
        B[MMR] --> B1["Diversity + Relevance"]
        C[Self-Query] --> C1["LLM extracts filters"]
        D[Multi-Query] --> D1["Multiple query variations"]
        E[Contextual Compression] --> E1["Filter irrelevant parts"]
        F[Ensemble] --> F1["Combine multiple retrievers"]
        G[Parent Document] --> G1["Retrieve parent context"]
    end
    
    style B fill:#c8e6c9
    style D fill:#c8e6c9
    style G fill:#c8e6c9
```

### 🔰 Example 1: Maximum Marginal Relevance (MMR)

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings()
vectorstore = Chroma(embedding_function=embeddings)

# Basic search - may return redundant results
basic_results = vectorstore.similarity_search(
    "What are AI agents?",
    k=5
)

# MMR search - balances relevance AND diversity
mmr_results = vectorstore.max_marginal_relevance_search(
    "What are AI agents?",
    k=5,
    fetch_k=20,    # Fetch more candidates
    lambda_mult=0.5  # 0=max diversity, 1=max relevance
)

# MMR reduces redundancy in results!
```

```mermaid
flowchart TB
    subgraph MMR["MMR Algorithm"]
        A[Query] --> B[Get top 20 candidates]
        B --> C[Select most relevant]
        C --> D["Add to results"]
        D --> E["Penalize similar documents"]
        E --> F["Select next best<br>(relevant + diverse)"]
        F --> G{K results?}
        G -->|No| E
        G -->|Yes| H[Return results]
    end
    
    style MMR fill:#e3f2fd
```

### 🔰 Example 2: Multi-Query Retrieval

```python
from langchain.retrievers.multi_query import MultiQueryRetriever
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma

# Setup
embeddings = OpenAIEmbeddings()
vectorstore = Chroma(embedding_function=embeddings)
llm = ChatOpenAI(temperature=0)

# Multi-query retriever generates query variations
retriever = MultiQueryRetriever.from_llm(
    retriever=vectorstore.as_retriever(search_kwargs={"k": 3}),
    llm=llm
)

# Example: User query is ambiguous
query = "What makes agents intelligent?"

# The retriever will:
# 1. Generate variations like:
#    - "What characteristics define intelligent AI agents?"
#    - "How do AI agents demonstrate intelligence?"
#    - "What are the components of agent intelligence?"
# 2. Search with each variation
# 3. Combine and deduplicate results

results = retriever.invoke(query)
print(f"Retrieved {len(results)} unique documents")
```

```mermaid
flowchart TB
    A["Original Query:<br>'What makes agents intelligent?'"]
    
    B["LLM generates variations"]
    
    C["Query 1: characteristics of intelligent agents"]
    D["Query 2: how agents demonstrate intelligence"]
    E["Query 3: components of agent intelligence"]
    
    F[Search with each]
    G[Combine & deduplicate]
    H[Final results]
    
    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F
    F --> G --> H
    
    style B fill:#fff9c4
```

### 🔰 Example 3: Self-Query Retrieval

```python
from langchain.retrievers.self_query.base import SelfQueryRetriever
from langchain.chains.query_constructor.base import AttributeInfo
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma

# Define metadata schema
metadata_field_info = [
    AttributeInfo(
        name="category",
        description="The category of the document: 'technical', 'business', 'legal'",
        type="string"
    ),
    AttributeInfo(
        name="year",
        description="The year the document was created",
        type="integer"
    ),
    AttributeInfo(
        name="author",
        description="The author of the document",
        type="string"
    )
]

document_content_description = "Technical documentation about AI and machine learning"

# Create self-query retriever
retriever = SelfQueryRetriever.from_llm(
    llm=ChatOpenAI(temperature=0),
    vectorstore=vectorstore,
    document_contents=document_content_description,
    metadata_field_info=metadata_field_info,
    verbose=True
)

# Natural language query with implicit filters
query = "Find technical documents about agents written by John after 2023"

# The LLM will:
# 1. Extract semantic query: "documents about agents"
# 2. Extract filters: category="technical", author="John", year>2023
# 3. Apply both to search

results = retriever.invoke(query)
```

```mermaid
flowchart TB
    A["Query: 'Find technical docs about agents by John after 2023'"]
    
    B[LLM parses query]
    
    C["Semantic: 'agents'"]
    D["Filter: category='technical'"]
    E["Filter: author='John'"]
    F["Filter: year > 2023"]
    
    G[Vector search with filters]
    H[Results]
    
    A --> B
    B --> C
    B --> D
    B --> E
    B --> F
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H
    
    style B fill:#fff9c4
```

### 🔰 Example 4: Parent Document Retriever

```python
from langchain.retrievers import ParentDocumentRetriever
from langchain.storage import InMemoryStore
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_chroma import Chroma

# Problem: Small chunks for precise matching, but need larger context
# Solution: Store small chunks for search, but retrieve parent documents

# Splitters
child_splitter = RecursiveCharacterTextSplitter(chunk_size=200)
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=1000)

# Stores
vectorstore = Chroma(embedding_function=OpenAIEmbeddings())
docstore = InMemoryStore()  # Stores parent documents

# Create retriever
retriever = ParentDocumentRetriever(
    vectorstore=vectorstore,
    docstore=docstore,
    child_splitter=child_splitter,
    parent_splitter=parent_splitter
)

# Add documents
from langchain_community.document_loaders import TextLoader
docs = TextLoader("large_document.txt").load()
retriever.add_documents(docs)

# Search finds small chunks, but returns larger parent chunks
results = retriever.invoke("specific technical detail")
# Returns ~1000 char chunks even though search used 200 char chunks!
```

```mermaid
flowchart TB
    subgraph Storage["Storage"]
        A["Parent Chunks (1000 chars)"]
        B["Child Chunks (200 chars)"]
        C["Vector Store (embeddings)"]
    end
    
    subgraph Retrieval["Retrieval"]
        D[Query]
        E[Search child chunks]
        F[Find matching children]
        G[Retrieve parent chunks]
        H[Return larger context]
    end
    
    D --> E
    E --> C
    C --> F
    F --> A
    A --> G --> H
    
    style H fill:#c8e6c9
```

### 🔰 Example 5: Ensemble Retriever

```python
from langchain.retrievers import EnsembleRetriever
from langchain_community.retrievers import BM25Retriever
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

# Keyword-based retriever (BM25)
bm25_retriever = BM25Retriever.from_documents(documents)
bm25_retriever.k = 3

# Semantic retriever (vector)
vectorstore = Chroma.from_documents(documents, OpenAIEmbeddings())
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 3})

# Combine with weighted ensemble
ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.4, 0.6]  # 40% keyword, 60% semantic
)

# Benefits:
# - BM25 good for exact keyword matches
# - Vector good for semantic meaning
# - Together: best of both worlds

results = ensemble_retriever.invoke("LangChain agent tools")
```

```mermaid
flowchart TB
    A[Query] --> B[BM25 Retriever]
    A --> C[Vector Retriever]
    
    B --> D["Results (weight=0.4)"]
    C --> E["Results (weight=0.6)"]
    
    D --> F[Reciprocal Rank Fusion]
    E --> F
    
    F --> G[Combined Results]
    
    style F fill:#fff9c4
    style G fill:#c8e6c9
```

---

## ⛓️ TOPIC 6: Building Complete RAG Chains

### 🔰 Example 1: Basic RAG Chain

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# Setup
embeddings = OpenAIEmbeddings()
vectorstore = Chroma(embedding_function=embeddings)
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
llm = ChatOpenAI(model="gpt-4")

# RAG prompt
prompt = ChatPromptTemplate.from_template("""
Answer the question based only on the following context:

Context:
{context}

Question: {question}

Answer based on the context above. If you cannot answer from the context, say "I don't have enough information to answer this question."
""")

# Helper to format documents
def format_docs(docs):
    return "\n\n".join(doc.page_content for doc in docs)

# RAG Chain
rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | prompt
    | llm
    | StrOutputParser()
)

# Use
response = rag_chain.invoke("What are AI agents?")
print(response)
```

```mermaid
flowchart LR
    A[Question] --> B[Retriever]
    B --> C[Format Docs]
    A --> D[Passthrough]
    
    C --> E[Prompt Template]
    D --> E
    
    E --> F[LLM]
    F --> G[Output Parser]
    G --> H[Answer]
    
    style E fill:#fff9c4
    style H fill:#c8e6c9
```

### 🔰 Example 2: RAG with Citations

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.pydantic_v1 import BaseModel, Field
from typing import List

# Structure for cited answer
class CitedAnswer(BaseModel):
    """Answer with source citations"""
    answer: str = Field(description="The answer to the question")
    sources: List[str] = Field(description="List of source document names used")
    confidence: str = Field(description="Confidence level: high, medium, low")

# Prompt for citations
citation_prompt = ChatPromptTemplate.from_template("""
Answer the question based on the following context. Include citations.

Context:
{context}

Sources available:
{sources}

Question: {question}

Provide your answer with citations to the sources.
""")

# Chain with structured output
def format_docs_with_sources(docs):
    formatted = []
    sources = []
    for doc in docs:
        source = doc.metadata.get("source", "unknown")
        sources.append(source)
        formatted.append(f"[{source}]: {doc.page_content}")
    return "\n\n".join(formatted), list(set(sources))

llm = ChatOpenAI(model="gpt-4").with_structured_output(CitedAnswer)

def create_rag_input(question):
    docs = retriever.invoke(question)
    context, sources = format_docs_with_sources(docs)
    return {
        "context": context,
        "sources": ", ".join(sources),
        "question": question
    }

# Full chain
rag_with_citations = (
    RunnableLambda(create_rag_input)
    | citation_prompt
    | llm
)

result = rag_with_citations.invoke("What are the components of an AI agent?")
print(f"Answer: {result.answer}")
print(f"Sources: {result.sources}")
print(f"Confidence: {result.confidence}")
```

```mermaid
flowchart TB
    A[Question] --> B[Retrieve Documents]
    B --> C[Format with Source Tags]
    C --> D[Citation Prompt]
    D --> E[LLM with Structured Output]
    
    E --> F["CitedAnswer {
        answer: '...',
        sources: ['doc1.pdf', 'doc2.pdf'],
        confidence: 'high'
    }"]
    
    style F fill:#c8e6c9
```

### 🔰 Example 3: Conversational RAG (with History)

```python
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.messages import HumanMessage, AIMessage
from langchain_core.runnables import RunnableWithMessageHistory
from langchain_core.chat_history import InMemoryChatMessageHistory

# Vector store
vectorstore = Chroma(embedding_function=OpenAIEmbeddings())
retriever = vectorstore.as_retriever()

# Contextualize question based on history
contextualize_prompt = ChatPromptTemplate.from_messages([
    ("system", """Given a chat history and the latest user question, 
    formulate a standalone question that can be understood without the chat history.
    Do NOT answer the question, just reformulate it if needed."""),
    MessagesPlaceholder(variable_name="chat_history"),
    ("human", "{input}")
])

# QA prompt
qa_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a helpful assistant. Answer based on the context provided.
    
Context: {context}"""),
    MessagesPlaceholder(variable_name="chat_history"),
    ("human", "{input}")
])

llm = ChatOpenAI(model="gpt-4")

# Contextualize chain
contextualize_chain = contextualize_prompt | llm | StrOutputParser()

def contextualized_retriever(input_dict):
    """Retrieves based on contextualized question"""
    if input_dict.get("chat_history"):
        # Reformulate question based on history
        standalone = contextualize_chain.invoke(input_dict)
        return retriever.invoke(standalone)
    return retriever.invoke(input_dict["input"])

# Full conversational RAG chain
def create_rag_chain():
    def get_context(input_dict):
        docs = contextualized_retriever(input_dict)
        return format_docs(docs)
    
    chain = (
        RunnablePassthrough.assign(context=get_context)
        | qa_prompt
        | llm
        | StrOutputParser()
    )
    return chain

# Session management
store = {}

def get_session_history(session_id: str):
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

# Wrap with history
conversational_rag = RunnableWithMessageHistory(
    create_rag_chain(),
    get_session_history,
    input_messages_key="input",
    history_messages_key="chat_history"
)

# Usage
config = {"configurable": {"session_id": "user-123"}}

response1 = conversational_rag.invoke(
    {"input": "What are AI agents?"},
    config=config
)
print(response1)

response2 = conversational_rag.invoke(
    {"input": "What tools do they use?"},  # "they" refers to agents
    config=config
)
print(response2)
```

```mermaid
sequenceDiagram
    participant User
    participant Chain as RAG Chain
    participant LLM
    participant Retriever
    
    User->>Chain: "What are AI agents?"
    Chain->>Retriever: Search "What are AI agents?"
    Retriever-->>Chain: Documents
    Chain->>LLM: Context + Question
    LLM-->>User: "AI agents are..."
    
    User->>Chain: "What tools do they use?"
    Chain->>LLM: Contextualize with history
    LLM-->>Chain: "What tools do AI agents use?"
    Chain->>Retriever: Search reformed question
    Retriever-->>Chain: Documents
    Chain->>LLM: Context + Question
    LLM-->>User: "AI agents use tools like..."
```

---

## 🎯 RAG Summary

```mermaid
mindmap
  root((RAG Pipeline))
    Ingestion
      Document Loading
        PDF
        Web
        Database
      Chunking
        Recursive
        Semantic
        Token-based
      Embeddings
        OpenAI
        HuggingFace
        Cached
      Storage
        Chroma
        Pinecone
        pgvector
    Retrieval
      Basic Search
        Similarity
        MMR
      Advanced
        Multi-Query
        Self-Query
        Parent Doc
        Ensemble
    Generation
      Simple RAG
      With Citations
      Conversational
```

### ✅ Key Takeaways

| Component | Recommendation | Why |
|-----------|---------------|-----|
| **Chunking** | RecursiveCharacterTextSplitter | Respects document structure |
| **Chunk Size** | 400-500 tokens | Balance precision and context |
| **Embeddings** | OpenAI for prod, MiniLM for dev | Quality vs cost trade-off |
| **Vector DB** | Chroma for dev, Pinecone for prod | Scale appropriately |
| **Retrieval** | Start with MMR | Balances relevance and diversity |
| **Generation** | Include citations | Builds trust and verifiability |

---

> **Next Section**: Model Context Protocol (MCP) - The Universal Standard for Tool Integration

---

# 📍 SECTION 7: MODEL CONTEXT PROTOCOL (MCP)

## 🤔 What is MCP and Why Does It Matter?

The Model Context Protocol (MCP) is an **open standard** introduced by Anthropic in late 2024. It's often called **"USB-C for AI"** — a universal way to connect AI models to tools, data sources, and services.

```mermaid
flowchart TB
    subgraph Before["Before MCP ❌"]
        A1[Model A] -->|Custom API| B1[Tool 1]
        A1 -->|Different API| C1[Tool 2]
        A2[Model B] -->|Another Custom API| B1
        A2 -->|Yet Another API| C1
        
        D1["N models × M tools = N×M integrations 😫"]
    end
    
    subgraph After["After MCP ✅"]
        A3[Model A] -->|MCP| E[MCP Standard]
        A4[Model B] -->|MCP| E
        E -->|MCP| B2[Tool 1]
        E -->|MCP| C2[Tool 2]
        
        D2["N models + M tools = N+M integrations 😊"]
    end
    
    style Before fill:#ffcdd2
    style After fill:#c8e6c9
```

### 🎯 The Problem MCP Solves

| Without MCP | With MCP |
|-------------|----------|
| Every model needs custom tool integration | Standard protocol for all |
| Duplicated effort across projects | Reusable MCP servers |
| Tight coupling between model and tools | Loose coupling via protocol |
| Difficult to switch models | Easy model swapping |
| Security handled ad-hoc | Built-in security patterns |

---

## 🏗️ MCP Architecture

```mermaid
flowchart TB
    subgraph Host["🖥️ HOST APPLICATION"]
        A[Claude Desktop / IDE / Custom App]
        B[MCP Client Library]
    end
    
    subgraph Protocol["📡 MCP PROTOCOL"]
        C[JSON-RPC 2.0 over stdio/SSE]
    end
    
    subgraph Servers["🔧 MCP SERVERS"]
        D[Database Server]
        E[File System Server]
        F[Web Search Server]
        G[Custom Tool Server]
    end
    
    subgraph Resources["📦 EXTERNAL RESOURCES"]
        H[(PostgreSQL)]
        I[File System]
        J[Search API]
        K[Your Service]
    end
    
    Host <--> Protocol
    Protocol <--> Servers
    D --> H
    E --> I
    F --> J
    G --> K
    
    style Host fill:#e3f2fd
    style Protocol fill:#fff9c4
    style Servers fill:#c8e6c9
```

### 🔑 Key Components

```mermaid
flowchart LR
    subgraph Components["MCP Components"]
        A[Host] --> A1["Application hosting the AI<br>Examples: Claude Desktop, IDE"]
        B[Client] --> B1["Library in host that<br>connects to servers"]
        C[Server] --> C1["Exposes tools, resources,<br>prompts to clients"]
        D[Transport] --> D1["Communication layer<br>stdio, HTTP+SSE"]
    end
    
    style A fill:#e3f2fd
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#fff9c4
```

---

## 📦 TOPIC 1: MCP Primitives

MCP servers can expose three types of primitives:

```mermaid
flowchart TB
    subgraph Primitives["MCP Primitives"]
        A[🔧 Tools] --> A1["Functions the model can call<br>Example: search_web, query_db"]
        B[📄 Resources] --> B1["Data the model can read<br>Example: files, database records"]
        C[💬 Prompts] --> C1["Reusable prompt templates<br>Example: code_review, summarize"]
    end
    
    style A fill:#c8e6c9
    style B fill:#bbdefb
    style C fill:#fff9c4
```

| Primitive | Description | Control | Example |
|-----------|-------------|---------|---------|
| **Tools** | Functions AI can execute | Model decides when | `search_web(query)` |
| **Resources** | Data AI can access | Application controls | `file://docs/guide.md` |
| **Prompts** | Template workflows | User selects | `code_review` prompt |

---

## 🔧 TOPIC 2: Building an MCP Server

### 🔰 Example 1: Basic MCP Server (Python)

```python
# weather_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent
import json

# Create server instance
server = Server("weather-server")

# Define a tool
@server.tool()
async def get_weather(location: str, unit: str = "celsius") -> str:
    """
    Get current weather for a location.
    
    Args:
        location: City name or coordinates
        unit: Temperature unit (celsius or fahrenheit)
    """
    # In production, call real weather API
    weather_data = {
        "location": location,
        "temperature": 22 if unit == "celsius" else 72,
        "unit": unit,
        "condition": "sunny",
        "humidity": 45
    }
    return json.dumps(weather_data)

@server.tool()
async def get_forecast(location: str, days: int = 5) -> str:
    """
    Get weather forecast for upcoming days.
    
    Args:
        location: City name
        days: Number of days (1-7)
    """
    forecast = [
        {"day": i, "temp": 20 + i, "condition": "partly cloudy"}
        for i in range(1, min(days + 1, 8))
    ]
    return json.dumps({"location": location, "forecast": forecast})

# List available tools
@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="get_weather",
            description="Get current weather for a location",
            inputSchema={
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                    "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}
                },
                "required": ["location"]
            }
        ),
        Tool(
            name="get_forecast",
            description="Get weather forecast",
            inputSchema={
                "type": "object",
                "properties": {
                    "location": {"type": "string"},
                    "days": {"type": "integer", "minimum": 1, "maximum": 7}
                },
                "required": ["location"]
            }
        )
    ]

# Run the server
async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph Server["Weather MCP Server"]
        A[Server Instance]
        B["@server.tool()<br>get_weather()"]
        C["@server.tool()<br>get_forecast()"]
        D["@server.list_tools()<br>Returns tool schemas"]
    end
    
    subgraph Protocol["MCP Protocol"]
        E[stdio transport]
        F[JSON-RPC messages]
    end
    
    subgraph Host["Host Application"]
        G[Claude Desktop]
    end
    
    Host <--> Protocol <--> Server
    
    style Server fill:#c8e6c9
```

### 🔰 Example 2: Database MCP Server

```python
# database_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, Resource, TextContent
import asyncpg
import json

server = Server("database-server")

# Database connection
db_pool = None

async def get_pool():
    global db_pool
    if db_pool is None:
        db_pool = await asyncpg.create_pool(
            "postgresql://user:pass@localhost/mydb"
        )
    return db_pool

# Tool: Execute SQL query
@server.tool()
async def query_database(sql: str, params: list = None) -> str:
    """
    Execute a SQL query on the database.
    
    Args:
        sql: SQL query to execute (SELECT only for safety)
        params: Optional query parameters
    """
    # Security: Only allow SELECT queries
    if not sql.strip().upper().startswith("SELECT"):
        return json.dumps({"error": "Only SELECT queries are allowed"})
    
    pool = await get_pool()
    async with pool.acquire() as conn:
        try:
            rows = await conn.fetch(sql, *(params or []))
            return json.dumps([dict(row) for row in rows], default=str)
        except Exception as e:
            return json.dumps({"error": str(e)})

@server.tool()
async def get_table_schema(table_name: str) -> str:
    """
    Get the schema of a database table.
    
    Args:
        table_name: Name of the table
    """
    pool = await get_pool()
    async with pool.acquire() as conn:
        schema = await conn.fetch("""
            SELECT column_name, data_type, is_nullable
            FROM information_schema.columns
            WHERE table_name = $1
            ORDER BY ordinal_position
        """, table_name)
        return json.dumps([dict(row) for row in schema])

@server.tool()
async def list_tables() -> str:
    """List all tables in the database."""
    pool = await get_pool()
    async with pool.acquire() as conn:
        tables = await conn.fetch("""
            SELECT table_name 
            FROM information_schema.tables 
            WHERE table_schema = 'public'
        """)
        return json.dumps([row['table_name'] for row in tables])

# Resource: Expose database schema as readable resource
@server.list_resources()
async def list_resources():
    pool = await get_pool()
    async with pool.acquire() as conn:
        tables = await conn.fetch("""
            SELECT table_name 
            FROM information_schema.tables 
            WHERE table_schema = 'public'
        """)
        
        return [
            Resource(
                uri=f"db://schema/{row['table_name']}",
                name=f"Schema: {row['table_name']}",
                description=f"Database schema for {row['table_name']} table",
                mimeType="application/json"
            )
            for row in tables
        ]

@server.read_resource()
async def read_resource(uri: str):
    # Parse table name from URI
    if uri.startswith("db://schema/"):
        table_name = uri.replace("db://schema/", "")
        schema = await get_table_schema(table_name)
        return TextContent(text=schema, mimeType="application/json")
    
    raise ValueError(f"Unknown resource: {uri}")

# List tools
@server.list_tools()
async def list_tools():
    return [
        Tool(
            name="query_database",
            description="Execute a SELECT query on the database",
            inputSchema={
                "type": "object",
                "properties": {
                    "sql": {"type": "string", "description": "SQL SELECT query"},
                    "params": {"type": "array", "description": "Query parameters"}
                },
                "required": ["sql"]
            }
        ),
        Tool(
            name="get_table_schema",
            description="Get schema of a database table",
            inputSchema={
                "type": "object",
                "properties": {
                    "table_name": {"type": "string"}
                },
                "required": ["table_name"]
            }
        ),
        Tool(
            name="list_tables",
            description="List all tables in the database",
            inputSchema={"type": "object", "properties": {}}
        )
    ]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph DBServer["Database MCP Server"]
        A[Tools]
        B[Resources]
        
        A --> A1[query_database]
        A --> A2[get_table_schema]
        A --> A3[list_tables]
        
        B --> B1["db://schema/users"]
        B --> B2["db://schema/orders"]
    end
    
    subgraph Security["Security Layer"]
        C["SELECT only queries"]
        D["Parameterized queries"]
    end
    
    subgraph DB["PostgreSQL"]
        E[(Database)]
    end
    
    DBServer --> Security --> DB
    
    style Security fill:#fff9c4
```

### 🔰 Example 3: File System MCP Server

```python
# filesystem_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, Resource, TextContent
import os
import json
from pathlib import Path

server = Server("filesystem-server")

# Configuration: Allowed directories (security!)
ALLOWED_PATHS = [
    Path("/home/user/documents"),
    Path("/home/user/projects")
]

def is_path_allowed(path: Path) -> bool:
    """Security check: is this path within allowed directories?"""
    path = path.resolve()
    return any(path.is_relative_to(allowed) for allowed in ALLOWED_PATHS)

@server.tool()
async def read_file(path: str) -> str:
    """
    Read contents of a file.
    
    Args:
        path: Path to the file
    """
    file_path = Path(path)
    
    if not is_path_allowed(file_path):
        return json.dumps({"error": "Access denied: path not in allowed directories"})
    
    if not file_path.exists():
        return json.dumps({"error": "File not found"})
    
    try:
        content = file_path.read_text()
        return json.dumps({
            "path": str(file_path),
            "content": content,
            "size": len(content)
        })
    except Exception as e:
        return json.dumps({"error": str(e)})

@server.tool()
async def write_file(path: str, content: str) -> str:
    """
    Write content to a file.
    
    Args:
        path: Path to the file
        content: Content to write
    """
    file_path = Path(path)
    
    if not is_path_allowed(file_path):
        return json.dumps({"error": "Access denied"})
    
    try:
        file_path.parent.mkdir(parents=True, exist_ok=True)
        file_path.write_text(content)
        return json.dumps({"success": True, "path": str(file_path)})
    except Exception as e:
        return json.dumps({"error": str(e)})

@server.tool()
async def list_directory(path: str) -> str:
    """
    List contents of a directory.
    
    Args:
        path: Directory path
    """
    dir_path = Path(path)
    
    if not is_path_allowed(dir_path):
        return json.dumps({"error": "Access denied"})
    
    if not dir_path.is_dir():
        return json.dumps({"error": "Not a directory"})
    
    entries = []
    for entry in dir_path.iterdir():
        entries.append({
            "name": entry.name,
            "type": "directory" if entry.is_dir() else "file",
            "size": entry.stat().st_size if entry.is_file() else None
        })
    
    return json.dumps(entries)

@server.tool()
async def search_files(directory: str, pattern: str) -> str:
    """
    Search for files matching a pattern.
    
    Args:
        directory: Directory to search in
        pattern: Glob pattern (e.g., "*.py")
    """
    dir_path = Path(directory)
    
    if not is_path_allowed(dir_path):
        return json.dumps({"error": "Access denied"})
    
    matches = list(dir_path.rglob(pattern))
    return json.dumps([str(m) for m in matches if is_path_allowed(m)])

# Expose files as resources
@server.list_resources()
async def list_resources():
    resources = []
    for allowed_path in ALLOWED_PATHS:
        if allowed_path.exists():
            for file in allowed_path.rglob("*"):
                if file.is_file() and is_path_allowed(file):
                    resources.append(Resource(
                        uri=f"file://{file}",
                        name=file.name,
                        description=f"File: {file.relative_to(allowed_path)}",
                        mimeType="text/plain"
                    ))
    return resources[:100]  # Limit to 100 resources

@server.read_resource()
async def read_resource(uri: str):
    if uri.startswith("file://"):
        path = Path(uri.replace("file://", ""))
        if is_path_allowed(path) and path.exists():
            return TextContent(text=path.read_text(), mimeType="text/plain")
    raise ValueError(f"Cannot read resource: {uri}")
```

```mermaid
flowchart TB
    subgraph FSServer["File System MCP Server"]
        A[Tools]
        B[Resources]
        C[Security]
        
        A --> A1[read_file]
        A --> A2[write_file]
        A --> A3[list_directory]
        A --> A4[search_files]
        
        C --> C1["Path allowlist"]
        C --> C2["Access validation"]
    end
    
    subgraph FS["File System"]
        D["/home/user/documents"]
        E["/home/user/projects"]
    end
    
    FSServer --> C --> FS
    
    style C fill:#ffcdd2
```

---

## 📱 TOPIC 3: Configuring MCP Clients

### 🔰 Example 1: Claude Desktop Configuration

```json
// ~/.config/claude/claude_desktop_config.json (macOS/Linux)
// %APPDATA%\Claude\claude_desktop_config.json (Windows)

{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["/path/to/weather_server.py"],
      "env": {
        "WEATHER_API_KEY": "your-api-key"
      }
    },
    "database": {
      "command": "python",
      "args": ["/path/to/database_server.py"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost/db"
      }
    },
    "filesystem": {
      "command": "python",
      "args": ["/path/to/filesystem_server.py"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_..."
      }
    }
  }
}
```

```mermaid
flowchart TB
    subgraph Claude["Claude Desktop"]
        A[Claude AI]
        B[MCP Client]
    end
    
    subgraph Config["Configuration"]
        C[claude_desktop_config.json]
    end
    
    subgraph Servers["MCP Servers"]
        D[Weather Server]
        E[Database Server]
        F[Filesystem Server]
        G[GitHub Server]
    end
    
    C --> B
    B <--> D
    B <--> E
    B <--> F
    B <--> G
    A <--> B
    
    style Claude fill:#e3f2fd
    style Servers fill:#c8e6c9
```

### 🔰 Example 2: Programmatic MCP Client

```python
# mcp_client.py
from mcp import ClientSession
from mcp.client.stdio import stdio_client
import asyncio
import json

async def use_mcp_server():
    """Example of using an MCP server programmatically"""
    
    # Connect to server via stdio
    server_params = {
        "command": "python",
        "args": ["weather_server.py"]
    }
    
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            # Initialize the connection
            await session.initialize()
            
            # List available tools
            tools = await session.list_tools()
            print("Available tools:")
            for tool in tools.tools:
                print(f"  - {tool.name}: {tool.description}")
            
            # List available resources
            resources = await session.list_resources()
            print("\nAvailable resources:")
            for resource in resources.resources:
                print(f"  - {resource.uri}: {resource.name}")
            
            # Call a tool
            result = await session.call_tool(
                name="get_weather",
                arguments={"location": "Tokyo", "unit": "celsius"}
            )
            print(f"\nWeather result: {result.content}")
            
            # Read a resource
            if resources.resources:
                resource_content = await session.read_resource(
                    uri=resources.resources[0].uri
                )
                print(f"\nResource content: {resource_content}")

if __name__ == "__main__":
    asyncio.run(use_mcp_server())
```

```mermaid
sequenceDiagram
    participant Client as MCP Client
    participant Server as MCP Server
    
    Client->>Server: initialize()
    Server-->>Client: capabilities
    
    Client->>Server: list_tools()
    Server-->>Client: [get_weather, get_forecast]
    
    Client->>Server: list_resources()
    Server-->>Client: [db://schema/users, ...]
    
    Client->>Server: call_tool("get_weather", {location: "Tokyo"})
    Server-->>Client: {temperature: 22, condition: "sunny"}
    
    Client->>Server: read_resource("db://schema/users")
    Server-->>Client: schema content
```

---

## 🔐 TOPIC 4: MCP Security Best Practices

```mermaid
flowchart TB
    subgraph Security["MCP Security Layers"]
        A[Transport Security] --> A1["Use TLS for remote servers"]
        B[Authentication] --> B1["API keys, OAuth tokens"]
        C[Authorization] --> C1["What can each client access?"]
        D[Input Validation] --> D1["Sanitize all inputs"]
        E[Sandboxing] --> E1["Limit server capabilities"]
        F[Audit Logging] --> F1["Log all tool calls"]
    end
    
    style A fill:#ffcdd2
    style B fill:#ffcdd2
    style C fill:#fff9c4
    style D fill:#fff9c4
    style E fill:#c8e6c9
    style F fill:#c8e6c9
```

### 🔰 Security Implementation

```python
# secure_server.py
from mcp.server import Server
from mcp.types import Tool
import logging
import hashlib
import hmac
import time
from functools import wraps

# Setup logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger("mcp-server")

server = Server("secure-server")

# Security configuration
ALLOWED_CLIENTS = {"client-1": "secret-key-1", "client-2": "secret-key-2"}
RATE_LIMITS = {}  # client_id -> (count, window_start)
MAX_REQUESTS_PER_MINUTE = 60

def rate_limit(client_id: str) -> bool:
    """Check if client has exceeded rate limit"""
    current_time = time.time()
    
    if client_id not in RATE_LIMITS:
        RATE_LIMITS[client_id] = (1, current_time)
        return True
    
    count, window_start = RATE_LIMITS[client_id]
    
    # Reset window if more than a minute has passed
    if current_time - window_start > 60:
        RATE_LIMITS[client_id] = (1, current_time)
        return True
    
    # Check if over limit
    if count >= MAX_REQUESTS_PER_MINUTE:
        return False
    
    RATE_LIMITS[client_id] = (count + 1, window_start)
    return True

def secure_tool(allowed_roles: list = None):
    """Decorator for securing tools"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            # Get client context (simplified - real impl would use MCP context)
            client_id = kwargs.get("_client_id", "unknown")
            
            # Rate limiting
            if not rate_limit(client_id):
                logger.warning(f"Rate limit exceeded for {client_id}")
                return {"error": "Rate limit exceeded"}
            
            # Audit logging
            logger.info(f"Tool call: {func.__name__} by {client_id} with args {kwargs}")
            
            try:
                result = await func(*args, **kwargs)
                logger.info(f"Tool success: {func.__name__}")
                return result
            except Exception as e:
                logger.error(f"Tool error: {func.__name__} - {e}")
                raise
        
        return wrapper
    return decorator

@server.tool()
@secure_tool(allowed_roles=["admin", "user"])
async def query_data(query: str) -> str:
    """Secure data query tool"""
    
    # Input validation
    if len(query) > 1000:
        return {"error": "Query too long"}
    
    # Sanitize (prevent injection)
    forbidden_patterns = ["DROP", "DELETE", "INSERT", "UPDATE", ";--"]
    for pattern in forbidden_patterns:
        if pattern.upper() in query.upper():
            logger.warning(f"Blocked potential injection: {query}")
            return {"error": "Invalid query pattern"}
    
    # Execute (simplified)
    return {"result": f"Query executed: {query}"}

@server.tool()
@secure_tool()
async def safe_file_read(path: str) -> str:
    """Read file with security checks"""
    from pathlib import Path
    
    # Prevent path traversal
    clean_path = Path(path).resolve()
    allowed_base = Path("/safe/directory").resolve()
    
    if not str(clean_path).startswith(str(allowed_base)):
        logger.warning(f"Path traversal attempt: {path}")
        return {"error": "Access denied"}
    
    # Check file extension
    allowed_extensions = {".txt", ".md", ".json", ".csv"}
    if clean_path.suffix not in allowed_extensions:
        return {"error": f"File type not allowed: {clean_path.suffix}"}
    
    return {"content": clean_path.read_text()}
```

```mermaid
flowchart TB
    subgraph Request["Incoming Request"]
        A[Tool Call]
    end
    
    subgraph Checks["Security Checks"]
        B{Rate Limit OK?}
        C{Input Valid?}
        D{Path Safe?}
        E{Pattern OK?}
    end
    
    subgraph Actions["Actions"]
        F[Execute Tool]
        G[Log Success]
        H[Return Error]
        I[Log Warning]
    end
    
    A --> B
    B -->|No| I --> H
    B -->|Yes| C
    C -->|No| I --> H
    C -->|Yes| D
    D -->|No| I --> H
    D -->|Yes| E
    E -->|No| I --> H
    E -->|Yes| F --> G
    
    style Checks fill:#fff9c4
```

---

## 🌐 TOPIC 5: MCP with HTTP/SSE Transport

For remote servers, MCP supports HTTP with Server-Sent Events (SSE).

### 🔰 Example: HTTP MCP Server

```python
# http_mcp_server.py
from mcp.server import Server
from mcp.server.sse import SseServerTransport
from starlette.applications import Starlette
from starlette.routing import Route
from starlette.responses import Response
import uvicorn

server = Server("http-server")

@server.tool()
async def greet(name: str) -> str:
    """Greet someone by name"""
    return f"Hello, {name}!"

# Create SSE transport
sse = SseServerTransport("/messages")

# Create Starlette app with SSE endpoint
async def handle_sse(request):
    async with sse.connect_sse(
        request.scope, request.receive, request._send
    ) as streams:
        await server.run(streams[0], streams[1], server.create_initialization_options())

async def handle_messages(request):
    await sse.handle_post_message(request.scope, request.receive, request._send)

app = Starlette(
    routes=[
        Route("/sse", endpoint=handle_sse),
        Route("/messages", endpoint=handle_messages, methods=["POST"]),
    ]
)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=8080)
```

```mermaid
flowchart LR
    subgraph Client["MCP Client"]
        A[Connect via HTTP]
    end
    
    subgraph Server["HTTP MCP Server"]
        B["/sse endpoint"]
        C["/messages endpoint"]
        D[SSE Transport]
        E[MCP Server Logic]
    end
    
    A -->|SSE stream| B
    A -->|POST messages| C
    B --> D
    C --> D
    D --> E
    
    style Server fill:#c8e6c9
```

---

## 🔧 TOPIC 6: Popular Pre-built MCP Servers

Anthropic and the community provide ready-to-use MCP servers:

```mermaid
mindmap
  root((MCP Servers))
    Official
      GitHub
      GitLab
      Google Drive
      Slack
      PostgreSQL
      SQLite
      Filesystem
      Puppeteer
    Community
      Notion
      Jira
      Confluence
      AWS
      Docker
      Kubernetes
      Custom APIs
```

### 🔰 Using Pre-built Servers

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://localhost/mydb"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/allowed/directory"
      ]
    },
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-puppeteer"]
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-...",
        "SLACK_TEAM_ID": "T..."
      }
    }
  }
}
```

### 🔰 Server Capabilities

| Server | Tools | Resources | Use Case |
|--------|-------|-----------|----------|
| **GitHub** | create_issue, search_code, create_pr | repo files | Code management |
| **PostgreSQL** | query, schema | table schemas | Database access |
| **Filesystem** | read, write, search | files | Local file access |
| **Puppeteer** | navigate, screenshot, click | - | Web automation |
| **Slack** | send_message, search | channels | Team communication |

---

## 🎯 TOPIC 7: Building a Complete MCP-Enabled Agent

### 🔰 Example: Research Agent with MCP Tools

```python
# mcp_agent.py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from mcp import ClientSession
from mcp.client.stdio import stdio_client
import asyncio
import json

class MCPAgent:
    """Agent that uses MCP servers for tools"""
    
    def __init__(self, model: str = "gpt-4"):
        self.llm = ChatOpenAI(model=model)
        self.mcp_sessions = {}
        self.tools = []
    
    async def connect_server(self, name: str, command: str, args: list, env: dict = None):
        """Connect to an MCP server"""
        server_params = {
            "command": command,
            "args": args,
            "env": env or {}
        }
        
        read, write = await stdio_client(server_params).__aenter__()
        session = ClientSession(read, write)
        await session.__aenter__()
        await session.initialize()
        
        self.mcp_sessions[name] = session
        
        # Get tools from this server
        tools_response = await session.list_tools()
        for tool in tools_response.tools:
            self.tools.append({
                "server": name,
                "name": tool.name,
                "description": tool.description,
                "schema": tool.inputSchema
            })
        
        print(f"Connected to {name}: {len(tools_response.tools)} tools available")
    
    def get_tools_for_llm(self):
        """Format tools for LLM"""
        return [
            {
                "type": "function",
                "function": {
                    "name": f"{tool['server']}__{tool['name']}",
                    "description": tool["description"],
                    "parameters": tool["schema"]
                }
            }
            for tool in self.tools
        ]
    
    async def call_tool(self, full_name: str, arguments: dict):
        """Call an MCP tool"""
        server_name, tool_name = full_name.split("__", 1)
        
        if server_name not in self.mcp_sessions:
            return {"error": f"Unknown server: {server_name}"}
        
        session = self.mcp_sessions[server_name]
        result = await session.call_tool(name=tool_name, arguments=arguments)
        
        return result.content
    
    async def run(self, user_input: str, max_iterations: int = 10):
        """Run the agent loop"""
        messages = [HumanMessage(content=user_input)]
        tools = self.get_tools_for_llm()
        
        for i in range(max_iterations):
            # Call LLM with tools
            response = await self.llm.abind(tools=tools).ainvoke(messages)
            messages.append(response)
            
            # Check if we have tool calls
            if not response.tool_calls:
                return response.content
            
            # Execute tool calls
            for tool_call in response.tool_calls:
                print(f"Calling tool: {tool_call['name']}")
                
                result = await self.call_tool(
                    tool_call['name'],
                    tool_call['args']
                )
                
                messages.append(ToolMessage(
                    content=json.dumps(result) if isinstance(result, dict) else str(result),
                    tool_call_id=tool_call['id']
                ))
        
        return "Max iterations reached"
    
    async def close(self):
        """Close all MCP connections"""
        for session in self.mcp_sessions.values():
            await session.__aexit__(None, None, None)

# Usage
async def main():
    agent = MCPAgent()
    
    # Connect to MCP servers
    await agent.connect_server(
        "weather",
        "python",
        ["weather_server.py"]
    )
    await agent.connect_server(
        "database",
        "python",
        ["database_server.py"]
    )
    
    # Run agent
    result = await agent.run(
        "What's the weather in Tokyo and what users do we have in the database?"
    )
    print(f"Result: {result}")
    
    await agent.close()

if __name__ == "__main__":
    asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph Agent["MCP Agent"]
        A[User Input]
        B[LLM with Tools]
        C[Tool Router]
    end
    
    subgraph Servers["MCP Servers"]
        D[Weather Server]
        E[Database Server]
        F[GitHub Server]
    end
    
    A --> B
    B --> C
    C -->|weather__get_weather| D
    C -->|database__query| E
    C -->|github__search| F
    
    D --> C
    E --> C
    F --> C
    C --> B
    B --> G[Final Response]
    
    style Agent fill:#e3f2fd
    style Servers fill:#c8e6c9
```

---

## 🎯 MCP Summary

```mermaid
mindmap
  root((Model Context Protocol))
    Architecture
      Host Application
      MCP Client
      MCP Server
      Transport stdio/SSE
    Primitives
      Tools
        Functions AI can call
      Resources
        Data AI can read
      Prompts
        Template workflows
    Building Servers
      Python SDK
      TypeScript SDK
      Tool decorators
      Security patterns
    Pre-built Servers
      GitHub
      PostgreSQL
      Filesystem
      Slack
      Puppeteer
    Security
      Path allowlists
      Rate limiting
      Input validation
      Audit logging
```

### ✅ Key Takeaways

| Concept | Key Point |
|---------|-----------|
| **MCP Purpose** | Universal standard for AI-tool integration |
| **Architecture** | Host → Client → Server → Resources |
| **Primitives** | Tools (functions), Resources (data), Prompts (templates) |
| **Security** | Path allowlists, input validation, rate limiting |
| **Transport** | stdio for local, HTTP+SSE for remote |
| **Ecosystem** | Many pre-built servers available |

---

> **Next Section**: Reasoning Patterns - ReAct, Reflection, Plan-and-Execute

---

# 📍 SECTION 8: REASONING PATTERNS FOR AI AGENTS

## 🤔 Why Reasoning Patterns Matter

Different tasks require different thinking strategies. Just like humans use different approaches for different problems, AI agents need various reasoning patterns.

```mermaid
flowchart TB
    subgraph Patterns["Reasoning Pattern Selection"]
        A{Task Type}
        
        A -->|Simple Q&A| B[Direct Response]
        A -->|Tool Usage| C[ReAct]
        A -->|Quality Critical| D[Self-Reflection]
        A -->|Multi-step| E[Plan-and-Execute]
        A -->|Parallel Tools| F[ReWOO]
        A -->|Complex Reasoning| G[Chain-of-Thought]
    end
    
    style B fill:#c8e6c9
    style C fill:#bbdefb
    style D fill:#fff9c4
    style E fill:#ffccbc
    style F fill:#e1bee7
    style G fill:#b2dfdb
```

| Pattern | Best For | Trade-off |
|---------|----------|-----------|
| **Chain-of-Thought** | Complex reasoning | Slower, more tokens |
| **ReAct** | Dynamic tool use | May loop unnecessarily |
| **Reflection** | High-quality output | 2x+ LLM calls |
| **Plan-and-Execute** | Long tasks | Upfront planning overhead |
| **ReWOO** | Parallel tool calls | Less adaptive |

---

## 💭 TOPIC 1: Chain-of-Thought (CoT)

### 🤔 What is Chain-of-Thought?

CoT prompts the model to **think step-by-step** before giving an answer. This improves accuracy on complex reasoning tasks.

```mermaid
flowchart LR
    subgraph Without["Without CoT ❌"]
        A1[Question] --> B1[Answer]
    end
    
    subgraph With["With CoT ✅"]
        A2[Question] --> B2[Step 1]
        B2 --> C2[Step 2]
        C2 --> D2[Step 3]
        D2 --> E2[Answer]
    end
    
    style Without fill:#ffcdd2
    style With fill:#c8e6c9
```

### 🔰 Example: Chain-of-Thought Implementation

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# Basic CoT prompt
cot_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a helpful assistant that thinks step-by-step.
    
When solving problems:
1. First, understand what is being asked
2. Break down the problem into smaller steps
3. Work through each step carefully
4. Show your reasoning before the final answer
5. Clearly state your final answer

Always format your response as:
THINKING:
[Your step-by-step reasoning]

ANSWER:
[Your final answer]"""),
    ("human", "{question}")
])

llm = ChatOpenAI(model="gpt-4", temperature=0)
cot_chain = cot_prompt | llm

# Test with a complex problem
response = cot_chain.invoke({
    "question": """A store has 150 apples. On Monday, they sold 23 apples. 
    On Tuesday, they received a shipment of 45 apples but 12 were rotten. 
    On Wednesday, they sold twice as many as Monday. 
    How many good apples do they have now?"""
})

print(response.content)

# Output:
# THINKING:
# 1. Start with 150 apples
# 2. Monday: 150 - 23 = 127 apples
# 3. Tuesday: Received 45, but 12 rotten, so +33 good apples
#    127 + 33 = 160 apples
# 4. Wednesday: Sold twice Monday's amount = 2 × 23 = 46 apples
#    160 - 46 = 114 apples
#
# ANSWER:
# The store has 114 good apples.
```

```mermaid
flowchart TB
    subgraph CoT["Chain-of-Thought Process"]
        A["Start: 150 apples"]
        B["Monday: -23 → 127"]
        C["Tuesday: +45-12 → 160"]
        D["Wednesday: -46 → 114"]
        E["Answer: 114 apples"]
    end
    
    A --> B --> C --> D --> E
    
    style E fill:#c8e6c9
```

### 🔰 Few-Shot Chain-of-Thought

```python
few_shot_cot_prompt = ChatPromptTemplate.from_messages([
    ("system", "You solve problems step-by-step."),
    
    # Example 1
    ("human", "What is 15% of 80?"),
    ("assistant", """THINKING:
1. 15% means 15/100 = 0.15
2. Multiply: 80 × 0.15
3. 80 × 0.15 = 12

ANSWER: 12"""),
    
    # Example 2
    ("human", "If a train travels 60 mph for 2.5 hours, how far does it go?"),
    ("assistant", """THINKING:
1. Distance = Speed × Time
2. Speed = 60 mph
3. Time = 2.5 hours
4. Distance = 60 × 2.5 = 150 miles

ANSWER: 150 miles"""),
    
    # Actual question
    ("human", "{question}")
])
```

---

## 🔄 TOPIC 2: ReAct (Reason + Act)

### 🤔 What is ReAct?

ReAct interleaves **reasoning** (thinking about what to do) with **acting** (using tools) and **observing** (processing results). It's the most common pattern for tool-using agents.

```mermaid
flowchart TB
    subgraph ReAct["ReAct Loop"]
        A[Question] --> B[THOUGHT: What do I need?]
        B --> C[ACTION: Use a tool]
        C --> D[OBSERVATION: Tool result]
        D --> E{Enough info?}
        E -->|No| B
        E -->|Yes| F[THOUGHT: Final reasoning]
        F --> G[ANSWER]
    end
    
    style B fill:#fff9c4
    style C fill:#bbdefb
    style D fill:#c8e6c9
    style G fill:#a5d6a7
```

### 🔰 Example 1: ReAct Prompt Pattern

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.tools import tool
import re

# Define tools
@tool
def search(query: str) -> str:
    """Search for information on the web."""
    # Simulated search results
    return f"Search results for '{query}': AI agents are autonomous systems that can perceive, reason, and act."

@tool
def calculator(expression: str) -> str:
    """Calculate a mathematical expression."""
    try:
        return str(eval(expression))
    except:
        return "Error in calculation"

@tool
def lookup(topic: str) -> str:
    """Look up a topic in the knowledge base."""
    kb = {
        "langchain": "LangChain is a framework for building LLM applications.",
        "react": "ReAct combines reasoning and acting in an interleaved manner.",
        "agents": "AI agents can autonomously complete tasks using tools."
    }
    return kb.get(topic.lower(), f"No information found for {topic}")

tools = [search, calculator, lookup]

# ReAct prompt
react_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are an AI assistant that uses tools to answer questions.

Available tools:
{tools}

Follow this EXACT format for EVERY response:

Question: the input question
Thought: think about what to do
Action: tool_name
Action Input: input for the tool
Observation: tool result (will be filled by system)
... (repeat Thought/Action/Action Input/Observation as needed)
Thought: I now know the final answer
Final Answer: the final answer

Important rules:
- Always start with a Thought
- Only use tools from the list above
- Stop when you have enough information
- Always end with Final Answer"""),
    ("human", "Question: {question}")
])

def format_tools(tools):
    return "\n".join([f"- {t.name}: {t.description}" for t in tools])

# Simple ReAct executor
class SimpleReActAgent:
    def __init__(self, llm, tools, max_iterations=5):
        self.llm = llm
        self.tools = {t.name: t for t in tools}
        self.max_iterations = max_iterations
    
    def run(self, question: str) -> str:
        prompt = react_prompt.format(
            tools=format_tools(list(self.tools.values())),
            question=question
        )
        
        history = prompt
        
        for i in range(self.max_iterations):
            response = self.llm.invoke(history)
            history += response.content
            
            # Check for final answer
            if "Final Answer:" in response.content:
                match = re.search(r"Final Answer:\s*(.+?)(?:\n|$)", response.content, re.DOTALL)
                if match:
                    return match.group(1).strip()
            
            # Extract action
            action_match = re.search(r"Action:\s*(\w+)", response.content)
            input_match = re.search(r"Action Input:\s*(.+?)(?:\n|$)", response.content)
            
            if action_match and input_match:
                tool_name = action_match.group(1)
                tool_input = input_match.group(1).strip()
                
                if tool_name in self.tools:
                    observation = self.tools[tool_name].invoke(tool_input)
                    history += f"\nObservation: {observation}\n"
                else:
                    history += f"\nObservation: Unknown tool '{tool_name}'\n"
        
        return "Max iterations reached without final answer"

# Usage
llm = ChatOpenAI(model="gpt-4", temperature=0)
agent = SimpleReActAgent(llm, tools)

result = agent.run("What is LangChain and what is 15 * 23?")
print(result)
```

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant LLM
    participant Tools
    
    User->>Agent: What is LangChain and 15*23?
    
    Agent->>LLM: Generate thought
    LLM-->>Agent: Thought: Need to lookup LangChain
    
    Agent->>LLM: Generate action
    LLM-->>Agent: Action: lookup, Input: langchain
    
    Agent->>Tools: Execute lookup("langchain")
    Tools-->>Agent: "LangChain is a framework..."
    
    Agent->>LLM: Continue with observation
    LLM-->>Agent: Thought: Now calculate 15*23
    
    Agent->>Tools: Execute calculator("15*23")
    Tools-->>Agent: "345"
    
    Agent->>LLM: Continue with observation
    LLM-->>Agent: Final Answer: LangChain is a framework... and 15*23=345
    
    Agent-->>User: Final Answer
```

### 🔰 Example 2: ReAct with LangGraph

```python
from typing import TypedDict, Annotated, Sequence
from langchain_core.messages import BaseMessage, HumanMessage, AIMessage, ToolMessage
from langchain_openai import ChatOpenAI
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode

# State
class AgentState(TypedDict):
    messages: Annotated[Sequence[BaseMessage], add_messages]

# Tools
@tool
def web_search(query: str) -> str:
    """Search the web for current information."""
    return f"Results for '{query}': Found relevant information about the topic."

@tool
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return f"Weather in {city}: 22°C, sunny"

@tool
def calculate(expression: str) -> str:
    """Calculate a mathematical expression."""
    return str(eval(expression))

tools = [web_search, get_weather, calculate]

# LLM with tools
llm = ChatOpenAI(model="gpt-4").bind_tools(tools)

# Nodes
def agent_node(state: AgentState):
    """The reasoning node - decides what to do"""
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

def should_continue(state: AgentState):
    """Decide if we should continue to tools or end"""
    last_message = state["messages"][-1]
    
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "tools"
    return "end"

# Build graph
workflow = StateGraph(AgentState)

# Add nodes
workflow.add_node("agent", agent_node)
workflow.add_node("tools", ToolNode(tools))

# Set edges
workflow.set_entry_point("agent")
workflow.add_conditional_edges(
    "agent",
    should_continue,
    {"tools": "tools", "end": END}
)
workflow.add_edge("tools", "agent")  # Loop back after tools

# Compile
react_agent = workflow.compile()

# Use
result = react_agent.invoke({
    "messages": [HumanMessage(content="What's the weather in Tokyo and calculate 123 * 456")]
})

# Print the conversation
for msg in result["messages"]:
    print(f"{type(msg).__name__}: {msg.content[:100] if msg.content else msg.tool_calls}")
```

```mermaid
flowchart TB
    subgraph LangGraph["ReAct Agent Graph"]
        A[START] --> B[Agent Node]
        B --> C{Has Tool Calls?}
        C -->|Yes| D[Tool Node]
        D --> B
        C -->|No| E[END]
    end
    
    subgraph AgentNode["Agent Node"]
        F[LLM with bound tools]
        G[Generates thoughts + actions]
    end
    
    subgraph ToolNode["Tool Node"]
        H[Executes tool calls]
        I[Returns observations]
    end
    
    B --> AgentNode
    D --> ToolNode
    
    style C fill:#fff9c4
```

---

## 🪞 TOPIC 3: Self-Reflection

### 🤔 What is Self-Reflection?

Reflection allows an agent to **critique its own output** and improve it. This is essential for high-quality results.

```mermaid
flowchart TB
    subgraph Reflection["Self-Reflection Pattern"]
        A[Generate Initial Response]
        B[Critique Response]
        C{Good Enough?}
        D[Revise Response]
        E[Return Final Response]
        
        A --> B
        B --> C
        C -->|No| D
        D --> B
        C -->|Yes| E
    end
    
    style B fill:#fff9c4
    style E fill:#c8e6c9
```

### 🔰 Example 1: Basic Reflection Chain

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from pydantic import BaseModel, Field
from typing import List

llm = ChatOpenAI(model="gpt-4", temperature=0.7)

# Step 1: Generate initial response
generate_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a helpful assistant that writes high-quality content.
Write a detailed response to the user's request."""),
    ("human", "{request}")
])

# Step 2: Critique the response
critique_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a critical reviewer. Analyze the following response and identify:
1. Factual errors or inaccuracies
2. Missing important information
3. Clarity and organization issues
4. Areas that could be improved

Be specific and constructive in your critique."""),
    ("human", """Original request: {request}

Response to critique:
{response}

Provide your detailed critique:""")
])

# Step 3: Revise based on critique
revise_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are an expert editor. Revise the response based on the critique provided.
Maintain the good parts while addressing all the issues raised."""),
    ("human", """Original request: {request}

Original response:
{response}

Critique:
{critique}

Write an improved response:""")
])

# Reflection chain
class ReflectionChain:
    def __init__(self, max_iterations: int = 2):
        self.max_iterations = max_iterations
        self.generate_chain = generate_prompt | llm | StrOutputParser()
        self.critique_chain = critique_prompt | llm | StrOutputParser()
        self.revise_chain = revise_prompt | llm | StrOutputParser()
    
    def invoke(self, request: str) -> dict:
        # Generate initial response
        response = self.generate_chain.invoke({"request": request})
        
        history = [{
            "iteration": 0,
            "response": response,
            "critique": None
        }]
        
        for i in range(self.max_iterations):
            # Critique
            critique = self.critique_chain.invoke({
                "request": request,
                "response": response
            })
            
            # Check if critique indicates satisfaction
            if "no major issues" in critique.lower() or "excellent" in critique.lower():
                history[-1]["critique"] = critique
                break
            
            # Revise
            response = self.revise_chain.invoke({
                "request": request,
                "response": response,
                "critique": critique
            })
            
            history.append({
                "iteration": i + 1,
                "response": response,
                "critique": critique
            })
        
        return {
            "final_response": response,
            "iterations": len(history),
            "history": history
        }

# Usage
chain = ReflectionChain(max_iterations=2)
result = chain.invoke("Explain how neural networks learn, targeting a high school audience")

print(f"Iterations: {result['iterations']}")
print(f"Final Response:\n{result['final_response']}")
```

```mermaid
sequenceDiagram
    participant User
    participant Generator
    participant Critic
    participant Reviser
    
    User->>Generator: Request
    Generator-->>Critic: Initial Response
    
    Critic->>Critic: Analyze for issues
    Critic-->>Reviser: Critique
    
    Reviser->>Reviser: Improve response
    Reviser-->>Critic: Revised Response
    
    Critic->>Critic: Re-analyze
    Critic-->>User: Final Response (if good)
```

### 🔰 Example 2: Reflexion Pattern (with Memory)

```python
from typing import List, Optional
from pydantic import BaseModel
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

class ReflexionMemory(BaseModel):
    """Stores reflections for future reference"""
    task: str
    attempt: str
    reflection: str
    success: bool

class ReflexionAgent:
    """
    Reflexion agent that learns from past mistakes.
    Key insight: Store reflections in memory to avoid repeating errors.
    """
    
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4", temperature=0)
        self.memory: List[ReflexionMemory] = []
        
        self.action_prompt = ChatPromptTemplate.from_messages([
            ("system", """You are a problem-solving agent. 
            
Previous reflections on similar tasks (learn from these):
{reflections}

Solve the current task carefully, avoiding past mistakes."""),
            ("human", "Task: {task}")
        ])
        
        self.evaluate_prompt = ChatPromptTemplate.from_messages([
            ("system", "Evaluate if the following response correctly solves the task. Respond with 'SUCCESS' or 'FAILURE' and explain why."),
            ("human", "Task: {task}\nResponse: {response}")
        ])
        
        self.reflect_prompt = ChatPromptTemplate.from_messages([
            ("system", """You are reflecting on a failed attempt. Analyze what went wrong and provide:
1. What was incorrect
2. Why it was incorrect
3. How to do better next time

Be specific and actionable."""),
            ("human", "Task: {task}\nFailed attempt: {attempt}\nEvaluation: {evaluation}")
        ])
    
    def get_relevant_reflections(self, task: str) -> str:
        """Get past reflections relevant to current task"""
        if not self.memory:
            return "No previous reflections."
        
        # In production, use embeddings for similarity search
        relevant = [m for m in self.memory if not m.success][-3:]  # Last 3 failures
        
        if not relevant:
            return "No relevant reflections found."
        
        return "\n\n".join([
            f"Task: {m.task}\nMistake: {m.attempt[:200]}...\nLesson: {m.reflection}"
            for m in relevant
        ])
    
    def run(self, task: str, max_attempts: int = 3) -> str:
        """Run with reflection loop"""
        
        for attempt in range(max_attempts):
            # Get relevant past reflections
            reflections = self.get_relevant_reflections(task)
            
            # Generate response
            response = (self.action_prompt | self.llm).invoke({
                "task": task,
                "reflections": reflections
            }).content
            
            # Evaluate
            evaluation = (self.evaluate_prompt | self.llm).invoke({
                "task": task,
                "response": response
            }).content
            
            if "SUCCESS" in evaluation.upper():
                # Store successful pattern
                self.memory.append(ReflexionMemory(
                    task=task,
                    attempt=response,
                    reflection="Successful approach",
                    success=True
                ))
                return response
            
            # Reflect on failure
            reflection = (self.reflect_prompt | self.llm).invoke({
                "task": task,
                "attempt": response,
                "evaluation": evaluation
            }).content
            
            # Store reflection
            self.memory.append(ReflexionMemory(
                task=task,
                attempt=response,
                reflection=reflection,
                success=False
            ))
            
            print(f"Attempt {attempt + 1} failed. Reflecting...")
        
        return f"Failed after {max_attempts} attempts. Last response: {response}"

# Usage
agent = ReflexionAgent()

# First task - might fail initially
result1 = agent.run("Write a Python function to find the nth Fibonacci number efficiently")
print(result1)

# Second similar task - will use reflections from first
result2 = agent.run("Write a Python function to calculate factorial efficiently")
print(result2)
```

```mermaid
flowchart TB
    subgraph Reflexion["Reflexion Pattern"]
        A[Task] --> B[Generate Action]
        B --> C[Execute/Evaluate]
        C --> D{Success?}
        D -->|Yes| E[Store Success Pattern]
        D -->|No| F[Reflect on Failure]
        F --> G[Store Reflection in Memory]
        G --> B
        E --> H[Return Result]
    end
    
    subgraph Memory["Memory Store"]
        I[Past Failures]
        J[Reflections]
        K[Success Patterns]
    end
    
    G --> I
    G --> J
    E --> K
    I --> B
    J --> B
    
    style D fill:#fff9c4
    style Memory fill:#e3f2fd
```

---

## 📋 TOPIC 4: Plan-and-Execute

### 🤔 What is Plan-and-Execute?

This pattern **creates a complete plan first**, then executes steps one by one. Good for complex, multi-step tasks.

```mermaid
flowchart TB
    subgraph PlanExecute["Plan-and-Execute Pattern"]
        A[Task] --> B[Create Full Plan]
        B --> C[Step 1]
        C --> D[Step 2]
        D --> E[Step 3]
        E --> F[...]
        F --> G[Final Step]
        G --> H[Compile Result]
    end
    
    subgraph Replanning["Optional Replanning"]
        I{Step Failed?}
        J[Replan Remaining Steps]
    end
    
    C --> I
    D --> I
    I -->|Yes| J
    J --> B
    I -->|No| D
    
    style B fill:#fff9c4
    style Replanning fill:#ffcdd2
```

### 🔰 Example: Plan-and-Execute Agent

```python
from typing import List, TypedDict, Optional
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from pydantic import BaseModel, Field
from langgraph.graph import StateGraph, END

# Models for structured output
class Step(BaseModel):
    """A single step in the plan"""
    step_number: int
    description: str
    tool_to_use: Optional[str] = None
    expected_output: str

class Plan(BaseModel):
    """Complete plan for a task"""
    goal: str
    steps: List[Step]
    estimated_complexity: str = Field(description="low, medium, or high")

class PlanExecuteState(TypedDict):
    """State for the plan-execute agent"""
    task: str
    plan: Optional[Plan]
    current_step: int
    step_results: List[str]
    final_result: Optional[str]

# LLM
llm = ChatOpenAI(model="gpt-4", temperature=0)

# Planner
plan_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a planning expert. Create a detailed step-by-step plan for the given task.

Available tools: search, calculator, code_executor

Create a plan with clear, actionable steps. Each step should be atomic and achievable."""),
    ("human", "Create a plan for: {task}")
])

planner = plan_prompt | llm.with_structured_output(Plan)

# Executor
execute_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are executing a step in a plan.

Overall goal: {goal}
Previous results: {previous_results}

Execute the current step and provide the result."""),
    ("human", "Execute step {step_number}: {step_description}")
])

# Replanner
replan_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are replanning after encountering an issue.

Original plan: {original_plan}
Completed steps: {completed_steps}
Issue encountered: {issue}

Create a revised plan to complete the remaining work."""),
    ("human", "Replan to achieve: {goal}")
])

# Graph nodes
def create_plan(state: PlanExecuteState) -> PlanExecuteState:
    """Create initial plan"""
    plan = planner.invoke({"task": state["task"]})
    return {
        "plan": plan,
        "current_step": 0,
        "step_results": []
    }

def execute_step(state: PlanExecuteState) -> PlanExecuteState:
    """Execute current step"""
    plan = state["plan"]
    current = state["current_step"]
    
    if current >= len(plan.steps):
        return state
    
    step = plan.steps[current]
    
    # Execute step (simplified - would use actual tools)
    result = (execute_prompt | llm).invoke({
        "goal": plan.goal,
        "previous_results": "\n".join(state["step_results"]),
        "step_number": step.step_number,
        "step_description": step.description
    }).content
    
    return {
        "current_step": current + 1,
        "step_results": state["step_results"] + [f"Step {step.step_number}: {result}"]
    }

def compile_result(state: PlanExecuteState) -> PlanExecuteState:
    """Compile final result from all step results"""
    compile_prompt = ChatPromptTemplate.from_template(
        """Compile these step results into a final answer for: {task}

Results:
{results}

Final Answer:"""
    )
    
    final = (compile_prompt | llm).invoke({
        "task": state["task"],
        "results": "\n\n".join(state["step_results"])
    }).content
    
    return {"final_result": final}

def should_continue(state: PlanExecuteState) -> str:
    """Check if we should continue executing or compile results"""
    if state["current_step"] >= len(state["plan"].steps):
        return "compile"
    return "execute"

# Build graph
workflow = StateGraph(PlanExecuteState)

workflow.add_node("plan", create_plan)
workflow.add_node("execute", execute_step)
workflow.add_node("compile", compile_result)

workflow.set_entry_point("plan")
workflow.add_edge("plan", "execute")
workflow.add_conditional_edges(
    "execute",
    should_continue,
    {"execute": "execute", "compile": "compile"}
)
workflow.add_edge("compile", END)

plan_execute_agent = workflow.compile()

# Usage
result = plan_execute_agent.invoke({
    "task": "Research the top 3 AI frameworks in 2024, compare their features, and recommend one for building agents",
    "plan": None,
    "current_step": 0,
    "step_results": [],
    "final_result": None
})

print("Plan:")
for step in result["plan"].steps:
    print(f"  {step.step_number}. {step.description}")

print(f"\nFinal Result:\n{result['final_result']}")
```

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> Executing
    Executing --> Executing: More steps
    Executing --> Compiling: All steps done
    Compiling --> [*]
    
    Executing --> Replanning: Step failed
    Replanning --> Executing
```

---

## ⚡ TOPIC 5: ReWOO (Reasoning WithOut Observation)

### 🤔 What is ReWOO?

ReWOO plans **all tool calls upfront** without waiting for observations. This enables parallel execution and reduces latency.

```mermaid
flowchart TB
    subgraph ReAct["ReAct (Sequential)"]
        A1[Think] --> B1[Act]
        B1 --> C1[Observe]
        C1 --> A1
    end
    
    subgraph ReWOO["ReWOO (Parallel)"]
        A2[Plan all actions] --> B2[Execute all in parallel]
        B2 --> C2[Combine results]
        C2 --> D2[Synthesize answer]
    end
    
    style ReAct fill:#ffcdd2
    style ReWOO fill:#c8e6c9
```

### 🔰 Example: ReWOO Implementation

```python
from typing import List, Dict, Any
from pydantic import BaseModel
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
import asyncio

class PlannedAction(BaseModel):
    """A planned action with dependencies"""
    id: str
    tool: str
    input: str
    depends_on: List[str] = []  # IDs of actions this depends on

class ReWOOPlan(BaseModel):
    """Complete plan with all actions"""
    actions: List[PlannedAction]
    synthesis_instruction: str

llm = ChatOpenAI(model="gpt-4", temperature=0)

# Planner that creates all actions upfront
plan_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a planner that creates a complete execution plan upfront.

Available tools:
- search: Search the web
- calculate: Do math
- lookup: Look up facts

Create a plan where each action has a unique ID (E1, E2, etc.).
Actions can reference other actions' results using #E1, #E2, etc.
Plan ALL actions needed, without waiting for results.

Example plan for "What is the population of France times 2?":
- E1: search("population of France")
- E2: calculate("#E1 * 2")  // Uses result of E1
- Synthesis: Use E2 to answer the question"""),
    ("human", "Create a complete plan for: {task}")
])

planner = plan_prompt | llm.with_structured_output(ReWOOPlan)

class ReWOOAgent:
    def __init__(self):
        self.tools = {
            "search": lambda q: f"Search result: Information about {q}",
            "calculate": lambda e: str(eval(e.replace("#", ""))),  # Simplified
            "lookup": lambda t: f"Fact about {t}: Some relevant information"
        }
    
    async def execute_action(self, action: PlannedAction, results: Dict[str, str]) -> str:
        """Execute a single action, substituting previous results"""
        input_text = action.input
        
        # Substitute references to previous results
        for ref_id, ref_result in results.items():
            input_text = input_text.replace(f"#{ref_id}", ref_result)
        
        # Execute tool
        if action.tool in self.tools:
            return self.tools[action.tool](input_text)
        return f"Unknown tool: {action.tool}"
    
    async def execute_plan(self, plan: ReWOOPlan) -> Dict[str, str]:
        """Execute all actions, respecting dependencies"""
        results = {}
        remaining = list(plan.actions)
        
        while remaining:
            # Find actions whose dependencies are satisfied
            ready = [a for a in remaining if all(d in results for d in a.depends_on)]
            
            if not ready:
                raise Exception("Circular dependency detected")
            
            # Execute ready actions in parallel
            tasks = [self.execute_action(a, results) for a in ready]
            action_results = await asyncio.gather(*tasks)
            
            # Store results
            for action, result in zip(ready, action_results):
                results[action.id] = result
            
            # Remove completed actions
            remaining = [a for a in remaining if a not in ready]
        
        return results
    
    async def run(self, task: str) -> str:
        """Run the ReWOO agent"""
        # Plan all actions
        plan = planner.invoke({"task": task})
        
        print("Planned actions:")
        for action in plan.actions:
            deps = f" (depends on: {action.depends_on})" if action.depends_on else ""
            print(f"  {action.id}: {action.tool}({action.input}){deps}")
        
        # Execute all actions
        results = await self.execute_plan(plan)
        
        print("\nResults:")
        for id, result in results.items():
            print(f"  {id}: {result}")
        
        # Synthesize final answer
        synthesis_prompt = ChatPromptTemplate.from_template(
            """Based on these results, answer the original question.

Question: {task}

Results:
{results}

Synthesis instruction: {instruction}

Answer:"""
        )
        
        answer = (synthesis_prompt | llm).invoke({
            "task": task,
            "results": "\n".join(f"{k}: {v}" for k, v in results.items()),
            "instruction": plan.synthesis_instruction
        }).content
        
        return answer

# Usage
agent = ReWOOAgent()

async def main():
    result = await agent.run(
        "Search for the population of Tokyo and New York, then calculate which is larger"
    )
    print(f"\nFinal Answer: {result}")

asyncio.run(main())
```

```mermaid
flowchart TB
    subgraph Planning["Planning Phase"]
        A[Task] --> B[Plan all actions]
        B --> C["E1: search(Tokyo population)"]
        B --> D["E2: search(NY population)"]
        B --> E["E3: calculate(compare #E1, #E2)"]
    end
    
    subgraph Execution["Parallel Execution"]
        C --> F[Execute E1]
        D --> G[Execute E2]
        F --> H[E3 waits for E1, E2]
        G --> H
        H --> I[Execute E3]
    end
    
    subgraph Synthesis["Synthesis"]
        I --> J[Combine results]
        J --> K[Generate answer]
    end
    
    style Execution fill:#c8e6c9
```

---

## 🆚 TOPIC 6: Pattern Comparison

```mermaid
flowchart TB
    subgraph Patterns["When to Use Each Pattern"]
        A["Chain-of-Thought"] --> A1["Complex reasoning<br>Math problems<br>Logic puzzles"]
        
        B["ReAct"] --> B1["Dynamic tool use<br>Unknown # of steps<br>Adaptive tasks"]
        
        C["Reflection"] --> C1["Quality critical<br>Code generation<br>Writing tasks"]
        
        D["Plan-and-Execute"] --> D1["Multi-step tasks<br>Research projects<br>Known workflow"]
        
        E["ReWOO"] --> E1["Parallelizable tasks<br>Latency sensitive<br>Independent subtasks"]
    end
    
    style A fill:#b2dfdb
    style B fill:#bbdefb
    style C fill:#fff9c4
    style D fill:#ffccbc
    style E fill:#e1bee7
```

### Comparison Table

| Pattern | LLM Calls | Latency | Adaptability | Best For |
|---------|-----------|---------|--------------|----------|
| **CoT** | 1 | Low | N/A | Pure reasoning |
| **ReAct** | N (iterative) | High | Very High | Dynamic tasks |
| **Reflection** | 2-3x base | Medium-High | Medium | Quality output |
| **Plan-Execute** | N+1 | Medium | Medium | Structured tasks |
| **ReWOO** | 2 | Low | Low | Parallel tasks |

### 🔰 Decision Tree

```mermaid
flowchart TB
    A{Task Type?}
    
    A -->|Pure reasoning| B[Chain-of-Thought]
    A -->|Uses tools| C{Known steps?}
    
    C -->|No| D{Quality critical?}
    C -->|Yes| E{Can parallelize?}
    
    D -->|Yes| F[ReAct + Reflection]
    D -->|No| G[ReAct]
    
    E -->|Yes| H[ReWOO]
    E -->|No| I[Plan-and-Execute]
    
    style B fill:#b2dfdb
    style G fill:#bbdefb
    style F fill:#fff9c4
    style I fill:#ffccbc
    style H fill:#e1bee7
```

---

## 🎯 Reasoning Patterns Summary

```mermaid
mindmap
  root((Reasoning Patterns))
    Chain-of-Thought
      Step-by-step thinking
      Few-shot examples
      Improved accuracy
    ReAct
      Think-Act-Observe loop
      Dynamic tool selection
      Most common pattern
    Self-Reflection
      Generate-Critique-Revise
      Quality improvement
      Learning from mistakes
    Plan-and-Execute
      Upfront planning
      Step-by-step execution
      Optional replanning
    ReWOO
      Plan all actions first
      Parallel execution
      Lower latency
```

### ✅ Key Takeaways

| Pattern | Key Insight |
|---------|-------------|
| **CoT** | "Think step by step" dramatically improves reasoning |
| **ReAct** | Interleave thinking and acting for adaptive behavior |
| **Reflection** | Self-critique catches errors humans would miss |
| **Plan-Execute** | Planning first reduces wasted effort |
| **ReWOO** | Parallel execution when observations aren't needed between steps |

---

> **Next Section**: Portfolio Projects and Interview Preparation

---

# 📍 SECTION 9: PORTFOLIO PROJECTS & INTERVIEW PREPARATION

## 🎯 Building a Strong Portfolio

Your portfolio is your proof of competence. For Agentic AI roles, you need projects that demonstrate **autonomous agent capabilities**, not just basic LLM wrappers.

```mermaid
flowchart TB
    subgraph Portfolio["Portfolio Strategy"]
        A[Foundation Project<br>RAG Chatbot] --> B[Intermediate Project<br>Multi-Agent System]
        B --> C[Advanced Project<br>Production Agent]
        C --> D[Showcase Project<br>Original Innovation]
    end
    
    subgraph Skills["Skills Demonstrated"]
        A --> A1[LangChain, Embeddings, Vector DB]
        B --> B1[Agent Orchestration, Tool Use]
        C --> C1[MCP, Deployment, Monitoring]
        D --> D1[Creativity, Problem Solving]
    end
    
    style A fill:#c8e6c9
    style B fill:#bbdefb
    style C fill:#fff9c4
    style D fill:#ffccbc
```

---

## 🚀 PROJECT 1: RAG-Powered Research Assistant

### Project Overview

Build a **research assistant** that can answer questions from uploaded documents with citations.

```mermaid
flowchart LR
    subgraph Input["Document Input"]
        A[PDF Upload]
        B[Web URLs]
        C[Text Files]
    end
    
    subgraph Processing["Processing Pipeline"]
        D[Document Loader]
        E[Text Splitter]
        F[Embeddings]
        G[Vector Store]
    end
    
    subgraph Query["Query System"]
        H[User Question]
        I[Semantic Search]
        J[Context Assembly]
        K[LLM Response]
        L[Citations]
    end
    
    A & B & C --> D --> E --> F --> G
    H --> I --> G
    G --> J --> K --> L
    
    style L fill:#c8e6c9
```

### Complete Implementation

```python
# research_assistant/main.py
import os
from typing import List, Optional
from fastapi import FastAPI, UploadFile, File, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import chromadb
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_community.document_loaders import PyPDFLoader, WebBaseLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough
import tempfile
import hashlib

app = FastAPI(title="Research Assistant API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

# Initialize components
embeddings = OpenAIEmbeddings()
llm = ChatOpenAI(model="gpt-4", temperature=0)
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
    separators=["\n\n", "\n", ". ", " ", ""]
)

# Persistent vector store
chroma_client = chromadb.PersistentClient(path="./chroma_db")
vector_store = Chroma(
    client=chroma_client,
    collection_name="research_docs",
    embedding_function=embeddings
)

# Models
class QueryRequest(BaseModel):
    question: str
    top_k: int = 5
    include_sources: bool = True

class Source(BaseModel):
    content: str
    metadata: dict
    relevance_score: float

class QueryResponse(BaseModel):
    answer: str
    sources: List[Source]
    confidence: str

class UploadResponse(BaseModel):
    message: str
    document_id: str
    chunks_created: int

# RAG Prompt
rag_prompt = ChatPromptTemplate.from_messages([
    ("system", """You are a helpful research assistant. Answer questions based ONLY on the provided context.

Rules:
1. Only use information from the context below
2. If the context doesn't contain the answer, say "I couldn't find this information in the provided documents"
3. Cite your sources using [Source N] notation
4. Be precise and factual

Context:
{context}"""),
    ("human", "{question}")
])

def format_docs_with_sources(docs) -> str:
    """Format documents with source numbers"""
    formatted = []
    for i, doc in enumerate(docs, 1):
        source_info = doc.metadata.get("source", "Unknown")
        formatted.append(f"[Source {i}] (From: {source_info})\n{doc.page_content}")
    return "\n\n---\n\n".join(formatted)

@app.post("/upload/pdf", response_model=UploadResponse)
async def upload_pdf(file: UploadFile = File(...)):
    """Upload and process a PDF document"""
    if not file.filename.endswith(".pdf"):
        raise HTTPException(400, "Only PDF files are supported")
    
    # Save temporarily
    with tempfile.NamedTemporaryFile(delete=False, suffix=".pdf") as tmp:
        content = await file.read()
        tmp.write(content)
        tmp_path = tmp.name
    
    try:
        # Load PDF
        loader = PyPDFLoader(tmp_path)
        documents = loader.load()
        
        # Generate document ID
        doc_id = hashlib.md5(content).hexdigest()[:12]
        
        # Add metadata
        for doc in documents:
            doc.metadata["source"] = file.filename
            doc.metadata["doc_id"] = doc_id
        
        # Split into chunks
        chunks = text_splitter.split_documents(documents)
        
        # Add to vector store
        vector_store.add_documents(chunks)
        
        return UploadResponse(
            message=f"Successfully processed {file.filename}",
            document_id=doc_id,
            chunks_created=len(chunks)
        )
    
    finally:
        os.unlink(tmp_path)

@app.post("/upload/url", response_model=UploadResponse)
async def upload_url(url: str):
    """Process a web page"""
    try:
        loader = WebBaseLoader(url)
        documents = loader.load()
        
        doc_id = hashlib.md5(url.encode()).hexdigest()[:12]
        
        for doc in documents:
            doc.metadata["source"] = url
            doc.metadata["doc_id"] = doc_id
        
        chunks = text_splitter.split_documents(documents)
        vector_store.add_documents(chunks)
        
        return UploadResponse(
            message=f"Successfully processed {url}",
            document_id=doc_id,
            chunks_created=len(chunks)
        )
    
    except Exception as e:
        raise HTTPException(400, f"Failed to process URL: {str(e)}")

@app.post("/query", response_model=QueryResponse)
async def query_documents(request: QueryRequest):
    """Query the research assistant"""
    
    # Retrieve relevant documents
    docs_with_scores = vector_store.similarity_search_with_score(
        request.question,
        k=request.top_k
    )
    
    if not docs_with_scores:
        return QueryResponse(
            answer="No documents have been uploaded yet. Please upload some documents first.",
            sources=[],
            confidence="none"
        )
    
    docs = [doc for doc, _ in docs_with_scores]
    scores = [score for _, score in docs_with_scores]
    
    # Build context
    context = format_docs_with_sources(docs)
    
    # Generate response
    chain = rag_prompt | llm | StrOutputParser()
    answer = chain.invoke({
        "context": context,
        "question": request.question
    })
    
    # Prepare sources
    sources = []
    if request.include_sources:
        for doc, score in docs_with_scores:
            sources.append(Source(
                content=doc.page_content[:500] + "..." if len(doc.page_content) > 500 else doc.page_content,
                metadata=doc.metadata,
                relevance_score=round(1 - score, 3)  # Convert distance to similarity
            ))
    
    # Determine confidence based on scores
    avg_score = sum(scores) / len(scores)
    if avg_score < 0.3:
        confidence = "high"
    elif avg_score < 0.5:
        confidence = "medium"
    else:
        confidence = "low"
    
    return QueryResponse(
        answer=answer,
        sources=sources,
        confidence=confidence
    )

@app.get("/documents")
async def list_documents():
    """List all uploaded documents"""
    collection = chroma_client.get_collection("research_docs")
    
    # Get unique document IDs
    results = collection.get(include=["metadatas"])
    
    docs = {}
    for metadata in results["metadatas"]:
        doc_id = metadata.get("doc_id", "unknown")
        source = metadata.get("source", "unknown")
        if doc_id not in docs:
            docs[doc_id] = {"doc_id": doc_id, "source": source, "chunks": 0}
        docs[doc_id]["chunks"] += 1
    
    return list(docs.values())

@app.delete("/documents/{doc_id}")
async def delete_document(doc_id: str):
    """Delete a document and its chunks"""
    collection = chroma_client.get_collection("research_docs")
    
    # Find all chunks with this doc_id
    results = collection.get(
        where={"doc_id": doc_id},
        include=["metadatas"]
    )
    
    if not results["ids"]:
        raise HTTPException(404, "Document not found")
    
    collection.delete(ids=results["ids"])
    
    return {"message": f"Deleted {len(results['ids'])} chunks", "doc_id": doc_id}

# Health check
@app.get("/health")
async def health():
    return {"status": "healthy", "model": "gpt-4"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

```mermaid
sequenceDiagram
    participant User
    participant API
    participant VectorDB
    participant LLM
    
    Note over User,LLM: Document Upload Flow
    User->>API: POST /upload/pdf
    API->>API: Parse PDF
    API->>API: Split into chunks
    API->>VectorDB: Store embeddings
    API-->>User: Upload confirmation
    
    Note over User,LLM: Query Flow
    User->>API: POST /query
    API->>VectorDB: Similarity search
    VectorDB-->>API: Relevant chunks
    API->>LLM: Context + Question
    LLM-->>API: Answer with citations
    API-->>User: Response + Sources
```

### Frontend (Streamlit)

```python
# research_assistant/frontend.py
import streamlit as st
import requests

API_URL = "http://localhost:8000"

st.set_page_config(page_title="Research Assistant", page_icon="📚", layout="wide")

st.title("📚 Research Assistant")
st.markdown("Upload documents and ask questions about them!")

# Sidebar for uploads
with st.sidebar:
    st.header("📁 Document Management")
    
    # PDF Upload
    uploaded_file = st.file_uploader("Upload PDF", type=["pdf"])
    if uploaded_file:
        if st.button("Process PDF"):
            with st.spinner("Processing..."):
                files = {"file": (uploaded_file.name, uploaded_file.read(), "application/pdf")}
                response = requests.post(f"{API_URL}/upload/pdf", files=files)
                if response.ok:
                    st.success(f"✅ {response.json()['message']}")
                else:
                    st.error(f"❌ {response.json()['detail']}")
    
    # URL Upload
    url = st.text_input("Or enter a URL")
    if url and st.button("Process URL"):
        with st.spinner("Processing..."):
            response = requests.post(f"{API_URL}/upload/url", params={"url": url})
            if response.ok:
                st.success(f"✅ {response.json()['message']}")
            else:
                st.error(f"❌ {response.json()['detail']}")
    
    # Show documents
    st.divider()
    st.subheader("📄 Uploaded Documents")
    docs_response = requests.get(f"{API_URL}/documents")
    if docs_response.ok:
        docs = docs_response.json()
        for doc in docs:
            col1, col2 = st.columns([3, 1])
            with col1:
                st.text(f"📄 {doc['source'][:30]}...")
            with col2:
                if st.button("🗑️", key=doc['doc_id']):
                    requests.delete(f"{API_URL}/documents/{doc['doc_id']}")
                    st.rerun()

# Main chat interface
st.header("💬 Ask Questions")

# Initialize chat history
if "messages" not in st.session_state:
    st.session_state.messages = []

# Display chat history
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])
        if "sources" in message:
            with st.expander("📖 Sources"):
                for i, source in enumerate(message["sources"], 1):
                    st.markdown(f"**Source {i}** (Score: {source['relevance_score']})")
                    st.text(source["content"][:300] + "...")

# Chat input
if question := st.chat_input("Ask about your documents..."):
    # Add user message
    st.session_state.messages.append({"role": "user", "content": question})
    with st.chat_message("user"):
        st.markdown(question)
    
    # Get response
    with st.chat_message("assistant"):
        with st.spinner("Thinking..."):
            response = requests.post(
                f"{API_URL}/query",
                json={"question": question, "top_k": 5}
            )
            
            if response.ok:
                data = response.json()
                st.markdown(data["answer"])
                
                # Show confidence
                confidence_colors = {"high": "🟢", "medium": "🟡", "low": "🔴"}
                st.caption(f"Confidence: {confidence_colors.get(data['confidence'], '⚪')} {data['confidence']}")
                
                # Show sources
                if data["sources"]:
                    with st.expander("📖 Sources"):
                        for i, source in enumerate(data["sources"], 1):
                            st.markdown(f"**Source {i}** (Relevance: {source['relevance_score']})")
                            st.text(source["content"][:300] + "...")
                
                # Save to history
                st.session_state.messages.append({
                    "role": "assistant",
                    "content": data["answer"],
                    "sources": data["sources"]
                })
            else:
                st.error("Failed to get response")
```

---

## 🤖 PROJECT 2: Multi-Agent Code Review System

### Project Overview

Build a **code review system** with specialized agents that collaborate to review code.

```mermaid
flowchart TB
    subgraph Input["Code Input"]
        A[Pull Request / Code Snippet]
    end
    
    subgraph Agents["Specialized Agents"]
        B[Security Reviewer<br>🔒]
        C[Performance Analyst<br>⚡]
        D[Style Checker<br>🎨]
        E[Logic Reviewer<br>🧠]
    end
    
    subgraph Orchestrator["Review Orchestrator"]
        F[Aggregate Findings]
        G[Prioritize Issues]
        H[Generate Report]
    end
    
    A --> B & C & D & E
    B & C & D & E --> F --> G --> H
    
    style F fill:#fff9c4
```

### Complete Implementation

```python
# code_review_agents/main.py
from typing import List, TypedDict, Annotated, Literal
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
import json

# Models
class CodeIssue(BaseModel):
    severity: Literal["critical", "warning", "info"] = Field(description="Issue severity")
    category: str = Field(description="Issue category")
    line_number: int | None = Field(default=None, description="Line number if applicable")
    description: str = Field(description="Issue description")
    suggestion: str = Field(description="How to fix")

class AgentReview(BaseModel):
    agent_name: str
    issues: List[CodeIssue]
    summary: str
    score: int = Field(ge=0, le=100, description="Score out of 100")

class ReviewState(TypedDict):
    code: str
    language: str
    reviews: List[AgentReview]
    final_report: str | None

# LLM
llm = ChatOpenAI(model="gpt-4", temperature=0)

# Agent prompts
SECURITY_PROMPT = """You are a security expert reviewing code for vulnerabilities.

Look for:
- SQL injection vulnerabilities
- XSS vulnerabilities
- Hardcoded secrets/credentials
- Insecure authentication
- Input validation issues
- Unsafe deserialization
- Path traversal vulnerabilities

Code to review ({language}):
```{language}
{code}
```

Provide your security review."""

PERFORMANCE_PROMPT = """You are a performance expert reviewing code for efficiency issues.

Look for:
- N+1 query problems
- Unnecessary loops or iterations
- Memory leaks
- Inefficient algorithms (O(n²) when O(n) possible)
- Missing caching opportunities
- Blocking operations in async code
- Large object allocations

Code to review ({language}):
```{language}
{code}
```

Provide your performance review."""

STYLE_PROMPT = """You are a code style expert reviewing for best practices.

Look for:
- Naming conventions
- Code organization
- Documentation/comments
- DRY violations
- Magic numbers/strings
- Function length
- Consistent formatting

Code to review ({language}):
```{language}
{code}
```

Provide your style review."""

LOGIC_PROMPT = """You are a senior developer reviewing code logic and correctness.

Look for:
- Logic errors and bugs
- Edge cases not handled
- Error handling issues
- Race conditions
- Off-by-one errors
- Null/undefined handling
- Type mismatches

Code to review ({language}):
```{language}
{code}
```

Provide your logic review."""

def create_reviewer_node(prompt_template: str, agent_name: str):
    """Factory to create reviewer nodes"""
    
    prompt = ChatPromptTemplate.from_messages([
        ("system", prompt_template),
        ("human", "Review this code thoroughly.")
    ])
    
    chain = prompt | llm.with_structured_output(AgentReview)
    
    def reviewer_node(state: ReviewState) -> ReviewState:
        review = chain.invoke({
            "code": state["code"],
            "language": state["language"]
        })
        review.agent_name = agent_name
        return {"reviews": state["reviews"] + [review]}
    
    return reviewer_node

def orchestrator_node(state: ReviewState) -> ReviewState:
    """Aggregate all reviews into final report"""
    
    report_prompt = ChatPromptTemplate.from_messages([
        ("system", """You are a lead code reviewer. Aggregate the reviews from different specialists 
and create a unified code review report.

Prioritize issues by severity (critical > warning > info).
Highlight the most important findings.
Provide an overall assessment and recommendation.

Format the report in Markdown."""),
        ("human", """Reviews from specialists:

{reviews}

Create a comprehensive code review report.""")
    ])
    
    reviews_text = ""
    for review in state["reviews"]:
        reviews_text += f"\n## {review.agent_name} (Score: {review.score}/100)\n"
        reviews_text += f"Summary: {review.summary}\n"
        for issue in review.issues:
            reviews_text += f"- [{issue.severity.upper()}] {issue.description}\n"
    
    chain = report_prompt | llm
    report = chain.invoke({"reviews": reviews_text})
    
    return {"final_report": report.content}

# Build the multi-agent graph
def build_code_review_graph():
    workflow = StateGraph(ReviewState)
    
    # Add reviewer nodes
    workflow.add_node("security", create_reviewer_node(SECURITY_PROMPT, "Security Reviewer"))
    workflow.add_node("performance", create_reviewer_node(PERFORMANCE_PROMPT, "Performance Analyst"))
    workflow.add_node("style", create_reviewer_node(STYLE_PROMPT, "Style Checker"))
    workflow.add_node("logic", create_reviewer_node(LOGIC_PROMPT, "Logic Reviewer"))
    workflow.add_node("orchestrator", orchestrator_node)
    
    # Parallel review execution
    workflow.set_entry_point("security")
    
    # All reviewers run, then orchestrator
    workflow.add_edge("security", "performance")
    workflow.add_edge("performance", "style")
    workflow.add_edge("style", "logic")
    workflow.add_edge("logic", "orchestrator")
    workflow.add_edge("orchestrator", END)
    
    return workflow.compile()

# API
from fastapi import FastAPI
from pydantic import BaseModel as PydanticBaseModel

app = FastAPI(title="Code Review Agents")

class CodeReviewRequest(PydanticBaseModel):
    code: str
    language: str = "python"

class CodeReviewResponse(PydanticBaseModel):
    reviews: List[dict]
    final_report: str
    overall_score: float

review_graph = build_code_review_graph()

@app.post("/review", response_model=CodeReviewResponse)
async def review_code(request: CodeReviewRequest):
    """Submit code for multi-agent review"""
    
    result = review_graph.invoke({
        "code": request.code,
        "language": request.language,
        "reviews": [],
        "final_report": None
    })
    
    # Calculate overall score
    scores = [r.score for r in result["reviews"]]
    overall_score = sum(scores) / len(scores) if scores else 0
    
    return CodeReviewResponse(
        reviews=[r.model_dump() for r in result["reviews"]],
        final_report=result["final_report"],
        overall_score=overall_score
    )

# Example usage
if __name__ == "__main__":
    sample_code = '''
def get_user(user_id):
    query = f"SELECT * FROM users WHERE id = {user_id}"  # SQL injection!
    result = db.execute(query)
    
    users = []
    for row in result:
        user = User(row)
        user.orders = db.execute(f"SELECT * FROM orders WHERE user_id = {row.id}")  # N+1
        users.append(user)
    
    API_KEY = "sk-1234567890abcdef"  # Hardcoded secret!
    
    return users
'''
    
    result = review_graph.invoke({
        "code": sample_code,
        "language": "python",
        "reviews": [],
        "final_report": None
    })
    
    print(result["final_report"])
```

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Security
    participant Performance
    participant Style
    participant Logic
    participant Orchestrator
    
    User->>API: Submit code
    
    par Parallel Reviews
        API->>Security: Review for vulnerabilities
        API->>Performance: Review for efficiency
        API->>Style: Review for best practices
        API->>Logic: Review for correctness
    end
    
    Security-->>Orchestrator: Security findings
    Performance-->>Orchestrator: Performance findings
    Style-->>Orchestrator: Style findings
    Logic-->>Orchestrator: Logic findings
    
    Orchestrator->>Orchestrator: Aggregate & prioritize
    Orchestrator-->>API: Final report
    API-->>User: Complete review
```

---

## 🔬 PROJECT 3: Autonomous Research Agent with MCP

### Project Overview

Build a **research agent** that can search the web, read papers, and synthesize findings.

```mermaid
flowchart TB
    subgraph Tools["MCP Tools"]
        A[Web Search]
        B[Paper Database]
        C[Note Taking]
        D[Citation Manager]
    end
    
    subgraph Agent["Research Agent"]
        E[Query Understanding]
        F[Research Planning]
        G[Information Gathering]
        H[Synthesis & Writing]
    end
    
    subgraph Output["Deliverables"]
        I[Research Summary]
        J[Key Findings]
        K[Citations]
        L[Further Questions]
    end
    
    Tools --> Agent --> Output
    
    style Agent fill:#bbdefb
```

### Complete Implementation

```python
# research_agent/mcp_server.py
"""MCP Server for Research Tools"""
from mcp.server import Server
from mcp.types import Tool, TextContent
import httpx
from typing import Any
import json

server = Server("research-tools")

# Simulated databases (in production, use real APIs)
PAPER_DB = {
    "attention": {
        "title": "Attention Is All You Need",
        "authors": ["Vaswani et al."],
        "year": 2017,
        "abstract": "The dominant sequence transduction models are based on complex recurrent or convolutional neural networks..."
    },
    "bert": {
        "title": "BERT: Pre-training of Deep Bidirectional Transformers",
        "authors": ["Devlin et al."],
        "year": 2018,
        "abstract": "We introduce a new language representation model called BERT..."
    },
    "gpt": {
        "title": "Language Models are Few-Shot Learners",
        "authors": ["Brown et al."],
        "year": 2020,
        "abstract": "We demonstrate that scaling up language models greatly improves task-agnostic, few-shot performance..."
    }
}

research_notes = []

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="web_search",
            description="Search the web for information on a topic",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {"type": "string", "description": "Search query"},
                    "num_results": {"type": "integer", "default": 5}
                },
                "required": ["query"]
            }
        ),
        Tool(
            name="search_papers",
            description="Search academic papers database",
            inputSchema={
                "type": "object",
                "properties": {
                    "topic": {"type": "string", "description": "Research topic"},
                    "year_from": {"type": "integer", "description": "Minimum year"}
                },
                "required": ["topic"]
            }
        ),
        Tool(
            name="save_note",
            description="Save a research note for later reference",
            inputSchema={
                "type": "object",
                "properties": {
                    "title": {"type": "string"},
                    "content": {"type": "string"},
                    "tags": {"type": "array", "items": {"type": "string"}}
                },
                "required": ["title", "content"]
            }
        ),
        Tool(
            name="get_notes",
            description="Retrieve saved research notes",
            inputSchema={
                "type": "object",
                "properties": {
                    "tag": {"type": "string", "description": "Filter by tag"}
                }
            }
        ),
        Tool(
            name="create_citation",
            description="Create a formatted citation for a paper",
            inputSchema={
                "type": "object",
                "properties": {
                    "paper_id": {"type": "string"},
                    "style": {"type": "string", "enum": ["apa", "mla", "chicago"], "default": "apa"}
                },
                "required": ["paper_id"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "web_search":
        # In production, use real search API (Tavily, Serper, etc.)
        results = [
            {"title": f"Result for {arguments['query']}", "snippet": "Relevant information..."},
            {"title": "Related article", "snippet": "More details..."}
        ]
        return [TextContent(type="text", text=json.dumps(results, indent=2))]
    
    elif name == "search_papers":
        topic = arguments["topic"].lower()
        year_from = arguments.get("year_from", 0)
        
        matching = [
            {**paper, "id": pid}
            for pid, paper in PAPER_DB.items()
            if topic in pid or topic in paper["title"].lower()
            and paper["year"] >= year_from
        ]
        return [TextContent(type="text", text=json.dumps(matching, indent=2))]
    
    elif name == "save_note":
        note = {
            "id": len(research_notes) + 1,
            "title": arguments["title"],
            "content": arguments["content"],
            "tags": arguments.get("tags", [])
        }
        research_notes.append(note)
        return [TextContent(type="text", text=f"Note saved with ID {note['id']}")]
    
    elif name == "get_notes":
        tag_filter = arguments.get("tag")
        if tag_filter:
            filtered = [n for n in research_notes if tag_filter in n.get("tags", [])]
        else:
            filtered = research_notes
        return [TextContent(type="text", text=json.dumps(filtered, indent=2))]
    
    elif name == "create_citation":
        paper_id = arguments["paper_id"]
        style = arguments.get("style", "apa")
        
        if paper_id not in PAPER_DB:
            return [TextContent(type="text", text=f"Paper '{paper_id}' not found")]
        
        paper = PAPER_DB[paper_id]
        
        if style == "apa":
            citation = f"{', '.join(paper['authors'])} ({paper['year']}). {paper['title']}."
        elif style == "mla":
            citation = f"{', '.join(paper['authors'])}. \"{paper['title']}.\" {paper['year']}."
        else:
            citation = f"{', '.join(paper['authors'])}, {paper['title']} ({paper['year']})."
        
        return [TextContent(type="text", text=citation)]
    
    return [TextContent(type="text", text=f"Unknown tool: {name}")]

if __name__ == "__main__":
    import asyncio
    from mcp.server.stdio import stdio_server
    
    asyncio.run(stdio_server(server))
```

```python
# research_agent/agent.py
"""Research Agent using MCP tools"""
from typing import TypedDict, Annotated, List
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
from langgraph.graph import StateGraph, END
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode
from mcp import ClientSession
from mcp.client.stdio import stdio_client
import asyncio
import json

# State
class ResearchState(TypedDict):
    messages: Annotated[List, add_messages]
    research_plan: List[str]
    current_step: int
    findings: List[dict]
    final_report: str | None

# Research prompts
PLANNING_PROMPT = """You are a research planning expert. Given a research question, create a systematic research plan.

Research Question: {question}

Create a step-by-step plan (3-5 steps) for researching this topic. Each step should be specific and actionable.

Available tools:
- web_search: Search the web
- search_papers: Search academic papers
- save_note: Save important findings
- create_citation: Generate citations

Output your plan as a JSON array of strings."""

RESEARCH_PROMPT = """You are a research assistant executing a research plan.

Current step: {step}
Previous findings: {findings}

Execute this step using the available tools. Search for information, take notes on important findings, and create citations for papers you reference.

Be thorough but focused on the research question."""

SYNTHESIS_PROMPT = """You are a research synthesis expert. Based on the research findings, create a comprehensive report.

Research Question: {question}

Findings:
{findings}

Create a well-structured research report with:
1. Executive Summary
2. Key Findings
3. Detailed Analysis
4. Conclusions
5. References

Use markdown formatting."""

class ResearchAgent:
    def __init__(self):
        self.llm = ChatOpenAI(model="gpt-4", temperature=0)
        self.mcp_client = None
        self.tools = []
    
    async def initialize_mcp(self):
        """Initialize MCP connection"""
        # In production, connect to actual MCP server
        # For demo, we'll simulate tool calls
        pass
    
    def create_plan(self, question: str) -> List[str]:
        """Create research plan"""
        response = self.llm.invoke(
            PLANNING_PROMPT.format(question=question)
        )
        try:
            return json.loads(response.content)
        except:
            return [
                "Search for background information",
                "Find relevant academic papers",
                "Identify key concepts and definitions",
                "Synthesize findings"
            ]
    
    async def execute_step(self, step: str, findings: List[dict]) -> dict:
        """Execute a single research step"""
        # Simulate tool usage
        result = {
            "step": step,
            "sources": ["Web search results", "Paper: Attention Is All You Need"],
            "key_points": [
                "Important finding 1",
                "Important finding 2"
            ],
            "notes": "Detailed notes from this research step..."
        }
        return result
    
    def synthesize(self, question: str, findings: List[dict]) -> str:
        """Synthesize findings into report"""
        findings_text = json.dumps(findings, indent=2)
        response = self.llm.invoke(
            SYNTHESIS_PROMPT.format(question=question, findings=findings_text)
        )
        return response.content
    
    async def research(self, question: str) -> str:
        """Main research loop"""
        print(f"📚 Starting research: {question}")
        
        # Create plan
        print("📋 Creating research plan...")
        plan = self.create_plan(question)
        for i, step in enumerate(plan, 1):
            print(f"  {i}. {step}")
        
        # Execute each step
        findings = []
        for i, step in enumerate(plan, 1):
            print(f"\n🔍 Executing step {i}: {step}")
            result = await self.execute_step(step, findings)
            findings.append(result)
            print(f"  ✅ Found {len(result['key_points'])} key points")
        
        # Synthesize
        print("\n📝 Synthesizing findings...")
        report = self.synthesize(question, findings)
        
        print("\n✅ Research complete!")
        return report

# API
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="Research Agent")

class ResearchRequest(BaseModel):
    question: str

class ResearchResponse(BaseModel):
    report: str
    steps_completed: int

agent = ResearchAgent()

@app.post("/research", response_model=ResearchResponse)
async def conduct_research(request: ResearchRequest):
    """Conduct autonomous research on a topic"""
    report = await agent.research(request.question)
    return ResearchResponse(
        report=report,
        steps_completed=4
    )

if __name__ == "__main__":
    import asyncio
    
    async def main():
        agent = ResearchAgent()
        report = await agent.research(
            "What are the key developments in transformer architectures since 2017?"
        )
        print("\n" + "="*50)
        print("RESEARCH REPORT")
        print("="*50)
        print(report)
    
    asyncio.run(main())
```

---

## 💼 INTERVIEW PREPARATION

### 🎯 What Companies Look For

```mermaid
mindmap
  root((Agentic AI<br>Interview))
    Technical Skills
      Python Proficiency
      LLM APIs & Prompting
      RAG & Embeddings
      Agent Frameworks
      System Design
    Practical Experience
      Portfolio Projects
      GitHub Activity
      Open Source
      Production Systems
    Soft Skills
      Problem Decomposition
      Communication
      Collaboration
      Learning Agility
    Domain Knowledge
      AI/ML Fundamentals
      Current State of Art
      Limitations & Ethics
```

### 📋 Common Interview Topics

| Category | Topics to Master |
|----------|------------------|
| **LLM Fundamentals** | Tokenization, attention, context windows, temperature, top-p |
| **Prompting** | Zero-shot, few-shot, chain-of-thought, system prompts |
| **RAG Systems** | Chunking strategies, embeddings, vector DBs, retrieval methods |
| **Agent Patterns** | ReAct, reflection, plan-execute, tool use |
| **Frameworks** | LangChain, LangGraph, CrewAI, AutoGen |
| **Evaluation** | RAGAS, human evaluation, A/B testing |
| **Production** | Observability, caching, rate limiting, cost optimization |

### 📝 Sample Interview Questions

#### **1. Conceptual Questions**

```markdown
Q: Explain the difference between RAG and fine-tuning. When would you use each?

A: 
RAG (Retrieval-Augmented Generation):
- Adds external knowledge at inference time
- No model modification needed
- Knowledge can be updated without retraining
- Best for: Dynamic knowledge, source attribution needed

Fine-tuning:
- Modifies model weights
- Knowledge baked into model
- Requires retraining for updates
- Best for: Style/format changes, specialized domains

Use RAG when:
- Knowledge changes frequently
- You need citations/sources
- Data is proprietary and can't be used for training
- Cost/time constraints prevent fine-tuning

Use fine-tuning when:
- Consistent style/format is critical
- Domain-specific terminology
- Improved base performance on specific tasks
```

```mermaid
flowchart TB
    subgraph Decision["RAG vs Fine-tuning Decision"]
        A{Knowledge updates<br>frequently?}
        A -->|Yes| B[RAG]
        A -->|No| C{Need source<br>attribution?}
        C -->|Yes| B
        C -->|No| D{Style/format<br>critical?}
        D -->|Yes| E[Fine-tuning]
        D -->|No| F{Budget for<br>training?}
        F -->|Yes| E
        F -->|No| B
    end
    
    style B fill:#c8e6c9
    style E fill:#bbdefb
```

#### **2. System Design Questions**

```markdown
Q: Design a customer support agent that can handle refunds, answer product questions, and escalate to humans.

A: Architecture Overview:

1. **Intent Classification Layer**
   - Classify incoming queries into categories
   - Route to appropriate handler

2. **Agent Components**
   - Product Q&A Agent: RAG over product docs
   - Refund Agent: Tool access to order/payment systems
   - Escalation Agent: Determines when human needed

3. **Safety & Guardrails**
   - Input validation
   - PII detection and handling
   - Action confirmation for financial transactions

4. **Human Handoff**
   - Criteria: Sentiment score, failed attempts, explicit request
   - Context transfer to human agent
```

```mermaid
flowchart TB
    subgraph Input["Customer Query"]
        A[Incoming Message]
    end
    
    subgraph Classification["Intent & Routing"]
        B[Intent Classifier]
        C{Route}
    end
    
    subgraph Agents["Specialized Agents"]
        D[Product Q&A<br>RAG Agent]
        E[Refund<br>Tool Agent]
        F[General<br>Chat Agent]
    end
    
    subgraph Safety["Safety Layer"]
        G[PII Filter]
        H[Action Guardrails]
        I[Escalation Check]
    end
    
    subgraph Output["Response"]
        J[Reply to Customer]
        K[Escalate to Human]
    end
    
    A --> B --> C
    C -->|Product| D
    C -->|Refund| E
    C -->|General| F
    
    D & E & F --> G --> H --> I
    I -->|Safe| J
    I -->|Escalate| K
```

#### **3. Coding Questions**

```python
"""
Q: Implement a retry mechanism for LLM calls with exponential backoff 
and structured output validation.
"""

import asyncio
from typing import TypeVar, Type
from pydantic import BaseModel, ValidationError
from langchain_openai import ChatOpenAI
import random

T = TypeVar("T", bound=BaseModel)

class LLMCallError(Exception):
    """Custom exception for LLM call failures"""
    pass

async def call_llm_with_retry(
    llm: ChatOpenAI,
    prompt: str,
    output_model: Type[T],
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 30.0
) -> T:
    """
    Call LLM with exponential backoff retry and output validation.
    
    Args:
        llm: The LLM instance
        prompt: The prompt to send
        output_model: Pydantic model for structured output
        max_retries: Maximum number of retry attempts
        base_delay: Initial delay between retries
        max_delay: Maximum delay cap
    
    Returns:
        Validated Pydantic model instance
    
    Raises:
        LLMCallError: After all retries exhausted
    """
    structured_llm = llm.with_structured_output(output_model)
    last_error = None
    
    for attempt in range(max_retries + 1):
        try:
            # Make the LLM call
            result = await structured_llm.ainvoke(prompt)
            
            # Validate output (already done by with_structured_output, but explicit check)
            if isinstance(result, output_model):
                return result
            
            # If we get here, something unexpected happened
            raise ValidationError("Unexpected output type")
            
        except Exception as e:
            last_error = e
            
            if attempt < max_retries:
                # Calculate delay with exponential backoff + jitter
                delay = min(
                    base_delay * (2 ** attempt) + random.uniform(0, 1),
                    max_delay
                )
                print(f"Attempt {attempt + 1} failed: {e}. Retrying in {delay:.2f}s...")
                await asyncio.sleep(delay)
            else:
                print(f"All {max_retries + 1} attempts failed")
    
    raise LLMCallError(f"Failed after {max_retries + 1} attempts. Last error: {last_error}")


# Example usage
class SentimentResult(BaseModel):
    sentiment: str
    confidence: float
    reasoning: str

async def analyze_sentiment(text: str) -> SentimentResult:
    llm = ChatOpenAI(model="gpt-4", temperature=0)
    
    prompt = f"""Analyze the sentiment of this text: "{text}"
    
Provide sentiment (positive/negative/neutral), confidence (0-1), and reasoning."""
    
    result = await call_llm_with_retry(
        llm=llm,
        prompt=prompt,
        output_model=SentimentResult,
        max_retries=3
    )
    
    return result

# Test
if __name__ == "__main__":
    result = asyncio.run(analyze_sentiment("I love this product! It's amazing!"))
    print(f"Sentiment: {result.sentiment}")
    print(f"Confidence: {result.confidence}")
    print(f"Reasoning: {result.reasoning}")
```

#### **4. Debugging Questions**

```python
"""
Q: This RAG system is returning irrelevant results. Debug it.
"""

# BROKEN CODE - Find the issues!
def broken_rag_query(question):
    # Issue 1: Using wrong embedding model
    embeddings = OpenAIEmbeddings(model="text-embedding-ada-001")  # Old model
    
    # Issue 2: No chunking - documents too large
    docs = loader.load()  # Single large document
    
    # Issue 3: Wrong similarity metric
    results = vector_store.similarity_search(question, k=100)  # Too many results
    
    # Issue 4: No relevance filtering
    context = "\n".join([doc.page_content for doc in results])  # All results used
    
    # Issue 5: Prompt doesn't constrain to context
    response = llm.invoke(f"Answer: {question}\n{context}")  # May hallucinate
    
    return response

# FIXED CODE
def fixed_rag_query(question: str, relevance_threshold: float = 0.7) -> str:
    # Fix 1: Use latest embedding model
    embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
    
    # Fix 2: Proper chunking
    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,
        chunk_overlap=200
    )
    docs = loader.load()
    chunks = text_splitter.split_documents(docs)
    
    # Fix 3: Retrieve appropriate number with scores
    results_with_scores = vector_store.similarity_search_with_score(
        question, 
        k=5  # Reasonable number
    )
    
    # Fix 4: Filter by relevance
    relevant_docs = [
        doc for doc, score in results_with_scores 
        if score >= relevance_threshold
    ]
    
    if not relevant_docs:
        return "I couldn't find relevant information to answer this question."
    
    context = "\n\n".join([doc.page_content for doc in relevant_docs])
    
    # Fix 5: Constrained prompt
    prompt = f"""Answer based ONLY on the context below. If the context doesn't contain the answer, say so.

Context:
{context}

Question: {question}

Answer:"""
    
    response = llm.invoke(prompt)
    return response.content
```

### 🏢 Companies Hiring (India Focus)

```mermaid
mindmap
  root((AI Companies<br>India))
    Startups
      Haptik
      Yellow.ai
      Sarvam AI
      Krutrim
    Product Companies
      Google India
      Microsoft India
      Amazon AWS
      Meta
    Consulting
      Fractal Analytics
      Tiger Analytics
      Quantiphi
      MuSigma
    Enterprise
      Infosys
      TCS Innovation
      Wipro AI
      Tech Mahindra
```

### 📊 Salary Expectations (2024-2025)

| Experience | Role | Range (LPA) |
|------------|------|-------------|
| 0-2 years | AI Engineer | ₹6-15L |
| 2-4 years | ML Engineer | ₹15-30L |
| 4-7 years | Senior AI Engineer | ₹30-50L |
| 7+ years | Staff/Principal | ₹50-80L+ |
| Startup equity | Early stage | +significant upside |

### ✅ Interview Preparation Checklist

```markdown
## Week Before Interview

- [ ] Review all portfolio projects - be ready to explain every line
- [ ] Practice explaining RAG, agents, and MCP in simple terms
- [ ] Prepare 2-3 stories about challenges you overcame
- [ ] Review LangChain/LangGraph documentation
- [ ] Practice coding problems (LeetCode medium level)

## Day Before

- [ ] Review company's AI products and blog posts
- [ ] Prepare questions to ask interviewer
- [ ] Get good sleep!

## Interview Day

- [ ] Have laptop ready for coding rounds
- [ ] Keep portfolio links handy
- [ ] Take notes during the interview
- [ ] Ask clarifying questions before diving into problems
```

---

## 🎯 Portfolio Summary

```mermaid
flowchart LR
    subgraph Projects["Your Portfolio"]
        A[RAG Research<br>Assistant]
        B[Multi-Agent<br>Code Review]
        C[MCP Research<br>Agent]
    end
    
    subgraph Skills["Skills Demonstrated"]
        D[RAG Pipeline]
        E[Agent Orchestration]
        F[Tool Integration]
        G[Production APIs]
        H[Frontend Development]
    end
    
    subgraph Ready["Interview Ready!"]
        I[Technical Knowledge]
        J[Practical Experience]
        K[Communication Skills]
    end
    
    Projects --> Skills --> Ready
    
    style Ready fill:#c8e6c9
```

### 🚀 Next Steps

1. **Build** all three portfolio projects
2. **Deploy** them (Vercel, Railway, or cloud)
3. **Document** with clear READMEs
4. **Share** on GitHub and LinkedIn
5. **Apply** to companies you're excited about!


