# PFC + LLC 电源研发知识库

版本：V1.9 · 2026-12-10

**阅读入口：Markdown（Typora）为主，离线 HTML 工具为辅。** 这里是经过整理的工程笔记，不是逐字聊天备份，也不是已经验收的量产设计。

## 开始阅读

| 章节 | 内容 |
|---|---|
| [项目交接](PROJECT_CONTEXT.md) | 新对话首先阅读；目标、参数、进度、下一步 |
| [LLC-01](docs/llc/01-lc-resonance.md) | LC 串联谐振、全桥方波激励 |
| [LLC-02](docs/llc/02-soft-switching.md) | MOSFET 寄生参数、ZVS/ZCS、变压器模型 |
| [LLC-03](docs/llc/03-operating-modes.md) | 全桥 LLC 拓扑、双谐振频率、工作模态 |
| [LLC-04](docs/llc/04-open-loop-simulation.md) | Simulink Model 9、40/50/150 kHz 验证 |
| [LLC-05](docs/llc/05-fha-gain.md) | FHA 基波近似、等效负载、增益公式 |
| [LLC-06](docs/llc/06-closed-loop.md) | Model 11、恒压恒流、VCO、PI、死区 |
| [LLC-07](docs/llc/07-resonant-tank-design-1.md) | 谐振腔参数计算第一节：规格、变比、λ 对增益影响 |
| [LLC-08](docs/llc/08-resonant-tank-design-2.md) | 谐振腔参数计算第二节：λ/Q 选型、参数计算及电流应力 |
| [LLC-09](docs/llc/09-transformer-design-1.md) | 变压器设计第一节：谐振电容、磁芯材质和结构、绕组材料 |
| [LLC-10](docs/llc/10-transformer-design-2.md) | 变压器设计第二节：伏秒、匝数、磁密、绕组股数及窗口预习 |
| [LLC-11](docs/llc/11-transformer-design-3.md) | 变压器设计第三节：窗口填充、迭代选型、铜损（完整口播已补齐） |
| [LLC-12](docs/llc/12-transformer-winding-spec.md) | 变压器绕制与打样规格书：引脚、三明治、绝缘、气隙与验收 |
| [LLC-13](docs/llc/13-resonant-inductor-design.md) | 谐振电感设计与制作：磁链、匝数、气隙、损耗和验收 |
| [LLC-14](docs/llc/14-semiconductor-selection.md) | MOSFET 与整流二极管：电流、耐压、导通及开关损耗 |
| [LLC-15](docs/llc/15-output-capacitor-design.md) | 输出滤波电容：纹波电流、ESR、电容量及并联选型 |
| [LLC 工作区初筛](calculations/llc-operating-envelope.md) | 独立 FHA 复算：感性边界、负载增益及保持时间 |
| [PFC 基础与工程参数](docs/pfc/01-boost-pfc.md) | 设计报告及计算书导读（课程尚未完整归档） |
| [整机参数与原始计算书](calculations/design-parameters.md) | 理论值、原书保存值、实际硬件配置分开 |
| [工程纠错与待验证问题](docs/engineering-review.md) | 原始公式错误及核查计划 |
| [参考资料索引](references/README.md) | 原始资料名称及出处 |
| [离线工具](tools/llc-lab.html) | 谐振参数、增益曲线、ZVS 死区估算 |
| [维护规范](AGENTS.md) · [更新记录](CHANGELOG.md) | 后续追加章节的统一规则 |

## 本地使用

首次：git clone https://github.com/xh2319260054/PFC-LLC-Knowledge-Base.git

已克隆：在仓库目录执行 git pull --ff-only。用 Typora 打开 README.md；数学公式开启 Typora 的数学公式支持。浏览器直接打开 index.html 或 tools/llc-lab.html，不需要服务器。

## 范围与限制

本版归档 LLC 基础六讲、谐振腔参数计算两节、变压器设计三节、绕制与打样规格书一节、谐振电感设计、半导体选型及输出电容设计各一节（LLC主功率课程已归档）及独立工作区初筛、PFC 报告和计算书的概要、已识别的问题及核心计算器。原始第三方报告、计算书、截图和完整口播未复制到仓库；保留于原项目或本地。没有原始 .slx，课程波形与响应为老师演示的转述，独立复现待完成。高压母线具有危险电压，实际设计需由具备资质人员验证。仓库为私有，避免未经授权传播原始资料。

后续每个技术模块可在 PFC+LLC 项目中新开聊天。让 AI 先读取 PROJECT_CONTEXT.md 和 AGENTS.md，不依赖老聊天完整加载。