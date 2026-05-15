# 第四篇：实用 MCP 及 Skills

> 扩展 Claude Code 的能力边界——用 MCP 控制浏览器、用 Playwright 跑 E2E 测试、用 Skill 一键生成设计级网页 PPT。

---

## 4.1 Chrome DevTools MCP

### 它解决了什么问题？

传统的 UI 测试需要手写代码定位元素、等待加载、断言结果。有了 Chrome DevTools MCP，你只需要对 AI 说：

> "打开首页，检查登录按钮是否存在，截图给我。"

Claude Code 会直接操控你的 Chrome 浏览器完成操作。**把"写测试代码"变成"描述测试步骤"**。

### MCP 是什么？

MCP（Model Context Protocol）是一种标准化协议，让 Claude Code 可以调用外部工具。Chrome DevTools MCP 就是其中一个 MCP Server——让 Claude Code 可以直接操控 Chrome 浏览器：

- 打开网页、前进后退、刷新
- 截图、获取页面文本快照
- 点击按钮、填写表单、拖拽元素
- 监控网络请求，查看请求/响应详情
- 读取浏览器控制台输出
- 录制性能 Trace，分析 Core Web Vitals
- 运行 Lighthouse 审计（可访问性、SEO、最佳实践）
- 在页面中执行任意 JavaScript

### 安装与配置

```bash
# 安装 Chrome DevTools MCP Server
npx @anthropic-ai/mcp-server-chrome-devtools
```

**前置条件：**
1. Chrome 浏览器已安装
2. 在 Claude Code 的 MCP 配置中注册该 Server

**配置示例（~/.claude/claude.json 或项目 .claude/mcp.json）：**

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

配置完成后重启 Claude Code，导航到目标页面即可开始使用。

### 核心工具一览

Chrome DevTools MCP 提供了 20+ 个工具，覆盖页面导航、元素交互、网络监控、控制台调试、性能分析、无障碍审计的全流程：

| 类别 | 工具 | 用途 |
|------|------|------|
| **导航** | `navigate_page` | 打开 URL / 前进 / 后退 / 刷新页面 |
| **页面管理** | `list_pages` / `select_page` / `new_page` / `close_page` | 管理多个浏览器标签页 |
| **截图** | `take_screenshot` | 截取页面或指定元素（支持 PNG / JPEG / WebP） |
| **快照** | `take_snapshot` | 获取页面的无障碍树文本快照（含元素 uid，供后续交互使用） |
| **交互** | `click` / `fill` / `fill_form` / `hover` / `drag` / `press_key` / `type_text` | 模拟用户操作：点击、输入、拖拽、按键 |
| **网络** | `list_network_requests` / `get_network_request` | 查看所有网络请求及请求/响应详情 |
| **控制台** | `list_console_messages` / `get_console_message` | 读取 console.log / error / warn 等输出 |
| **性能** | `performance_start_trace` / `performance_stop_trace` / `performance_analyze_insight` | 录制性能 Trace，分析 LCP / INP / CLS 等 Core Web Vitals |
| **审计** | `lighthouse_audit` | 运行 Lighthouse 审计（可访问性、SEO、最佳实践） |
| **脚本** | `evaluate_script` | 在页面中执行任意 JavaScript 并获取返回值 |
| **模拟** | `emulate` | 模拟不同网络、CPU、地理位置、设备视口 |

### 典型使用场景

- **UI 功能验证**：登录流程是否正确、表单提交是否正常
- **视觉回归**：截图对比，检查 UI 是否被意外改坏
- **性能诊断**：页面为什么加载慢、哪个资源拖慢了速度
- **API 调试**：确认请求是否发出、参数是否正确、返回了什么
- **无障碍检查**：Lighthouse 评分、页面结构是否合理

### 使用技巧

1. 先 `take_snapshot` 获取页面结构 → 得到每个元素的 uid
2. 根据 uid 进行 `click` / `fill` / `hover` 操作
3. 再用 `take_screenshot` 确认操作结果
4. 网络有问题的页面，用 `emulate` 模拟慢网速（如 Slow 3G）测试加载表现

**在 Claude Code 对话中的使用示例：**

```
请打开 http://localhost:3000，截图并检查页面是否有明显的布局问题。

请打开注册页面，填写表单提交，检查控制台有没有报错。

请用 Lighthouse 审计首页，告诉我可访问性得分和 SEO 得分。
```

---

## 4.2 Playwright E2E 测试

### Playwright 是什么？

Playwright 是微软出品的端到端（E2E）测试框架，支持 **Chromium / Firefox / WebKit** 三大浏览器引擎。它能模拟真实用户在浏览器中的全部操作，并验证页面结果。

### Chrome MCP vs Playwright：互补关系

| | Chrome DevTools MCP | Playwright |
|------|------|------|
| **用途** | 实时探索式交互 | 可重复的自动化测试 |
| **触发方式** | 你在对话中让 AI 去操作浏览器 | 运行 `npx playwright test` |
| **何时用** | 开发中，让 AI 帮你检查页面 | 上线前编写回归测试，CI/CD 自动运行 |
| **持久性** | 一次性交互 | 脚本写好后跑 100 次不衰减 |

**互补工作流：**
1. 开发时用 Chrome MCP —— "AI 帮我看一下这个页面布局对不对"
2. 功能完成后用 Playwright —— "AI 帮我写测试，保证这个功能以后不会被人改坏"

### 安装

```bash
# 安装 Playwright MCP Server
npm install -g @playwright/mcp

# 在 Claude Code MCP 配置中注册（同 Chrome MCP 配置方式）
```

### 核心能力

- **跨浏览器**：同一套脚本跑 Chromium + Firefox + WebKit，不需要改一行代码
- **自动等待**：自动等待元素可交互，无需手写 `sleep()` 或 `waitFor()`——这是 Playwright 最强大的特性之一
- **Trace Viewer**：录制完整执行过程，可以回放每一帧的截图、每一个网络请求、每一步操作日志
- **Codegen（代码生成）**：手动操作浏览器 → Playwright 自动生成对应的测试代码——你甚至不需要写第一版测试
- **并行测试**：多个测试文件独立并发执行，显著加快测试速度
- **截图与录屏**：测试失败时自动截图 + 录屏，方便排查

### Vibe Coding 中的运用流程

```
1. 用 Playwright Codegen 录制你的手动操作
   → 让 AI 帮你优化和扩展测试用例
2. 加入项目 CI/CD 流程
   → 每次 git push 自动跑 E2E 测试
3. 测试失败 → 自动截图
   → 把截图和报错贴给 Claude Code 分析修复
```

### 让 AI 帮你写测试

**你的 prompt：**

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

---

## 4.3 网页 PPT Skill ① · 歸藏（guizang-ppt-skill）

### 项目概述

设计师**歸藏（op7418）**将自己十年设计经验压缩进一个 Claude Code Skill。灵感来自《Monocle》《卫报》《NYT》等杂志排版美学——用一句话就能生成杂志风格的横向翻页 HTML 幻灯片。

- **GitHub**：`op7418/guizang-ppt-skill`
- **Stars**：⭐ 740+
- **许可**：MIT 开源

### 安装

```bash
# 推荐：一键安装
npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill

# 或直接克隆
git clone https://github.com/op7418/guizang-ppt-skill.git ~/.claude/skills/guizang-ppt-skill
```

触发关键词："帮我做一份杂志风 PPT"、"生成一个 horizontal swipe deck" 等。

### 核心特性

#### 10 种页面布局

| 布局 | 适用场景 |
|------|---------|
| 开场封面 | 标题 + 副标题 + 日期/作者 |
| 章节幕封 | 大章节切换的过渡页 |
| 数据大字报 | 核心数据突出展示 |
| 左文右图 | 文字说明 + 配图 |
| 图片网格 | 多图展示（项目截图、人物照片等） |
| Pipeline 流程图 | 步骤/流程/时间线展示 |
| 悬念问题 | 引发思考的提问页 |
| 大引用 | 引用/金句展示 |
| Before/After 对比 | 前后效果对比 |
| 图文混排 | 灵活的图文排版 |

#### 5 套主题预设

| 主题 | 风格 |
|------|------|
| 墨水经典 | 黑白为主，书法感 |
| 靛蓝瓷 | 蓝白调，清冷高级 |
| 森林墨 | 绿色系，自然沉静 |
| 牛皮纸 | 暖黄底，复古质感 |
| 沙丘 | 大地色，温暖柔和 |

**只能五选一，不开放自定义 hex 值。** 这是设计师的克制——确保每一套主题都经过精细打磨，不会出现配色翻车。

#### 其他亮点

- **WebGL 流体/色散背景**：Hero 封面页有动态流体动画，视觉效果出众
- **单文件 HTML 输出**：生成的 PPT 是一个独立的 HTML 文件，双击浏览器即可打开
- **多种翻页方式**：键盘 ← →、滚轮、触屏滑动、底部圆点导航
- **ESC 缩略图索引**：按 ESC 键呼出全局缩略图，快速跳转
- **字体三级分工**：衬线（观点）→ 非衬线（信息）→ 等宽（元数据）

### 适合 / 不适合场景

| ✅ 适合 | ❌ 不适合 |
|---------|----------|
| 线下分享 / 私享会 | 大量表格数据汇报 |
| AI 产品发布 | 培训课件 |
| Demo Day 演示 | 需要多人协作编辑 |
| 带个人风格的演讲 | 甲方要求 .pptx 格式 |

---

## 4.4 网页 PPT Skill ② · 桦树设计（huashu-design）

### 项目概述

**Huashu Design（桦树设计）**由独立开发者花叔（Alchain Hust）创建。定位是——"打字。回车。一份能交付的设计。"发布不到三周即获 12,500+ stars，成为 Claude Code 生态中最火爆的设计 Skill。

不止于 PPT——覆盖原型、动画、信息图、设计评审五大交付物。让 AI 直接生成能交付的设计稿，无需打开 Figma、Keynote 等图形工具。

- **GitHub**：`alchaincyf/huashu-design`
- **Stars**：⭐ 12,500+
- **许可**：个人免费 / 商业需授权
- **跨 Agent 通用**：Claude Code / Cursor / Codex / OpenClaw / Hermes

### 安装

```bash
npx skills add alchaincyf/huashu-design
```

### 六大核心能力

| 能力 | 交付物 | 典型耗时 |
|------|--------|----------|
| **交互原型** | 单文件 HTML，真实 iPhone 边框，可点击操作 | 10-15 min |
| **演讲幻灯片** | HTML deck + **可编辑 PPTX**（真文本框，非图片） | 15-25 min |
| **时间轴动画** | MP4 (25/60fps) + GIF + BGM 配乐 | 8-12 min |
| **设计变体** | 3+ 并排对比，可实时调参切换风格 | 10 min |
| **信息图/可视化** | 印刷级排版，可导 PDF / PNG / SVG | 10 min |
| **5 维设计评审** | 雷达图 + Keep / Fix / Quick Wins 建议 | 3 min |

### 技术亮点

**HTML Slides → 可编辑 PPTX（核心杀手功能）**

通过自研 `html2pptx.js` 读取 DOM 的 `computedStyle`，逐元素翻译成 PowerPoint 对象。导出的 PPTX 中的文字是**真正的文本框**——你可以在 PowerPoint 中直接编辑文字、调整字号、修改颜色，而不是一张不可编辑的截图。

**Stage + Sprite 时间轴动画引擎**

支持 60fps 插帧导出 MP4 + BGM 合成。可以生成产品演示动画、功能展示 GIF、带背景音乐的宣传短片。

**品牌资产协议**

自动从品牌来源（官网、Logo）抓取色票与视觉规范，确保生成的设计与企业品牌保持一致。即使没有品牌资产，也内置了 20 种设计哲学作为兜底：Swiss Design、Brutalism、Material Design、Bauhaus 等。

### 与歸藏 PPT Skill 的对比

| | 歸藏 PPT Skill | 桦树设计 (Huashu) |
|------|------|------|
| **定位** | 杂志风横滑 HTML 页面 | 全能设计交付工具 |
| **布局数** | 10 种 | 覆盖原型/PPT/动画/信息图/评审 |
| **主题** | 5 套固定预设（设计师精选） | 自动提取品牌色 + 20 种设计哲学 |
| **PPTX 导出** | ❌（HTML 单文件） | ✅（真文本框，可编辑） |
| **动画/视频** | WebGL 流体背景 | MP4 + GIF + BGM 动画引擎 |
| **适合场景** | 追求视觉风格一致性的演讲 | 需要多样化交付物的项目 |
| **上手难度** | 低（一句话生成） | 中（功能更多，选项更多） |

### 选择建议

- 如果你要做一场**有个人风格的演讲或分享**，用歸藏 PPT Skill——10 种布局 + 5 套主题简洁够用，设计师品味有保证
- 如果你需要**给客户/甲方交付设计稿**，用桦树设计——PPTX 可编辑导出、原型可点击演示、动画可生成 MP4
- **两个都装也不冲突**，不同场景用不同 Skill

---

MCP & Skills 篇到此结束。回顾一下你学到了什么：

- Chrome DevTools MCP 让 AI 直接操控浏览器——截图、点击、填表、查网络、看性能
- Playwright 让你拥有可重复运行的自动化测试——写一次、跑百次、CI/CD 自动跑
- 歸藏 PPT Skill 让你一句话生成杂志风格 HTML 幻灯片——10 布局 + 5 主题 + WebGL 背景
- 桦树设计让你直接交付设计稿——原型、PPTX、MP4、信息图、设计评审五合一

配合前面环境安装、上手实战、深入进阶三篇的内容，你现在拥有了一套完整的 Vibe Coding 工具箱——从环境搭建到应用开发，从自动化测试到设计交付。
