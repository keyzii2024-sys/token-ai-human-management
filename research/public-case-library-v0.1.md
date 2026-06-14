# 公开案例库 v0.1

说明：本库只收录可追溯公开来源。企业厂商案例可能带有营销倾向，默认需要二次核验；个人自述案例用于痛点和流程观察，不直接推断普遍结论。

## 海外案例 6 个

| 编号 | 案例 | 类型 | 观察重点 | 可信度 | 可映射文章 / 章节 | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| INT-001 | Morgan Stanley 与 OpenAI 构建金融顾问 AI 助手 | 企业 / 金融 / 知识管理 | 通过评估框架保证 AI 在金融顾问场景中可靠、一致、高标准输出，适合讨论高风险行业的审查和治理 | A- | 生产系统、人机团队、第 19 章 | https://openai.com/index/morgan-stanley/ |
| INT-002 | Klarna AI 客服助手 | 企业 / 客服 / 自动化 | AI 客服承担大量对话，适合讨论效率、客户体验、人工兜底和“自动化不是无人化” | B+ | 人机团队、创业幻觉、生产系统 | https://openai.com/index/klarna/ |
| INT-003 | Moderna 部署 ChatGPT Enterprise | 企业 / 医疗科技 / 组织采用 | 跨职能部署 ChatGPT Enterprise，适合讨论公司级 AI 采用、GPT 资产和组织学习 | A- | 生产系统、第 19 章、第 20 章 | https://openai.com/index/moderna/ |
| INT-004 | Khan Academy 的 Khanmigo 试点 | 教育 / 人机协作 / 风险审查 | 用 AI 做学习助手，同时强调试点、监督、错误标记，适合讨论高风险场景的人类审查 | A- | 人机团队、质量审查、风险治理 | https://openai.com/index/khan-academy/ |
| INT-005 | Box 使用 Cursor 做企业级编码协作 | 企业 / AI 编程 / 工程效率 | 大规模工程团队使用 Cursor，强调安全、治理、迁移效率和路线图吞吐 | B+ | AI 编程工具、生产系统、Token 成本 | https://cursor.com/blog/box |
| INT-006 | Cursor 论坛中的 AI 幻觉与规则失效案例 | 个人 / 开发者 / 失败案例 | 开发者记录 AI 违反项目规则、虚构框架版本、跳过错误处理，适合讨论上下文和审查 | B | 上下文断裂、多 AI 协作、质量审查 | https://forum.cursor.com/t/ai-hallucinations-are-not-harmless-when-ai-gaslights-you-a-case-study/130182 |

## 国内案例 6 个

| 编号 | 案例 | 类型 | 观察重点 | 可信度 | 可映射文章 / 章节 | 来源 |
| --- | --- | --- | --- | --- | --- | --- |
| CN-001 | 独立开发者一个月使用 Claude Code 的复盘 | 个人 / AI 编程 / 自述 | 作者认为 AI 提升安全感和效率，但需要持续监督、主动干预，约 40% 时间用于与 AI 交流 | B+ | 人机团队、上下文断裂、AI 编程工具 | https://fatbobman.com/zh/posts/dancing-with-ai-my-month-with-claude-code/ |
| CN-002 | 产品经理日常 AI 工具工作流 | 个人 / 产品经理 / 知识工作 | AI 渗透需求文档、竞品分析、用户调研、会议纪要，适合讨论个人工具使用到工作流 | B | 人机团队、生产系统、工具场景 | https://www.woshipm.com/share/6226920.html |
| CN-003 | 产品经理如何用 ChatGPT 提升工作效率 | 个人 / 产品管理 / 提示词方法 | 强调背景、约束、目标和追问，尤其提醒追问时不能省略上文背景 | B | 上下文断裂、反馈管理、工具使用 | https://developer.jdcloud.com/article/2911 |
| CN-004 | 华为盘古大模型：浦发银行“物的银行”和国家电网巡检 | 企业 / 金融与电力 / 行业模型 | 浦发银行物流场景提升性能、缩短开发；国家电网巡检用行业预训练模型覆盖缺陷检测 | B+ | 生产系统、行业 AI、成熟度模型 | https://www.huawei.com/cn/huaweitech/publication/90/huawei-cloud-pangu-model-releases-ai-productivity |
| CN-005 | 华为盘古金融 OCR：广东省农信联社 | 企业 / 金融 OCR / 高风险场景 | 金融 OCR 字段识别精度从 83.9% 提升到 91.0%，适合讨论质量、审查和金融场景治理 | B+ | Token 成本、质量审查、生产系统 | https://e.huawei.com/cn/topic/finance/finance-foundation-model |
| CN-006 | 豆包大模型行业实践精选 | 企业 / 行业案例集 / 平台生态 | 覆盖字节内部、智能终端、汽车、金融、互联网、医疗、企业服务等行业实践，适合作为国内案例入口 | B | 工具库、企业落地、案例采样 | https://www.volcengine.com/docs/6624/1333857 |

## 初步观察

1. 海外案例更容易找到详细的企业客户故事，尤其是金融、客服、医疗科技、教育和工程工具。
2. 国内公开案例更多来自厂商解决方案页、产品经理社区、开发者博客和行业案例集，细节粒度不均，需要二次核验。
3. 企业成功案例普遍强调效率提升，但对审查成本、失败路径、人工兜底讲得较少。
4. 个人开发者案例更适合观察上下文断裂、监督成本、返工、手感和责任边界。
5. 案例库后续应把“正向企业案例”和“失败/痛点案例”分开存放，避免叙事失衡。

## 下一轮案例采样关键词

### 海外

1. `Claude Code case study developer workflow`
2. `Cursor forum AI hallucination case study`
3. `ChatGPT Enterprise customer story evaluation framework`
4. `AI customer service human fallback case study`
5. `AI coding agent productivity study real codebase`

### 国内

1. `Claude Code 使用 复盘`
2. `Cursor AI 编程 真实项目`
3. `产品经理 AI 工作流`
4. `AI POC 落地 失败 案例`
5. `大模型 客服 案例 人工兜底`
