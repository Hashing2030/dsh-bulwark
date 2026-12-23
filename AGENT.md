# 项目说明

## 项目概述

**dsh-bulwark**（旧名 dsh-fortress）是一个 DeepSeek Harness (DSH) 插件：向 systemPrompt 注入一段可配置的守则，并在工具调用层拦截对受保护路径的修改与对受保护插件的卸载。

- 宿主框架：DeepSeek Harness (DSH) 插件系统
- 语言：TypeScript 5（ESM，`package.json` 为 `type: module`）
- 插件框架：Cordis（`@deepseek-ai/cordis`），`ctx.effect` 生命周期托管
- 形态：单包、仅宿主端（无客户端、无 React、无 HTTP 路由）
- 入口：`src/index.ts`（具名导出 `name` / `inject` / `apply`），由 `tsdown` 打成 `dist/index.js`
- 词法切分：`src/shell-tokenizer.ts`（纯函数、零依赖）
- 配置文件：`$DSH_HOME/dsh-bulwark/config.json`（未设 DSH_HOME 时退回 `~/.dsh`），字段见 `CONFIG.md`
- 守卫调试：设置 `DSH_BULWARK_DEBUG=1` 才输出 `[dsh-bulwark:debug]` 日志（默认静默）
- 逃生通道：`DSH_FORTRESS_DISABLE=1` 让 DSH 启动时完全不加载本插件（变量名是旧名遗留，勿改）

> 本插件是**基于命令文本与工具名的启发式守卫**，用于拦截 AI 误操作，不是安全沙箱；
> 绕过面与限制见 README「威胁模型与已知边界」。

## 项目结构

- `src/index.ts` —— 插件主体：配置读取 / 守则注入 / `tools.guard()` 守卫 / 配置热重载
- `src/shell-tokenizer.ts` —— bash 命令词法切分
- `tests/e2e.test.ts` —— 端到端回归（迷你测试框架，node 直接运行）
- `tests/shell-tokenizer.test.ts` —— tokenizer 用例
- `scripts/protect.sh` —— 配置 CLI（add / list / remove / test / set-rules）
- `types/deepseek-ai.d.ts` —— `@deepseek-ai/*` 类型桩
- `cordis.yml` / `cordis.patch.yml` —— loader 补丁（两份内容必须一致）

## 核心操作指令

- 安装依赖：`pnpm install`
- 类型检查：`pnpm typecheck`
- 构建：`pnpm build`（tsdown → `dist/index.js`）
- 测试：`pnpm test`（先 tokenizer 再 e2e）；也可单独 `pnpm test:e2e`
- 本地开发启动：`dsh web --patch cordis.yml`（须从项目根目录运行）

## 代码风格规范

- 类型定义：必须使用 TypeScript 强类型约束，禁止 `any`（特殊场景需注释说明）。
- 模块拆分：按功能点拆分模块，单文件尽量不超过 800 行。
- 代码注释：中文注释，四层结构（总体 → 定义 → 举例 → 详细）。
- 命名规范：变量名直接反映含义，避免缩写。
- Git 提交信息使用中文（或 `chore:` 等前缀 + 中文说明）。

## 安全要求

- 敏感凭证：API 密钥、令牌必须从环境变量或本地密钥存储读取，严禁写进仓库，也不要写进日志。
- 守卫日志不能默认打印工具参数（命令原文可能含密钥）；调试日志由 `DSH_BULWARK_DEBUG=1` 控制。

## 注意事项（红线）

- 不要修改宿主框架（`node_modules`、`@deepseek-ai/*`）里的任何东西；对 `@deepseek-ai/*` 只用 `import type`。
- 修改守卫逻辑前先看 `tests/e2e.test.ts`，改动后 `pnpm test` 必须通过。
- 配置文件改动会热重载（目录 watch）；不要把 `DSH_HOME` 写死为个人路径。
- 变更前检查分叉/未提交修改，不要回滚用户本地未提交的改动。
