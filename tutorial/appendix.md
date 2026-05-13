# 附录

---

## A. 常用 Claude Code 命令速查

### 启动与退出

| 命令 | 说明 |
|------|------|
| `claude` | 在终端启动交互式对话 |
| `claude "你的 prompt"` | 以非交互方式执行一条 prompt |
| `claude --model opus` | 使用指定模型启动（opus/sonnet/haiku） |
| `/exit` 或 `Ctrl+C` | 退出 Claude Code |

### 对话控制

| 命令 | 说明 |
|------|------|
| `/clear` | 清空当前对话历史，重新开始 |
| `/compact` | 压缩对话历史，释放上下文空间 |
| `/review` | 让 Claude Code review 当前项目的变更 |
| `/init` | 为当前项目生成/更新 CLAUDE.md |
| `/doctor` | 诊断 Claude Code 的配置问题 |

### 模式切换

| 命令 | 说明 |
|------|------|
| `/fast` | 切换快速模式（仅 Opus 4.6 支持） |

### 权限管理

| 命令 | 说明 |
|------|------|
| `/permissions` | 查看和管理工具权限设置 |

### 斜杠命令速记

| 命令 | 说明 |
|------|------|
| `/help` | 显示帮助信息 |
| `/config` | 打开设置界面 |
| `/status` | 查看当前会话状态 |
| `/cost` | 查看当前会话的 API 费用 |

---

## B. 常见报错与解决方案

### 环境相关

**`'claude' is not recognized as an internal or external command`**

原因：npm 全局安装的 bin 目录不在系统 PATH 中。

解决：
```bash
npm config get prefix
# 把输出的路径加到系统环境变量 PATH 中
# 或重新打开终端（某些情况重新加载 PATH 即可）
```

**`ANTHROPIC_API_KEY is not set`**

原因：Claude Code 找不到 API Key。

解决：
- 检查 `~/.bashrc` 或 `~/.zshrc` 中的 `export ANTHROPIC_API_KEY=...` 是否正确
- 运行 `source ~/.bashrc` 或重开终端
- 或者启动 `claude` 后在设置中手动输入

**`Error: connect ECONNREFUSED`（Docker 相关）**

原因：Docker Engine 未启动。

解决：启动 Docker Desktop，等待右下角 Docker 图标变成稳定状态。

**`error during connect: this error may indicate that the docker daemon is not running`**

同上，Docker Desktop 没有在运行。

### Node.js 相关

**`npm ERR! code EACCES`（权限错误）**

原因：全局安装目录没有写权限。

解决：
- 检查 `npm config get prefix` 是否指向你的用户目录
- 或者用管理员终端运行（不推荐长期这样）

**`node: command not found` 或 `npm: command not found`**

原因：Node.js 未安装或未在 PATH 中。

解决：
```bash
# 如果用 nvm
nvm use lts

# 如果用 volta
volta install node

# 如果直接装 Node.js，去官网重新安装并确保勾选 Add to PATH
```

### Git 相关

**`Permission denied (publickey)`**

原因：SSH Key 未配置或未添加到 GitHub。

解决：
```bash
# 确认 Key 存在
ls ~/.ssh/id_ed25519.pub

# 如果不存在，生成一个
ssh-keygen -t ed25519 -C "你的邮箱"

# 把公钥内容添加到 GitHub → Settings → SSH Keys
cat ~/.ssh/id_ed25519.pub
```

**`fatal: not a git repository`**

原因：当前目录不是 Git 仓库。

解决：先 `git init` 初始化仓库，或者 `cd` 到正确的目录。

### Claude Code 对话相关

**AI 生成代码后项目跑不起来**

这很常见。处理步骤：
1. 复制完整报错信息
2. 粘贴给 Claude Code，说明"你刚才写的代码运行后报了这个错，请修复"
3. 如果同一问题 AI 修了 3 次还不行，用 `/clear` 重开对话，用更详细的 prompt 重新描述

**AI 忘记前面的上下文、开始跑偏**

解决：
- 使用 `/compact` 压缩历史
- 在新 prompt 开头重申关键上下文（项目技术栈、当前目标）
- 如果跑偏严重，`/clear` 重来

**模型响应很慢**

可能原因：
- 网络问题（国内访问 Anthropic API 可能需要代理）
- 模型本身响应速度（Sonnet 比 Opus 快）
- 对话历史太长（`/compact` 解决）

---

## C. 推荐学习资源

### 官方文档（必读）

- **Claude Code 官方文档**：https://docs.anthropic.com/en/docs/claude-code
- **Next.js 官方教程**：https://nextjs.org/learn —— 交互式教程，适合零基础
- **Tailwind CSS 文档**：https://tailwindcss.com/docs —— 搜索式文档，用到什么查什么
- **Drizzle ORM 文档**：https://orm.drizzle.team/docs/overview
- **Playwright 文档**：https://playwright.dev/docs/intro
- **Docker 入门指南**：https://docs.docker.com/get-started/

### 视频教程

- YouTube 搜索 "Claude Code tutorial" —— 看别人怎么用 AI 编程
- Bilibili 搜索 "vibe coding" 或 "Claude Code 教程" —— 中文社区内容

### 社区

- **Anthropic Discord**：https://discord.gg/anthropic —— 有 Claude Code 用户频道
- **GitHub Issues**：https://github.com/anthropics/claude-code —— 报 bug、看更新
- **V2EX / 知乎 / 掘金**：搜索 "Claude Code" "vibe coding" —— 中文用户分享

---

## D. 术语表

| 术语 | 全称 | 一句话解释 |
|------|------|-----------|
| **API** | Application Programming Interface | 程序的"接线口"，前端和后端通过 API 通信 |
| **App Router** | — | Next.js 13+ 的路由系统，用文件夹结构定义 URL |
| **CI/CD** | Continuous Integration / Continuous Deployment | 代码提交后自动测试、自动部署的流水线 |
| **Client Component** | — | 在浏览器中运行的 React 组件（需要 `"use client"`） |
| **Cookie** | — | 浏览器存储的小段数据，每次请求自动发送给服务器 |
| **CRUD** | Create, Read, Update, Delete | 增删改查，数据操作的四项基本操作 |
| **CSR** | Client-Side Rendering | 在浏览器中渲染页面（JS 执行后才显示内容） |
| **Docker Compose** | — | 用一个 YAML 文件定义和启动多个 Docker 容器 |
| **E2E** | End-to-End | 端到端测试，模拟用户操作测试整个应用 |
| **Foreign Key** | — | 外键，表中的一个列，引用另一张表的主键 |
| **JWT** | JSON Web Token | 一种加密的用户凭证，适合前后端分离场景 |
| **Layout** | — | Next.js 中的布局组件，包裹子页面的"外壳" |
| **localStorage** | — | 浏览器中持久存储数据的 API，数据不会因刷新丢失 |
| **MCP** | Model Context Protocol | 让 AI 调用外部工具的协议 |
| **Middleware** | — | 请求处理中间层，用于鉴权、重定向等 |
| **Migration** | — | 数据库迁移，把 Schema 变更应用到数据库 |
| **NextAuth.js** | — | Next.js 的鉴权库（已更名为 Auth.js） |
| **OAuth** | Open Authorization | "用 GitHub 登录"这种第三方授权登录 |
| **ORM** | Object Relational Mapping | 用代码操作数据库，不用手写 SQL |
| **Primary Key** | — | 主键，表中每行数据的唯一标识 |
| **SC** / **RSC** | Server Component / React Server Component | 在服务器端渲染的 React 组件 |
| **Schema** | — | 数据库表结构的定义 |
| **Server Action** | — | Next.js 中在服务端执行的异步函数 |
| **Session** | — | 会话，服务器记住用户登录状态的方式 |
| **SSG** | Static Site Generation | 构建时生成所有 HTML 页面，访问时直接返回 |
| **SSH Key** | Secure Shell Key | 你电脑和 GitHub 之间的"钥匙"，用于免密码认证 |
| **SSR** | Server-Side Rendering | 每次请求时在服务器生成 HTML |
| **Token** | — | 令牌，一段代表用户身份的加密字符串 |
| **TypeScript** | — | 带类型标注的 JavaScript，更适合大型项目 |
| **Webhook** | — | 事件触发时自动发送 HTTP 请求的机制 |

---

> 这套教程的目的是让你**先跑起来，再理解，最后精通**。
>
> Vibe coding 不是"AI 替你写代码你就什么都不用管"，而是让你把精力从"怎么写代码"转移到"要做什么、为什么这样做、怎么做得更好"。代码是手段，创造才是目的。
