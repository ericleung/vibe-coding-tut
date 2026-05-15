# 第三篇：深入篇

> 从玩具项目到真正的全栈应用——现代技术栈 + AI 协作进阶。

---

## 3.1 OpenSpec 入门

### OpenSpec 是什么？

当需求只有一句话（"帮我做个 todo app"），AI 能搞定。但当需求变成：

> "做一个用户系统，支持邮箱注册和手机号注册，邮箱注册需要邮件验证，手机号注册需要短信验证码，两种方式都能绑定微信，注册后 7 天内不验证就自动注销账号……"

一句话 prompt 就不够用了。AI 可能会：
- 漏掉某些条件
- 实现顺序搞反
- 给你生成一堆代码但跑不通

**OpenSpec 用一份结构化的规范（spec）文件，把所有需求写得明明白白，AI 按规范执行，不跑偏。**

你可以把它理解为"和 AI 签的合同"——白纸黑字写了要做什么、怎么验收，AI 按合同交付。

### 为什么需要它？

- **需求复杂后，一句话 prompt 不够用**：人脑的 working memory 有限，你很难一次性把所有细节想清楚
- **避免 AI 遗漏**：spec 文件是你整理思路的过程，写到文档里就不会忘
- **可复用**：同一个 spec 可以给不同的 AI 工具执行，对比效果
- **可版本管理**：spec 文件和代码一起 commit，团队协作时有共同的依据

### OpenSpec 基本语法

一份 OpenSpec 文件通常包含以下部分：

```markdown
# 功能名称

## 概述
一段话描述这个功能是什么、给谁用的。

## 用户故事
- 作为一个 [角色]，我想要 [做什么]，以便 [达成什么目标]

## 功能需求
1. 系统应该 [具体行为]
2. 系统应该 [具体行为]

## 输入
- 字段名：类型，说明，是否必填

## 输出
- 成功时：返回什么
- 失败时：返回什么

## 边界条件
- 什么情况下不允许操作
- 数据超出限制时怎么处理

## 验收标准
1. [可测试的条件]
2. [可测试的条件]
```

### 从安装到使用

**安装 OpenSpec CLI：**

```bash
npm install -g @anthropic-ai/openspec
```

**初始化一个 spec 项目：**

```bash
mkdir my-project-specs
cd my-project-specs
openspec init
```

**创建第一份 spec 文件：**

```bash
openspec new user-register
```

这会创建一个 `specs/user-register.md` 模板文件，你填入具体需求即可。

**让 Claude Code 读取 spec 并生成代码：**

```bash
claude
```

在 Claude Code 的交互界面中：

```
请阅读 specs/user-register.md 这份 OpenSpec，
严格按照里面的需求描述，帮我实现用户注册功能。
技术栈：Next.js 14 + Drizzle + PostgreSQL。
```

### 使用技巧

**粒度控制——多细才算刚好？**

一份 spec 覆盖一个"功能模块"比较合适：
- 好："用户注册登录"是一份 spec
- 差："整个用户系统包括注册、登录、找回密码、修改资料、绑定第三方……"——太长、AI 容易遗漏
- 差："登录按钮的样式"——太细、写 spec 的时间不如直接一句话 prompt

**验收标准怎么写？**

验收标准应该是"可测试的"，也就是你跑一遍就能判断通过还是没通过：

```diff
- 差："用户体验良好"
+ 好："输入未注册的邮箱和正确格式的密码，点击注册按钮，页面跳转到登录页，显示'注册成功'提示"
```

**spec 的版本管理：**

spec 文件是纯文本，放进 Git 仓库和代码一起管理：

```bash
git add specs/user-register.md
git commit -m "添加用户注册 OpenSpec"
```

### 使用案例

假设需要实现"用户注册登录"功能。以下是一份 OpenSpec 示例：

```markdown
# 用户注册

## 概述
新用户通过邮箱和密码创建账号。注册成功后自动登录并跳转到首页。

## 用户故事
- 作为一个新用户，我想要用邮箱注册账号，以便使用系统功能
- 作为一个已注册用户，我想要接收注册成功确认，以便确认账号已创建

## 功能需求
1. 系统应该提供注册表单：邮箱输入框、密码输入框、确认密码输入框、注册按钮
2. 邮箱格式必须合法（包含 @ 和域名）
3. 密码至少 8 位，包含至少一个字母和一个数字
4. 确认密码必须与密码一致
5. 邮箱已注册时，提示"该邮箱已被注册"
6. 注册成功后，自动创建用户 Session，跳转到首页

## 边界条件
- 邮箱不区分大小写（User@Example.com 和 user@example.com 视为同一邮箱）
- 密码最多 128 位
- 重复提交表单时，后端应检查并拒绝重复注册

## 验收标准
1. 输入未注册的邮箱 + 合法密码 + 确认密码 → 点击注册 → 跳转首页、已登录状态
2. 输入已注册的邮箱 → 点击注册 → 页面显示"该邮箱已被注册"
3. 密码输入 123 → 点击注册 → 提示"密码至少 8 位，包含至少一个字母和一个数字"
4. 确认密码与密码不同 → 点击注册 → 提示"两次输入的密码不一致"
```

把这份 spec 丢给 Claude Code，它会按照验收标准逐条实现，不会遗漏。

---

## 3.2 Next.js 入门

### Next.js 是什么？

Next.js 是 React 的全栈框架。说人话：**你可以在一个项目里同时写前端页面和后端接口，不用分两个项目**。

为什么 Vibe Coding 选 Next.js：

- **全栈一把梭**：不需要前端一个项目、后端一个项目。一个 `page.tsx` 写页面，一个 `route.ts` 写接口
- **生态最全**：几乎所有 React 生态的库都能直接用
- **AI 训练数据多**：Claude 对 Next.js 非常熟悉，生成的代码质量高
- **部署最省心**：Vercel 上一键部署（Next.js 就是 Vercel 开发和维护的）

### 项目初始化

```bash
# 创建项目
npx create-next-app@latest my-app

# 安装时的选项：
# ✔ TypeScript? …… Yes
# ✔ ESLint? …… Yes
# ✔ Tailwind CSS? …… Yes  （后面会讲，先选上）
# ✔ src/ directory? …… Yes
# ✔ App Router? …… Yes
# ✔ Import alias? …… 默认回车

# 进入项目
cd my-app

# 启动开发服务器
npm run dev
```

浏览器打开 `http://localhost:3000`，看到 Next.js 的欢迎页就成功了。

### 核心概念速览

**文件即路由（App Router）**

这是 Next.js 最重要的概念：**文件夹和文件的层级关系直接决定了网站的 URL 结构**。

```
src/app/
  page.tsx          → http://localhost:3000/
  about/
    page.tsx         → http://localhost:3000/about
  blog/
    page.tsx         → http://localhost:3000/blog
    [slug]/
      page.tsx       → http://localhost:3000/blog/任意文章名
```

不需要配置路由表，创建文件夹 + `page.tsx` 文件，路由就自动生效了。

**服务端组件 vs 客户端组件**

Next.js 默认所有组件在**服务端渲染**（在服务器上生成 HTML，发给浏览器）：

```tsx
// 默认是服务端组件——可以直接查数据库
export default async function Page() {
  const data = await db.query("SELECT * FROM tasks");
  return <div>{/* 渲染 data */}</div>;
}
```

当需要交互（点击按钮、输入表单等）时，加一行 `"use client"`：

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>点击了 {count} 次</button>;
}
```

**简单记忆：** 默认不写就在服务端（适合展示内容），需要交互就加 `"use client"`。

**layout.tsx 和 page.tsx**

- `layout.tsx`：包裹页面的"外壳"，同级路由和子路由共享。适合放导航栏、页脚
- `page.tsx`：每个路由的具体页面内容

```
src/app/
  layout.tsx        ← 全局布局（包裹所有页面）
  page.tsx          ← 首页内容
  dashboard/
    layout.tsx      ← 仪表盘布局（只包裹 dashboard 下的页面）
    page.tsx        ← 仪表盘首页内容
```

**API Route：在 Next.js 里写后端接口**

```tsx
// src/app/api/tasks/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  const tasks = [
    { id: 1, text: "学习 Next.js", completed: false },
  ];
  return NextResponse.json(tasks);
}

export async function POST(request: Request) {
  const body = await request.json();
  // 保存到数据库...
  return NextResponse.json({ success: true });
}
```

不用单独开一个 Express 服务器，API 和页面在同一个项目里。

### 实战：用 Claude Code 写一个 API Route

**你的 prompt：**

```
我在一个 Next.js 14 项目中（App Router），请帮我：
在 src/app/api/hello/route.ts 创建一个 GET API，
返回 { message: "Hello Vibe Coding!", timestamp: 当前时间 }
```

验证：启动 `npm run dev`，浏览器打开 `http://localhost:3000/api/hello`，看到 JSON 返回。

---

## 3.3 Tailwind CSS 入门

### Tailwind CSS 是什么？

Tailwind CSS 是一种"直接在 HTML 里写样式"的 CSS 框架。传统的写法是：

```html
<!-- 传统：HTML 和 CSS 分离 -->
<button class="btn-primary">提交</button>
<!-- 然后去 .css 文件里定义 .btn-primary 的样式 -->
```

Tailwind 的写法：

```html
<button class="bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600">
  提交
</button>
```

每个 class 控制一个 CSS 属性：
- `bg-blue-500` → `background-color: #3b82f6`
- `text-white` → `color: white`
- `px-4` → `padding-left: 1rem; padding-right: 1rem`
- `py-2` → `padding-top: 0.5rem; padding-bottom: 0.5rem`
- `rounded-lg` → `border-radius: 0.5rem`
- `hover:bg-blue-600` → 鼠标悬停时变深

### 为什么适合 Vibe Coding？

- **不需要在 CSS 文件和 HTML 之间来回跳**：改样式就在同一个地方
- **AI 生成十分准确**：Claude 对 Tailwind class 的掌握非常好，很少出错
- **自带设计系统**：颜色（slate/gray/blue/red……）、间距（p-1 到 p-96）、字号都有预设值，不用担心"这个蓝色到底是 #3b82f6 还是 #2563eb"

### 核心概念

**utility-first（工具优先）：** 用大量单一功能的 class 组合出样式，而不是写自定义 CSS。上手时可能觉得 class 好长，但习惯后效率极高——不需要想 class 命名、不需要在文件间跳转。

**响应式前缀：** 同一个元素在不同屏幕大小下表现不同：

```html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  <!-- 手机：1 列，平板：2 列，桌面：3 列 -->
</div>
```

前缀规则：
- 什么都不加 → 所有屏幕
- `sm:` → ≥640px
- `md:` → ≥768px
- `lg:` → ≥1024px
- `xl:` → ≥1280px

设计时从手机端开始写，需要的话往上加 `md:` `lg:` 变体。

### 实战：用 Claude Code 重写 Todo App 的 UI

**你的 prompt：**

```
请把 Todo App 的 index.html 和 style.css 用 Tailwind CSS 重写。
要求：
1. 通过 CDN 引入 Tailwind（不需要安装 npm 包）
2. 保留所有现有功能
3. UI 风格：白色卡片居中，圆角阴影，蓝色主色调
4. 已完成的任务文字变灰+删除线
5. 筛选按钮组用圆角标签样式，当前选中的高亮为蓝色
```

### 常用 class 速查

| 类别 | 常用 class |
|------|-----------|
| **布局** | `flex` `grid` `grid-cols-{n}` `gap-{n}` `items-center` `justify-between` |
| **宽度** | `w-full` `w-1/2` `max-w-lg` `w-{n}` |
| **内边距** | `p-{n}` `px-{n}` `py-{n}` `pt-{n}` `pb-{n}` |
| **外边距** | `m-{n}` `mx-auto` `mt-{n}` `mb-{n}` |
| **颜色背景** | `bg-white` `bg-blue-500` `bg-slate-50` `bg-gray-100` |
| **文字颜色** | `text-white` `text-gray-900` `text-blue-600` |
| **字号** | `text-sm` `text-base` `text-lg` `text-xl` `text-2xl` |
| **字重** | `font-normal` `font-medium` `font-semibold` `font-bold` |
| **圆角** | `rounded` `rounded-lg` `rounded-xl` `rounded-full` |
| **阴影** | `shadow` `shadow-md` `shadow-lg` |
| **悬停** | `hover:bg-blue-600` `hover:text-white` `hover:shadow-lg` |
| **过渡** | `transition` `duration-200` |

### 实战示例

**卡片组件：**

```html
<div class="bg-white rounded-xl shadow-md p-6 max-w-sm mx-auto">
  <h3 class="text-lg font-semibold text-gray-900 mb-2">卡片标题</h3>
  <p class="text-gray-600 text-sm">这是卡片的内容描述。</p>
  <button class="mt-4 bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600 transition">
    了解更多
  </button>
</div>
```

**导航栏：**

```html
<nav class="flex items-center justify-between px-6 py-4 bg-white shadow-sm">
  <div class="text-xl font-bold text-blue-600">Logo</div>
  <div class="flex gap-4">
    <a href="#" class="text-gray-600 hover:text-blue-600 transition">首页</a>
    <a href="#" class="text-gray-600 hover:text-blue-600 transition">关于</a>
    <a href="#" class="text-gray-600 hover:text-blue-600 transition">联系</a>
  </div>
</nav>
```

**表单布局：**

```html
<form class="max-w-md mx-auto space-y-4">
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1">邮箱</label>
    <input type="email" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
  </div>
  <div>
    <label class="block text-sm font-medium text-gray-700 mb-1">密码</label>
    <input type="password" class="w-full border border-gray-300 rounded-lg px-3 py-2 focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none" />
  </div>
  <button type="submit" class="w-full bg-blue-500 text-white py-2 rounded-lg hover:bg-blue-600 transition font-medium">
    登录
  </button>
</form>
```

---

## 3.3.5 Shadcn/ui 入门

### Shadcn/ui 是什么？

Shadcn/ui 是基于 Radix UI + Tailwind CSS 的组件库。它和传统组件库最大的不同：

**传统组件库（如 Ant Design）：** `npm install antd` → 组件在 `node_modules` 里，你看不到源码，改样式很麻烦

**Shadcn/ui：** 运行 `npx shadcn-ui@latest add button` → 按钮组件的**源码直接出现在你的 `components/ui/button.tsx` 里**。你可以随便改，因为你是代码的主人。

### 为什么适合 Vibe Coding？

- **AI 可以直接复制组件源码到你的项目**，你看得到每一行代码
- **所有组件都可以修改**：不是黑盒，想怎么改怎么改
- **用 Tailwind 写样式**：和你项目里其他元素的写法一致
- **无障碍访问**：Radix UI 底层确保组件符合 WCAG 标准

### 项目初始化

在 Next.js 项目里（Tailwind CSS 已经装好的前提）：

```bash
npx shadcn-ui@latest init
```

配置选项：
```
✔ Which style would you like to use? › Default
✔ Which color would you like to use as base color? › Slate
✔ Where is your global CSS file? › src/app/globals.css
✔ Would you like to use CSS variables? › Yes
✔ Where is your tailwind.config located? › tailwind.config.ts
✔ Configure the import alias? › @/*
```

完成后，Shadcn/ui 会更新你的 `tailwind.config.ts` 和 `globals.css`，添加必要的配置。

### 安装组件

```bash
# 安装按钮组件
npx shadcn-ui@latest add button
# → 生成 src/components/ui/button.tsx

# 一次装多个
npx shadcn-ui@latest add card dialog form table dropdown-menu
```

安装后你就能在项目里直接 import 使用：

```tsx
import { Button } from "@/components/ui/button";

export default function Page() {
  return <Button variant="default">点击我</Button>;
}
```

### 常用组件快速上手

**Button 按钮：**

```tsx
import { Button } from "@/components/ui/button";

<Button variant="default">默认</Button>
<Button variant="destructive">删除</Button>
<Button variant="outline">边框</Button>
<Button variant="secondary">次要</Button>
<Button variant="ghost">幽灵</Button>
<Button size="sm">小</Button>
<Button size="lg">大</Button>
```

**Dialog 对话框：**

```tsx
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";

<Dialog>
  <DialogTrigger asChild>
    <Button>打开对话框</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>标题</DialogTitle>
      <DialogDescription>描述内容</DialogDescription>
    </DialogHeader>
  </DialogContent>
</Dialog>
```

**Form 表单（配合 react-hook-form）：**

```tsx
// 安装表单相关
npx shadcn-ui@latest add form input
```

**Table 表格：**

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
```

**Dropdown Menu 下拉菜单：**

```tsx
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
```

### Block 使用

Shadcn/ui 还提供 **Blocks**——完整页面模板，比如 Dashboard、Login、Settings 页面。这些不是 `npm install`，而是直接复制完整代码到你项目里。

打开 https://ui.shadcn.com/blocks 浏览可用 Block，选中的直接复制到你的 `src/app/` 目录下即用。

### 实战：用 Shadcn/ui 重构 Todo App UI

**你的 prompt：**

```
请帮我把这个 Todo App 用 Next.js + Tailwind CSS + Shadcn/ui 重写。
- 任务列表用 Card 组件
- 添加按钮用 Button 组件
- 删除操作用 AlertDialog 确认（而不是直接删除）
- 输入框用 Input 组件
- 整体布局用 Shadcn 的风格
```

---

## 3.4 PostgreSQL 入门

### PostgreSQL 是什么？

PostgreSQL（简称 Postgres）是世界上最先进的开源关系型数据库。说人话：**它帮你把数据整整齐齐地存起来，想怎么查就怎么查**。

对比 SQLite：
- **SQLite**：数据存在一个文件里，适合小项目、移动端
- **PostgreSQL**：独立的数据库服务，支持并发访问、复杂查询、扩展丰富，是生产环境的主流选择

既然目标是做出"真正的全栈应用"，从 Postgres 开始学更接近真实世界。

### 用 Docker 一键启动 Postgres + pgAdmin

不需要去官网下载安装包，用前面学过的 Docker 一条命令搞定：

```bash
# 启动 Postgres
docker run --name my-postgres \
  -e POSTGRES_PASSWORD=123456 \
  -p 5432:5432 \
  -d postgres:16
```

如果用的是 Podman：

```bash
podman run --name my-postgres \
  -e POSTGRES_PASSWORD=123456 \
  -p 5432:5432 \
  -d postgres:16
```

**验证数据库正在运行：**

```bash
docker ps
# 或
podman ps
# 应该能看到 postgres 容器状态为 Up
```

### 更推荐：用 Docker Compose 编排

单独一条 `docker run` 还行，但如果要同时跑 Postgres + pgAdmin（数据库管理界面），还要配网络让它们通信，命令就很长了。这时候用 Docker Compose：

创建 `docker-compose.yml`：

```yaml
version: "3.9"

services:
  postgres:
    image: postgres:16
    container_name: my-postgres
    environment:
      POSTGRES_PASSWORD: 123456
      POSTGRES_DB: myapp
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4
    container_name: my-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: 123456
    ports:
      - "5050:80"
    depends_on:
      - postgres

volumes:
  pgdata:
```

```bash
# 启动所有服务
docker compose up -d
# 或 podman-compose up -d

# 停止所有服务
docker compose down
# 停止并删除数据
docker compose down -v
```

### 基本概念

| 概念 | 类比 | 说明 |
|------|------|------|
| **Database（数据库）** | 一个 Excel 文件 | 一个应用一般用一个数据库 |
| **Table（表）** | Excel 里的一张工作表 | 比如 `users` 表、`tasks` 表 |
| **Row（行）** | 工作表里的一行 | 一条具体数据，比如一个用户 |
| **Column（列）** | 工作表里的一列 | 数据的属性，比如 `email`、`name` |
| **Primary Key（主键）** | 行号 | 每行数据的唯一标识，用于精确查找 |
| **Foreign Key（外键）** | 跨表引用 | 比如 `tasks` 表中的 `user_id` 引用 `users` 表的 id |

### 不用手写 SQL

这是 vibe coding 的关键：**让 AI 帮你写 SQL**。

**你的 prompt：**

```
我用 PostgreSQL 16，数据库名 myapp。
请帮我写建表 SQL：
1. users 表：id (自增主键), email (唯一), password_hash, name, created_at
2. tasks 表：id (自增主键), title, completed (默认 false), user_id (外键关联 users), created_at

同时写 3 条查询示例：
1. 查询某个用户的所有未完成任务
2. 查询今天创建的所有任务
3. 统计每个用户的任务完成率
```

### pgAdmin4 安装与使用

pgAdmin 是 Postgres 的 Web 管理工具，前面 Docker Compose 已经启动了：

1. 浏览器打开 `http://localhost:5050`
2. 登录：`admin@example.com` / `123456`
3. 添加服务器：右键 Servers → Register → Server
   - Name：随便填，比如 `My Local PG`
   - Connection → Host：`postgres`（Docker Compose 里的 service 名）
   - Port：`5432`
   - Username：`postgres`
   - Password：`123456`
4. 连接后可以：
   - 浏览数据库和表结构
   - 直接执行 SQL 查询（Query Tool）
   - 导入导出数据
   - 查看表数据（右键表 → View/Edit Data）

有了 pgAdmin，你不需要用命令行操作数据库——图形界面更直观，方便边学边查看数据变化。

### Drizzle ORM 深入使用

**为什么用 ORM 而不是手写 SQL？**

ORM（Object Relational Mapping）让你用 TypeScript 代码操作数据库，而不是写原始 SQL：

```diff
- const result = await db.query("SELECT * FROM tasks WHERE user_id = $1", [userId])
+ const tasks = await db.select().from(tasksTable).where(eq(tasksTable.userId, userId))
```

好处：TypeScript 自动检查类型、编辑器有自动补全、项目重构时不容易漏改。

推荐 **Drizzle**——轻量、TypeScript 原生支持、生成的 SQL 很干净、对 AI 友好。

**安装与配置：**

```bash
npm install drizzle-orm postgres
npm install -D drizzle-kit
```

创建 `src/db/schema.ts`：

```ts
import { pgTable, serial, text, boolean, timestamp, integer } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  email: text("email").unique().notNull(),
  passwordHash: text("password_hash").notNull(),
  name: text("name").notNull(),
  createdAt: timestamp("created_at").defaultNow(),
});

export const tasks = pgTable("tasks", {
  id: serial("id").primaryKey(),
  title: text("title").notNull(),
  completed: boolean("completed").default(false),
  userId: integer("user_id").references(() => users.id),
  createdAt: timestamp("created_at").defaultNow(),
});
```

Schema 定义好后，生成迁移文件并应用到数据库：

```bash
# 生成迁移文件
npx drizzle-kit generate

# 应用到数据库
npx drizzle-kit migrate
```

**基础 CRUD 操作：**

```ts
import { db } from "@/db";
import { tasks } from "@/db/schema";
import { eq, and, count } from "drizzle-orm";

// Create — 创建
await db.insert(tasks).values({ title: "学习 Drizzle", userId: 1 });

// Read — 查询所有
const allTasks = await db.select().from(tasks);

// Read — 条件查询（某用户的未完成任务）
const activeTasks = await db
  .select()
  .from(tasks)
  .where(and(eq(tasks.userId, 1), eq(tasks.completed, false)));

// Update — 更新
await db.update(tasks).set({ completed: true }).where(eq(tasks.id, 1));

// Delete — 删除
await db.delete(tasks).where(eq(tasks.id, 1));
```

**在 Next.js 中集成 Drizzle：**

先在服务端组件或 API Route 中查询数据库，然后把数据传给客户端组件渲染。Next.js App Router 默认就是服务端组件，所以你可以直接在 `page.tsx` 里查数据库：

```tsx
// src/app/tasks/page.tsx
import { db } from "@/db";
import { tasks } from "@/db/schema";
import { eq } from "drizzle-orm";

export default async function TasksPage({ searchParams }) {
  const userId = 1; // 实际项目中从 Session 获取
  const taskList = await db.select().from(tasks).where(eq(tasks.userId, userId));

  return (
    <ul>
      {taskList.map((task) => (
        <li key={task.id}>
          {task.title} {task.completed ? "✅" : "⬜"}
        </li>
      ))}
    </ul>
  );
}
```

### ORM 备选：Prisma

Drizzle 的另一个流行选择是 Prisma：

- **优势**：更成熟、生态大、文档多、有可视化 Studio
- **劣势**：生成的 client 较重（node_modules 大）、需要额外的生成步骤

初学阶段两者皆可。本教程用 Drizzle，因为它更轻、AI 生成代码的出错率更低。

---

## 3.4.6 ChromeDevToolsMCP / Playwright 自动化测试

> **📖 完整专题**：本教程有专门一篇《实用 MCP 及 Skills》深入讲解 Chrome DevTools MCP 的全部工具、Playwright 的安装与使用、以及两个网页 PPT Skill。本节聚焦在全栈开发流程中如何使用它们完成测试工作。详见 `04-mcp-skills.md`。

### ChromeDevToolsMCP：让 AI 直接操控浏览器

MCP（Model Context Protocol）让 Claude Code 可以调用外部工具。ChromeDevToolsMCP 就是其中一个——让 Claude Code 可以直接操控你的 Chrome 浏览器。

**能做什么：**
- 打开你项目中的任意页面
- 截图，让 AI "看到"页面长什么样
- 点击按钮、填写表单
- 查看浏览器控制台的报错和警告
- 检查网络请求是否正常

**安装与配置：**

```bash
# 安装 ChromeDevToolsMCP 服务器
npm install -g @anthropic-ai/mcp-server-chrome-devtools

# 在 Claude Code 的 MCP 配置中添加
# ~/.claude/mcp.json 或项目 .claude/mcp.json
```

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-chrome-devtools"]
    }
  }
}
```

**使用场景：**

```
// 在 Claude Code 对话中
请打开 http://localhost:3000，截图并检查页面是否有明显的布局问题。

请打开注册页面，填写表单提交，检查控制台有没有报错。
```

**价值：** 你不需要自己截图、标注问题、描述给 AI。AI 直接能看到页面、发现问题、修复代码——形成真正的"AI 自查自修"闭环。

### Playwright：E2E 自动化测试

Playwright 是微软出品的端到端（E2E）测试框架。它能模拟真实用户在浏览器中的操作，并验证页面结果。

**安装：**

```bash
npm install -D @playwright/test
npx playwright install
```

**让 AI 帮你写测试用例：**

```
我在一个 Next.js 项目中，请用 Playwright 帮我写 3 条 E2E 测试：
1. 打开首页，验证标题包含"任务管理"
2. 添加一条新任务，验证任务出现在列表中
3. 点击任务复选框，验证任务文字变成灰色+删除线
```

AI 会生成类似这样的测试文件：

```ts
// tests/todo.spec.ts
import { test, expect } from "@playwright/test";

test("首页标题包含'任务管理'", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page.locator("h1")).toContainText("任务管理");
});

test("添加新任务", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await page.fill("input[placeholder='添加新任务']", "测试任务");
  await page.click("button:has-text('添加')");
  await expect(page.locator(".task-item")).toContainText("测试任务");
});

test("标记任务完成", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await page.fill("input[placeholder='添加新任务']", "待完成的任务");
  await page.click("button:has-text('添加')");
  await page.click(".task-item input[type='checkbox']");
  await expect(page.locator(".task-item.completed")).toBeVisible();
});
```

**运行测试：**

```bash
npx playwright test
```

Playwright 会打开浏览器，自动执行操作，输出测试报告。测试失败时还会自动截图和录屏，方便排查。

### ChromeDevToolsMCP vs Playwright：互补关系

| | ChromeDevToolsMCP | Playwright |
|------|------|------|
| **用途** | 实时调试 | 自动化测试 |
| **触发方式** | 你让 AI 去浏览器看看 | 运行 `npx playwright test` |
| **何时用** | 开发中，让 AI 帮你检查页面 | 写完功能后，写测试保证不回归 |
| **报告** | AI 直接告诉你发现了什么 | 测试报告、截图、录屏 |

**互补工作流：**
1. 开发时用 ChromeDevToolsMCP——"AI 帮我看一下这个页面布局对不对"
2. 功能完成后用 Playwright——"AI 帮我写测试，保证这个功能以后不会被人改坏"

---

## 3.5 全栈实战：任务管理平台

现在把前面学到的所有技术串起来，做一个小型任务管理平台。

### 需求概览

- 用户可以注册、登录、登出
- 登录后可以创建项目
- 每个项目内可以添加、编辑、删除任务，标记完成
- 数据全部持久化到 PostgreSQL

### 技术栈

| 层 | 技术 |
|---|------|
| 框架 | Next.js 14 (App Router) |
| 样式 | Tailwind CSS + Shadcn/ui |
| 数据库 | PostgreSQL 16 (Docker) |
| ORM | Drizzle |
| 鉴权 | Cookie + Session |

### 分模块搭建

#### Round 1：项目骨架

**你的 prompt：**

```
帮我创建一个 Next.js 14 项目，App Router，TypeScript，已安装 Tailwind CSS。
然后安装并初始化 Shadcn/ui，安装 Drizzle + postgres。

创建如下目录结构：
src/
  app/
    layout.tsx  (全局布局，含导航栏)
    page.tsx    (首页)
  db/
    schema.ts   (Drizzle schema)
  components/
    ui/         (Shadcn 组件)
```

#### Round 2：数据库 Schema + Docker

**你的 prompt：**

```
创建 docker-compose.yml：Postgres 16 + pgAdmin4。
在 src/db/schema.ts 中定义：
- users 表：id, email, password_hash, name, created_at
- projects 表：id, name, description, user_id(外键), created_at
- tasks 表：id, title, description, completed, project_id(外键), user_id(外键), created_at

然后生成迁移文件。
```

#### Round 3：Auth 模块（注册 + 登录 + 登出）

参考下一节（3.6 鉴权入门）的具体实现，用 Claude Code 分步搭建。

#### Round 4：项目管理 CRUD

**你的 prompt：**

```
帮我实现项目的增删改查（CRUD）：
1. 创建项目页面：表单（名称、描述），用 Shadcn Form + Dialog
2. 项目列表页：卡片网格布局，每个卡片显示名称、描述、任务数
3. 编辑项目：点击卡片上的编辑按钮，弹出 Dialog 修改
4. 删除项目：使用 Shadcn AlertDialog 二次确认
5. 所有 API 用 Server Actions 或 API Route 实现
```

#### Round 5：任务管理 CRUD

**你的 prompt：**

```
在每个项目详情页内实现任务管理：
1. 项目详情页路由：/projects/[id]
2. 页面内显示任务列表（Table 组件）
3. 添加任务：输入框 + 按钮，或 Dialog 表单
4. 标记完成：点击复选框切换状态
5. 编辑任务：点击编辑按钮，Dialog 表单修改
6. 删除任务：AlertDialog 确认后删除
```

#### Round 6：UI 美化

**你的 prompt：**

```
用 Tailwind + Shadcn/ui 美化整个应用：
- 首页：Hero 区域 + 特性介绍
- 仪表盘：项目统计卡片 + 最近任务列表
- 全局导航栏：logo + 项目列表 + 用户菜单（DropdownMenu）
- 响应式适配：手机端也能正常使用
```

### 每轮完成后的 Git 提交

```bash
git add .
git commit -m "Round 3: 实现用户注册登录"
# 下一轮...
git add .
git commit -m "Round 4: 实现项目管理 CRUD"
```

---

## 3.6 鉴权入门

### 三种主流鉴权方式

| 方式 | 简单解释 | 适用场景 |
|------|---------|---------|
| **Session + Cookie** | 登录后服务器记住你，浏览器自动带上凭证 | 传统 Web 应用（本教程使用） |
| **JWT** | 把用户信息加密成一张"电子票"，每次请求带上 | 前后端分离、移动 App、微服务 |
| **OAuth** | "用 GitHub 账号登录"——第三方替你认证 | 社交登录、企业 SSO |

作为入门，我们用 **Session + Cookie**——最简单也最经典，你登录购物网站时背后大概率就是这一套。

### Cookie + Session 实现登录

**直觉理解：**

```
用户登录 → 邮箱+密码正确 → 服务器创建一个 Session（内存里记下这个用户是谁）
→ 服务器返回 Set-Cookie: session_id=xxxxx
→ 浏览器自动保存这个 Cookie
→ 之后每次请求，浏览器自动带上 Cookie
→ 服务器读 Cookie 里的 session_id → 知道是哪个用户
```

**用 Claude Code 生成三件套：**

```
我在 Next.js 14 项目中需要实现 Session + Cookie 登录。
请帮我生成三部分代码：

1. 注册 API Route（src/app/api/auth/register/route.ts）：
   - 接收 email, password, name
   - bcrypt 加密密码
   - 存入 users 表
   - 创建 Session，返回 Set-Cookie

2. 登录 API Route（src/app/api/auth/login/route.ts）：
   - 接收 email, password
   - 查询 users 表验证密码
   - 创建 Session，返回 Set-Cookie

3. 注册/登录页面（src/app/login/page.tsx + src/app/register/page.tsx）：
   - 用 Shadcn Form 组件
   - 提交表单调用 API Route
   - 成功后跳转到首页

技术选型：
- 密码加密：bcryptjs
- Session：使用加密的 Cookie 存储 session 数据（推荐用 iron-session 或 jose）
```

### 保护路由

未登录的用户应该被重定向到登录页：

```ts
// src/middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const session = request.cookies.get("session");

  // 未登录，重定向到登录页
  if (!session && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"], // 只保护 /dashboard 下的路由
};
```

### 登出

```
帮我实现登出功能：
1. API Route /api/auth/logout：清除 Session Cookie
2. 导航栏添加登出按钮，点击后调用登出 API，跳转到首页
```

---

## 3.7 部署与运维基础

### 部署到 Vercel

Vercel 是 Next.js 最天然的部署平台（Next.js 就是 Vercel 开发的），零配置一键部署。

**部署步骤：**

1. 把你的项目推送到 GitHub
2. 打开 https://vercel.com ，用 GitHub 账号注册/登录
3. 点击 "New Project" → 导入你的 GitHub 仓库
4. **框架会自动检测为 Next.js**——不需要任何配置
5. 点击 "Deploy"

几分钟后 Vercel 会给你一个 `https://你的项目名.vercel.app` 的域名，自动 HTTPS。

之后每次 `git push`，Vercel 会自动重新部署——这就是 CI/CD 的最简形式。

### 环境变量管理

**本地开发：** `.env.local` 文件

```bash
# .env.local（不要提交到 Git！加入 .gitignore）
DATABASE_URL=postgres://postgres:123456@localhost:5432/myapp
SESSION_SECRET=你的随机密钥
```

**生产环境：** 在 Vercel 控制台 → Settings → Environment Variables 中添加相同的变量。

`.env.local` 只用于本地，生产环境的环境变量在 Vercel 控制台配置，这样敏感信息不会暴露在代码仓库中。

### Postgres 用什么云服务？

你本地的 Postgres 是 Docker 跑的，但部署到 Vercel 后需要云上的 Postgres：

| 服务 | 特点 | 免费额度 |
|------|------|---------|
| **Supabase** | PostgreSQL + 自带 API + Auth + Storage，一站式 | 500MB 数据库，足够学习和小项目 |
| **Neon** | Serverless Postgres，按需休眠，冷启动快 | 0.5GB 存储 + 每月 10 万次查询 |
| **Railway** | 简洁易用，Docker 部署友好 | $5/月 免费额度 |

**推荐初学者用 Supabase：** 免费额度大、有图形化管理界面、一键创建项目、自动给数据库 URL。

```bash
# 拿到数据库 URL 后，设置环境变量
# .env.local（本地）
DATABASE_URL=postgres://xxx:xxx@db.xxx.supabase.co:5432/postgres

# Vercel 控制台也设置同样的 DATABASE_URL
```

### 域名绑定

1. 购买域名（阿里云、腾讯云、Name.com 等）
2. 在 Vercel 项目 → Settings → Domains → 添加你的域名
3. 按 Vercel 提示在域名服务商处添加 DNS 记录
4. 等待 DNS 生效（通常几分钟到几小时），自动颁发 HTTPS 证书

完成后，你的全栈应用就有了自己的专属域名 + HTTPS。

---

## 3.8 AI 协作进阶技巧

### CLAUDE.md 文件

CLAUDE.md 是放在项目根目录的一份文件，Claude Code 每次启动时会自动读取。它告诉 AI 你的项目约定。

**基本结构：**

```markdown
# CLAUDE.md

## 技术栈
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS + Shadcn/ui
- PostgreSQL + Drizzle ORM

## 代码规范
- 所有组件放在 src/components/
- 数据库操作放在 src/db/
- API Route 放在 src/app/api/
- 使用 Server Actions 处理表单提交
- 用 Prettier 格式化，2 空格缩进

## 常用命令
- 开发：npm run dev
- 数据库迁移：npx drizzle-kit generate && npx drizzle-kit migrate
- 测试：npx playwright test

## 注意事项
- 不要删除 src/db/schema.ts
- 修改 schema 后要先 generate 再 migrate
```

有了 CLAUDE.md，你不需要每次对话都重复"这个项目是 Next.js + Drizzle + Tailwind..."。

### 多轮迭代技巧

长对话中 AI 容易"跑偏"——说着说着忘了最初的目标。几个技巧：

1. **定期让 AI 总结进度：**
   ```
   请总结一下目前完成了什么、还有什么没做。
   ```

2. **在新一轮对话开头重申上下文：**
   ```
   我们在做一个任务管理平台。上一轮完成了用户注册登录，
   现在需要实现项目管理功能。技术栈：Next.js 14 + Drizzle + Shadcn/ui。
   ```

3. **使用 `/compact` 命令：** 当对话太长时，Claude Code 的 `/compact` 会压缩历史记录，保留关键信息、丢掉冗余——这样 AI 能保持"清醒"。

### 大需求拆解策略

一个经验法则：

- **单一功能**（加个按钮、改个样式）→ 一句话 prompt
- **功能模块**（用户注册、任务管理）→ 写一小段 prompt + 验收条件
- **完整子系统**（用户系统、后台管理）→ 写 OpenSpec
- **全新项目**（从零到完整应用）→ 拆成多个 OpenSpec，一个一个来

什么时候让 AI 一次做多件事？当这些事彼此**高度独立**时可以并行（比如"同时生成 User Table 的 Schema 和 Project Table 的 Schema"）。其他情况，**一次一件事、跑通再做下一个**。

### 代码审查：让 AI review 自己的代码

这是 vibe coding 的进阶用法：让 AI 审查自己（或其他模型）生成的代码。

```
请 review src/app/api/auth/login/route.ts 的代码，关注：
1. 安全漏洞（SQL 注入、密码明文等）
2. 性能问题（N+1 查询等）
3. 错误处理是否完善
4. 代码结构是否清晰

如果有问题，请给出修复建议。
```

你还可以把 Claude Code 的代码丢给 Codex review（或反过来），不同模型的视角会发现不同的问题。

### 测试让 AI 写

```
请为 src/app/api/tasks/route.ts 写单元测试：
- 测试创建任务
- 测试查询任务列表
- 测试删除任务
- 测试未登录用户被拒

用 vitest 框架，数据库用 mock。
```

以及 E2E 测试（参考 3.4.6 的 Playwright 部分）。

关键是：**写测试不是负担，因为你只需要描述要测什么，AI 来写测试代码**。

---

深入篇到此结束。回顾一下你学到了什么：

- OpenSpec 让你能精确描述复杂需求
- Next.js + Tailwind + Shadcn/ui = 现代全栈前端方案
- PostgreSQL + Drizzle = 可靠的数据持久化
- Docker 让你一条命令启动/销毁完整开发环境
- ChromeDevToolsMCP + Playwright = 调试和测试让 AI 参与
- Session + Cookie = 用户登录的最简实现
- Vercel + Supabase = 免费部署全栈应用
- CLAUDE.md + 拆解策略 + review = AI 协作效率翻倍

配合附录的速查表，你现在可以独立用 AI 做出有用户系统、有数据库、能部署上线、能分享给朋友用的完整全栈项目了。

下一篇《实用 MCP 及 Skills》将带你深入浏览器自动化测试和 AI 设计交付——用 MCP 操控 Chrome、用 Playwright 写 E2E、用 Skill 生成网页 PPT。
