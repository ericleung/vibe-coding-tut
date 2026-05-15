# Vibe Coding 从小白到上手 — 教程大纲

---

## 0. 概念篇（建议新增）

Vibe Coding 到底是什么、为什么重要、以及你学完这套教程能做到什么。

- **0.1 什么是 Vibe Coding**
  - 一句话定义：用自然语言描述意图，AI 帮你写代码
  - 与传统编程的区别：你从"写代码的人"变成"指挥 AI 写代码的人"
- **0.2 你需要什么基础**
  - 不需要：编程语言 syntax 倒背如流、算法题刷过 300 道
  - 需要：清晰的逻辑思维、能把需求拆成步骤、基本的计算机操作
- **0.3 这套教程的目标**
  - 学完环境篇 → 你的电脑能跑起来、Claude Code 能正常工作
  - 学完上手篇 → 能用 AI 独立做出一个可用的 Todo App
  - 学完深入篇 → 能用现代技术栈做出一个完整的全栈项目
  - 学完 MCP & Skills 篇 → 能操控浏览器自动化测试、用 AI 一键生成设计级 PPT
- **0.4 学习心态建议**
  - AI 写的代码你要读——别当黑盒
  - 遇到报错是正常流程，把报错贴回给 AI 是 vibe coding 的核心技能之一
  - 先跑通，再理解，最后优化

---

## 1. 环境安装篇

从零开始，把一台新电脑配置到能跑 Claude Code + 完成基础开发。

### 1.1 终端入门（建议新增）
- **为什么小白需要这一节**：后续所有操作都在终端里完成
- Windows Terminal 安装与美化
- 基本命令：`cd`、`ls`、`mkdir`、`pwd`、`rm`、`cat`
- 路径概念：绝对路径 vs 相对路径
- 包管理器的概念：你为什么要装各种东西
- **PowerShell 7 安装**：为什么需要 PS7（Windows 自带 PS5.1 默认 GBK 编码，处理中文、Node.js、Python 输出时易乱码）
  - winget 安装：`winget install --id Microsoft.PowerShell --source winget`
  - 验证：`pwsh -v` 显示 7.x.x
  - 查找 pwsh.exe 路径：`where.exe pwsh`
  - Windows Terminal 设为默认 PS7
- **PS7 UTF-8 编码配置**：通过 Profile 文件自动配置 UTF-8，一劳永逸解决中文乱码
  - 创建/编辑 Profile：`$PROFILE`
  - 配置 `[Console]::InputEncoding` / `OutputEncoding`、`$OutputEncoding`、`$PSDefaultParameterValues`
  - 验证：`$OutputEncoding.WebName` 应为 utf-8
  - 备选方案对比：全局 Beta UTF-8（影响老软件）vs Profile 配置（仅当前用户）
- **ripgrep (rg) 安装**：Rust 编写的超高速文本搜索工具，AI 工具（Claude Code / Codex）内部依赖 rg 进行代码搜索
  - winget 安装：`winget install BurntSushi.ripgrep.MSVC`
  - 验证：`rg --version`
  - 为什么必须装：没有 rg，AI 的代码搜索能力会降级，是最容易被忽略的基础环节

### 1.2 Git 安装与配置
- Git 是什么、为什么 Vibe Coding 需要它（版本回退 = 后悔药）
- Windows 下安装 Git for Windows
- 基本配置：`git config --global user.name` / `user.email`
- 连接 GitHub：SSH Key 生成与配置
- `git clone` 验证连通性
- GitHub 注册登录、页面功能介绍（仓库、Issue、PR、Actions）
- Gitee（码云）注册登录、页面功能介绍——国内访问更快的备选

### 1.3 Node.js 安装
- Node.js 是什么、为什么需要它（前端/后端都离不开）
- **推荐使用 nvm-windows** 安装（版本切换方便）
- 安装完成后验证：`node -v`、`npm -v`
- npm 基本用法：`npm init`、`npm install`、`npm run`
- npm 国内镜像源配置（淘宝源 `npmmirror.com`）
- npm 全局安装包目录与 prefix 配置——避免 C 盘爆满
- Volta 安装与配置（指定安装目录）——更快的 Node.js 版本管理工具，替代 nvm 的另一个选择
- 可选：yarn / pnpm 简介

### 1.4 VS Code 安装与配置（建议新增）
- VS Code 安装
- 必备扩展推荐：
  - ESLint / Prettier（代码格式化）
  - Tailwind CSS IntelliSense
  - Thunder Client / Postman 替代（API 调试）
  - Peacock（为不同项目窗口设置不同主题色，多项目切换不易混淆）
- 基本操作：打开项目、集成终端、搜索、命令面板
- 设置推荐：自动保存、格式化 on save
- 在 VS Code 中使用 Git：源代码管理面板、暂存、提交、查看差异、分支切换——不用敲命令也能完成日常 git 操作

### 1.5 Docker Desktop 安装
- Docker 是什么：傻瓜式理解——"把整个运行环境打包成一个盒子"
- Windows 下安装 Docker Desktop（WSL2 前置条件）
- 基本概念：镜像（Image）vs 容器（Container）vs Docker Compose
- 验证：`docker run hello-world`
- 为什么 Vibe Coding 需要它：Postgres、Redis 等数据库一键启动，不用手动装

### 1.5.5 Podman Desktop 安装
- Podman 是什么：Docker 的开源替代品，无需后台守护进程，更轻量安全
- 与 Docker 的区别：无 root 运行、无守护进程、兼容 Docker CLI 语法
- Windows 下安装 Podman Desktop
- `podman machine init` → `podman machine start` 初始化虚拟机
- 验证：`podman run hello-world`
- Podman 无缝兼容 Docker Compose（`podman-compose`）
- 适用场景：不想装 Docker Desktop（受限于商业许可）或追求更轻量方案的读者

### 1.6 Claude Code 安装与配置
- Claude Code 是什么、它和 ChatGPT/网页版 Claude 有什么区别
- 安装：`npm install -g @anthropic-ai/claude-code`
- 获取 API Key：Anthropic Console 注册、充值
- 配置 API Key 到环境变量 / Claude Code settings
- 验证：`claude` 命令是否能正常启动交互
- 基本用法走一遍：用一句话让 Claude Code 创建一个 Hello World 页面

### 1.6.5 Codex / Codex App 安装与配置
- Codex 是什么：OpenAI 的终端 AI 编程助手，与 Claude Code 定位类似
- Codex vs Claude Code 简要对比：模型差异、定价、功能侧重
- 安装：`npm install -g @openai/codex` 或下载 Codex App 桌面版
- 获取 OpenAI API Key、配置到环境变量
- 验证与基本使用——用同一个 Hello World 需求对比 Claude Code 的输出风格
- 为什么都装：不同模型各有所长，实际开发中可以切换使用、互为补充

### 1.6.6 CC-Switch 的安装与配置
- CC-Switch 是什么：快速切换 Claude Code 配置的工具（API Key、模型、region 等）
- 解决了什么问题：多个 Anthropic 账号、多个项目、不同 region 之间来回切很麻烦
- 安装与基本配置
- 配置文件说明：profile 概念、如何为不同项目设置不同 profile
- 使用演示：工作项目用一个 key、个人项目用另一个 key、无缝切换

### 1.7 环境检查清单
- 一份自查表，确保每一步都装成功了
- 常见安装报错 FAQ

---

## 2. 上手篇

你第一次用自然语言完整做出一个可运行的应用。

### 2.1 提示词编写要点
- **核心原则：描述你想要的，而不是你怎么做到**
  - 好："做一个能添加、删除、标记完成的任务列表，数据保存在本地"
  - 差："用 React 的 useState 写一个组件……"
- **给上下文**：告诉 AI 你的项目是什么、技术栈是什么
- **拆步骤**：一次让 AI 做一件事，而不是一口气描述整个系统
  - 第一步：搭项目骨架
  - 第二步：加一个功能
  - 第三步：修一个 bug
- **迭代思维**：第一版不求完美，跑通后再让 AI 改
- **报错怎么办**：把完整报错信息贴给 AI，加上"我刚刚做了什么"
- **如何让 AI 解释它写的代码**："请逐行解释刚才的代码"

### 2.2 Todo App 实例开发（核心实战）
- **2.2.1 需求定义**
  - 功能清单：添加任务、标记完成、删除任务、筛选（全部/未完成/已完成）
  - 技术选型：纯前端（HTML + CSS + JS），先不涉及框架
  - 为什么选纯前端起步：小白先理解"一个页面怎么跑起来"
- **2.2.2 项目初始化**
  - 让 Claude Code 创建项目结构
  - 理解生成的文件：`index.html`、`style.css`、`app.js`
- **2.2.3 功能开发（逐轮迭代）**
  - Round 1：静态页面结构
  - Round 2：添加任务功能
  - Round 3：删除与标记完成
  - Round 4：筛选功能
  - Round 5：美化 UI
- **2.2.4 Bug 修复演练**
  - 故意制造一个 bug（比如筛选后删除异常）
  - 演示如何把问题描述 + 报错信息 + 当前代码上下文贴给 Claude Code 修复
- **2.2.5 代码 Review**
  - 让 Claude Code 解释核心逻辑
  - 理解数据流：用户操作 → JS 处理 → DOM 更新

### 2.3 版本控制实践 [必要]
- 在 Todo App 开发过程中，每完成一个 round 就 commit 一次
- `git init` → `git add` → `git commit`
- 如果 AI 改坏了怎么办：`git diff` 看改动 → `git restore` 回退
- 把项目推送到 GitHub / Gitee：`git remote add` → `git push`
- 使用 VS Code 源代码管理面板完成以上操作（可视化更友好、降低门槛）

### 2.4 从本地到线上 [必要]
- 用 GitHub Pages 一键部署你的 Todo App
- 把链接发给朋友试用——这是 vibe coding 的完整闭环

---

## 3. 深入篇

从玩具项目到真正的全栈应用。

### 3.1 OpenSpec 入门
- OpenSpec 是什么：用规范驱动 AI 写代码，一份 spec 文件让 AI 准确理解你的完整需求
- 为什么需要它：需求复杂后，一句话 prompt 不够用，AI 容易遗漏或跑偏
- OpenSpec 基本语法：功能描述、输入输出、边界条件、验收标准
- 详细讲解从安装到使用：
  - 安装与 CLI 初始化
  - 编写第一份 spec 文件
  - 用 Claude Code 读取 spec 并生成代码
- 使用技巧：
  - spec 粒度控制——多细才算刚好
  - 如何写"验收标准"让 AI 自测
  - spec 的版本管理（和代码一起 commit）
- 使用案例：用 OpenSpec 描述一个"用户注册登录"功能，完整走一遍 spec → 代码生成 → review → 迭代

### 3.2 Next.js 入门
- Next.js 是什么、为什么 Vibe Coding 选它（全栈一把梭、生态最全）
- 项目初始化：`create-next-app`
- 核心概念快速过：
  - 文件即路由（App Router）
  - 服务端组件 vs 客户端组件
  - `layout.tsx` 和 `page.tsx` 的作用
  - API Route（在 Next.js 里写后端接口）
- 实战：把一个简单的 API Route 用 Claude Code 写出来

### 3.3 Tailwind CSS 入门
- Tailwind CSS 是什么：用 class 直接在 HTML 里写样式
- 为什么适合 Vibe Coding：不需要在 CSS 文件和 HTML 之间来回跳，AI 生成的 Tailwind class 通常很准确
- 核心概念：utility-first、响应式前缀（`sm:` `md:` `lg:`）
- 实战：用 Claude Code 把 Todo App 的 UI 用 Tailwind 重写一遍，对比原生 CSS 版本的差异
- 常用 class 速查：布局（flex/grid）、颜色（slate/blue/red）、间距（p-/m-）、排版（text-/font-）
- 实战示例：卡片组件、导航栏、表单布局——三个最常见的 UI 模式

### 3.3.5 Shadcn/ui 入门
- Shadcn/ui 是什么：基于 Radix UI + Tailwind CSS 的组件库，"复制粘贴"而非 npm install 的哲学
- 为什么适合 Vibe Coding：AI 可以直接复制组件源码到你的项目里，你可以看到和修改每个组件的每一行代码
- 项目初始化：`npx shadcn-ui@latest init`，配置 tsconfig、颜色主题等
- 安装组件：`npx shadcn-ui@latest add button` → 组件出现在 `components/ui/` 下
- 常用组件快速上手：Button、Dialog、Form、Table、Dropdown Menu
- Block 使用：Shadcn 提供的完整页面模板（Dashboard、Login、Settings），直接复制即用
- 实战：用 Shadcn/ui 重构 Todo App 的 UI——从一个纯功能页面升级到专业级界面

### 3.4 PostgreSQL 入门
- PostgreSQL 是什么、为什么不用 SQLite（真实项目更接近、并发支持、生态丰富）
- 用 Docker Compose 一键启动 Postgres + pgAdmin（不用手动安装配置数据库本身）
- 基本概念：表（Table）、行（Row）、列（Column）、主键（Primary Key）、外键（Foreign Key）
- 不用手写 SQL：让 AI 帮你生成建表语句和查询
- pgAdmin4 安装与使用：Web 界面管理数据库、查看表结构、执行 SQL 查询、导入导出数据
- Drizzle ORM 深入使用：
  - Schema 定义（表结构用 TypeScript 写）
  - 迁移（Migration）：`drizzle-kit generate` → `drizzle-kit migrate`
  - 基本的 CRUD 操作（insert / select / update / delete）
  - 与 Next.js 集成：在 API Route / Server Component 中查询数据库
- ORM 备选介绍：Prisma（更成熟、生态更大，但生成的 client 较重）

### 3.4.6 ChromeDevToolsMCP / Playwright 自动化测试
- ChromeDevToolsMCP 是什么：让 Claude Code 直接操控 Chrome 浏览器的 MCP 服务器
  - 能做什么：打开页面、点击按钮、截图、查看控制台报错、检查网络请求
  - 安装与配置 MCP Server
  - 使用场景：让 Claude Code 跑一遍你的页面，自动发现 UI bug、布局问题、控制台报错
- Playwright 是什么：微软出品的 E2E 自动化测试框架
  - 安装与基本用法：`npx playwright install`
  - 让 Claude Code 帮你写测试用例：登录流程、表单提交、页面跳转
  - 运行测试与查看报告（包括截图和录屏回放）
- ChromeDevToolsMCP（实时调试）vs Playwright（自动化测试）的互补关系
- 实战：让 Claude Code 为 Todo App 或任务管理平台编写 3 条核心 E2E 测试用例

### 3.5 全栈实战：任务管理平台
- 把前面学的 Next.js + Tailwind + Shadcn/ui + Postgres 串联起来
- 功能：用户注册登录、创建项目、项目内管理任务、数据持久化
- 用 Claude Code 分模块搭建：
  - Auth 模块（基于 Session + Cookie 的登录方案，简单直接）
  - 项目管理 CRUD
  - 任务管理 CRUD
  - UI 用 Tailwind + Shadcn/ui 美化

### 3.6 鉴权入门
- 什么是 Session、JWT、OAuth——三种主流鉴权方式的概念与区别
- Cookie + Session 实现登录快速上手：
  - 用户登录 → 服务端创建 Session → 返回 Set-Cookie → 浏览器自动携带
  - 用 Claude Code 生成登录表单 + API Route + Session 校验三件套
- 保护路由：哪些页面需要登录才能访问（middleware 拦截未登录用户）
- 登出与 Session 过期处理

### 3.7 部署与运维基础
- 部署到 Vercel（Next.js 项目一键部署，自动 HTTPS + CDN）
- 环境变量管理：`.env.local` 本地 vs Vercel 控制台配置
- Postgres 用什么云服务：Supabase（免费额度大、自带 API）/ Neon（Serverless Postgres）/ Railway（简洁）
- 域名绑定与 HTTPS

### 3.8 AI 协作进阶技巧
- CLAUDE.md 文件：告诉 Claude Code 你的项目约定（技术栈、代码风格、目录结构），每次对话自动加载
- 多轮迭代技巧：如何保持 AI 不跑偏——适时回顾目标、在关键节点让 AI 总结当前进度
- 大需求拆解策略：什么时候该让 AI 一次做多件事 vs 逐步推进
- 代码审查：让 AI review 自己的代码，发现潜在问题和改进空间
- 测试让 AI 写：单元测试（Vitest / Jest）、E2E 测试（Playwright）

---

## 4. 实用 MCP 及 Skills

扩展 Claude Code 能力边界——用 MCP 控制浏览器、用 Playwright 跑 E2E 测试、用 Skill 一键生成网页 PPT。

### 4.1 Chrome DevTools MCP
- **它解决了什么问题**：把"写测试代码"变成"描述测试步骤"，AI 直接操控浏览器
- 安装：`npx @anthropic-ai/mcp-server-chrome-devtools`
- 前置条件：Chrome 浏览器 + 在 Claude Code MCP 配置中注册
- **核心工具一览**：
  - 导航：`navigate_page`（打开 URL / 前进 / 后退 / 刷新）
  - 页面管理：`list_pages` / `select_page` / `new_page` / `close_page`
  - 截图：`take_screenshot`（支持 PNG / JPEG / WebP）
  - 快照：`take_snapshot`（获取无障碍树文本 + 元素 uid，后续交互的依据）
  - 交互：`click` / `fill` / `fill_form` / `hover` / `drag` / `press_key` / `type_text`
  - 网络：`list_network_requests` / `get_network_request`（查看请求与响应详情）
  - 控制台：`list_console_messages` / `get_console_message`
  - 性能：`performance_start_trace` / `performance_stop_trace` / `performance_analyze_insight`（Core Web Vitals）
  - 审计：`lighthouse_audit`（可访问性、SEO、最佳实践）
  - 脚本：`evaluate_script`（执行任意 JS）
  - 模拟：`emulate`（网络、CPU、地理位置、设备视口）
- 典型场景：UI 功能验证、视觉回归、性能诊断、API 调试、无障碍检查
- 使用技巧：先 snapshot 获取页面结构 → 根据 uid 操作 → 截图确认结果

### 4.2 Playwright E2E 测试
- Playwright 是什么：微软出品的 E2E 测试框架，支持 Chromium / Firefox / WebKit 三大浏览器引擎
- Chrome MCP（探索式交互）vs Playwright（可重复自动化测试）——两者互补
- 安装：`npm install -g @playwright/mcp`，在 Claude Code MCP 配置中注册
- **核心能力**：
  - 跨浏览器：同一套脚本跑 Chromium + Firefox + WebKit
  - 自动等待：自动等待元素可交互，无需手写 sleep/wait
  - Trace Viewer：录制完整执行过程，回放每帧截图和日志
  - Codegen：手动操作浏览器 → 自动生成测试代码
  - 并行测试：多个测试文件独立并发执行
- Vibe Coding 中的运用流程：Codegen 录制操作 → AI 优化扩展测试用例 → 加入 CI/CD → 每次 push 自动跑

### 4.3 网页 PPT Skill ① · 歸藏（guizang-ppt-skill）
- 作者歸藏（op7418），十年设计经验压缩进一个 Skill，一句话生成杂志风格横滑 HTML 幻灯片
- 安装：`npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill`
- **10 种页面布局**：开场封面、章节幕封、数据大字报、左文右图、图片网格、Pipeline 流程图、悬念问题、大引用、Before/After 对比、图文混排
- **5 套主题预设**：墨水经典、靛蓝瓷、森林墨、牛皮纸、沙丘（不开放自定义 hex，设计师的克制）
- **WebGL 动态背景**：Hero 封面页有流体/色散动画
- **单文件 HTML 输出**：双击浏览器即开，支持键盘、滚轮、触屏翻页，ESC 缩略图索引
- 适合场景：线下分享、AI 产品发布、Demo Day
- ⭐ 740+ · MIT 开源 · GitHub: op7418/guizang-ppt-skill

### 4.4 网页 PPT Skill ② · 桦树设计（huashu-design）
- 独立开发者花叔创建，发布不到三周即 12,500+ stars。定位："打字、回车、一份能交付的设计"
- 安装：`npx skills add alchaincyf/huashu-design`（跨 Agent 通用）
- **六大核心能力**：
  - 交互原型：单文件 HTML，真实 iPhone 边框，可点击（10-15 min）
  - 演讲幻灯片：HTML deck + 可编辑 PPTX（真文本框，非图片）（15-25 min）
  - 时间轴动画：MP4 (25/60fps) + GIF + BGM（8-12 min）
  - 设计变体：3+ 并排对比，实时调参（10 min）
  - 信息图：印刷级排版，可导 PDF/PNG/SVG（10 min）
  - 设计评审：雷达图 + Keep/Fix/Quick Wins（3 min）
- **技术亮点**：html2pptx.js（HTML → PPTX 真文本框）、Stage+Sprite 动画引擎（60fps）、品牌资产协议
- 内置 20 种设计哲学（Swiss Design / Brutalism / Material Design / Bauhaus 等）
- **对比歸藏 PPT Skill**：歸藏定位精准（杂志风、设计一致性高），桦树覆盖面广（原型/PPT/动画/信息图/评审五合一、支持 PPTX 导出）
- 个人免费 / 商业需授权 · ⭐ 12,500+ · GitHub: alchaincyf/huashu-design

---

## 附录

- **A. 常用 Claude Code 命令速查**（`/init`、`/compact`、`/review`、`/clear`、模型切换等）
- **B. 常见报错与解决方案**（环境变量未配置、API Key 无效、Node 版本不兼容、Docker 启动失败等）
- **C. 推荐学习资源**（官方文档、社区、视频教程）
- **D. 术语表**（ORM、CRUD、SSR、CSR、SSG、MCP、Session、JWT、OAuth、Webhook、CI/CD 等）
