# Research AI Portfolio

面向研究所 AI 应用、知识工程与智能研发工具岗位的公开作品入口。这里仅链接可公开、可说明个人边界的材料；不包含任职单位内部代码、数据、文档或未获授权的团队资产。

## 可复现工程

### [CodeAtlas-C](https://github.com/g18042663173-a11y/codeatlas-c)

面向大型 C 工程代码理解的本地知识库：使用 Clang AST/USR 构建可信代码图谱，融合符号匹配、BM25、本地向量与调用图扩展，经 RRF 与特征重排组织上下文；无 A/B 证据时在模型前拒答。Agent 仅开放六类只读工具并限制调用预算，用知识快照钉住同一套 facts / index。

对外冻结评测：在公开 cJSON、lwIP 共 **20** 道固定代码检索开发题上，Recall@10 较 BM25 平均提升 **15** 个百分点（分库为 +10 / +20）；本地检索 P95 低于 **50 ms**；拒答 **100%**，certain 影响分析 F1 为 **1.0**。

该仓库是基于公开语料的个人可复现工程，不是华为官方产品，不含华为内部代码或数据。

### [doc-agent](https://github.com/g18042663173-a11y/doc-agent)

企业文档生成 Agent：材料 → IR → 可编辑 Word/PPT。含 `toolkit/`（Skill + WPF + IR 门禁）与 `mvp/`（FastAPI + React 本地工作台）两套交付；默认 stub 模型，不依赖外部密钥。

### [问题工单经验知识库](https://github.com/g18042663173-a11y/issue-ticket-kb)

面向 C 语言开发团队的问题沉淀与检索工作台：AI 只生成草稿，人工确认后才进入正式检索；实现中文检索、状态机、修订历史、批量恢复、数据出境守卫、MCP 只读/草稿工具和 Windows 桌面交付。隔离 PostgreSQL 16.15 上 174 项测试通过；28 条 synthetic 数据、34 条固定评测的 Recall@5 为 `1.0000`、MRR 为 `0.8978`、负例通过率为 `1.0000`。

仓库不包含真实工单、数据库、密钥、`.env` 或大型安装包。工程实现主要借助 Coding Agent；本人负责需求定义、方案取舍、结果验收与交付边界。

### [Cross-Domain Ads CTR](https://github.com/g18042663173-a11y/cross-domain-ads-ctr)

跨域广告点击率预估。模型结合结构化特征、信息流兴趣和广告点击历史，使用 SENet / FM / DCN-M 做特征交叉，用 Symmetric InfoNCE 对齐双域表征。

[查看架构图](https://github.com/g18042663173-a11y/cross-domain-ads-ctr/blob/main/project_architecture.svg) · [用合成数据运行两个模型](https://github.com/g18042663173-a11y/cross-domain-ads-ctr#快速开始)

[历史离线实验](https://github.com/g18042663173-a11y/cross-domain-ctr/blob/66d029d37a534c8176b5e7fa858e56a9645da475/README.md)记录了相较 Baseline 的 AUC **+2.18%**、GAUC **+1.49%**。公开样本用于验证训练与评估流程，复核这些指标需要原始竞赛数据。

## 课题参与说明

- [星载复杂电磁环境干扰识别：既有课题方案研读与复现](projects/satellite-interference.md)

## 科研题目索引

- Query2Com：面向车联网协同感知的通信—感知联合研究（仅列题目，未发表内容不在此公开）。

## 边界声明

- 课题报告中的算法数字均明确标注为“报告结果”，不写成个人独立训练或原创成果。
- 本地复现用于理解与答辩准备，不用小规模学习工程替代或冒充报告原方案。
- CodeAtlas 对外只使用上述 20 题 / +10/+20pt 冻结口径；旧稿中的 58 题或 `64.4% → 74.5%` 等数字不再作为公开证据。
- 如公开仓库与简历数字不一致，以仓库当前固定评测报告和 CI 结果为准。
