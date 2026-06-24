# 《Token 经济学与人机管理学》项目交接文件

生成时间：2026-06-13  
项目目录：`/Users/keyanzi/Documents/Codex/2026-06-13/cloud-code-codex-ai-token-ai`

## 1. 项目一句话

这是一本持续更新的“活书”项目，暂名《Token 经济学与人机管理学》。核心判断是：Token 是 AI 时代的智能燃料，未来公司的核心竞争力不是“有没有 AI 工具”，而是能否把 Token、上下文、人类判断和 AI 执行组织成可管理、可审查、可复用的生产系统。

## 2. 目标读者

优先读者：

1. 企业管理者
2. 产品经理
3. 初中级创业者
4. 重度使用 AI 工具的泛人群

读者读完后应形成一套闭环世界观：

1. 我要用 AI 做什么？
2. 我要怎么用 AI？
3. 如何利用 AI 管理项目？
4. 怎样计算 Token 成本？
5. 如何实现更好的人机协作？

## 3. 已完成内容

### 网页 MVP

当前本地站点运行地址：

`http://localhost:4173/`

已完成页面：

1. `index.html`：公开首页 v0.3，包含首屏、阅读路径、文章入口、核心模型、作者介绍和订阅入口。
2. `articles/index.html`：五篇核心文章列表。
3. `cases.html`：案例页面。
4. `templates.html`：模板中心。
5. `changelog.html`：版本记录。
6. `visuals.html`：五张核心可视化图表。
7. `assets/site.css`：多页面共享样式。
8. `index-v02-legacy.html`：旧版首页备份。

### 五篇核心文章进度

| 编号 | 文章 | 状态 | 文件 |
| --- | --- | --- | --- |
| 01 | Token 是 AI 时代的智能燃料 | 初稿 + 发布版 v0.2 | `drafts/article-01-token-is-intelligent-fuel.md` / `articles/token-is-intelligent-fuel-v02.html` |
| 02 | 为什么 AI 不会让创业变得无限简单 | 初稿 + 发布版 v0.2 | `drafts/article-02-ai-does-not-make-startups-easy.md` / `articles/ai-does-not-make-startups-easy-v02.html` |
| 03 | 上下文断裂 | 初稿 + 发布版 v0.2 | `drafts/article-03-context-breakdown.md` / `articles/context-breakdown-v02.html` |
| 04 | 从使用 AI 工具，到建设 AI 生产系统 | 初稿 + 发布版 v0.2 | `drafts/article-04-from-tools-to-production-system.md` / `articles/from-tools-to-production-system-v02.html` |
| 05 | 人机团队 | 初稿 + 发布版 v0.2 | `drafts/article-05-human-ai-team.md` / `articles/human-ai-team-v02.html` |

### 调研与模板

已生成研究文件：

1. `research/book-blueprint.md`：全书蓝图。
2. `research/chapter-summaries.md`：章节摘要。
3. `research/reference-books.md`：参考书库。
4. `research/ai-tools.md`：AI 工具库。
5. `research/public-case-library-v0.1.md`：公开案例库。
6. `research/structured-public-cases-v0.1.md`：结构化案例卡。
7. `research/context-management-template.md`：上下文管理模板。
8. `research/multi-ai-collaboration-template.md`：多 AI 协作模板。
9. `research/ai-production-system-template.md`：AI 生产系统模板。
10. `research/human-ai-team-template.md`：人机团队模板。

已生成备忘录：

1. `research/memo-article-publishing-upgrade.md`
2. `research/memo-case-collection-plan.md`
3. `research/memo-context-article-v02-upgrade.md`
4. `research/memo-production-system-article-v02-upgrade.md`
5. `research/memo-ai-startup-illusion.md`
6. `research/memo-ai-production-maturity.md`
7. `research/memo-ai-workflow-governance.md`
8. `research/memo-human-ai-team-roles.md`
9. `research/memo-human-ai-team-metrics.md`
10. `research/memo-multi-ai-collaboration.md`

## 4. 已收集案例

当前结构化公开案例库已包含海外和国内案例，整体比例接近平衡。

海外案例：

1. Morgan Stanley × OpenAI：金融顾问助手、内部知识库、eval、人类审查。
2. Klarna AI 客服：客服自动化、人工兜底、自动化边界。
3. Moderna ChatGPT Enterprise：公司级采用、内部 mChat、GPT 扩散。
4. Khan Academy Khanmigo：教育场景、人类监督、安全边界。
5. Box 使用 Cursor：企业工程团队 AI 编程、规则、测试、安全控制。
6. Cursor 论坛幻觉案例：上下文混乱、Token 浪费、开发返工。

国内案例：

1. Fatbobman Claude Code 一月复盘：独立开发者真实使用、主动介入、沟通成本。
2. 人人都是产品经理 AI 工作流：产品经理在 PRD、竞品、会议纪要等场景使用 AI。
3. 京东云产品经理 ChatGPT 方法：背景、约束、追问、上下文管理。
4. 华为盘古 × 浦发银行 / 国家电网：行业模型进入生产流程。
5. 广东农信 OCR：模型自动化 + 人工校验 + 质量指标。
6. 豆包大模型行业实践精选：国内行业场景入口，后续需要拆成具体案例。

注意：不少案例来自厂商官方材料，适合引用机制和公开指标，但不能夸大成第三方审计结论。个人案例适合呈现痛点，不适合外推为普遍规律。

## 5. 当前项目卡点

### 卡点一：立场和语气还需要定

现在的内容偏“理论 + 方法论 + 案例观察”，整体稳健。但书最终要不要更锋利，需要作者判断。

待确认：

1. 对“AI 无限自动化”的批判要写得多尖锐？
2. 对“人人都能创业”的幻觉，要不要直接点名反驳？
3. 对企业 AI 转型失败，要不要用更强表达，比如“买账号不是转型”？

### 卡点二：真实一手案例不足

目前案例主要来自公开资料、厂商案例、论坛和文章。用户自己的真实实践还没有系统进入书里。

待确认：

1. 作者自己的 ChatGPT / Codex / Cloud Code / 多 AI 协作经历哪些可以公开？
2. 是否允许匿名写成“一个创业者 / 一个产品经理 / 一个项目团队”的案例？
3. 是否需要未来做 5-10 个访谈？

### 卡点三：公开发布细节需要选择

目前网页活书优先，首页已补作者介绍、更新机制、读者路径和联系入口占位。电子书后置整理。

待确认：

1. 正式域名计划使用 `yanni1006.xyz`。
2. 联系方式当前使用邮箱 `keyzii@163.com`，后续可加公众号、个人微信或表单。
3. 作者署名已确定为“柯燕子”。

### 卡点四：可视化首版已补，后续要继续工具化

已有表格和结构，也已新增 `visuals.html`，包含五张核心图。下一步如果继续增强可视化，应把成熟度自测做成交互表单，并把图表嵌回对应文章。

已补：

1. Token 生产流图。
2. 上下文断裂路径图。
3. AI 生产系统闭环图。
4. 人机团队角色矩阵。
5. AI 成熟度自测结果卡。

### 卡点五：网页公开预览结构已完成，下一步要补真实发布信息或进入电子书

目前五篇核心文章中：

1. 第 01 篇已发布版 v0.2。
2. 第 02 篇已发布版 v0.2。
3. 第 03 篇已发布版 v0.2。
4. 第 04 篇已发布版 v0.2。
5. 第 05 篇已发布版 v0.2。

当前已部署到 GitHub Pages，公开链接为 `https://keyzii2024-sys.github.io/token-ai-human-management/`；首页已重设计为 v0.3。后续可再绑定 `yanni1006.xyz`。电子书在网页完成后整理。

## 6. 需要用户确认的最短清单

新窗口开始后，建议先问用户这 5 个问题，或者让用户直接选择默认方案。

1. 书的语气：稳健客观，还是更锋利、更有个人判断？
2. 发布优先级：网页活书优先，还是电子书书稿优先？
3. 真实案例边界：作者个人经历是否可以匿名写入？
4. 商业化方向：只写书，还是未来延展成课程、咨询、企业 AI 改造工具包？
5. 下一步优先级：继续打磨网页子页面，还是开始整理电子书书稿？

默认建议：

1. 语气：稳健为主，关键判断处锋利。
2. 发布：网页活书优先，电子书后置整理。
3. 案例：作者经历先匿名写入，后续再决定是否公开身份。
4. 商业化：先不硬卖，但保留工具包和咨询入口的结构。
5. 下一步：先检查并打磨文章页 / 图表页 / 案例页的公开视觉一致性，电子书后置整理。

## 7. 下一步执行计划

### 方案 A：补真实发布信息

优先级最高。

1. 首页邮箱已替换为 `keyzii@163.com`。
2. 作者署名已确定为“柯燕子”。
3. 用户已确认需要域名，具体域名计划使用 `yanni1006.xyz`。
4. 确定是否加公众号、表单、个人微信或企业联系入口。
5. 做最终移动端视觉检查。

### 方案 B：整理电子书书稿

适合网页公开发布完成后进入微信读书或电子书形态。

1. 把五篇核心文章合并成书稿骨架。
2. 去除网页按钮和重复段落。
3. 增加前言、作者介绍和章节导读。
4. 标注需要后续补图和补案例的位置。
5. 输出 Markdown 或 DOCX 初版。

### 方案 C：继续增强可视化

适合用户想先把网页工具化。

1. 把 AI 成熟度自测结果卡做成交互表单。
2. 给五张图增加可复制说明文案。
3. 把图表嵌回对应五篇文章。
4. 做移动端和桌面端视觉检查。

## 8. 新窗口启动提示词

可以在新窗口直接复制下面这段：

```text
继续《Token 经济学与人机管理学》项目。请先读取项目根目录的 HANDOFF.md，并基于其中状态继续执行。五篇核心文章已完成发布版 v0.2，首批可视化图表页已完成；首页邮箱已替换为 keyzii@163.com，作者署名已确定为柯燕子。项目已部署到 GitHub Pages，公开链接为 `https://keyzii2024-sys.github.io/token-ai-human-management/`；首页已重设计为 v0.3，旧版备份在 `index-v02-legacy.html`。后续可再绑定 yanni1006.xyz。用户要求先继续做网页公开发布，做完网页再整理电子书书稿。默认下一步：打磨文章页、图表页、案例页和模板页的公开视觉一致性。
```

## 9. 给下一位 Codex 的注意事项

1. 这是 projectless workspace，不是 git 仓库。
2. 文件都在 `/Users/keyanzi/Documents/Codex/2026-06-13/cloud-code-codex-ai-token-ai`。
3. 用户偏好“先有后优”，不要卡在完美主义。
4. 用户允许开子代理，但要把任务拆清楚。
5. 涉及最新工具、案例、价格、公司信息时必须联网核验。
6. 编辑文件用 `apply_patch`。
7. 本地浏览器地址是 `http://localhost:4173/`，之前已有静态服务。
8. 页面风格目前由 `assets/site.css` 控制，保持简洁、可读、表格化。
9. 文章发布版命名沿用 `articles/<slug>-v02.html`。
10. 每次新增发布版后，更新文章旧入口页、`articles/index.html` 和 `changelog.html`。
