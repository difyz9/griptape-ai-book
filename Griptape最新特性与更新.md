# Griptape最新特性与更新


## 📋 检查摘要

本文档记录了通过对比官方资源后发现的**新增内容**、**遗漏功能**和**需要更新**的部分。

## 🆕 新发现的重要特性

### 1. Griptape Cloud企业级服务

#### 1.1 云平台组件
- **Data Sources**: 数据源管理和自动ETL
- **Knowledge Bases**: 托管向量数据库服务
- **Assistants**: 云端AI助手
- **Structures**: 云端结构运行环境
- **Tools**: 自定义云工具开发
- **API服务**: RESTful API访问

#### 1.2 云集成示例
```python
# Griptape Cloud Structure运行
from griptape.drivers.structure_run.griptape_cloud import GriptapeCloudStructureRunDriver
from griptape.tools import StructureRunTool

cloud_tool = StructureRunTool(
    structure_run_driver=GriptapeCloudStructureRunDriver(
        base_url="https://cloud.griptape.ai",
        api_key="your_api_key",
        structure_id="structure_id"
    )
)
```

### 2. 新增重要工具

#### 2.1 ComputerTool - 代码执行工具
```python
from griptape.tools import ComputerTool
from griptape.structures import Agent

# 支持Python代码执行和Shell命令
agent = Agent(tools=[ComputerTool()])
result = agent.run("用Python计算前50个质数并画图显示")
```

#### 2.2 MCP工具支持
```python
# Model Context Protocol集成
from griptape.tools.mcp.tool import MCPTool
from griptape.tools.mcp.sessions import StdioConnection

mcp_tool = MCPTool(connection={
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-everything"]
})
```

### 3. 扩展的LLM驱动支持

#### 3.1 新增提供商
- **Grok** (X.AI)
- **Perplexity AI**
- **NVIDIA NIM**
- **Ollama** (本地模型)
- **HuggingFace Hub/Pipeline**

#### 3.2 使用示例
```python
from griptape.drivers.prompt.grok import GrokPromptDriver
from griptape.drivers.prompt.perplexity import PerplexityPromptDriver

# Grok模型
grok_driver = GrokPromptDriver(model="grok-beta")

# Perplexity模型
perplexity_driver = PerplexityPromptDriver(model="llama-3.1-sonar-small-128k-online")
```

### 4. Engines引擎系统

#### 4.1 新的引擎类型
- **RAG Engine**: 检索增强生成引擎
- **Extraction Engine**: 数据提取引擎  
- **Summary Engine**: 文本摘要引擎
- **Eval Engine**: 评估引擎

#### 4.2 RAG Engine详细配置
```python
from griptape.engines.rag import RagEngine
from griptape.engines.rag.stages import (
    RetrievalRagStage,
    ResponseRagStage, 
    QueryRagStage
)
from griptape.engines.rag.modules import (
    VectorStoreRetrievalRagModule,
    TextChunksRerankRagModule,
    PromptResponseRagModule
)

# 完整RAG引擎配置
rag_engine = RagEngine(
    query_stage=QueryRagStage(),
    retrieval_stage=RetrievalRagStage(
        retrieval_modules=[
            VectorStoreRetrievalRagModule(
                vector_store_driver=vector_driver,
                query_params={"top_n": 20}
            )
        ]
    ),
    response_stage=ResponseRagStage(
        response_modules=[
            PromptResponseRagModule()
        ]
    )
)
```

### 5. 统一配置系统

#### 5.1 DriversConfig预设
```python
from griptape.configs.drivers import (
    OpenAiDriversConfig,
    AnthropicDriversConfig,
    GoogleDriversConfig,
    AmazonBedrockDriversConfig,
    AzureOpenAiDriversConfig,
    CohereDriversConfig
)

# 使用预设配置
from griptape.configs import Defaults
Defaults.drivers_config = OpenAiDriversConfig()

# 上下文配置
with AnthropicDriversConfig():
    agent = Agent()  # 自动使用Anthropic配置
```

#### 5.2 配置序列化
```python
# 保存和加载配置
config_json = Defaults.drivers_config.to_json()
loaded_config = DriversConfig.from_json(config_json)
```

### 6. Events和可观测性

#### 6.1 事件系统
```python
from griptape.events import EventBus, EventListener
from griptape.drivers.event_listener import (
    WebhookEventListenerDriver,
    AmazonSqsEventListenerDriver,
    PusherEventListenerDriver
)

# 事件监听设置
event_listener = EventListener(
    event_listener_driver=WebhookEventListenerDriver(
        webhook_url="https://your-webhook.com"
    )
)
EventBus.add_event_listeners([event_listener])
```

#### 6.2 可观测性驱动
```python
from griptape.drivers.observability import (
    DatadogObservabilityDriver,
    OpenTelemetryObservabilityDriver,
    GriptapeCloudObservabilityDriver
)

# 可观测性配置
observability_driver = DatadogObservabilityDriver(
    api_key="your_datadog_key"
)
```

### 7. 扩展的向量数据库支持

#### 7.1 新增数据库
- **AstraDB** (DataStax)
- **MongoDB Atlas**
- **PGVector** (PostgreSQL)
- **Azure MongoDB**
- **Marqo**

#### 7.2 配置示例
```python
from griptape.drivers.vector import (
    AstraDbVectorStoreDriver,
    MongoDbAtlasVectorStoreDriver,
    PgVectorVectorStoreDriver
)

# AstraDB配置
astra_driver = AstraDbVectorStoreDriver(
    api_endpoint="your_endpoint",
    token="your_token",
    collection_name="documents"
)
```

## 🔄 需要更新的现有内容

### 1. 安装要求
- **旧**: Python 3.8+
- **新**: Python 3.8+ (推荐3.9+，支持3.10+)

### 2. 核心概念扩展
原有四个核心概念需要扩展为七个：
- Agent, Tools, Memory, Structures (原有)
- **新增**: Drivers, Engines, Events

### 3. 架构图更新
需要包含Griptape Cloud、Engines、Events和Configs层级。

### 4. 学习路径调整
建议参考官方Trade School的6个课程：
1. Chatbot using Rulesets
2. Compare Movies using Workflows
3. Image Generation with Pipelines
4. ShotGrid Tool Integration
5. Image Query SEO
6. Structures Calling Structures

## 📚 官方学习资源整合

### 1. 官方文档结构
```
docs.griptape.ai/stable/
├── griptape-cloud/          # 云服务文档
├── griptape-framework/      # 框架文档
├── reference/               # API参考
└── recipes/                 # 实用案例
```

### 2. Trade School课程
```
learn.griptape.ai/latest/courses/
├── chatbot-rulesets/
├── compare-movies-workflow/
├── create-image-pipeline/
├── shotgrid-tool/
├── image-query/
└── structures-calling-structures/
```

## 🎯 建议的学习顺序更新

### 阶段1：核心基础 (第1-3周)
1. **Framework基础** + **Cloud平台介绍**
2. **Structures** + **Tasks** + **基础Tools**  
3. **Memory** + **Events** + **简单Workflows**

### 阶段2：进阶应用 (第4-6周)  
4. **Drivers配置** + **多LLM集成**
5. **Engines系统** + **高级Tools** + **MCP集成**
6. **Cloud服务** + **可观测性** + **RAG深入**

### 阶段3：实战项目 (第7-9周)
7. **官方Trade School课程实践**
8. **多Agent协作系统**
9. **生产级应用开发**

### 阶段4：部署优化 (第10-12周)
10. **Cloud部署** + **性能优化**
11. **监控运维** + **安全配置**  
12. **高级特性** + **社区贡献**

## 🚀 推荐的后续行动

1. **立即更新**核心概念和架构图
2. **补充**Griptape Cloud相关内容
3. **整合**官方Trade School课程
4. **更新**工具列表和驱动支持
5. **添加**Engines和Events的详细说明
6. **完善**实践练习，对标官方课程

---

*此文档将持续更新，确保与Griptape官方发展保持同步*
