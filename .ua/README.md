# Pi 知识图谱与源码导览

这份图谱按一次请求在 Pi 中的流转组织阅读路线。从命令行参数、会话创建和模型调用入手，再跟踪工具执行、状态持久化和 p4 客户端连接。共覆盖 **7,581 个文件、25,866 个节点、84,366 条关系**，分为 **10 个架构层**。

分析基于 [`study-notes` 的合并提交 `efa439b5557b`](https://github.com/AManHasNoName12138/pi/commit/efa439b5557b21d76744d055cbb8548a7563c655)，包含 [上游 `main` 的 `e029fe4c21d8`](https://github.com/earendil-works/pi/commit/e029fe4c21d86dd47947e925aac775eab91bb0bd)。图谱与指纹记录的是生成前的源码快照，便于对照源码行号。

![Pi 中文架构总览](preview.png)

## 按问题选入口

| 想弄清的问题 | 建议阅读顺序 |
| --- | --- |
| CLI 怎么创建会话？ | 从 [`cli.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/cli.ts) 进入 [`main`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/main.ts#L606)，查看参数处理与运行模式选择，再读 [`createAgentSessionFromServices`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/agent-session-services.ts#L220)。 |
| 如何在自己的程序里使用 Pi？ | 先读 SDK 的 [`createAgentSession`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/sdk.ts#L191)，再看 [`AgentSession`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/agent-session.ts#L432) 如何接收输入和传递事件。 |
| 一次模型响应为什么会接着调用工具？ | 沿 [`runLoop`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/agent/src/agent-loop.ts#L172) 查看消息和停止条件，在 [`executeToolCalls`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/agent/src/agent-loop.ts#L518) 跟踪工具结果，再对照 [`read.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/tools/read.ts)。 |
| 会话如何保存和恢复？ | 先看 CLI 的 [`SessionManager`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/session-manager.ts#L999) 如何组织会话记录。研究持久任务时，再从 [`Durable scheduler`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/durable/src/harness/scheduler.ts) 入手。 |
| p4 如何从本地服务进入会话进程？ | 从 [`startServer`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/server.ts#L187) 追到 [`startWorker`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/server.ts#L475) 和 [`runWorker`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/worker.ts#L37)。macOS 侧可对照 [`LocalSocket.swift`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4-mac/PiKit/Sources/Pi/LocalSocket.swift) 与 [`local-socket.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/local-socket.ts)。 |
| p4 的端口转发如何关联到当前会话？ | 先看 [`ports/worker.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/plugins/ports/worker.ts) 如何选择工具，再沿 [`portTools`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/plugins/ports/agent-tools.ts#L40) 查看机器选择和权限复核。Radius 的转发状态由 [`machineForwards`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/plugins/radius/machine-forwards.ts#L102) 同步。 |

[开发者入门指南](../docs/UA_ONBOARDING.md) 与 [Linux 和 Windows 源码构建与数据隔离手册](../study-notes/Pi_Linux_Windows_Source_Build_and_Isolation_Guide.md) 保留了先前的 `6b339afc92e1` 基线。查看当前架构、数量和源码位置时，请使用本页的快照链接。

## 本地浏览

已安装 Understand Anything 时，在项目根目录运行 `/understand-dashboard`。也可以使用下方命令，按本次验证的版本从源码启动面板。命令适用于 Bash，需要 Git、Node.js 和 pnpm。示例将工具放在项目的同级目录。

```bash
PI_PROJECT_DIR="$(pwd)"
git clone https://github.com/Egonex-AI/Understand-Anything.git ../understand-anything
git -C ../understand-anything checkout 772c02e7e29f686adeb863a6424ad34d119bc8bc
pnpm --dir ../understand-anything install --frozen-lockfile --ignore-scripts
pnpm --dir ../understand-anything --filter @understand-anything/core build
GRAPH_DIR="$PI_PROJECT_DIR" pnpm --dir ../understand-anything --filter @understand-anything/dashboard exec vite --host 127.0.0.1
```

打开终端打印的完整本地地址，保留 `?token=` 参数。先点架构层，再选文件查看相邻节点。学习模式提供 15 步导览。28 个导览文件带有 144 段按行讲解，其余 7,553 个文件提供概览。若工作目录已切换到更新的提交，用本页固定的源码链接核对行号。

## 架构分层

| 架构层 | 文件 | 主要职责 |
| --- | ---: | --- |
| 数据契约与遥测 | 279 | pi-schema 负责构造和校验 JSON Schema 并推导类型，pi-telemetry 为模型调用和跨进程通信提供追踪与指标接口。 |
| 模型接入与智能体循环 | 532 | pi-ai 统一模型目录、认证和流式响应，pi-agent-core 管理消息状态并循环调用模型和工具。 |
| 工具与执行环境 | 188 | pi-mcp 接入外部工具，pi-codemode 在 QuickJS 沙箱中运行模型生成的脚本，pi-env 通过守护进程提供本地和远程的文件、进程与终端操作。 |
| 终端界面 | 133 | pi-tui 为 Pi 命令行和 p2 提供终端差量渲染、输入编辑、自动补全与交互组件。 |
| Chord 跨进程运行时 | 1,237 | Chord 通过契约和对象引用连接不同进程，管理访问权限、共享状态、实时查询和插件热重载。 |
| Durable 持久会话与任务 | 318 | Durable 基于 Chord 管理智能体会话、文档和后台任务，持久化运行状态以便中断后恢复。 |
| Pi 命令行与 SDK | 883 | Pi 通过交互、打印、RPC 和 TypeScript SDK 提供编程智能体，统一管理会话、内置工具与扩展。 |
| p2 自托管应用 | 1,175 | p2 通过自托管服务管理设备登录、会话和插件，提供 Web 界面、终端交互与 macOS 菜单栏客户端。 |
| p4 本地服务与客户端 | 2,622 | p4 基于 Chord 和 Durable，在本地服务器、每个会话独立的工作进程和 React 页面中运行插件，并提供 macOS 与 Windows 客户端。 |
| 工程自动化与评测 | 214 | 仓库根配置、文档和开发扩展支持日常开发，脚本、Nix 与 GitHub Actions 负责构建发布，pi-evals 在容器中评测智能体行为。 |

图中另有 6 个 Docker 构建阶段和 7 个 Makefile 任务，均与所在文件归入同一层。它们计入图节点，文件计数只按路径统计一次。

<details>
<summary>展开工作区包之间的直接依赖</summary>

箭头从使用方指向它依赖的包。图中仅显示 `packages/*` 和 `apps/*` 的 `package.json` 在 `dependencies` 中明确声明的仓库内依赖。可以从 `apps/p4` 追到 `packages/durable` 与 `packages/chord`，再与命令行的依赖对照。

```mermaid
flowchart TD
  w0["apps/p2"]
  w1["apps/p4"]
  w2["packages/agent"]
  w3["packages/ai"]
  w4["packages/chord"]
  w5["packages/codemode"]
  w6["packages/coding-agent"]
  w7["packages/durable"]
  w8["packages/env"]
  w10["packages/mcp"]
  w11["packages/schema"]
  w12["packages/telemetry"]
  w13["packages/tui"]
  w0 --> w4
  w0 --> w3
  w0 --> w5
  w0 --> w7
  w0 --> w8
  w0 --> w10
  w0 --> w11
  w0 --> w12
  w0 --> w13
  w1 --> w4
  w1 --> w3
  w1 --> w5
  w1 --> w7
  w1 --> w8
  w1 --> w10
  w1 --> w11
  w2 --> w3
  w2 --> w11
  w3 --> w11
  w3 --> w12
  w4 --> w11
  w4 --> w12
  w6 --> w2
  w6 --> w3
  w6 --> w5
  w6 --> w10
  w6 --> w11
  w6 --> w13
  w7 --> w4
  w7 --> w3
  w7 --> w5
  w7 --> w11
  w7 --> w12
  w8 --> w4
  w8 --> w7
  w10 --> w11
```

</details>

## 15 步源码导览

### 1. 从一次提问认识 Pi

假设你在项目目录启动 Pi，输入“读一下 README 的前三十行，告诉我这个项目做什么”。这次请求需要智能体理解问题、调用文件工具，再根据读到的内容回答。先在 README 里找到交互、打印、RPC 和 TypeScript SDK 四种入口，接下来沿着交互路径追踪这次请求。

[`README.md`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/README.md)

### 2. 命令行如何选择模式

从 cli.ts 进入 main，观察命令行参数怎样参与启动。把直接运行 pi 与通过管道传入文本的情形放在一起，沿 readPipedStdin、resolveAppMode 和 prepareInitialMessage 分别找出输入来源、运行模式和首条消息。这样就能区分启动时已有的文本和稍后在终端里输入的问题。

[`packages/coding-agent/src/cli.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/cli.ts) → [`packages/coding-agent/src/main.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/main.ts)

### 3. 用 SDK 组装会话

模式确定后，转到 SDK 的 createAgentSession，看看模型、工具与扩展如何组合成一个会话。把刚才的问题交给 AgentSession.prompt，再找到 AgentSession.subscribe，观察调用方怎样接收运行中的事件。打印模式和终端界面都能围绕这套会话接口组织输入输出。

[`packages/coding-agent/src/core/sdk.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/sdk.ts) → [`packages/coding-agent/src/core/agent-session.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/agent-session.ts)

### 4. 从分支恢复上下文

如果你在先前的对话中继续提问，模型应该看到哪些历史消息？从 SessionManager.appendMessage 追到 getBranch，再读 buildSessionContext，留意当前条目如何沿父链找到祖先。即使另一个分支也保存在会话文件中，它的回答也不会混入当前分支的上下文。

[`packages/coding-agent/src/core/session-manager.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/session-manager.ts)

### 5. 跟踪智能体的两轮生成

有了上下文，就能跟着 Agent.runPromptMessages 进入智能体循环。假如第一轮模型请求读取 README，在 runLoop 中依次找出 streamAssistantResponse、executeToolCalls 和 createToolResultMessage。工具结果成为下一轮的输入，模型这时才能根据文件内容回答问题。

[`packages/agent/src/agent.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/agent/src/agent.ts) → [`packages/agent/src/agent-loop.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/agent/src/agent-loop.ts)

### 6. 模型请求与流式事件

把上一站的 streamAssistantResponse 展开来看，先在 types.ts 对照请求选项、消息内容和流式事件。再读 createModels 和 ModelsImpl.stream，观察模型集合怎样找到服务商并派发请求。统一的事件结构让智能体能逐步接收回答，也能识别模型发出的工具调用。

[`packages/ai/src/types.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/ai/src/types.ts) → [`packages/ai/src/models.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/ai/src/models.ts)

### 7. 检查参数并读取文件

模型给出了读文件的参数，程序还需要判断这些值能否用于执行。先读 pi-schema 的 compile 和 Validator，理解怎样按 JSON Schema 校验输入，再看 createReadToolDefinition 如何定义读取操作。沿 selectLinesFromStream 追踪“前三十行”这个条件，区分用户指定的行范围与工具自身的输出上限。

[`packages/schema/src/validator.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/schema/src/validator.ts) → [`packages/coding-agent/src/core/tools/read.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/core/tools/read.ts)

### 8. 将外部工具接入循环

如果所需资料保存在外部服务中，同一轮工具执行还能怎样取得结果？从 McpClient.listTools 和 McpClient.callTool 了解 MCP 客户端怎样发现并调用远端工具。再看 createMcpToolDefinition 和 convertMcpResult，找出扩展怎样把远端工具及其返回内容转换成 Pi 能处理的形式。

[`packages/coding-agent/src/extensions/mcp/tools.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/extensions/mcp/tools.ts) → [`packages/mcp/src/client.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/mcp/src/client.ts)

### 9. 把回答逐步显示在终端

回到开头的终端，沿 InteractiveMode.handleEvent 查看会话事件如何更新聊天内容。再转到 TuiBase.scheduleRender，观察界面如何安排重绘并更新有变化的部分。这样就能把模型逐步返回的文本和用户看到的屏幕变化对应起来。

[`packages/coding-agent/src/modes/interactive/interactive-mode.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/coding-agent/src/modes/interactive/interactive-mode.ts) → [`packages/tui/src/tui.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/tui/src/tui.ts)

### 10. p2 如何托管多个会话

现在把视角从一个终端移到自托管的 p2，想象两台设备分别打开不同会话。沿 startServer 看 HTTP 和 WebSocket 请求如何被路由到独立会话进程，再看 workerCore 怎样向插件提供执行环境、模型和 Durable 运行接口。追踪一次请求时，先确定它属于哪个会话，就能找到处理它的工作进程。

[`apps/p2/src/hosts/server.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p2/src/hosts/server.ts) → [`apps/p2/src/runtime/worker.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p2/src/runtime/worker.ts)

### 11. Chord 如何激活对象

跨进程的插件调用需要找到目标对象，并确认它依赖的资源已经就绪。从 createHost 和 ChordHost.route 看宿主怎样组织插件与路由，再读 Attempt.activate，观察一次对象激活如何等待依赖。遇到插件重载时，可以回到 ChordHost.reload，沿同一组入口检查对象何时恢复可用。

[`packages/chord/src/host/host.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/chord/src/host/host.ts) → [`packages/chord/src/host/attempt.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/chord/src/host/attempt.ts)

### 12. Durable 如何保存变更

Chord 管理对象的运行期，Durable 则让会话变更能在进程结束后保留下来。从 createSession 进入 SessionImpl.commitWith，接着看 Writer.admit 怎样接收变更、批量写入并按顺序发布提交。回到 observeCommits，思考观察者在什么时点才能看到一次更新。

[`packages/durable/src/session/session.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/durable/src/session/session.ts) → [`packages/durable/src/session/writer.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/durable/src/session/writer.ts)

### 13. p4 如何启动会话进程

带着对 Chord 和 Durable 的理解，再看 p4 如何把插件放进本地服务器和会话工作进程。沿 startServer 找到实例锁、数据库与服务端插件，再从 startWorker 转到 runWorker，定位会话锁、独立存储与就绪通知。把两类锁的作用范围标出来，就能分清哪些资源归服务器管理，哪些随会话进程退出而释放。

[`apps/p4/src/server.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/server.ts) → [`apps/p4/src/worker.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4/src/worker.ts)

### 14. 桌面窗口怎样承载页面

沿 p4 服务提供的页面继续看桌面端，先在 macOS 的 PiWindowModel 中追踪导航和窗口状态变化。再到 Windows 的 PageHost.StartAsync，看 WebView2 如何与窗口和页面模型连接。对照 failed 和 OnProcessFailed 分别处理的事件，看看页面导航出错和浏览器进程故障会怎样影响原生窗口。

[`apps/p4-mac/PiKit/Sources/Window/PiWindowModel.swift`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4-mac/PiKit/Sources/Window/PiWindowModel.swift) → [`apps/p4-windows/Pi/PageHost.cs`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/apps/p4-windows/Pi/PageHost.cs)

### 15. 检查构建与智能体行为

最后回到最初的读文件请求，想想如何判断一次改动有没有影响回答。打开 ci.yml，查看推送和拉取请求触发的检查、测试与预览包构建。再单独阅读评测程序中的 resolveModelSelection、seedWorkspace 和 toTranscriptEvents，思考如何固定模型和初始文件，再用运行记录核对工具调用及最终回答。

[`.github/workflows/ci.yml`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/.github/workflows/ci.yml) → [`packages/evals/src/harness.ts`](https://github.com/AManHasNoName12138/pi/blob/efa439b5557b21d76744d055cbb8548a7563c655/packages/evals/src/harness.ts)

## 覆盖范围与校验

本次使用 [Understand Anything 的 `understand` 技能](https://github.com/Egonex-AI/Understand-Anything/blob/772c02e7e29f686adeb863a6424ad34d119bc8bc/understand-anything-plugin/skills/understand/SKILL.md)，按仓库[忽略规则](.understandignore)和扫描器默认规则全量分析。分析时间为 `2026-12-13T00:03:21.993Z`。扫描到的 7,581 个文件均有唯一的主节点、中文概览和增量指纹。

| 文件类别 | 代码 | 配置 | 文档 | 基础设施 | 数据 | 脚本 | 标记与样式 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 文件数 | 6,589 | 459 | 307 | 20 | 0 | 82 | 124 |

| 节点类型 | 数量 | 关系类型 | 数量 |
| --- | ---: | --- | ---: |
| `function` | 16,751 | `imports` | 24,992 |
| `file` | 6,795 | `contains` | 22,935 |
| `class` | 1,521 | `calls` | 13,349 |
| `config` | 460 | `tested_by` | 8,980 |
| `document` | 307 | `exports` | 7,494 |
| `pipeline` | 24 | `depends_on` | 4,273 |
| `service` | 8 | `documents` | 1,493 |
|  |  | `configures` | 722 |
|  |  | `inherits` | 93 |
|  |  | `triggers` | 29 |
|  |  | `defines_schema` | 4 |
|  |  | `deploys` | 2 |

- 扫描器识别的 **24,992 条内部导入**逐条匹配，其中 19,186 条跨批次。按工作区清单的 `source` 条件导出和测试资源加载器补充的依赖归在 `depends_on` 下。查看 p4 到 Chord 和 Durable 的联系时，请同时查看这两类关系。
- **文件摘要**中 3,071 份基于语义分析，3,579 份按职责和重复模式生成，931 份根据结构提取。每个节点的 `summarySource` 记录来源。函数和类按导出、长度或方法数筛选，动态调用与间接引用可能没有连线。
- **7,346 个文件完成结构提取**，235 个文件缺少专用解析器。另有 264 个节点没有可确认的连线。两类清单可在报告中按 `unsupportedFiles` 和 `isolatedFiles` 查找，可能有重叠。
- **图谱校验通过**，检查覆盖合并结果、数据格式、节点引用、架构层归属、导览与讲解行号。`tested_by` 来自静态依赖和文件命名约定，无法据此推算测试覆盖率。本次未运行 Pi 应用测试。

## 图谱文件

[知识图谱](knowledge-graph.json) · [逐文件讲解](code-lessons.json) · [分析与校验报告](analysis-report.json) · [增量指纹](fingerprints.json) · [元数据](meta.json) · [中文输出配置](config.json)

图谱和指纹体积较大，GitHub 可能不会直接渲染完整 JSON。可在本地面板中浏览，或下载文件按 `filePath` 查询。当前配置关闭自动更新。
