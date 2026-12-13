# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库性质

- WeFlow-Lite 的公开桌面壳：Electron + React + TypeScript，pnpm workspace，唯一的包是 `apps/desktop`。
- 负责读取微信数据库、获取密钥、导出媒体的运行时（代码中称 Engine）是私有可执行文件 `weflow-lite-runtime-release[.exe]`，**不在仓库中**，只以本地资源的形式参与开发和打包。仓库里没有任何数据库解析逻辑。
- 没有 ESLint / Prettier，质量门禁只有 typecheck 和 test；格式约定见 `.editorconfig`（TS 4 空格缩进、LF、文件尾换行）。
- CI 只有手动触发的发布 workflow，push / PR 不跑任何检查，所以提交前在本地跑完 typecheck 和 test。
- 许可证为 CC BY-NC-SA 4.0。

## 常用命令

```powershell
# 环境：Node.js 24、pnpm 11.5.2、PATH 中有 Python
corepack pnpm install --frozen-lockfile
python -m pip install grpcio-tools==1.80.0   # 仅 npm run contracts:ts 需要

npm test                    # 全部单测
npm run desktop:typecheck   # contracts:ts + node / web / tests 三份 tsconfig 的 tsc --noEmit
npm run contracts:ts        # contracts/proto → generated/ts
npm run desktop:build       # contracts:ts + electron-vite build + 沙箱 preload 校验
npm run dev                 # 开发模式
npm run package             # 按当前平台打包到 apps/desktop/release-lite
```

单个测试（在 `apps/desktop` 下执行）：

```powershell
node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test src/main/engine-request-queue.test.ts
node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test --test-name-pattern="bypass" src/main/engine-request-queue.test.ts
```

- 脚本一律用 `npm run <script>` 启动，不要用 `pnpm run`：`tools/*.mjs` 包装器依赖 `npm_execpath` 和 `npm --prefix`。pnpm 只用来安装依赖。
- Python 不只是生成契约时需要：`desktop:build`、`dev` 的包装器在结束时还会调用 `tools/dev-cache-maintenance.py`。
- `npm run dev` 和 `npm run package` 启动前会检查 `apps/desktop/resources/runtime/runtime-payload/` 下的 Engine 可执行文件。该目录已被 gitignore，缺失时直接报错；test、typecheck、`desktop:build` 都不依赖它。
- `npm run cache:status` / `cache:clean` 查看、清理开发缓存；`npm run cache:run -- <命令>` 在一次性临时目录里运行会产生文件的临时脚本，退出时自动清理。

## 架构

### 分层

```
Renderer（React，沙箱，无 Node）
   │  window.weflowLite（contextBridge 暴露）
Preload
   │  ipcRenderer.invoke ↔ ipcMain.handle，通道名以 weflow-lite: 开头
Main
   │  子进程 stdio：4 字节大端长度前缀 + Protobuf 帧
Engine（私有可执行文件，不在仓库）
```

| 位置 | 职责 |
|---|---|
| `contracts/proto/` → `generated/ts/` | Protobuf 契约与 ts-proto 生成物（已提交）。只改 `.proto` 再跑 `npm run contracts:ts`，不要手改 `generated/`。代码通过别名 `@weflow-lite/protocol/*` 引用 |
| `contracts/security/lite-startup.ts` | 手写的小契约，Main 和 Renderer 都以相对路径直接引用 |
| `apps/desktop/src/shared/` | 三端共享的类型与通道常量。同时被 node 和 web 两份 tsconfig 编译，运行环境分别是 Node 和浏览器，所以只能放与环境无关的代码 |
| `src/preload/index.ts` | 把每个 IPC 调用包成 `window.weflowLite` 的方法；桥的类型 `RendererBridge` 就是导出对象的类型 |
| `src/main/index.ts` | Main 装配：窗口、全部 IPC handler、对话框、本地存储、启动顺序 |
| `src/main/engine-client.ts` | `EngineClient`，与 Engine 通信的唯一入口 |
| `src/main/*-wire.ts` | Protobuf 消息 ↔ `shared/` 纯类型的转换与响应校验 |
| `src/main/integration-*.ts` | 数据集成：可选开启的本地 HTTP 服务（只监听 127.0.0.1），第三方应用凭令牌按授权范围读取数据，令牌用 `safeStorage` 加密落盘 |
| `src/renderer/src/app/` | 应用外壳：门控、导航、账号与工作区上下文 |
| `src/renderer/src/features/` | `export`（导出消息）、`annual`（年度 / 双人报告）、`integration`（数据集成）三个页面，以及共用的 `chat`（会话列表与查询）、`analytics`（聚合分析模型）、`settings` |

### Engine 通信

- `EngineClientFrame` / `EngineServerFrame`（`contracts/proto/alpha/transport/v1/desktop_engine.proto`）各是一个 oneof，**字段号就是方法 id**。Engine 在 `hello.supportedMethodIds` 里上报支持的方法，壳据此做功能开关（例如 v2 导出任务要求 121–125 全部支持）。不要重排或复用字段号。
- Engine 串行处理 stdin 上的请求。`EngineRequestQueue`（`engine-request-queue.ts`）只有一条车道，按 `engineRequestPriority(frame)` 分优先级排队；只有 `bypass`，以及在没有账号 / 凭据切换排队时的 `status`、`work`，会绕过车道直接写出。新增请求时确认它该走哪条车道，否则会排在取密钥这类长达数分钟的操作后面。
- 超时从请求真正写出时开始计，排队时间另算（排队上限 240 s）。
- `EngineClient` 的方法都是同一模式：`await this.start()` → `this.call({ requestId, <oneof 字段>: 请求 }, 超时)` → 有 `frame.error` 就 `throw new Error(frame.error.code)` → 用 wire mapper 转换响应。
- 启动顺序由 `engine-launch-order.test.ts` 锁定：以零参数拉起 Engine，等它在 stderr 上输出 `LITE_RUNTIME_WATCH_READY` 确认帧之后才发送 `hello`。

### 新增一条「渲染进程 → Engine」调用

改动贯穿以下几处，缺一不可：

1. `contracts/proto/alpha/engine/v1/engine.proto` 定义 Request / Response，并在 `desktop_engine.proto` 的两个 oneof 里用新的字段号各加一项。
2. `npm run contracts:ts`。
3. `EngineClient` 新增方法（复杂响应另建 `*-wire.ts`）；需要时更新 `engineRequestPriority`。
4. `src/shared/bridge.ts`：`IPC_CHANNELS` 加通道名，`WeFlowLiteBridge` 加方法签名。
5. `src/main/index.ts`：`ipcMain.handle`，校验入参后调用 `EngineClient`。
6. `src/preload/index.ts`：加对应的 `ipcRenderer.invoke` 包装。
7. Renderer 的 hook 里经 TanStack Query 调用 `window.weflowLite.*`。

### 安全不变量

这些约束散落在多个文件里，改动 Main / Preload 前先确认没有破坏：

- `index.ts` 重写了 `ipcMain.handle`：此后注册的每个 handler 都要求调用方是主窗口的主 frame（`isTrustedMainRendererEvent`），且应用未在关闭、`ProtectionLatch` 未触发（少数支持类通道除外）。新增 handler 会自动被覆盖，不要绕过它直接使用原始的 `ipcMain.handle`。
- 渲染进程固定为 `sandbox: true` + `contextIsolation: true` + `nodeIntegration: false`。默认 session 拒绝全部权限；主窗口 session 只额外允许写剪贴板（`clipboard-permission.ts`）。
- Preload 必须是自包含的 bundle：只能 `require('electron')`，不能动态 `import()`，不能引用共享 chunk。`tools/sandbox-preload-plugin.ts` 把每个入口单独打包，`tools/check-sandbox-preloads.cjs` 在构建后校验。
- Renderer 不能让 Main 打开任意路径：导出产物的路径由 Main 记录为回执（`ChatExportReceipts`），`reveal` 和读取 manifest 只接受有回执的路径。
- `ProtectionLatch`（`joint-protection.ts`）：Engine 返回终局性的完整性 / 会话错误（`isProtectionFailure`）时触发，Main 随即停止 Engine 并拒绝所有业务操作，直到重启。
- 应用发起的外向网络请求只有两处：头像（`avatar-transport.ts`，域名限 `*.qlogo.cn` / `*.qpic.cn`）和 CSP `img-src` 里放行的 `webrd01.is.autonavi.com`；CSP 的 `connect-src` 只有 `'self'`。
- 错误以固定的 SCREAMING_SNAKE 机器码跨边界传递。不要把原始 stderr、文件路径、密钥字节传给 Renderer 或写进诊断日志；密钥用完立即 `fill(0)`。

### 诊断日志

- 事件 schema 为 `alpha.diagnostic.v1`（`src/main/diagnostic-event.ts`），词表是封闭的：module、outcome、stage、operation 都有白名单，未知 operation 的事件被丢弃。
- 错误码目录在 `src/shared/diagnostic-codes.ts`，操作名目录在 `diagnostic-operations.ts`；目录项是由 `diagnosticNumber()`（`diagnostic-number.ts`）从符号名哈希得到的数字 id，仓库内没有生成这些目录的脚本。未登记的错误码在诊断里归为 `DIAGNOSTIC_UNCLASSIFIED_ERROR`，所以新增错误码或操作名时要手动把 id 加进目录。`IPC_CHANNELS` 里的通道名自动算作合法 operation。
- `app-log.ts` 是用户可选开启的本地运行日志，不上报。

### 窗口与 Renderer

- 主窗口是唯一的可信渲染进程，门控顺序在 `App.tsx`：数据服务参考号 → 运行环境文件错误 → 应用锁 → 引导向导 → `AppShell`。
- 独立窗口（聊天记录、报告等）：由主渲染进程 `window.open('about:blank', 'weflow-lite-record-<uuid>')` 创建，Main 只放行这一种形式（上限 12 个），窗口无框、沙箱、不带应用 preload。内容由主渲染进程通过 React portal 绘制（`components/window/PortalWindow.tsx`、`features/chat/record-window.ts`），所有 bridge 调用都留在父渲染进程。窗口控制用 `windowChrome.control(action, frameName)` 按 frame name 寻址。
- 自绘标题栏：Windows / Linux 无边框，macOS 保留系统红绿灯（`shared/window-chrome.ts`、`main/window-chrome.ts`）。
- 没有路由库：`app/navigation.ts` 是一个外部 store，配合 `useSyncExternalStore` 使用；页面组件注册在 `app/pages.tsx`，`export` 页常驻不卸载。
- 服务端状态统一走 TanStack Query；需要跨页面存活的状态用模块级外部 store（如 `features/export/export-dialog-store.ts`、`export-tasks.ts`）。
- `useWorkspace()`（`app/workspace-context.tsx`）提供当前账号和 `accountEpoch`；页面以 `${activeAccountId}:${accountEpoch}` 作 React key，切换账号即整体重置。
- 样式是各 feature 自己的手写 CSS，颜色取自 `styles.css` 的语义变量（`--background`、`--primary` …）；Tailwind v4 已接入，但组件基本不用原子类。`components/ui` 是 shadcn 风格的基础组件（见 `components.json`），图标用 lucide-react，动画用 motion，长列表用 `@tanstack/react-virtual`。路径别名 `@` 指向 `src/renderer/src`。
- 界面文案为中文。

## 测试约定

- 测试框架是 `node:test` + `node:assert/strict`，由 Node 24 直接执行 `.ts` 文件（类型剥离）。没有 Jest / Vitest，没有 DOM 环境，不经过打包器，也不需要 Engine 可执行文件。
- 测试文件只能放在 `src/main/` 或 `src/renderer/src/` 的顶层，命名 `<模块名>.test.ts`：`test` 脚本的 glob（`src/main/*.test.ts src/renderer/src/*.test.ts`）不递归。
- 因此可测的逻辑要抽成纯 `.ts` 模块；`.tsx` 无法被测试导入，组件的测试改为读取源码文本再 `assert.match`。十几个测试文件以这种方式断言 `main/index.ts`、`App.tsx`、`app/AppShell.tsx` 以及年度报告、导出中心的组件和 hook，**改动这些文件里被断言的行（哪怕只是换个写法）都会让测试失败**，改完要跑测试。
- 被测试在运行时导入的模块，相对导入必须带 `.ts` 扩展名（Node 的 ESM 解析要求）；只经过打包器的模块可以省略。
- `electron`、`node:child_process` 和生成的 Protobuf（含 TS `enum`，类型剥离不支持）都无法直接加载。需要它们的模块按现有做法打桩：`engine-launch-order.test.ts` 用 `module.registerHooks` + esbuild 转换，`aggregate-analysis-ipc.test.ts` 用 `stripTypeScriptTypes` + `vm.runInNewContext` 执行 Preload。
- `npm test` 依赖 devDependencies：部分测试引入了 `vite`、`esbuild`、`@tanstack/react-query`。

## 构建与发布

- electron-vite 有 main / preload / renderer 三个构建目标，产物在 `apps/desktop/out/`。
- electron-builder 的配置在 `apps/desktop/package.json` 的 `build` 字段：Windows x64（NSIS）、macOS arm64（zip）、Linux x64（tar.gz）。Electron fuses 已加固；Engine payload 通过 `extraResources` 打进安装包，`afterPack` 再校验一次。
- 版本号在 `apps/desktop/package.json` 的 `version`，经 `__WEFLOW_LITE_VERSION__` 注入 Main。
- `.github/workflows/release.yml` 只能手动触发（输入 version / draft / ref），而且不构建本仓库：它按 `secrets.JOB` 的配置浅克隆另一个需要 token 才能访问的源码仓库，并在那里运行发布入口脚本。`main` 上的 `release: vX.Y.Z` 提交由 `github-actions[bot]` 写入。
