# AGENTS.md - LobeChat AI 开发指南

> **AI 助手角色**: 具备 React/TypeScript 专长的全栈高级工程师
> **项目类型**: Next.js + Electron 桌面应用（Monorepo 架构）

---

## 1. 常用命令速查

### 开发环境
```bash
pnpm install          # 安装依赖
bun run dev          # 启动完整开发服务器
bun run dev:spa      # 仅启动 SPA 模式
```

### 构建与测试
```bash
bun run build        # 生产环境构建
bun run lint         # 运行所有代码检查（TS + 样式 + 类型 + 循环依赖）
bun run lint:fix     # 自动修复代码风格问题

# ⚠️ 只运行单个测试文件 - 永远不要运行全部测试（约需10分钟）
bunx vitest run --silent='passed-only' 'src/path/to/file.test.ts'
```

### 包管理器使用规范
| 操作 | 命令 |
|-----------|---------|
| 安装依赖 | `pnpm add <包名>` / `pnpm add -D <包名>` |
| 运行脚本 | `bun run <脚本名>` |
| 运行可执行文件 | `bunx <命令>` |

**⚠️ 禁止使用 `npm` 或 `yarn`**

---

## 2. 代码风格指南

### TypeScript 规范
- 启用严格模式 - 禁止使用 `any`，使用 `unknown` 配合类型守卫
- 对象类型优先使用 `type` 而非 `interface`
- 公共 API 必须显式声明返回类型
### 命名规范
```typescript
// PascalCase: 组件名称
const UserProfile = () => {}
// camelCase: Hooks、工具函数、变量
const useUserData = () => {}
const formatDate = () => {}
// UPPER_SNAKE_CASE: 常量
const MAX_RETRY_COUNT = 3
```
### 导入顺序（ESLint 强制）
```typescript
// 1. React/Next  2. 外部库  3. 内部别名(@/)  4. 相对路径(./)
import { useState } from 'react';
import { create } from 'zustand';
import { Button } from '@/components/Button';
import { helper } from './utils';
```
### 文件目录结构
```
src/
├── app/           # Next.js 应用路由
├── components/    # 可复用 UI 组件
├── features/      # 功能模块
├── hooks/         # 自定义 Hooks
├── libs/          # 第三方库封装
├── services/      # API 服务层
├── store/         # Zustand 状态管理
├── types/         # 全局类型定义
└── utils/         # 工具函数
```

---

## 3. Git 工作流

### 分支策略
- **开发分支**: `canary` | **发布分支**: `main`
- 功能分支从 `canary` 创建

### 分支命名与提交规范
```
分支: feat/功能名, fix/bug描述, docs/文档更新
提交:  ✨ feat:, 🐛 fix:, 📚 docs:, ♻️ refactor: (使用 gitmoji)
```
---

## 4. 测试规范

- 测试文件与组件同目录: `Component.tsx` + `Component.test.tsx`
- 外部服务模拟放在 `__mocks__/` 目录
- 使用 `vi.mock()` 进行模块模拟
- 编写测试前请先阅读 `.agents/skills/testing/SKILL.md`

---

## 5. 源码学习指南

### 学习路径
```
阶段1: 架构概览 → 阶段2: 核心模块 → 阶段3: 功能深入 → 阶段4: 贡献实践
```

### 核心模块优先级
| 优先级 | 模块 | 说明 |
|--------|------|------|
| P0 | `src/app/` | Next.js 路由和页面结构 |
| P0 | `src/store/` | Zustand 状态管理 |
| P1 | `src/features/` | 功能模块实现 |
| P1 | `src/services/` | API 服务层 |
| P2 | `src/components/` | UI 组件库 |
| P2 | `src/hooks/` | 自定义 Hooks |

### 笔记存放
```
docs/my-notes/          # 个人学习笔记目录
├── architecture/       # 架构笔记
├── modules/           # 模块分析
└── questions/         # 问题记录
```

---

## 6. 重要规则

1. **永远不要运行 `bun run test`** - 使用上面的单文件测试命令
2. **文件路径使用单引号包裹** - 避免 shell 扩展问题
3. **脚本使用 `bun`，包管理使用 `pnpm`**
4. **PR 审查前阅读 `.agents/skills/code-review/SKILL.md`**
5. **禁止提交 `console.log`** - 使用 `logger.debug()`
6. **移动优先设计** - 使用 `antd-style` 断点

---

## 7. 技术栈

| 类别 | 技术 |
|----------|-----------|
| 框架 | Next.js 15（App Router） |
| UI 组件 | Ant Design 5 + antd-style |
| 状态管理 | Zustand + Immer |
| 数据请求 | TanStack Query |
| 测试 | Vitest + React Testing Library |
| 样式 | CSS-in-JS（Emotion） |
| 桌面端 | Electron |

*最后更新: 2026年3月*
