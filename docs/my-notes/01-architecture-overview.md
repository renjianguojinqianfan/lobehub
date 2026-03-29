# LobeHub 整体架构概览

> **生成日期**: 2026-03-29  
> **文档版本**: v1.0  
> **探索范围**: Monorepo 结构、核心模块、运行时层、数据层

---

## 一、架构总览

### 1.1 分层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRESENTATION 层                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  src/features/ - 69个业务功能模块（UI组件 + 本地状态）   │   │
│  │  src/app/ - Next.js App Router 路由和页面              │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                        STATE 层                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  src/store/ - 27个全局状态管理（Zustand + Immer）        │   │
│  │  src/services/ - 61个 API 服务层                        │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                        API 层                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  src/server/ - tRPC API (Routers + Modules + Services)  │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                        RUNTIME 层                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  packages/agent-runtime - Agent 执行引擎                │   │
│  │  packages/model-runtime - 多模型运行时（80+提供商）     │   │
│  │  packages/context-engine - 上下文管道处理               │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                        DATA 层                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  packages/database - Drizzle ORM + PostgreSQL           │   │
│  │  packages/file-loaders - 多格式文件加载器               │   │
│  └─────────────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│                        INFRASTRUCTURE 层                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  packages/types - 全局类型定义                          │   │
│  │  packages/utils - 通用工具函数                          │   │
│  │  packages/const - 常量定义                              │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 二、Monorepo 包组织

### 2.1 包结构（59个子包）

```
lobehub/
├── apps/
│   └── desktop/              # Electron 桌面应用
├── packages/
│   ├── types/                # 全局类型定义 ⭐
│   ├── utils/                # 通用工具函数 ⭐
│   ├── const/                # 常量定义
│   ├── config/               # 应用配置
│   ├── database/             # 数据库层（Drizzle ORM）⭐⭐
│   ├── agent-runtime/        # Agent 执行引擎 ⭐⭐⭐
│   ├── model-runtime/        # 模型运行时（80+提供商）⭐⭐⭐
│   ├── context-engine/       # 上下文管道引擎 ⭐⭐
│   ├── conversation-flow/    # 对话流渲染
│   ├── prompts/              # 提示词管理系统
│   ├── builtin-tools/        # 内置工具聚合入口
│   ├── builtin-tool-*/       # 20+ 具体内置工具
│   ├── builtin-skills/       # 内置技能集
│   ├── builtin-agents/       # 内置 Agent 模板
│   ├── chat-adapter-*/       # 聊天适配器（微信/QQ/飞书）
│   ├── file-loaders/         # 多格式文件加载
│   ├── fetch-sse/            # SSE 流式请求
│   ├── web-crawler/          # 网页爬取
│   └── ... (59 total)
└── src/                      # 主 Next.js 应用
```

### 2.2 核心包依赖关系

```
                        @lobechat/types ⭐ (被所有包依赖)
                                │
            ┌───────────────────┼───────────────────┐
            ▼                   ▼                   ▼
    @lobechat/utils    @lobechat/const    @lobechat/config
            │                   │                   │
            └───────────────────┼───────────────────┘
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
        @lobechat/database ⭐⭐      @lobechat/model-runtime ⭐⭐⭐
                    │                       │
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │                       │
        @lobechat/agent-runtime ⭐⭐⭐   @lobechat/context-engine ⭐⭐
                    │                       │
                    └───────────┬───────────┘
                                │
                    ┌───────────▼───────────┐
                    │  @lobechat/builtin-*  │
                    └───────────────────────┘
                                │
                    ┌───────────▼───────────┐
                    │      src/features/    │
                    └───────────────────────┘
```

### 2.3 包命名规范

| 前缀模式 | 用途 | 示例 |
|----------|------|------|
| `@lobechat/*` | 核心基础设施 | `types`, `utils`, `const` |
| `@lobechat/agent-*` | Agent 相关 | `agent-runtime`, `agent-manager-runtime` |
| `@lobechat/model-*` | 模型相关 | `model-runtime`, `model-bank` |
| `@lobechat/builtin-*` | 内置资源 | `builtin-tools`, `builtin-skills` |
| `@lobechat/builtin-tool-*` | 具体工具 | `builtin-tool-calculator`, `builtin-tool-web-browsing` |
| `@lobechat/chat-adapter-*` | 平台适配器 | `chat-adapter-wechat`, `chat-adapter-qq` |
| `@lobechat/*-runtime` | 运行时 | `agent-runtime`, `model-runtime` |
| `@lobechat/*-engine` | 引擎 | `context-engine` |

---

## 三、核心技术栈与决策

### 3.1 技术栈总览

| 层级 | 技术 | 决策原因 |
|------|------|----------|
| **框架** | Next.js 16 + React 19 | App Router + RSC，减少客户端 JS |
| **语言** | TypeScript 5.9 | 全链路类型安全 |
| **状态管理** | Zustand + Immer | 轻量(~1KB)、无样板代码、TS 原生支持 |
| **样式** | antd-style (CSS-in-JS) | 动态主题、组件级样式隔离 |
| **API** | tRPC | 端到端类型安全，无需 API 文档 |
| **数据库** | PostgreSQL + Drizzle ORM | 类型安全 SQL、自动迁移 |
| **ORM** | Drizzle | 类型安全、SQL-like API |
| **认证** | Better Auth | 现代、支持 MFA、Passkey |
| **桌面端** | Electron + electron-vite | 跨平台、Node.js 访问 |
| **包管理** | pnpm workspaces | 严格依赖管理、workspace 协议 |

### 3.2 关键架构决策

#### 为什么选择 Zustand 而不是 Redux?

| 维度 | Zustand | Redux |
|-----|---------|-------|
| 包体积 | ~1KB | ~10KB+ |
| 模板代码 | 极少 | 多 (actions/reducers/types) |
| TypeScript | 原生支持 | 需额外配置 |
| 中间件 | 简洁 | 复杂的 middleware 链 |
| 学习曲线 | 低 | 高 |

**Slice 模式实现**:
```typescript
// 每个功能域一个 Slice
interface AgentStore extends 
  AgentSliceAction,
  BotSliceAction, 
  PluginSliceAction {}

// 使用 createWithEqualityFn + shallow 优化重渲染
export const useAgentStore = createWithEqualityFn<AgentStore>()(
  devtools(createStore), 
  shallow
);
```

#### 为什么选择 tRPC 而不是 REST?

- **端到端类型安全**: 客户端和服务端共享类型定义
- **自动 API 文档**: 无需手动维护 Swagger/OpenAPI
- **开发体验**: IDE 自动补全、重构安全
- **性能**: 支持批量请求、订阅

#### 为什么选择 Drizzle 而不是 Prisma?

- **类型安全 SQL**: 保留 SQL 的灵活性
- **轻量级**: 无生成步骤、无 schema 文件
- **性能**: 运行时开销更小

---

## 四、核心模块详解

### 4.1 Agent Runtime (packages/agent-runtime/)

**职责**: Agent 执行引擎，管理 Agent 的决策循环和指令执行

**核心组件**:

```typescript
// AgentRuntime - 引擎类
class AgentRuntime {
  constructor(agent: Agent, config?: RuntimeConfig)
  
  // 核心执行循环
  async step(state: AgentState, context?: AgentRuntimeContext): Promise<StepResult>
  
  // 工具审批与干预
  async approveToolCall(state: AgentState, approvedToolCall: ChatToolPayload)
  interrupt(state: AgentState, reason: string, canResume: boolean)
  async resume(state: AgentState, reason?: string, context?: AgentRuntimeContext)
}

// Agent 接口 - "大脑"
interface Agent {
  runner: (context: AgentRuntimeContext, state: AgentState) => Promise<AgentInstruction | AgentInstruction[]>
  modelRuntime?: (payload: unknown) => AsyncIterable<any>
  calculateUsage?: (operationType, operationResult, previousUsage) => Usage
  tools?: ToolRegistry
}

// 指令类型系统
-type AgentInstruction = 
  | { type: 'call_llm', payload: CallLLMPayload }
  | { type: 'call_tool', payload: CallingToolPayload }
  | { type: 'call_tools_batch', payload: ToolsBatchPayload }
  | { type: 'exec_task' | 'exec_tasks' }
  | { type: 'request_human_approve' }
  | { type: 'request_human_prompt' }
  | { type: 'finish', reason: FinishReason }
```

**关键文件**:
- `src/core/runtime.ts` - AgentRuntime 核心引擎
- `src/types/instruction.ts` - 指令类型系统
- `src/agents/GeneralChatAgent.ts` - 通用聊天 Agent 实现

### 4.2 Model Runtime (packages/model-runtime/)

**职责**: 统一模型运行时层，支持 80+ 模型提供商

**核心组件**:

```typescript
// LobeRuntimeAI - 基础接口
interface LobeRuntimeAI {
  baseURL?: string
  
  // 核心对话能力
  chat?: (payload: ChatStreamPayload, options?: ChatMethodOptions) => Promise<Response>
  
  // 多模态能力
  createImage?: (payload: CreateImagePayload) => Promise<CreateImageResponse>
  createVideo?: (payload: CreateVideoPayload) => Promise<CreateVideoResponse>
  
  // 嵌入能力
  embeddings?: (payload: EmbeddingsPayload, options?: EmbeddingsOptions) => Promise<Embeddings[]>
  
  // 模型管理
  models?: () => Promise<AIBaseModelCard[]>
}

// ModelRuntime - 包装器
class ModelRuntime {
  constructor(runtime: LobeRuntimeAI, hooks?: ModelRuntimeHooks)
  
  static initializeWithProvider(
    provider: string,
    params: ClientOptions & ProviderSpecificParams,
    hooks?: ModelRuntimeHooks
  ): ModelRuntime
}

// 80+ 提供商映射
const providerRuntimeMap = {
  openai: LobeOpenAI,
  anthropic: LobeAnthropicAI,
  google: LobeGoogleAI,
  azure: LobeAzureOpenAI,
  bedrock: LobeBedrockAI,
  ollama: LobeOllamaAI,
  deepseek: LobeDeepSeekAI,
  // ... 80+ more
}
```

**适配器工厂模式**:
```typescript
// OpenAI 兼容工厂
export function createOpenAICompatibleRuntime(
  options: OpenAICompatibleFactoryOptions
): new (...args: any[]) => LobeOpenAICompatibleRuntime

// Anthropic 兼容工厂
export function createAnthropicCompatibleRuntime(
  options: AnthropicCompatibleFactoryOptions
): new (...args: any[]) => LobeAnthropicCompatibleRuntime
```

**关键文件**:
- `src/core/ModelRuntime.ts` - 模型运行时主类
- `src/core/BaseAI.ts` - LobeRuntimeAI 基础接口
- `src/runtimeMap.ts` - 80+ 提供商运行时映射

### 4.3 Database (packages/database/)

**职责**: 数据层，Drizzle ORM + PostgreSQL

**核心组件**:

```typescript
// Drizzle Schema 定义
export const agents = pgTable('agents', {
  id: text('id').primaryKey(),
  slug: varchar('slug', { length: 100 }),
  title: varchar('title', { length: 255 }),
  systemRole: text('system_role'),
  model: text('model'),
  provider: text('provider'),
  params: jsonb('params').default({}),
  plugins: jsonb('plugins').$type<string[]>(),
  userId: text('user_id').references(() => users.id),
  ...timestamps,
})

// Repository 模式
class CompressionRepository {
  constructor(db: LobeChatDatabase, userId: string)
  
  async createCompressionGroup(params: CreateCompressionGroupParams): Promise<string>
  async getCompressionGroups(topicId: string): Promise<CompressionGroupResult[]>
  async updateCompressionContent(groupId: string, content: string, metadata?)
  async markMessagesAsCompressed(messageIds: string[], groupId: string)
}
```

**Schema 列表** (26+):
- `agents` - Agent 表
- `messages` - 消息表
- `messageGroups` - 消息组（支持多模型并行）
- `sessions` - 会话表
- `topics` - 话题表
- `users` - 用户表
- `files` - 文件表
- `chunks` / `embeddings` - RAG 相关
- `aiInfra` - AI 基础设施表

**关键文件**:
- `src/schemas/` - Drizzle Schema 定义
- `src/repositories/` - Repository 模式实现
- `src/core/db-adaptor.ts` - 数据库适配器

---

## 五、业务功能模块 (src/features/)

### 5.1 核心功能模块

| 模块 | 职责 | 关键组件 |
|------|------|----------|
| **Conversation** | 对话核心功能 | `ChatList/`, `ChatItem/`, `Messages/` |
| **ChatInput** | 聊天输入框 | `Desktop/`, `Mobile/`, `InputEditor/` |
| **AgentBuilder** | Agent 构建器 | `AgentBuilderProvider.tsx` |
| **AgentSetting** | Agent 设置面板 | `AgentMeta/`, `AgentPrompt/`, `AgentPlugin/` |

### 5.2 MCP 插件系统

| 模块 | 职责 |
|------|------|
| **MCP** | MCP 插件管理 |
| **MCPPluginDetail** | MCP 插件详情 |
| **PluginSettings** | 插件设置 |

### 5.3 其他重要模块

- **FileSidePanel** / **FileViewer** - 文件管理
- **PageEditor** / **PageExplorer** - 页面管理
- **ModelSelect** / **ModelSwitchPanel** - 模型选择
- **ResourceManager** - 资源管理
- **DataImporter** - 数据导入
- **SkillStore** - 技能商店

---

## 六、状态管理 (src/store/)

### 6.1 Store 组织

| Store | 职责 | Slice 数量 |
|-------|------|------------|
| **agent** | Agent 状态管理 | 6 (agent, bot, builtin, cron, knowledge, plugin) |
| **chat** | 聊天状态管理 | 10 (aiAgent, aiChat, builtinTool, message, operation, plugin, portal, thread, topic, translate, tts) |
| **session** | 会话状态管理 | 1+ |
| **user** | 用户状态管理 | 5 (auth, common, onboarding, preference, settings) |
| **aiInfra** | AI 基础设施状态 | 1+ |
| **file** | 文件状态 | 1+ |
| **discover** | 发现页状态 | 1+ |

### 6.2 Store 设计模式

```typescript
// Slice Pattern
interface AgentStore {
  ...initialState,
  ...flattenActions<AgentStoreAction>([
    createAgentSlice(...params),
    createBotSlice(...params),
    createBuiltinAgentSlice(...params),
    createCronSlice(...params),
    createKnowledgeSlice(...params),
    createPluginSlice(...params),
  ]),
}

// 使用
const useAgentStore = createWithEqualityFn<AgentStore>()(
  devtools(createStore), 
  shallow
);
```

---

## 七、服务端 API (src/server/)

### 7.1 tRPC Router 结构

```
src/server/routers/
├── lambda/           # 主业务路由 (56+ 路由)
│   ├── index.ts      # 根路由聚合
│   ├── agent.ts      # Agent 管理
│   ├── aiChat.ts     # AI 对话
│   ├── aiAgent.ts    # AI Agent
│   ├── aiModel.ts    # AI 模型
│   ├── aiProvider.ts # AI 提供商
│   ├── message.ts    # 消息管理
│   ├── session.ts    # 会话管理
│   ├── topic.ts      # 话题管理
│   ├── file.ts       # 文件管理
│   ├── knowledge.ts  # 知识库
│   ├── plugin.ts     # 插件
│   ├── user.ts       # 用户
│   └── ... (56+ 路由)
├── async/            # 异步处理路由
├── mobile/           # 移动端专用路由
└── tools/            # 工具路由
```

### 7.2 Server Modules

- **AgentRuntime** - Agent 运行时协调
- **AgentTracing** - Agent 追踪
- **AssistantStore** - 助手商店
- **ContentChunk** - 内容分块
- **ModelRuntime** - 模型运行时
- **PluginStore** - 插件商店

---

## 八、架构设计模式总结

| 模式 | 应用位置 | 说明 |
|------|----------|------|
| **Layered Architecture** | 全项目 | 清晰的分层：Presentation → State → API → Service → Infrastructure |
| **Slice Pattern** | Store | 每个 store 由多个 slice 组成，关注点分离 |
| **Strategy Pattern** | Agent.runner | 不同的 Agent 实现不同的决策策略 |
| **Factory Pattern** | Model Runtime | 统一创建兼容 OpenAI/Anthropic API 的运行时 |
| **Adapter Pattern** | Model providers | 将不同提供商 API 适配为统一接口 |
| **Repository Pattern** | Database | 封装数据访问逻辑 |
| **State Machine** | AgentState.status | 管理 Agent 执行状态 |
| **Instruction Pattern** | AgentRuntime | 将 Agent 决策与执行分离 |
| **Hook Pattern** | ModelRuntimeHooks | 在关键生命周期点插入自定义逻辑 |

---

## 九、关键文件清单

### 9.1 运行时层

| 文件 | 说明 |
|------|------|
| `packages/agent-runtime/src/core/runtime.ts` | AgentRuntime 核心引擎 |
| `packages/agent-runtime/src/types/instruction.ts` | Agent 指令类型系统 |
| `packages/agent-runtime/src/agents/GeneralChatAgent.ts` | 通用聊天 Agent 实现 |
| `packages/model-runtime/src/core/ModelRuntime.ts` | 模型运行时主类 |
| `packages/model-runtime/src/core/BaseAI.ts` | LobeRuntimeAI 基础接口 |
| `packages/model-runtime/src/runtimeMap.ts` | 80+ 提供商运行时映射 |

### 9.2 数据层

| 文件 | 说明 |
|------|------|
| `packages/database/src/schemas/agent.ts` | Agent 表 Drizzle Schema |
| `packages/database/src/schemas/message.ts` | Message 表 Drizzle Schema |
| `packages/database/src/repositories/compression/index.ts` | Compression Repository |
| `packages/database/src/core/db-adaptor.ts` | 数据库适配器 |

### 9.3 状态管理

| 文件 | 说明 |
|------|------|
| `src/store/agent/store.ts` | Agent Store 定义 |
| `src/store/chat/store.ts` | Chat Store 定义 |
| `src/store/middleware/createDevtools.ts` | Redux DevTools 中间件 |

### 9.4 服务端 API

| 文件 | 说明 |
|------|------|
| `src/server/routers/lambda/index.ts` | 主 tRPC 路由聚合（56+ 路由） |
| `src/server/modules/AgentRuntime/AgentRuntimeCoordinator.ts` | Agent 运行时协调器 |
| `src/libs/trpc/lambda/context.ts` | tRPC 上下文创建 |

### 9.5 配置

| 文件 | 说明 |
|------|------|
| `pnpm-workspace.yaml` | pnpm workspace 定义 |
| `next.config.ts` | Next.js 配置 |
| `tsconfig.json` | TypeScript 配置 |
| `vite.config.ts` | Vite 配置（SPA 模式） |

---

## 十、下一步学习建议

### 10.1 深入学习路径

1. **Week 1**: 基础架构层
   - 项目启动流程 + pnpm workspace 配置
   - Zustand 状态管理（src/store/）
   - Drizzle ORM + 数据库设计

2. **Week 2**: 运行时层 ⭐⭐⭐
   - packages/agent-runtime
   - packages/model-runtime
   - 流式响应实现

3. **Week 3**: 业务功能层
   - src/features/Chat
   - src/tools/（Artifacts、Inspector）
   - MCP 插件系统集成

4. **Week 4**: 高级特性
   - 知识库 RAG 实现
   - Electron 桌面应用
   - tRPC API 设计

### 10.2 练习任务

| 难度 | 任务 | 学习目标 |
|------|------|----------|
| ⭐ | 添加新的 AI 模型配置 | 理解 model-runtime 配置 |
| ⭐⭐ | 自定义 Chat 主题 | 理解 antd-style + @lobehub/ui |
| ⭐⭐⭐ | 实现新的内置 tool | 理解 src/tools/ 扩展机制 |
| ⭐⭐⭐⭐ | 添加数据库表 + API | 理解 Drizzle + tRPC 流程 |
| ⭐⭐⭐⭐⭐ | 开发 MCP 插件 | 理解插件生态系统 |

---

*文档生成时间: 2026-03-29*  
*探索代理: 4个并行探索任务*  
*覆盖范围: Monorepo结构、核心模块、运行时层、数据层*
