# 企业知识库智能问答助手

面向企业员工与 HR 的制度查询和日常咨询场景，以模拟企业员工手册、考勤休假及招聘流程等资料为基础，构建支持自然语言提问、来源展示和多轮会话的知识问答助手。

## 核心亮点

- **资料整理与索引**：整理知识资料，通过文本切分与向量化构建检索索引。
- **混合检索与精排**：结合向量检索、BM25、RRF 与 BGE Reranker，筛选相关资料。
- **问答与会话管理**：结合检索结果和历史对话生成回答，支持流式展示与会话记录保存。
- **异常兜底**：云端模型首次有效输出前发生指定异常时，尝试切换本地模型生成回答。

## 系统流程图

下图展示资料整理、离线建库、检索问答及会话保存的主要处理步骤。

```mermaid
flowchart TB
    UI["前端层<br/>Vue 3 + Element Plus<br/>Login.vue / Chat.vue"]
    API["接口层<br/>FastAPI · main.py<br/>用户 / 聊天 / 历史路由"]
    AUTH["身份验证<br/>AuthUtil + JWTUtil"]
    USER["用户服务<br/>UsersService + UsersDao<br/>注册、bcrypt、登录"]
    HISTORY["历史服务<br/>HistoryService + HistoryDao<br/>读取当前用户的会话"]
    CHAT["问答编排<br/>ChatService · LangChain LCEL"]
    HYBRID["混合检索<br/>HybridRetriever<br/>向量 Top 10 + BM25 Top 10 + RRF"]
    RERANK["精排<br/>BGE Reranker · Top 3"]
    PROMPT["HR Prompt<br/>当前问题 + 历史对话 + 检索资料"]
    QWEN["云端 Qwen<br/>正常使用"]
    OLLAMA["本地 Ollama<br/>qwen3:1.7b · 故障兜底"]
    SSE["流式回答<br/>ChatController · SSE"]
    SAVE["保存完整问答<br/>ChatDao"]
    MYSQL[("MySQL<br/>users + history")]
    CHROMA[("ChromaDB<br/>hr_rag · 知识片段向量索引")]
    RAW["HR 原始资料<br/>PDF + DOCX + Markdown"]
    CSV["正式知识 CSV<br/>整理后的知识条目"]
    BUILD["离线建库<br/>TextSplit + Embedding + HRDataBuild"]

    UI -->|"注册、登录、提问"| API
    API -->|"校验 Token"| AUTH
    API -->|"注册 / 登录"| USER
    USER --> MYSQL
    API -->|"根据 historyId 读取历史"| HISTORY
    HISTORY --> MYSQL
    API -->|"当前问题 + 历史"| CHAT

    CHAT -->|"当前问题"| HYBRID
    CHROMA -->|"同一批 Chunk 供两路检索"| HYBRID
    HYBRID -->|"RRF Top 10"| RERANK
    RERANK -->|"Top 3 Document"| PROMPT
    CHAT -->|"格式化历史"| PROMPT

    PROMPT --> QWEN
    QWEN -.->|"首次有效输出前发生指定故障"| OLLAMA
    QWEN -->|"正常生成"| SSE
    OLLAMA -->|"兜底生成"| SSE
    SSE -->|"逐段显示回答"| UI
    SSE -->|"回答完整成功后"| SAVE
    SAVE --> MYSQL
    SAVE -->|"发送 DONE 和根 historyId"| UI

    RAW -.->|"Loader 读取、人工核对整理"| CSV
    CSV --> BUILD
    BUILD --> CHROMA

    classDef layer fill:#eef2ff,stroke:#4f46e5,color:#172554,stroke-width:2px
    classDef model fill:#ecfdf5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef data fill:#effcf6,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef source fill:#f8fafc,stroke:#64748b,color:#334155

    class UI,API,AUTH,USER,HISTORY,CHAT,HYBRID,RERANK,PROMPT,SSE,SAVE,BUILD layer
    class QWEN,OLLAMA model
    class MYSQL,CHROMA data
    class RAW,CSV source
```