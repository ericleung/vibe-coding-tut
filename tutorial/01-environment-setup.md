# 第一篇：环境安装篇

> 从零开始，把一台 Windows 电脑配置到能跑 Claude Code 并完成基础开发。

---

## 1.1 终端入门

### 为什么你需要学终端？

后续所有操作——装软件、跑项目、用 Claude Code——全都在终端里完成。终端就是你和电脑"打字聊天"的窗口。对于 vibe coding，终端是你和 AI 之间的桥梁：你在终端里告诉 AI 要做什么，AI 在终端里帮你执行。

### 安装 Windows Terminal

Windows 10/11 自带了一个老式"命令提示符"（黑底白字那个），不好用。推荐安装 **Windows Terminal**：

1. 打开 Microsoft Store，搜索 "Windows Terminal"
2. 点击安装
3. 安装完成后，在开始菜单搜索 "Windows Terminal" 打开

Windows Terminal 支持多标签页、配色主题、GPU 加速渲染，比系统自带的好很多。

### 基本命令

打开终端后，你会看到一个光标在闪烁。这就是你输入命令的地方。以下是你需要掌握的最基本命令：

| 命令 | 作用 | 示例 |
|------|------|------|
| `pwd` | 显示当前所在目录 | `pwd` → `/c/Users/你的用户名` |
| `ls` | 列出当前目录下的文件和文件夹 | `ls` |
| `cd 目录名` | 进入某个目录 | `cd projects` |
| `cd ..` | 返回上一级目录 | `cd ..` |
| `mkdir 目录名` | 创建新目录 | `mkdir my-app` |
| `rm 文件名` | 删除文件 | `rm old-file.txt` |
| `rm -rf 目录名` | 删除目录（谨慎使用） | `rm -rf node_modules` |
| `cat 文件名` | 查看文件内容 | `cat package.json` |
| `clear` | 清屏 | `clear` |

### 路径概念

- **绝对路径**：从根目录开始的完整路径，如 `/c/Users/你的用户名/projects/my-app`
- **相对路径**：从当前目录开始的路径，如 `./src/app`（`.` 代表当前目录，`..` 代表上一级）

在 Windows Terminal 中使用的是 Linux 风格的路径（用 `/` 而不是 `\`），这一点习惯就好。

### 包管理器的概念

你可能会困惑：为什么装个开发环境要装这么多东西（Git、Node、Docker……）？

把它们理解成"工具箱"：每个工具解决一类问题。

- **Git** → 管理代码版本（后悔药）
- **Node.js** → 运行 JavaScript 代码（前端和后端的基础）
- **Docker** → 打包和运行服务（比如一键启动数据库）
- **Claude Code** → AI 编程助手

而 **npm**（随 Node.js 一起安装）则是"装工具的工具"——它帮你安装和管理 JavaScript 生态里的各种库和工具。

### PowerShell 7 安装

#### 为什么需要 PS7？

Windows 自带的 PowerShell 5.1 基于 .NET Framework，默认编码是 **GBK（CP936）**。处理中文、Node.js 输出、Python 输出时极易乱码。具体表现：

- `Get-Content` 读取 UTF-8 文件会乱码
- 管道传中文经常出错
- Node/Python 的中文输出行为不一致

**PowerShell 7** 基于 .NET Core，原生 UTF-8 支持，彻底解决了这些问题。它是 Vibe Coding 的推荐终端。

#### 安装 PS7（winget）

以**管理员身份**打开 PowerShell，运行：

```powershell
winget install --id Microsoft.PowerShell --source winget
```

安装完成后验证：

```powershell
# 注意：新安装的 PowerShell 7 命令是 pwsh，不是 powershell
pwsh -v
# 应显示 7.x.x
```

#### 查找 pwsh.exe 路径

后续配置 Windows Terminal 需要用到此路径：

```powershell
where.exe pwsh
# 或进入 PS7 后运行
(Get-Command pwsh).Source
# winget 安装的路径通常在：
# C:\Users\你的用户名\AppData\Local\Microsoft\WindowsApps\
```

#### 将 PowerShell 7 设为 Windows Terminal 默认

1. 打开 Windows Terminal → `Ctrl+,` 进入设置
2. 添加新配置文件 → 命令行填 pwsh.exe 的完整路径
3. 将默认配置文件切换为 PowerShell 7

---

### PS7 · UTF-8 编码配置

安装完 PS7 后，还需要配置 **Profile 文件**，确保每次启动终端时自动切换到 UTF-8 编码——一劳永逸解决中文乱码。

#### 配置方法

打开 PowerShell 7（`pwsh`），依次运行：

```powershell
# 1. 创建 Profile 文件（如果不存在）
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force }

# 2. 一行命令写入 UTF-8 配置
@'
$utf8 = [System.Text.UTF8Encoding]::new($false)
[Console]::InputEncoding = $utf8
[Console]::OutputEncoding = $utf8
$OutputEncoding = $utf8
$PSDefaultParameterValues['Out-File:Encoding'] = 'utf8'
$PSDefaultParameterValues['Set-Content:Encoding'] = 'utf8'
$PSDefaultParameterValues['Add-Content:Encoding'] = 'utf8'
'@ | Out-File -FilePath $PROFILE -Encoding utf8

# 3. 立即生效（或重新打开终端）
. $PROFILE
```

#### 验证配置

```powershell
$PSVersionTable.PSVersion        # Major 应为 7
$OutputEncoding.WebName          # 应为 utf-8
[Console]::InputEncoding.WebName # 应为 utf-8
```

#### VS Code 集成

VS Code 的 `settings.json` 中添加：

```json
"terminal.integrated.defaultProfile.windows": "PowerShell 7"
```

并配置 profiles 指向 pwsh.exe 路径。

#### 方案对比

| 方案 | 优点 | 缺点 |
|------|------|------|
| **Profile 配置 UTF-8（推荐）** | 仅对当前用户生效，不影响系统其他程序，安全可控 | 每个用户需单独配置 |
| **系统全局 Beta UTF-8** | 所有程序默认 UTF-8 | 可能影响某些老软件正常运行 |

> 路径：设置 → 语言设置 → 管理语言设置 → 更改系统区域设置 → 勾选"Beta: Unicode UTF-8"。不推荐。

---

### ripgrep (rg) 安装

#### 什么是 rg？

`rg`（ripgrep）是一款基于 **Rust** 编写的超高速文本搜索工具，专门用于在代码库中递归搜索文件内容。它在速度、易用性和默认行为上全面超越传统的 `grep` 和 Windows 自带的 `findstr`：

- **毫秒级搜索**：百万行代码库中搜索关键词只需几十毫秒
- **智能默认**：自动忽略 `.gitignore` 中指定的文件、跳过二进制文件、不搜隐藏目录
- **友好输出**：带行号、带语法高亮、自动分页

#### 为什么 Vibe Coding 必须装？

**Claude Code / Codex 等 AI 编程工具内部大量依赖 `rg` 进行代码搜索与上下文理解。** 当你对 AI 说"找到项目中所有使用 `useState` 的地方"，Claude Code 底层调用的就是 `rg`。

没有 `rg`，AI 的代码搜索能力会直接降级——这是环境准备中最基础也最容易被忽略的一环。

#### 安装

```powershell
# Windows（推荐）
winget install BurntSushi.ripgrep.MSVC

# 验证
rg --version
# 输出类似：ripgrep 14.1.0
```

#### 基本用法

```bash
# 在当前目录递归搜索关键词
rg "useState"

# 只搜索指定文件类型
rg "interface" -t ts

# 显示匹配行前后各 2 行上下文
rg "TODO" -C 2

# 只列出包含匹配内容的文件名
rg "import.*from" -l
```

---

## 1.2 Git 安装与配置

### Git 是什么？

Git 是**版本控制工具**。你可以把它理解为：

- 写代码时的"存档点"——每完成一个功能，存一个档
- 改坏了可以随时读档回到之前的状态
- 多人协作时，各自改各自的，最后合并

对于 vibe coding，Git 尤其重要：AI 生成的代码不一定每次都符合预期，有 Git 你就可以放心让 AI 改，改坏了随时回退。

### 安装 Git for Windows

1. 打开 https://git-scm.com/downloads/win
2. 下载 64-bit Git for Windows Setup
3. 运行安装程序，一路点 "Next" 即可（默认配置就很好）
   - 注意：编辑器的选择页面，建议选 "Use Visual Studio Code as Git's default editor"（如果你后面会装 VS Code）
4. 安装完成后，打开终端，验证：

```bash
git --version
# 输出类似：git version 2.47.0
```

### 基本配置

装完后先配置你的名字和邮箱（这些信息会记录在每次提交中）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

### 连接 GitHub

GitHub 是代码托管平台，你可以把本地代码推送到 GitHub 上保存和分享。

**第一步：注册 GitHub 账号**

1. 打开 https://github.com ，点击 Sign up
2. 输入邮箱、密码、用户名，完成注册
3. 注册后建议开启两步验证（Settings → Password and authentication → Two-factor authentication）

**GitHub 页面速览：**

- **Repository（仓库）**：存放一个项目的所有代码，类似一个项目的文件夹
- **Issues**：问题跟踪区，可以在这里记录 bug 或功能需求
- **Pull Requests（PR）**：当你修改了代码，提交 PR 请求合并到主分支
- **Actions**：自动化流水线，比如每次提交代码自动测试、自动部署

**Gitee（码云）** 是国内代码托管平台，功能与 GitHub 类似，但国内访问更快：

1. 打开 https://gitee.com ，注册账号
2. 页面结构和 GitHub 基本一致：仓库、Issue、PR 都有
3. 如果你觉得 GitHub 访问慢，可以先用 Gitee 做练习，操作逻辑一样

**第二步：配置 SSH Key**

SSH Key 是连接你电脑和 GitHub/Gitee 的"钥匙"，不用每次都输密码：

```bash
# 生成 SSH Key（一路回车即可）
ssh-keygen -t ed25519 -C "你的邮箱@example.com"

# 查看公钥内容
cat ~/.ssh/id_ed25519.pub
```

然后把输出的内容复制，添加到：
- GitHub：Settings → SSH and GPG keys → New SSH key
- Gitee：设置 → SSH 公钥 → 添加公钥

**第三步：验证连通性**

```bash
# 测试 GitHub
ssh -T git@github.com
# 看到 "Hi 你的用户名! You've successfully authenticated..." 就成功了

# 测试 Gitee
ssh -T git@gitee.com
# 看到 "Hi 你的用户名! You've successfully authenticated..." 就成功了

# 克隆一个测试仓库验证整条链路
git clone git@github.com:octocat/hello-world.git
```

---

## 1.3 Node.js 安装

### Node.js 是什么？

Node.js 让你能在电脑上直接运行 JavaScript 代码（而不只是在浏览器里）。对于 vibe coding：

- 几乎所有前端项目都依赖 Node.js
- Next.js、Vite、Tailwind CSS 等工具都需要 Node.js
- Claude Code 本身也是通过 npm（Node 的包管理器）安装的

### 推荐安装方式：nvm-windows

**为什么用 nvm 而不是直接装 Node.js？**

不同项目可能需要不同版本的 Node.js。nvm（Node Version Manager）让你可以随时切换版本、安装新版本、卸载旧版本，比直接装 Node.js 灵活得多。

1. 打开 https://github.com/coreybutler/nvm-windows/releases
2. 下载最新版本的 `nvm-setup.exe`
3. 运行安装程序（默认路径即可）
4. 安装完成后，**新开一个终端**，验证：

```bash
nvm version
# 输出类似：1.1.12
```

5. 用 nvm 安装 Node.js：

```bash
# 查看可用的 Node.js 版本
nvm list available

# 安装 LTS（长期支持版，推荐）
nvm install lts

# 使用这个版本
nvm use lts
```

6. 验证 Node.js 和 npm：

```bash
node -v
# 输出类似：v22.11.0

npm -v
# 输出类似：10.9.0
```

### npm 基本用法

npm 是 Node.js 的包管理器，用来安装各种 JavaScript 工具和库：

```bash
# 初始化一个新项目（创建 package.json）
npm init -y

# 安装一个包
npm install 包名

# 全局安装一个工具（比如 Claude Code）
npm install -g 包名
```

### npm 国内源配置

国内直接访问 npm 官方源可能很慢，建议配置淘宝镜像：

```bash
# 设置为淘宝镜像源
npm config set registry https://registry.npmmirror.com

# 查看当前源
npm config get registry
```

### npm 全局安装目录配置

默认情况下，`npm install -g` 会把包装到 C 盘（`C:\Users\你的用户名\AppData\Roaming\npm`）。随着全局安装的工具越来越多，C 盘空间会被占用。可以自定义全局安装路径：

```bash
# 在你想放工具的盘创建一个目录（比如 D 盘）
mkdir /d/npm-global

# 设置全局安装路径
npm config set prefix /d/npm-global

# 把这个路径加到系统环境变量 PATH 中（这样才能在终端直接使用全局安装的命令）
# 操作：系统属性 → 环境变量 → 用户变量 → Path → 新建 → 添加 D:\npm-global
```

### Volta — 另一个选择

Volta 是比 nvm 更现代的 Node.js 版本管理工具，特点是：

- 自动切换版本：进入不同项目时自动切换到项目指定的 Node 版本
- 更快：用 Rust 编写，启动速度比 nvm 快
- 安装目录可控：可以指定安装目录

```bash
# 安装 Volta（PowerShell 管理员）
winget install Volta.Volta

# 或者从官网下载安装包
# https://docs.volta.sh/guide/getting-started

# 指定安装目录（环境变量，安装前设置）
# VOLTA_HOME=D:\volta

# 安装 Node.js
volta install node

# 验证
node -v
```

nvm 和 Volta 选一个即可，不需要都装。如果你追求简单稳定，用 nvm；如果追求速度和自动化，用 Volta。

### 可选：yarn / pnpm

除了 npm 之外，还有两个常用的包管理器：

- **yarn**：Facebook 出品，速度比老版本 npm 快，锁文件更严格
- **pnpm**：磁盘空间最省，安装速度最快，严格隔离依赖

本教程统一使用 npm（跟着来即可），但你知道有这些替代品就行。

---

## 1.4 VS Code 安装与配置

### 安装 VS Code

VS Code 是目前最流行的代码编辑器，免费、轻量、扩展生态强大。

1. 打开 https://code.visualstudio.com/
2. 下载 Windows 版，运行安装
3. 安装时建议勾选：
   - "将 '通过 Code 打开' 操作添加到文件资源管理器目录上下文菜单"
   - "将 '通过 Code 打开' 操作添加到文件资源管理器文件上下文菜单"
   - 这两个选项让你可以在任意文件夹右键 → "通过 Code 打开"

### 必备扩展推荐

点击 VS Code 左侧的扩展图标（或按 `Ctrl+Shift+X`），搜索并安装以下扩展：

| 扩展名 | 用途 |
|--------|------|
| **ESLint** | 代码质量检查，帮你发现潜在 bug |
| **Prettier** | 代码格式化，保存时自动统一格式 |
| **Tailwind CSS IntelliSense** | Tailwind 的 class 自动补全与提示 |
| **Thunder Client** | 轻量级 API 调试工具，Postman 的 VS Code 替代品 |
| **Peacock** | 给不同项目窗口设置不同颜色主题，多项目切换不混淆 |

安装 Peacock 后，打开一个项目，按 `Ctrl+Shift+P`，输入 `Peacock: Change to a Favorite Color`，选一个颜色。这样每个项目窗口都有独特的边框颜色，来回切换时一眼就能分辨。

### 基本操作

- **打开项目**：`Ctrl+O` 或 File → Open Folder，选择你的项目根目录
- **集成终端**：`Ctrl+` ` 打开/关闭 VS Code 内置终端（不需要切到外部终端）
- **搜索文件**：`Ctrl+P`，输入文件名即可快速跳转
- **搜索内容**：`Ctrl+Shift+F`，在整个项目中搜索代码内容
- **命令面板**：`Ctrl+Shift+P`，几乎一切操作都可以从这里触发

### 推荐设置

打开设置（`Ctrl+,`），搜索并修改以下项目：

- **Files: Auto Save** → 设为 `afterDelay`（自动保存，不需要每次手动 `Ctrl+S`）
- **Editor: Format On Save** → 勾选（保存时自动格式化代码）
- **Editor: Default Formatter** → 选 `Prettier - Code formatter`

### 在 VS Code 中使用 Git

VS Code 自带 Git 集成，日常操作不用敲命令：

1. 打开一个有 Git 仓库的项目，左侧会看到**源代码管理**图标（树枝状图标，快捷键 `Ctrl+Shift+G`）
2. **暂存更改**：修改文件后，在源代码管理面板中，将鼠标移到文件名上，点击 `+`（Stage Changes）
3. **提交**：在输入框中写提交信息，点击 ✓ 按钮（Commit）
4. **查看差异**：点击任意修改过的文件，会显示左右对比视图——左边旧版本、右边新版本
5. **分支切换**：点击左下角的分支名（如 `main`），在弹出的菜单中选择或创建分支
6. **推送/拉取**：点击左下角的同步按钮

这些可视化操作对初学者更友好，等熟悉了再过渡到命令行。

---

## 1.5 Docker Desktop 安装

### Docker 是什么？

用最直白的话说：Docker 让你把"一个软件的运行环境"打包成一个**盒子**。这个盒子可以拿到任何电脑上，环境完全一致，不会出现"我电脑上能跑、你电脑上怎么不行"的情况。

对于 vibe coding，Docker 最大的价值是：**Postgres、Redis、MySQL 这些数据库，不需要手动安装配置，敲一条命令就能跑起来**。

### 核心概念速览

- **镜像（Image）**：环境的模板，类似于"安装包"。比如 `postgres:16` 是一个装了 Postgres 16 的镜像
- **容器（Container）**：从镜像启动的运行实例，类似于"正在运行的软件"。一个镜像可以启动多个容器
- **Docker Compose**：用一个 YAML 文件定义多个容器（比如你的应用 + 数据库 + Redis），然后一条命令全部启动

这三者关系：**Image → 启动 → Container；多个 Container → 用 Compose 编排**

### 安装 Docker Desktop

Docker Desktop 在 Windows 上依赖 WSL2（Windows Subsystem for Linux）：

**第一步：启用 WSL2（如果还没启用）**

以管理员身份打开 PowerShell，运行：

```powershell
wsl --install
```

安装完成后**重启电脑**。

**第二步：安装 Docker Desktop**

1. 打开 https://www.docker.com/products/docker-desktop/
2. 下载 Windows 版
3. 运行安装程序，确保勾选 "Use WSL 2 instead of Hyper-V"
4. 安装完成后，启动 Docker Desktop（开始菜单能找到）
5. 首次启动可能需要等一会儿（Docker 引擎在后台初始化）

**第三步：验证**

```bash
docker --version
# 输出类似：Docker version 27.3.1

docker run hello-world
# 如果能正常拉取并输出 "Hello from Docker!" 就成功了
```

### 为什么 Vibe Coding 需要 Docker？

假设你要学 PostgreSQL（后面章节会用到）。传统做法是：

1. 去官网下载 PostgreSQL 安装包
2. 一路 Next 安装
3. 配置端口、用户、密码
4. 配置 PATH 环境变量
5. 启动服务

用 Docker 的做法：

```bash
docker run --name my-postgres -e POSTGRES_PASSWORD=123456 -p 5432:5432 -d postgres:16
```

一条命令搞定。不要了直接 `docker rm -f my-postgres`，电脑干干净净。

---

## 1.5.5 Podman Desktop 安装

### Podman 是什么？

Podman 是 Docker 的开源替代品，由 Red Hat 开发。它能做和 Docker 几乎一样的事情，但有两个核心区别：

- **无需后台守护进程**：Docker 有一个常驻后台的 Docker Engine，Podman 没有，每次运行命令直接启动容器
- **默认无 root 运行**：更安全，不会因为容器配置失误而影响宿主机

最棒的是，Podman 的命令语法**完全兼容 Docker**——你把 `docker` 换成 `podman` 就行，其他参数一毛一样。

### 为什么选 Podman 而不是 Docker？

- Docker Desktop 从 2022 年起对大型企业用户收费（个人和小企业仍免费），部分用户想避开许可风险
- Podman 更轻量，没有常驻后台进程，不占内存
- 如果你追求"可控"和"开源"，Podman 是更纯粹的选择

但注意：Docker 的生态和教程资料远多于 Podman。作为初学者，**用 Docker 或 Podman 都可以**，本教程会同时给出两者的命令。

### 安装 Podman Desktop

1. 打开 https://podman-desktop.io/
2. 下载 Windows 版安装包
3. 运行安装程序
4. 启动 Podman Desktop

### 初始化 Podman 虚拟机

Podman 在 Windows 上需要先初始化一个 Linux 虚拟机：

```bash
# 初始化虚拟机
podman machine init

# 启动虚拟机
podman machine start
```

### 验证

```bash
podman --version
# 输出类似：podman version 5.2.0

podman run hello-world
# 输出 "Hello from Podman!" 就成功了
```

### Docker Compose 兼容

Podman 可以通过 `podman-compose` 支持 Docker Compose 文件：

```bash
# 安装 podman-compose（通过 pip）
pip install podman-compose

# 用法和 docker-compose 一样
podman-compose up -d
```

### 选 Docker 还是 Podman？

| | Docker Desktop | Podman Desktop |
|------|------|------|
| 上手难度 | 简单 | 稍高（需初始化和启动虚拟机） |
| 生态教程 | 非常丰富 | 相对较少 |
| 资源占用 | 较高（常驻后台） | 较低 |
| 许可 | 个人免费 | 完全开源 |
| 命令兼容 | docker xxx | podman xxx（也可以 alias docker=podman） |

**建议：初学者优先用 Docker Desktop，装起来省心。** 如果你装 Docker Desktop 遇到问题（比如 WSL2 搞不定），再切换到 Podman 也不迟——使用体验 90% 一样。

---

## 1.6 Claude Code 安装与配置

### Claude Code 是什么？

Claude Code 是 Anthropic 出品的**终端 AI 编程助手**。它和 ChatGPT/网页版 Claude 的区别：

- **网页版 Claude**：你在浏览器里和 AI 聊天
- **Claude Code**：AI 直接接入你的终端和代码编辑器，可以读文件、写代码、运行命令、操作 Git——你在终端里说"帮我做一个 todo app"，它会直接创建文件、写代码、帮你跑起来

这就是 vibe coding 的核心工具：你描述需求，AI 帮你实现。

### 安装

```bash
npm install -g @anthropic-ai/claude-code
```

安装完成后验证：

```bash
claude --version
# 输出类似：1.0.0
```

### 获取 API Key

Claude Code 需要调用 Anthropic 的 API，所以需要 API Key：

1. 打开 https://console.anthropic.com/
2. 注册 Anthropic 账号（需要邮箱验证）
3. 登录后进入 Dashboard，点击 "Get API keys"
4. 点击 "Create Key"，输入名称（比如 `my-claude-code`）
5. **复制并保存好这个 Key**（它只会显示一次！）
6. **充值**：API 是按量付费的，你需要先在 Console 里充值（支持信用卡）。个人开发者一般充 $20-$50 能用很久

### 配置 API Key

有两种方式配置 API Key，选其一即可：

**方式一：环境变量（推荐）**

在终端配置文件（`~/.bashrc` 或 `~/.zshrc`）中添加：

```bash
export ANTHROPIC_API_KEY="sk-ant-xxxxx"
```

然后执行 `source ~/.bashrc` 使其生效。

**方式二：Claude Code 内置配置**

启动 Claude Code 后，它会提示你输入 API Key，直接粘贴即可，Claude Code 会安全存储。

### 验证与第一次交互

```bash
# 进入你的工作目录
cd ~/projects

# 启动 Claude Code
claude
```

启动后，你会进入一个交互式界面。输入你的第一个 prompt：

```
在当前目录创建一个 hello.html 文件，内容是一个简单的 HTML 页面，
标题是"Hello Vibe Coding"，页面中间显示一行大字"我的第一个 AI 生成的页面"，
背景色用深蓝色，文字用白色。
```

Claude Code 会创建文件、写入代码，然后告诉你做了什么。你可以在文件资源管理器中找到这个文件，双击用浏览器打开查看效果。

这就是 vibe coding 的第一步——你描述需求，AI 生成代码，你验证结果。

---

## 1.6.5 Codex / Codex App 安装与配置

### Codex 是什么？

Codex 是 OpenAI 出品的终端 AI 编程助手，和 Claude Code 定位类似：在终端里用自然语言驱动 AI 写代码。

两者的核心差异：

| | Claude Code | Codex |
|------|------|------|
| 背后模型 | Claude（Anthropic） | GPT（OpenAI） |
| 代码风格 | 稳健、解释详细 | 生成速度更快、代码更简洁 |
| 长上下文 | 更强（200K tokens） | 标准（128K tokens） |
| 适合场景 | 复杂项目、大量文件协作 | 快速脚本、简单功能 |

### 安装

```bash
# 终端版
npm install -g @openai/codex

# 或者下载桌面 App 版（有图形界面）
# 打开 https://github.com/openai/codex 查看最新下载链接
```

### 配置

```bash
# 设置 OpenAI API Key
export OPENAI_API_KEY="sk-xxxxx"
```

### 验证与基本使用

```bash
codex
# 进入交互式界面
```

用同样的 Hello World 需求跑一遍 Codex，对比 Claude Code 的输出风格——Codex 通常生成的代码更短更直接，Claude Code 会给出更多解释和上下文。

### 为什么要两个都装？

不同模型各有所长：
- 某个模型在一个任务上卡住了，换个模型可能就过了
- 你可以把一个工具的代码丢给另一个工具 review（"帮我 review 这段代码有什么问题"）
- 写测试或文档这类独立性强的任务时可以两边各干各的，提高效率

但**初学阶段不必两个都装**——先把 Claude Code 用熟了，感觉不够时再考虑加 Codex。

---

## 1.6.6 CC-Switch 的安装与配置

### CC-Switch 是什么？

当你有了多个 Anthropic 账号、或者需要不同项目使用不同的 API Key / region 时，每次手动改配置很烦。CC-Switch 就是解决这个问题的：它可以创建多个 profile，一键切换。

典型场景：
- 公司项目用一个 Anthropic 账号（公司付费）
- 个人项目用另一个 Anthropic 账号（自己付费）
- 海外项目用美区 API、国内项目用最近的 region

### 安装与配置

```bash
npm install -g cc-switch
```

**配置文件**通常在 `~/.cc-switch/profiles.json`（或类似路径，以实际文档为准）：

```json
{
  "profiles": {
    "work": {
      "api_key": "sk-ant-work-xxxxx",
      "region": "us"
    },
    "personal": {
      "api_key": "sk-ant-personal-xxxxx",
      "region": "us"
    }
  }
}
```

### 使用

```bash
# 查看所有 profile
cc-switch list

# 切换到 work profile
cc-switch use work

# 查看当前使用的 profile
cc-switch current
```

切换后，后续 `claude` 命令自动使用对应 profile 的 API Key。

---

## 1.7 环境检查清单

逐项核对，确保每一步都成功了：

| # | 检查项 | 验证命令 | 预期结果 |
|---|--------|----------|----------|
| 1 | 终端可用 | 打开 Windows Terminal | 能正常打开 |
| 2 | PS7 已安装 | `pwsh -v` | 显示 7.x.x |
| 3 | PS7 UTF-8 已配置 | `$OutputEncoding.WebName` | 应为 utf-8 |
| 4 | Git 已安装 | `git --version` | 显示版本号 |
| 5 | Git 用户已配置 | `git config --global user.name` | 显示你的名字 |
| 6 | GitHub SSH 连通 | `ssh -T git@github.com` | 显示 "successfully authenticated" |
| 7 | rg 已安装 | `rg --version` | 显示 ripgrep 版本号 |
| 8 | Node.js 已安装 | `node -v` | 显示版本号 |
| 9 | npm 源已配置 | `npm config get registry` | 显示 `https://registry.npmmirror.com` |
| 10 | VS Code 已安装 | 开始菜单搜 VS Code | 能正常启动 |
| 11 | Docker 已安装 | `docker run hello-world` | 显示 "Hello from Docker!" |
| 12 | Claude Code 已安装 | `claude --version` | 显示版本号 |
| 13 | Claude Code API Key | 启动 `claude` | 能正常进入交互界面 |

### 常见安装报错 FAQ

**Q: `ssh -T git@github.com` 返回 "Permission denied"**

A: SSH Key 没添加到 GitHub。检查 `cat ~/.ssh/id_ed25519.pub` 的内容是否已经粘贴到 GitHub → Settings → SSH Keys。

**Q: `npm install -g` 提示权限错误**

A: 检查 npm 全局安装目录（`npm config get prefix`）是否在系统 PATH 中。或者用管理员终端运行。

**Q: Docker Desktop 启动后一直转圈**

A: WSL2 未正确安装。在 PowerShell（管理员）运行 `wsl --update`，然后重启 Docker Desktop。

**Q: `claude` 命令找不到**

A: npm 全局安装的 bin 目录不在 PATH 中。运行 `npm config get prefix` 查看路径，然后加到系统环境变量 PATH 中。

**Q: Claude Code 启动后提示 API Key 无效**

A: 去 Anthropic Console 确认：1) Key 是否完整复制（以 `sk-ant-` 开头）；2) 账户是否有余额；3) Key 是否被删除或轮换。

---

环境安装篇到此结束。如果你的 13 项检查全部通过，恭喜——你的电脑已经准备好进行 vibe coding 了。下一篇将带你用 Claude Code 做出第一个完整的应用。
