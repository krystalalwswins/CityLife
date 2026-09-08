# CityLife AI Agent：从业务到代码的系统学习与面试指南

> 适用目标：理解这个项目怎样在 Java 本地生活业务中接入 Agent，能够讲清楚业务问题、技术选型、完整调用链、核心代码和实现边界。
>
> 核对基线：`b7f58a1927f66d176ba545daef1555c053fb0afe`。本文依据仓库代码静态分析，不代表已经完成模型、MySQL、Redis、Milvus 等服务的联调或性能测试。参数均指仓库默认配置，可被环境变量覆盖。教学案例是可能的执行过程，不是实际运行日志。

## 0. 明天面试，今晚怎样读

建议按下面顺序学习，不要先背类名。

| 时间 | 阅读内容 | 必须能回答的问题 |
| --- | --- | --- |
| 20 分钟 | 第 1～3 节 | 为什么加 Agent？基于什么构建？自己写了什么？ |
| 40 分钟 | 第 4～6 节 | 一次请求怎样走完？模型怎么调用 Java 方法？循环怎么结束？ |
| 35 分钟 | 第 7～8 节 | RAG 如何入库和检索？历史消息怎样进入上下文？ |
| 25 分钟 | 第 9～10 节 | SSE 怎样推送？出错怎么办？哪些能力还没有？ |
| 30 分钟 | 第 11～13 节 | 脱稿讲案例，回答追问，核对简历 |

如果只剩一小时：先读第 1 节、第 4 节、第 5 节、第 7.1～7.5 节、第 9 节和第 12 节。最后关掉文档，用自己的话复述第 11 节的案例。

## 1. 先讲清楚：做了什么，解决了什么问题

### 1.1 原有系统解决的是“确定的业务操作”

CityLife 是本地生活项目。原有 Java 后端提供店铺查询、附近店铺、探店笔记、关注、优惠券、秒杀等能力，Vue 前端提供对应操作页面。业务数据主要在 MySQL，Redis 支撑登录态、缓存、地理位置查询和部分高并发业务，RocketMQ 用于订单相关异步处理。

传统接口通常要求用户已经知道自己要做什么，例如输入店铺 ID 查详情、选择分类查附近店铺。

### 1.2 Agent 解决的是“自然语言需求需要组合多种能力”

用户可能问：“这家店适合三个人聚餐吗？有什么值得点的？评价里要注意什么？”

这不一定对应一个现成接口。系统需要理解问题，查询店铺，读取探店笔记，必要时检索相关内容，最后组织建议。

只调用一次大模型存在两个问题：模型未必知道平台里的真实店铺和规则；模型也不能直接执行项目里的 Java 业务方法。为此，项目把已有查询能力包装为工具，让模型提出工具调用请求，由 Java 执行并反馈结果。

**本项目的核心能力是：自然语言进入系统后，模型根据当前信息决定查询什么，Java 执行查询，再让模型根据查询结果继续决定，直到得到答案。**

| 业务或工程问题 | 项目里的解决方式 | 实际收益与边界 |
| --- | --- | --- |
| 用户问题不对应固定接口 | 手写多轮 Agent Loop | 可组合多个查询工具，但模型不保证每次都选对工具 |
| 模型不了解平台数据 | 业务查询工具＋RAG 检索工具 | 给回答提供平台资料，不能保证完全消除幻觉 |
| 用户追问时缺少上下文 | MySQL 历史消息窗口 | 保留近期聊天，减少历史无限增长；不是精确 Token 预算 |
| 模型可能重复调用、迟迟不结束 | 最大步数、终止条件、异常结束 | 限制 Loop 轮数；不等于整个请求有统一时限 |
| 多轮执行期间前端一直等待 | SSE 状态推送＋最终文本流 | 用户能看到进展；不意味着 Loop 内每次模型调用都流式 |

### 1.3 面试中的项目定位

可以称为“基于 Spring AI 的单 Agent、多轮 Tool Calling 本地生活助手”，也可以说“ReAct 风格的 Think-Execute 循环”。

代码中的 `MULTI_AGENT` 场景名和 `multi-agent.max-steps` 配置名，不代表实现了多个独立 Agent 协作。核心是一个执行循环，没有独立 Planner、Researcher、Reviewer 之间的任务交接。

`THINKING` 是程序记录的执行阶段，不是模型内部思维链的完整记录。不要把状态日志介绍成“可以看到模型全部思考过程”。

## 2. 基于什么构建：技术与职责分工

### 2.1 技术栈

| 技术 | 本项目具体用途 | 需要理解到什么程度 |
| --- | --- | --- |
| Java 17、Spring Boot 3.2.4 | 应用容器、接口、事务、异步任务 | Controller 接请求，Service 组织业务，Bean 由 Spring 管理 |
| Spring AI 1.0.3 | 模型调用、消息类型、工具回调、向量存储抽象 | 提供基础接口，项目在上面写控制逻辑 |
| OpenAI 兼容接口 | 连接配置的聊天与 Embedding 服务 | 使用 OpenAI 适配器不等于使用 OpenAI 的模型 |
| 默认聊天模型 `qwen3.5-flash` | 决策工具、生成答案 | 调用远程模型，没有自行训练模型 |
| 默认 Embedding 模型 `text-embedding-v4` | 将文档和查询转为向量 | 与聊天模型职责不同 |
| Milvus | 保存和检索三类文档向量 | 负责相似性检索，不负责写最终自然语言答案 |
| MySQL＋MyBatis-Plus | 业务资料、会话、消息持久化 | 数据查询与消息窗口读取 |
| Spring 事务事件＋线程池 | 消息提交后异步启动聊天任务 | 是应用内事件，不是 RocketMQ 任务队列 |
| Spring MVC `SseEmitter` | 从服务端推送状态和答案片段 | 使用持续的 HTTP 响应传输 SSE 事件 |
| Vue＋Pinia＋fetch | 展示聊天、处理流、保存前端状态 | fetch 读取响应流并解析 SSE |

版本来源：[pom.xml](../pom.xml)；默认模型和连接参数来源：[application.yaml](../src/main/resources/application.yaml)。

### 2.2 Spring AI 做什么，你的代码做什么

| 层次 | 主要职责 |
| --- | --- |
| 模型服务 | 根据消息和工具定义生成文本或工具调用请求；生成 Embedding |
| Spring AI | 封装模型通信；提供 `ChatModel`、`StreamingChatModel`、`Prompt`、消息对象、`ToolCallback`、`VectorStore` |
| 项目自己实现 | 设计工具、编写提示词、构建 Loop、控制步数和错误、维护历史窗口、构建索引、组织事件与 SSE |
| 原有业务 Service | 执行店铺查询、附近检索、笔记查询等确定的业务操作 |

例如，Spring AI 能把带 `@Tool` 的方法转换成可调用工具；但“什么时候调用、调用后是否继续、错误后如何结束、结果如何推送”由这个项目的代码组织。

## 3. 设计链路：为什么分成这些模块

理解设计时，可以按“需求 → 能力 → 控制 → 数据 → 交互”来还原，而不是死记目录。

1. 用户需要自然语言咨询，因此需要模型理解需求并组织答案。
2. 答案需要平台真实资料，因此把现有 Service 包装成查询工具。
3. 一次查询不一定够，因此增加模型决策与工具反馈循环。
4. 语义问题不适合只做精确匹配，因此增加向量检索工具。
5. 用户会连续追问，因此增加会话表、消息表和历史窗口。
6. 循环可能很慢，因此增加异步处理、执行状态回调和 SSE。
7. 模型行为不确定，因此增加步数限制、终止解析和失败兜底。

下面是职责关系，不代表每次请求都会访问全部模块。

```mermaid
flowchart TD
    U["Vue 聊天界面"] --> A["聊天接口与异步监听器"]
    A --> M["MySQL 会话记忆"]
    A --> L["手写 Agent Loop"]
    L --> C["Spring AI ChatModel"]
    C --> L
    L --> T["工具注册与执行"]
    T --> B["店铺和笔记 Service"]
    T --> R["RAG 检索器与 Milvus"]
    T --> L
    L --> O["Observer 状态回调"]
    O --> S["SSE 推送"]
    A --> F["最终答案流式整理"]
    F --> S
    S --> U
```

### 3.1 核心类地图

后端路径以 `src/main/java/com/hmdp/` 为起点。

| 文件 | 职责 | 重点阅读方法 |
| --- | --- | --- |
| `ai/controller/AiAgentController.java` | 暴露聊天、会话、推荐、分析、重建接口 | `chat`、`streamConversation` |
| `ai/service/impl/AiAgentServiceImpl.java` | 用户校验、消息落库、发布事件；组织同步入口 | `createChatMessage`、`recommend`、`analyzeShop` |
| `component/ChatMessageCreatedEventListener.java` | 异步聊天总流程、Observer、流式整理与落库 | `doHandle`、`streamFinalAnswer` |
| `ai/agent/loop/AgentLoopExecutor.java` | 统一入口，创建结果与日志容器 | `execute` |
| `ai/agent/loop/ManualToolAgentLoopExecutor.java` | 真正的模型决策与工具执行循环 | `execute`、`buildLoopOptions` |
| `ai/agent/loop/AgentLoopToolRegistry.java` | 工具列表与名称索引 | 构造器、`getToolCallback` |
| `ai/tool/DianPingAgentTools.java` | 本地业务与检索工具 | 各 `@Tool` 方法 |
| `ai/agent/prompt/AgentLoopPromptProvider.java` | 决策、重试、终止引导、最终整理提示词 | `systemPrompt`、`buildFinalAnswerPrompt` |
| `ai/rag/indexer/AiVectorIndexServiceImpl.java` | 把知识和业务数据构造成向量文档 | `rebuildAll`、`rebuildShop` |
| `ai/rag/retriever/AiRagRetriever.java` | 向量召回、店铺过滤、知识关键词补强 | `searchKnowledge`、`searchBlogReviewsByShop` |
| `ai/memory/DbConversationMemoryService.java` | 消息持久化与窗口加载 | `loadRecentMessagesBefore` |
| `service/impl/ChatSseServiceImpl.java` | 保存连接并发送 SSE | `connect`、`send` |

### 3.2 两类入口必须分清

所有接口前缀为 `/ai/agent`。

| 接口 | 行为 | 历史窗口与消息落库 | 最终答案 SSE |
| --- | --- | --- | --- |
| `POST /chat`、`POST /messages` | 保存用户消息后异步运行 | 有 | 有 |
| `POST /recommend` | 同步运行同一个 Loop | 方法中没有接入 | 无 |
| `GET /analyze/shop/{shopId}` | 带店铺 ID 同步运行同一个 Loop | 方法中没有接入 | 无 |
| `POST /conversations` | 创建会话 | 创建会话记录 | 无 |
| `GET /conversations/{id}/stream` | 为已有会话建立推送连接 | 校验会话归属 | 建立通道 |
| `GET /conversations/{id}/messages` | 查询已保存消息 | 读取记录 | 无 |

同步推荐目前主要填充 `summary`，没有把工具结果进一步装配成完整的推荐卡片列表；店铺分析也主要返回 `summary`，`sampleSize` 被设为 0 并说明没有走固定样本分析链路。DTO 中存在字段，不等于当前入口填充了所有结构化结果。

## 4. 完整调用链：用户发送一句话之后

源码入口：[AiAgentServiceImpl](../src/main/java/com/hmdp/ai/service/impl/AiAgentServiceImpl.java)、[ChatMessageCreatedEventListener](../src/main/java/com/hmdp/component/ChatMessageCreatedEventListener.java)、[前端 ai.js](../frontend-vue/src/api/modules/ai.js)、[前端 store](../frontend-vue/src/store/ai.js)。

### 4.1 前端准备与提交

1. Pinia 中的 `sendMessage` 检查登录和是否正在等待。
2. `ensureConversation` 确保有会话 ID；没有则调用创建会话接口。
3. 读取已有消息，记录最近 assistant 消息 ID，便于后续轮询识别新回复。
4. `askBackendByStream` 发起 SSE 连接，再提交 `POST /ai/agent/chat`。
5. 当前前端发送的正文包含 `conversationId` 和 `content`；后端 `AgentChatRequest.prompt` 上的 `@JsonAlias("content")` 使其可以接收 `content`。
6. 当前店铺信息会由前端 `buildPrompt` 拼进文本；聊天 DTO 没有独立 `shopId` 字段。同步分析入口则会设置结构化 `loopRequest.shopId`。

注意：代码发起订阅后就提交聊天，没有等待 `connected` 确认完成，所以不能说已经彻底消除早期事件丢失竞态。后续轮询兜底可以读取已落库结果。

### 4.2 后端先落库，再启动异步任务

`AiAgentController.chat` 把请求转换成 `CreateChatMessageRequest`，调用 `createChatMessage`。

这个 Service 方法带 `@Transactional`，主要做四件事：

1. 从 `UserHolder` 获取当前用户，检查内容非空。
2. 获取或创建会话，已有会话要校验归属。
3. 写入 `role=user` 的消息，获得消息 ID。
4. 发布 `ChatMessageCreatedEvent`，返回会话 ID 和用户消息 ID。

返回的是“请求已经受理”，不是 AI 最终答案。

监听器使用：

```java
@Async("aiAgentTaskExecutor")
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
```

`AFTER_COMMIT` 的作用是：用户消息提交成功后再处理，避免异步线程读不到尚未提交的消息，或事务回滚后还继续生成回答。`@Async` 把耗时任务交给线程池，不让提交消息的 HTTP 请求一直等待模型。

线程池默认核心线程 4、最大线程 8、队列容量 200。这里没有使用 RocketMQ；线程池和 Spring 事件都属于当前应用进程，不能宣称任务已经具备持久化消息队列的重启恢复能力。

### 4.3 异步监听器组织整个聊天任务

`handleChatMessageCreated` 通过 `ConversationExecutionCoordinator` 尝试按会话串行执行，然后进入 `doHandle`：

1. 发送 `status` 事件，其中 `payload.status=queued`。
2. 加载当前用户消息 ID 之前的历史窗口。
3. 组装 `AgentLoopRequest`：问题、坐标和历史消息。
4. 调用 `agentLoopExecutor.execute(request, observer)`。
5. Loop 执行期间，Observer 接收阶段变化和工具结果。
6. Loop 返回候选答案，发送 `answering` 状态。
7. 调用 `streamFinalAnswer`，尝试流式整理最终答案。
8. 将最终文本保存为 assistant 消息，更新会话。
9. 推送 `message`、`answer_done`、`done`。

`queued` 是状态值，不是独立 SSE 事件类型；并且在代码中是进入处理函数后才发送，不能用它精确测量线程池排队时间。

### 4.4 面试讲调用链时的顺序

先讲“前端提交与订阅是两个 HTTP 请求”，再讲“落库后异步”，最后展开“Loop、结果整理、保存和推送”。不要一开始就陷入工具参数或向量维度细节。

## 5. Agent Loop：最核心、必须读懂的代码

源码：[ManualToolAgentLoopExecutor.java](../src/main/java/com/hmdp/ai/agent/loop/ManualToolAgentLoopExecutor.java)。

### 5.1 Agent 的循环到底循环什么

循环的是：**给模型当前上下文 → 检查模型输出 → 执行工具 → 把结果加入上下文 → 再调用模型。**

一次聊天可能包含多次模型调用；一次 Loop 迭代也不等于一次用户聊天。代码中的 `step` 表示一次模型决策轮次，不能直接当作工具调用次数。

```mermaid
flowchart TD
    I["构造消息并初始化"] --> M["调用模型"]
    M --> Q{"模型输出类型"}
    Q -->|"普通非空文本"| F["结束并返回答案"]
    Q -->|"单独有效 terminate"| F
    Q -->|"普通工具请求"| T["查注册表并执行工具"]
    T --> R["工具结果加入消息列表"]
    R --> B{"还有迭代额度"}
    Q -->|"空内容"| P["追加重试提示"]
    P --> B
    B -->|"有"| M
    B -->|"无"| E["错误结束"]
    M -->|"调用异常"| E
    T -->|"未知工具或执行异常"| E
```

图示展示正常分类和主要失败路径；畸形模型响应与无效 terminate 的实际边界见第 10 节。

### 5.2 消息列表怎样构造

```java
messages.add(new SystemMessage(promptProvider.systemPrompt()));
messages.addAll(historyMessages); // 如果非空
messages.add(new UserMessage(promptProvider.buildUserPrompt(request)));
```

| 消息类型 | 在当前循环中的作用 |
| --- | --- |
| `SystemMessage` | 定义角色、工具使用原则、回答与终止要求 |
| 历史 `UserMessage` / `AssistantMessage` | 帮助模型理解追问 |
| 当前 `UserMessage` | 本轮问题和坐标、店铺 ID、topK 等信息 |
| `AssistantMessage` | 保存模型文本或工具调用请求 |
| `ToolResponseMessage` | 保存程序执行工具后的结果，供模型下一轮使用 |

模型本身不会因为上次问过就自动记住。每次调用都需要程序把需要的信息放进 Prompt。

### 5.3 为什么关闭 Spring AI 自动工具执行

项目实际配置：

```java
OpenAiChatOptions.builder()
    .internalToolExecutionEnabled(false)
    .parallelToolCalls(false)
    .toolCallbacks(toolRegistry.getToolCallbacks())
    .build();
```

- `internalToolExecutionEnabled(false)`：工具执行由项目控制，不交给框架内部自动完成。
- `parallelToolCalls(false)`：向模型接口声明不使用并行工具调用；程序仍会遍历返回列表，逐个顺序执行普通工具。
- `toolCallbacks(...)`：提供工具定义与回调对象，让模型知道有哪些可用工具。

关闭自动执行不会强制模型只能返回工具调用。模型仍能返回普通文本，代码会把非空文本视为最终答案。

选择手写循环的理由是需要显式记录阶段、限制轮数、拦截未知工具、处理终止和向前端推送进展。代价是工具协议、错误响应和边界处理也需要自己维护。

### 5.4 可复述的伪代码

下面是教学伪代码，不是可以直接编译的完整方法：

```java
maxSteps = Math.max(config.maxSteps, 1);
messages = system + recentHistory + currentQuestion;

for (step = 1; step <= maxSteps; step++) {
    notifyThinking(step);
    response = chatModel.call(new Prompt(messages, loopOptions));
    assistant = response.getResult().getOutput();
    messages.add(assistant);

    if (!assistant.hasToolCalls()) {
        if (hasText(assistant.getText())) return finished(assistant.getText());
        if (step < maxSteps) {
            messages.add(blankRetryPrompt);
            continue;
        }
        return error("空响应，无法完成");
    }

    if (onlyOneValidTerminate(assistant)) return finished(terminateAnswer);

    for (toolCall : assistant.getToolCalls()) {
        if (isTerminate(toolCall)) continue;
        callback = registry.getToolCallback(toolCall.name());
        if (callback == null) return error("未知工具");
        result = callback.call(toolCall.arguments(), toolContext);
        responses.add(new ToolResponse(toolCall.id(), toolCall.name(), result));
        recordAndNotifyToolResult(result);
    }
    messages.add(new ToolResponseMessage(responses)); // 实际代码要求 responses 非空
}
return error("达到最大步数");
```

实际实现还在模型调用、工具执行周围捕获异常，并维护 `AgentLoopExecution`、trace 和日志。

### 5.5 结束与失败条件

| 情况 | 当前处理 |
| --- | --- |
| 没有工具调用且有文本 | `FINISHED`，直接返回文本 |
| 只有一个 terminate，JSON 可解析且 answer 非空 | `FINISHED`，`terminatedByTool=true` |
| 没有工具调用且文本为空 | 有剩余轮次则追加提示重试，否则 `ERROR` |
| 模型调用抛异常 | 捕获后 `ERROR`，生成说明性兜底答案 |
| 请求未注册的工具 | `ERROR`，停止执行 |
| 普通工具执行抛异常 | `ERROR`，停止执行；没有通用工具重试循环 |
| 超过最大轮次 | `ERROR`，告知达到限制 |

默认最大轮次为 20，实际下限为 1。最大轮次保证 for 循环不会无限迭代，但不能保证单次工具调用必然及时返回，也不包含 Loop 之后的最终答案整理调用。

提示词还要求避免重复查询、信息足够就终止，并针对“简单推荐”追加结束引导。这些是软约束；代码没有通用的“相同工具＋相同参数”去重机制。简单推荐是关键词启发式识别，不是独立分类模型。

### 5.6 terminate 的正确理解

它是一个控制工具：模型把最终答案放在参数 `answer` 中，并可附带 `reason`。Java 解析参数后直接结束 Loop，不真正执行 terminate 的工具回调。

但是聊天入口随后可能再调用一次流式模型整理答案，所以“terminate 后绝不调用模型”是错误表述。

## 6. Tool Calling：模型怎样使用已有 Java 业务

源码：[工具注册表](../src/main/java/com/hmdp/ai/agent/loop/AgentLoopToolRegistry.java)、[本地工具](../src/main/java/com/hmdp/ai/tool/DianPingAgentTools.java)。

### 6.1 一个普通 Java 方法怎样变成工具

```java
@Tool(description = "获取单个店铺详情")
public ShopToolDTO getShopDetail(
        @ToolParam(description = "店铺ID") Long shopId) {
    Result result = shopService.queryById(shopId);
    // 校验结果，并转换成模型需要的 DTO
}
```

`@Tool` 提供工具用途，`@ToolParam` 提供参数含义。`ToolCallbacks.from(...)` 将这些方法转换为回调与工具定义，包括名称、描述、输入结构。注册表再按工具名称建立 Map。

```java
ToolCallbacks.from(dianPingAgentTools, controlTools, mcpLocalLifeTools)
```

这是一种基于 Bean 的注册方式。给已注册工具 Bean 增加 `@Tool` 方法可被转换；新增一组工具 Bean 时，需要把它纳入注册构造逻辑。当前没有远程工具自动发现和动态热注册。

### 6.2 模型返回的是请求，不是 Java 执行结果

例如模型可能返回以下概念结构，字段形式用来帮助理解：

```json
{
  "id": "call_1",
  "name": "getShopDetail",
  "arguments": "{\"shopId\":42}"
}
```

程序据此完成：

1. 用 `name` 从 Map 找到 `ToolCallback`。
2. 把 arguments JSON 交给回调，转换成方法参数并调用本地 Java 方法。
3. Java 方法通过 Service 查询业务数据并返回 DTO。
4. 回调得到序列化结果 `responseData`。
5. 构造 `ToolResponseMessage.ToolResponse(id, name, responseData)`。
6. 把工具响应加入消息列表，再调用模型。

`id` 用来对应“哪一次调用”的结果；工具名只能标识方法，无法单独区分同一个工具的多次调用。

模型没有直接访问数据库，也没有获得任意执行 Java 代码的权限。它只能请求注册的工具；业务权限、参数校验和查询范围仍然要由 Java 代码负责。

### 6.3 工具清单与数据来源

| 工具 | 做什么 | 主要数据路径 |
| --- | --- | --- |
| `getShopDetail` | 查店铺详情 | `IShopService.queryById`，复用现有店铺查询 |
| `searchNearbyShops` | 按分类、坐标和分页查附近店铺 | `queryShopByType`，有坐标时走 Redis GEO 查询链 |
| `searchShopsByKeyword` | 匹配店名、商圈、地址 | MyBatis-Plus `like` 查询，最多 10 条 |
| `searchKnowledgeBase` | 查询平台知识 | 知识向量检索＋关键词补强 |
| `getShopReviewTexts` | 获取店铺探店笔记样本 | `tb_blog`，按点赞降序，限制条数与文本长度 |
| `getShopReviewSummary` | 整理样本、拼接文本、给出样本量提示 | 复用 `getShopReviewTexts`，不是工具内部又调用 LLM 总结 |
| `vectorSearchShopProfiles` | 语义召回候选店铺 | 店铺画像向量集合 |
| `vectorSearchBlogs` | 语义召回探店笔记 | 笔记向量集合 |
| `vectorSearchBlogsByShop` | 在指定店铺范围内检索笔记 | 笔记向量集合＋shopId 过滤 |
| `getRouteAdvice` | 路线建议 | 外部 HTTP 适配层或本地估算 |
| `getWeatherDiningAdvice` | 天气相关就餐建议 | 外部 HTTP 适配层或按月份推断 |
| `terminate` | 提交最终答案并结束循环 | Loop 特殊解析 |

这里“评论”主要指 `tb_blog` 中的探店笔记，不是把 `tb_blog_comments` 里的所有评论都建立了向量索引。

### 6.4 为什么工具层复用 Service

已有 Service 负责确定的业务逻辑，工具层负责面向模型的接口说明、参数和结果转换。这样 AI 入口和普通页面能够复用查询能力，避免另写一套 SQL 和缓存流程。

但不是所有工具都经过同一种缓存。例如关键词工具直接使用 `lambdaQuery`，不能说“所有 AI 查询都经过 Redis 缓存”。当前工具以查询和建议为主，也不能说 Agent 已经自动完成秒杀、支付或预约。

### 6.5 ToolContext 与日志

代码传入 `ToolContext.TOOL_CALL_HISTORY = List.copyOf(messages)`。它提供的是当前 Loop 的消息快照，而不是数据库全部历史；当前工具也不等于都实际使用了这个上下文字段。

工具原始响应会交回模型。日志中会做截断，避免持久化和显示无限膨胀。**截断日志不等于截断了当前 Loop 的工具响应上下文。**

## 7. RAG：怎样把项目数据变成模型可用的知识

源码：[索引构建器](../src/main/java/com/hmdp/ai/rag/indexer/AiVectorIndexServiceImpl.java)、[检索器](../src/main/java/com/hmdp/ai/rag/retriever/AiRagRetriever.java)、[基础配置](../src/main/java/com/hmdp/ai/config/CommonConfiguration.java)。

### 7.1 先分清三个概念

- **Embedding**：把一段文本转换成一组数，用于表达语义特征。它不负责生成推荐答案。
- **向量检索**：把问题也转成向量，在已有向量中查找相近的文档。
- **RAG**：检索出外部资料，再把资料交给生成模型，让回答基于这些资料。

本项目把 RAG 暴露成 Agent 工具。因此实际链路是：模型决定需要资料 → 调用检索工具 → 工具返回片段 → 作为 ToolResponse 放回 Prompt → 模型回答或继续决策。

并不是每次聊天都强制执行一次 RAG，也不是配置了 Milvus，模型就会自动读取全部向量数据。

### 7.2 为什么同时保留 MySQL 与 Milvus

MySQL 保存结构化业务数据，适合“ID 等于 42”“分类等于 1”等精确条件。向量检索适合“适合聊天聚餐”“偏清淡的菜品”等自然语言语义需求。

Milvus 中的店铺文档是从业务数据构建出的检索副本，不能替代 MySQL 作为业务事实来源。资料变更后如果没有重建，向量副本可能过期；需要精确店铺信息时可以调用详情工具。

店铺画像目前主要拼接店名、分类 ID、商圈、地址、人均、评分、评论数、销量、营业时间，没有凭空补充菜品和环境标签。因此语义检索能力受原始文本质量限制；想了解菜品、环境，需要笔记资料进一步支持。

### 7.3 三类向量集合

| Bean / 集合 | 数据来源 | 文本构造 | 使用场景 |
| --- | --- | --- | --- |
| `knowledgeVectorStore` / `knowledge_vector` | `classpath:knowledge/*.txt` | `TextReader` 读取，`TokenTextSplitter` 切块 | 平台规则、优惠券、会员等知识 |
| `shopProfileVectorStore` / `shop_profile_vector` | `tb_shop` | 结构化字段拼成店铺介绍 | 候选店铺召回 |
| `blogReviewVectorStore` / `blog_review_vector` | `tb_blog`，关联店名 | 标题＋店名＋正文 | 探店笔记和评价相关资料 |

当前代码只对知识 txt 明确使用 TokenTextSplitter；店铺和笔记按构造的一条条 Document 入库。不要说“三类数据都统一切块”。

分成三类集合是为了区分资料用途、分别重建和设置检索方式；不是每个用户创建一个集合。

### 7.4 建库链路：写入之前做什么

以店铺画像为例：

1. `shopService.list()` 读取店铺。
2. `toShopProfileDocument` 拼出文本。
3. metadata 保存 `shopId`、`docType`、分类、地址、评分、坐标等字段。
4. 创建 `Document(id, text, metadata)`。
5. 调用 `shopProfileVectorStore.add(documents)`。
6. VectorStore 集成 EmbeddingModel 完成向量化，并写入 Milvus。

知识文档增加读取 txt 和切块步骤；笔记文档保存 blogId 对应的来源信息，并加上 shopId、userId 等 metadata。

默认向量维度配置为 1024，三个 VectorStore 使用相同的 EmbeddingModel 和 Milvus 客户端。入库与查询应使用兼容的 Embedding 模型及维度；更换模型后即使维度相同，也不能自动认为旧向量仍可比较。

批处理策略是每批最多 10 个 Document。这限制了文档数量，不是严格限制每批 Token 总量。

### 7.5 查询链路与元数据过滤

`vectorSearchBlogsByShop(42, "招牌菜和环境", 3)` 的逻辑是：

1. 设置查询文本、topK 和相似度阈值。
2. 构造精确过滤条件。
3. 调用 `blogReviewVectorStore.similaritySearch(...)`。
4. 返回符合条件的向量命中文档。
5. 转为 DTO，交给模型。

过滤代码：

```java
Filter.Expression filter = new FilterExpressionBuilder()
        .eq(AiMetadataConstants.SHOP_ID, shopId)
        .build();
```

语义相似回答“内容相关吗”，metadata 过滤回答“属于这家店吗”。两者结合，可以避免查询 42 号店的招牌菜时，混入另一家火锅店的相似笔记。

**当前明确的在线店铺范围过滤发生在笔记检索 `searchBlogReviewsByShop`。普通店铺画像检索没有自动加入预算、距离或分类过滤。** 用户提供这些条件，不代表程序已经硬性执行了这些筛选。附近距离是另一个业务工具的能力。

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `ai.agent.rag.top-k` | 5 | 默认最多返回多少条，过滤后可能少于这个数 |
| `similarity-threshold` | 0.65 | 店铺画像、笔记等一般向量检索阈值 |
| `knowledge-similarity-threshold` | 0.35 | 知识向量检索阈值 |

部分工具允许传入 topK 覆盖默认值。阈值是检索过滤参数，不是“答案正确率 65%”。当前没有专门的 reranker 模型，也没有通过代码证明检索效果提升了某个百分比。

### 7.6 平台知识的关键词补强

平台规则里可能包含 SVIP、秒杀、退款等准确业务词，仅依靠语义召回可能漏掉。因此 `searchKnowledge` 执行：

1. 先做知识向量检索。
2. 正常返回后，再扫描本地知识 txt，按空行切段并计算关键词命中数。
3. 如果关键词有结果，保留有关键词命中的向量结果，与关键词结果合并。
4. 按关键词相关度等规则排序并限制 topK。
5. 如果关键词没有结果，则保留原有向量结果。

关键词抽取采用去标点、停用词替换、短文本保留、连续二元组和业务词补充，不是完整中文分词或 BM25。

两个边界：向量查询直接抛异常时不会走到后面的关键词补强，因此不是 Milvus 故障兜底；去重键包含 sourceId，而向量分块与关键词段落的 sourceId 不同，因此不保证同一知识跨路径彻底去重。

### 7.7 初始化、重建与维度检查

- `KnowledgeBaseInitializer` 在启动时按配置调用 `ensureInitialized`，默认启用。
- `has...Documents` 使用固定查询词＋阈值检索进行存在性探测，不是严格查询集合条数；有数据但未命中时也可能触发重建。
- `rebuildAll` 按三类资料依次删除对应文档并重建，不是跨集合原子替换。
- `rebuildShop(shopId)` 更新这个店铺的画像和笔记向量。
- 手动入口为 `POST /ai/agent/index/rebuild/all` 与 `POST /ai/agent/index/rebuild/shop/{shopId}`。

当前没有在这套索引服务中实现业务数据变更后的自动持续同步。面试可以说“提供全量和按店铺重建能力”，不要说“已实时同步 MySQL 到 Milvus”。

`CommonConfiguration` 会检查已有 collection 的维度。维度不匹配且允许 schema 初始化时删除旧 collection，后续初始化重建；不允许时抛异常。这是当前项目的兼容策略，删除会影响旧向量数据，不是无损迁移。启动索引的 `fail-fast=false` 仅影响初始化器捕获到的重建错误，不代表所有 Milvus Bean 创建错误都能被忽略。

## 8. 会话记忆：模型为什么能够理解追问

源码：[DbConversationMemoryService](../src/main/java/com/hmdp/ai/memory/DbConversationMemoryService.java)、[建表 SQL](../src/main/resources/db/ai-agent.sql)。

### 8.1 两张表，各自保存什么

| 表 | 主要字段 | 用途 |
| --- | --- | --- |
| `tb_ai_conversation` | id、user_id、title、scene、status、时间 | 管理用户的会话列表与归属 |
| `tb_ai_message` | id、conversation_id、role、content、tool_name、tool_payload | 保存用户、助手和工具摘要消息 |

数据持久化与模型上下文是两件事：数据库可以保留很多消息，但模型每次只收到程序选择的一部分。

### 8.2 历史窗口的实际算法

```java
loadRecentMessagesBefore(conversationId, beforeMessageId, windowSize)
```

查询条件是：同一会话，角色属于 user/assistant，ID 小于本轮用户消息 ID；按 ID 倒序取 `max(windowSize * 2, 1)` 条，再反转为正序。

默认 `windowSize=8`，最多加载 16 条历史 user/assistant 消息。它接近“8 轮问答”，但代码按消息条数截取，不保证总是 8 组完整的一问一答。

使用 `beforeMessageId` 是因为当前用户消息已经落库；不加边界就可能将它当历史读取，再作为当前问题加入一次。

### 8.3 三种上下文不要混淆

| 内容 | 是否进入本轮模型调用 |
| --- | --- |
| 窗口内的历史 user/assistant | 是 |
| 以前聊天轮次保存的 tool 消息 | 否，历史查询明确排除 |
| 当前 Loop 新产生的工具结果 | 是，放入 ToolResponseMessage 后参与下一轮决策 |

历史工具摘要不恢复，能减少历史噪声；代价是新一轮想看精确工具结果时，可能需要重新查询。

### 8.4 怎样解释“控制 Token 消耗”

准确说法是：“通过历史消息条数窗口限制历史上下文增长，间接降低 Token 消耗。”

当前没有计算每条消息的实际 Token，也没有全局上下文预算、自动摘要压缩或长期记忆检索。本轮 Loop 消息还会不断追加，工具原始响应也可能较长，所以不能说已经严格保证不超过模型上下文上限。

Pinia＋localStorage 保存当前窗口和会话 ID，是前端体验状态；MySQL 是聊天历史来源。推荐快捷入口和本地 mock 产生的显示内容不一定对应后端已保存的会话消息，不能说页面上的所有内容都在 MySQL。

## 9. SSE：怎样把执行进度和答案推到前端

源码：[ChatSseServiceImpl](../src/main/java/com/hmdp/service/impl/ChatSseServiceImpl.java)、[监听器](../src/main/java/com/hmdp/component/ChatMessageCreatedEventListener.java)。

### 9.1 先分清两个“流”

| 阶段 | 模型调用方式 | 前端收到什么 |
| --- | --- | --- |
| Agent Loop 决策与执行 | `chatModel.call`，同步调用 | THINKING/EXECUTING 等状态、工具消息 |
| Loop 完成后的答案整理 | `streamingChatModel.stream` | 文本 `answer_delta` |
| 流式关闭或不可用 | 按固定字符数拆分已有候选答案 | 同样发送 `answer_delta`，但不是真实模型增量生成 |

这意味着：项目同时有真实模型流和文本分块兜底，但不是在每轮思考过程中逐 Token 转发模型输出。片段 delta 也不必然等于一个 Token。

### 9.2 连接保存在哪里

`connect(userId, conversationId)` 创建 `new SseEmitter(0L)`，应用层不设置 emitter 超时时间，然后保存在：

```java
ConcurrentHashMap<StreamKey, CopyOnWriteArrayList<SseEmitter>>
// StreamKey = userId + conversationId
```

一个用户的一场会话可对应多个连接。发送时按这个 key 找到连接列表，调用 `emitter.send(SseEmitter.event().name(type).data(event))`。

连接完成、超时、出错时移除。发送 `done` 事件本身不等于调用 `complete()`；前端在得到答案后会中止读取。代理和网络仍然可能中断连接，0L 不代表永不断线。

### 9.3 事件类型与数据含义

| SSE event | 主要内容 | 前端含义 |
| --- | --- | --- |
| `connected` | conversationId | 已建立连接 |
| `status` | status、detail，可能含 step/toolNames | 展示处理阶段；queued/answering 都是这里的状态值 |
| `message` | 保存后的 tool 或 assistant 消息 | 完整消息通知 |
| `answer_delta` | delta、chunkIndex | 追加文本片段 |
| `answer_done` | messageId、content、status、terminatedByTool | 最终答案完成，以完整 content 为准 |
| `error` | detail | 异步处理异常通知 |
| `done` | status | 任务处理结束 |

`StreamingLoopObserver.onTrace` 推状态，`onToolExecuted` 保存工具摘要并推 message。Loop 自己返回 ERROR 时，监听器仍可能整理其兜底答案并正常走完成事件；不是每种失败都会发送独立的 error 事件。

### 9.4 最终答案为什么还要调用一次模型

Loop 的输出是候选答案。监听器把用户问题、坐标、候选答案和工具日志摘要组成新的 Prompt，让流式模型整理成适合前端展示的自然语言，再逐片段发送。

好处是统一回答格式并提供真实流式生成；代价是额外一次模型调用、额外延迟和 Token，并可能改变候选答案措辞或引入偏差。这个阶段没有重新装入完整历史和完整工具结果，只提供了整理提示中的有限内容。

工具摘要最多使用前 6 条日志，每条 payload 截断至 320 字符后加省略号；其中可能包括状态日志，所以不能声称整理模型看到了所有检索证据。

### 9.5 流式失败怎样恢复

| 情况 | 实际逻辑 |
| --- | --- |
| streaming 关闭或没有 StreamingChatModel | 将候选答案按 chunk 发送 |
| 流正常且有内容 | 返回拼接出的流式文本 |
| 流为空 | 分块发送完整候选答案 |
| 异常且没有输出 | 分块发送完整候选答案 |
| 异常且已输出内容是候选答案前缀 | 只补候选答案剩余部分 |
| 异常且已输出内容不匹配候选答案前缀 | 保留部分内容，再追加完整候选答案 |

最后一种情况可能重复或衔接不自然，不是保证无缝续写。`fallback-chunk-size` 默认 24 字符、代码下限 8，分块循环没有人为延时。

默认 YAML 流超时为 75 秒；属性类的初始值是 45 秒，会被 YAML 默认覆盖。`Flux.timeout(Duration)` 作用于流信号等待，不是整个 Agent 任务统一的总耗时截止时间。

### 9.6 前端为什么使用 fetch，断线怎么办

前端使用 fetch，在请求头带登录 token，通过 `response.body.getReader()` 读字节流、`TextDecoder` 解码，再按空行划分 SSE 事件。它不是直接 new EventSource；fetch 方便携带当前项目使用的 authorization 请求头。

store 收到 delta 后累加文本，收到 answer_done 后使用完整答案。流失败会尝试轮询消息接口，根据 assistant ID 判断是否出现新回复；记录 `chatSent` 是为了尽量避免重复提交。某些网络类错误还会进入带提示的本地 mock 回答，不能把 mock 显示当成后端 Agent 成功运行。

选 SSE 的原因是聊天请求可以普通 POST 提交，长任务结果主要是服务端单向推送，暂不需要 WebSocket 双向消息协议。当前连接保存在单进程内，没有实现多实例事件分发、Last-Event-ID 重放或持久化事件恢复。

## 10. 可靠性、可观测性与真实边界

### 10.1 哪些兜底实际存在

| 层次 | 已有机制 | 不能扩大成什么 |
| --- | --- | --- |
| Loop | 步数限制、空文本重试提示、异常结束、terminate | 不能扩大成自动修复一切错误、通用工具重试 |
| 模型网络 | 配置连接、读写、call 超时 | 不能扩大成统一 Agent 任务总超时 |
| 答案流 | 流为空/失败时使用候选答案 | 不能保证无重复续写 |
| 外部路线/天气 | 开关、白名单、HTTP 超时、本地降级 | 不能扩大成实时导航和天气始终可用 |
| 前端 | SSE 失败后轮询，部分错误再 mock | mock 不是模型真实结果 |

### 10.2 轨迹、工具日志和落库是不同层次

| 内容 | 实际行为 |
| --- | --- |
| AgentLoopTrace | 保存在执行结果中，包含 step/status/detail/toolNames |
| 普通工具 ToolExecutionLog | 原始响应超过 1200 字符时截断并加省略号 |
| 状态日志 | 也进入内存 toolLogs，名称如 agentLoop.thinking |
| MySQL tool 消息 | 普通工具回调时写入；payload 序列化后最多 1000 字符 |
| SSE status | 实时发送阶段；onTrace 本身不落库 |
| 当前 Loop 的 ToolResponse | 使用原始 responseData，不使用日志截断版 |

项目能观察运行阶段，并保留聊天与工具摘要；没有完整持久化每一步 trace、完整 Prompt 和工具调用参数，不能声称可以完整重放所有执行现场。

### 10.3 MCP 相关类怎样介绍才准确

`LocalLifeMcpService` 当前通过 HTTP 向配置的 `/tools/invoke` 发送 `{tool, arguments}`，支持 data/result/payload 包装、默认 2500ms 超时和工具白名单。默认远程调用关闭。

这在仓库中体现为自定义 HTTP 外部工具适配层，没有展示标准 MCP 客户端的完整协议交互。若对接外部 MCP 网关，转换可由网关承担，但不能只因类名包含 Mcp 就宣称当前客户端已完成标准 MCP 协议接入。

本地路线降级使用经纬度计算球面距离并估算方式/时间，不是道路导航；天气降级按月份推断冷暖季节，不是实时天气。降级 DTO 会标注 `degraded` 和 `local-fallback`。

### 10.4 面试时诚实说明的改进项

下面是代码边界或改进方向，不是已经实现的成果：

1. **响应健壮性**：模型结果的 null/畸形结构检查不完整；无效 terminate 或 terminate 与普通工具混合时，存在跳过调用但未补齐对应工具响应的边界。
2. **全局预算**：没有统一任务 deadline、精确 Token 预算或工具输出总长度限制；最大步数只控制 Loop 迭代。
3. **并发会话**：有基于本地 ReentrantLock 的串行协调意图，但锁移除时机存在竞态，且不覆盖多实例。`beforeMessageId` 也可能排除先前任务稍后才生成的 assistant 消息。不能宣称严格保证并发消息顺序和完整上下文。
4. **索引维护**：存在性探测不是严格判空；删除后重建不是原子切换，也没有持续增量同步。
5. **检索质量**：无专门 reranker、无严格跨来源去重；应建立一组固定问题与期望资料，评估召回、回答依据和工具选择。
6. **流式与事件恢复**：二次整理增加成本；连接是进程内状态，没有持久化事件重放。

如果问“优先改什么”，可以选一个具体方向讲清楚，例如“先补响应校验和工具错误协议，再做任务总预算与索引增量更新”，不要把所有复杂框架都堆上去。

## 11. 用一个完整案例串起来

案例：用户在 42 号店铺页面问：“这家店适合三个人聚餐吗？有哪些推荐菜和需要注意的问题？”以下是教学示例，模型实际选择可能不同。

### 第一步：接收与准备

前端把店铺 ID、名称等信息拼入问题文本，建立会话订阅并提交聊天。后端保存用户消息，例如 ID 为 101，事务提交后触发异步监听器。监听器加载 ID 小于 101 的近期历史，构建 Loop 请求。

### 第二步：第一轮模型决策

程序记录 THINKING。模型发现缺少真实店铺信息，返回 `getShopDetail(shopId=42)`。Java 根据名称找到 ToolCallback，通过店铺 Service 获取详情，把结果加入 ToolResponseMessage，并推送 EXECUTING 状态及工具消息。

### 第三步：第二轮模型决策

模型收到店铺详情，但还缺少菜品和评价依据，于是请求 `vectorSearchBlogsByShop(shopId=42, query="聚餐 招牌菜 注意事项", topK=3)`。

检索器构造 shopId 精确条件，将查询向量与该店相关笔记进行检索，返回笔记片段。Java 再把结果交给模型。如果模型选择 `getShopReviewSummary`，则走数据库笔记样本路径；这两种选择不能混为同一个实现。

### 第四步：第三轮结束

模型认为资料足够，单独调用 `terminate(answer, reason)`。Java 解析非空 answer，设置 FINISHED。若模型直接输出普通非空文本，当前代码也接受结束。

### 第五步：流式整理与持久化

监听器把候选答案和有限工具日志摘要交给流式模型整理，收到片段就发送 answer_delta。完成后保存 assistant 消息，发送 answer_done，前端显示完整回答。

### 第六步：用户追问

用户再问“那如果不吃辣呢？”后端重新加载近期 user/assistant 历史，并加入新问题。模型可以理解追问对象；如果历史里缺少足够菜品依据，应再调用工具查询，而不是依赖从未保存的隐藏状态。

这个案例展示了四种不同职责：业务 Service 提供事实，RAG 找相关文本，模型决定与总结，Java 控制流程和推送。

## 12. 简历三条怎样与代码对齐

### 12.1 Agent 工具调用

简历表述：基于 Spring AI 构建本地生活 Agent，设计 Agent Loop 实现“模型决策 → Tool Calling → 工具执行 → 结果反馈 → 再次决策”，通过最大迭代次数、异常兜底及任务终止条件避免无限调用。

这条有明确代码支撑。讲解时补充：手动关闭框架自动工具执行，使用注册表按名称调用 ToolCallback，把工具结果放入 ToolResponseMessage；默认最多 20 轮；有效 terminate 或普通文本均可结束。异常兜底主要是结束任务并返回说明，不是所有错误都会自动修复和重试。

### 12.2 RAG 与历史窗口

简历表述总体成立，但“评论知识库”应解释为探店笔记向量，“元数据过滤”最明确的例子是按 shopId 检索该店笔记，“控制 Token”是基于消息数量的间接控制。

更精确的措辞可写为：

> 基于 Milvus 构建店铺画像、探店笔记及平台规则向量知识库，通过 Embedding 与语义检索召回相关资料，并通过 shopId 元数据过滤限定店铺笔记检索范围；采用历史消息窗口限制历史上下文增长。

### 12.3 SSE 流式交互

简历表述有代码支撑。需要解释阶段区别：Loop 中推送工具执行状态，Loop 结束后通过 StreamingChatModel 流式整理答案；流式不可用时分块发送候选答案。

不能讲成“每一步模型思考都逐 Token 输出”“完全没有二次模型调用”或“断线可以从任意 Token 无缝恢复”。

### 12.4 两分钟项目介绍练习稿

> 我的项目是在原有 Java 本地生活系统上增加 AI 助手，主要处理店铺咨询、推荐和探店评价分析。用户的问题往往需要组合店铺查询和笔记检索，所以我基于 Spring AI 将现有 Service 包装成工具，并组织了一个多轮执行循环。
>
> 每轮把系统提示词、近期历史和已有工具结果交给模型。模型返回工具名称和 JSON 参数后，Java 从注册表找到 ToolCallback 执行，再把结果封装为 ToolResponseMessage 交回模型。信息足够就结束，同时用最大轮次和异常处理控制执行边界。
>
> 数据方面，我把店铺画像、探店笔记和平台规则构建成三个 Milvus 向量集合，通过 Embedding 做语义召回；查询指定店铺的笔记时增加 shopId 过滤，减少串店信息。聊天历史保存在 MySQL，只加载近期 user 和 assistant 消息，限制历史上下文增长。
>
> 交互方面，用户消息先落库，事务提交后异步处理，通过 SSE 推送执行状态，最终答案再由流式模型整理输出。当前实现是单 Agent 的多轮工具调用，主要用于查询和建议；索引增量同步、完整执行轨迹持久化和全局 Token 预算是后续可以完善的方向。

这段用于练习表达，请按你实际参与的工作调整主语，不要把尚未理解或未验证的内容说成亲自完成的成果。

## 13. 高频追问：回答要落到本项目

### Q1：为什么不是直接调一次大模型？

模型没有平台数据库里的实时资料，也不能自己执行 Service。工具提供真实查询能力，循环让模型在拿到结果后继续补查或总结。简单问题也允许直接回答，不强制每次调用工具。

### Q2：为什么不直接用固定工作流？

固定工作流适合步骤稳定的任务；这里用户可能问规则、店铺或笔记，需要的工具不同，因此让模型选择下一步。代价是路径不确定，需要边界控制。当前同步推荐和店铺分析也复用同一个 Loop，而不是各自拥有完整固定分析流水线。

### Q3：Tool Calling 与 RAG 是什么关系？

Tool Calling 解决“如何请求并执行能力”，RAG 解决“如何找资料给模型”。RAG 可以被包装成一个工具，本项目就是这么接入的；其他工具也可以直接查询 MySQL，不必经过向量库。

### Q4：模型怎么知道有哪些工具？

通过 @Tool 方法生成工具定义，包含名称、描述和输入结构，随模型调用提供。模型返回结构化调用请求，Java 根据名称分发。模型没有直接调用本地方法。

### Q5：怎么证明你实现了 Agent Loop？

看 ManualToolAgentLoopExecutor 的 for 循环：每轮调用模型、处理工具请求、执行回调、追加 ToolResponseMessage，再进入下一轮。不是仅在代码里写了一个 Agent 类名。

### Q6：怎么避免无限调用？

代码设置最大步数、文本回答终止和 terminate 终止；空输出只在额度内重试，未知工具或工具异常结束。提示词减少重复调用。但还没有整个任务的硬 deadline 或相同工具参数去重，所以不把“有步数限制”扩大成“任何情况都立即停止”。

### Q7：为什么按店铺过滤还要向量检索？

过滤确定数据范围，向量检索在范围内找相关内容。shopId 防止串店，查询文本让结果聚焦菜品或环境；仅过滤会拿到很多不相关笔记，仅向量检索可能拿到别家店。

### Q8：怎么保证 RAG 回答可靠？

当前用平台数据、元数据过滤、样本提示和提示词约束降低无依据回答，但不能保证零幻觉。后续应评估检索命中、工具选择和答案依据；没有测试数据时不报准确率提升数字。

### Q9：历史 8 轮会不会仍然超 Token？

会。实际是最多 16 条历史消息，长消息、本轮工具响应和多次迭代仍可能占用大量 Token。当前是消息窗口，不是 Token 级预算；改进可以是按 Token 裁剪、工具结果限长和摘要。

### Q10：为什么事务提交后异步？

保证用户消息已经提交，再让异步线程读取和处理；模型耗时不占住提交请求。这里是 Spring 应用内事件，不具备持久化 MQ 的消费重试和进程重启恢复能力。

### Q11：SSE 与 WebSocket 怎么选？

当前请求由 POST 发起，服务器单向推送进度和答案，SSE 满足需求。前端用 fetch 读取流，也能带授权头。当前还需要注意代理超时、连接丢失和多实例分发。

### Q12：一次回答调用几次模型？

取决于决策轮数。Loop 每个 step 调用一次 ChatModel；聊天路径通常还会额外调用一次 StreamingChatModel 整理答案。同步推荐/分析直接返回 Loop 结果，没有这次流式整理。

### Q13：数据更新后向量怎么办？

目前提供全量和单店重建接口，启动时做检索探测。尚未自动持续同步。可以进一步在业务更新后发事件更新索引，并考虑删除、幂等、失败重试和版本切换。

### Q14：工具报错会让模型自己纠正吗？

当前普通工具执行异常直接结束 Loop，不会把结构化错误返回模型让它自主修正参数。那是一种可改进策略，不能说已经实现。

### Q15：新增一个工具要改哪些地方？

先确定业务 Service 能力和返回 DTO，在已注册工具类中增加 @Tool 方法及参数描述；如果是新工具 Bean，要加入注册逻辑。再验证模型能理解用途、参数边界合理，并检查错误和日志路径。不要把所有 Service 方法无差别暴露给模型。

## 14. 最后按代码做一次自检

按下面顺序打开文件，每个文件只回答一个问题，再深入细节。

1. [AiAgentController](../src/main/java/com/hmdp/ai/controller/AiAgentController.java)：聊天入口与同步推荐入口有什么区别？
2. [AiAgentServiceImpl](../src/main/java/com/hmdp/ai/service/impl/AiAgentServiceImpl.java)：消息什么时候落库，事件什么时候发布？
3. [ChatMessageCreatedEventListener](../src/main/java/com/hmdp/component/ChatMessageCreatedEventListener.java)：异步任务怎样串起历史、Loop、流式和最终保存？
4. [ManualToolAgentLoopExecutor](../src/main/java/com/hmdp/ai/agent/loop/ManualToolAgentLoopExecutor.java)：工具结果在哪一行加入 messages？哪些分支 return？
5. [AgentLoopToolRegistry](../src/main/java/com/hmdp/ai/agent/loop/AgentLoopToolRegistry.java)：工具名如何映射到回调？
6. [DianPingAgentTools](../src/main/java/com/hmdp/ai/tool/DianPingAgentTools.java)：哪几个工具直接查询业务，哪几个走向量检索？
7. [AiVectorIndexServiceImpl](../src/main/java/com/hmdp/ai/rag/indexer/AiVectorIndexServiceImpl.java)：一条店铺如何变成 Document？
8. [AiRagRetriever](../src/main/java/com/hmdp/ai/rag/retriever/AiRagRetriever.java)：shopId 过滤在哪里，知识补强什么时候运行？
9. [DbConversationMemoryService](../src/main/java/com/hmdp/ai/memory/DbConversationMemoryService.java)：历史查询排除了什么？
10. [ChatSseServiceImpl](../src/main/java/com/hmdp/service/impl/ChatSseServiceImpl.java)：用户、会话和连接如何对应？

完成标准：不看文档，能够从“用户在店铺页面提问”讲到“模型请求工具、Java 查数据、反馈模型、流式输出、保存回答”，并且能指出每个环节对应哪个类。做到这一点，比背更多框架名更有助于回答项目追问。
