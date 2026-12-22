# reference

`reference` 集中维护多个上游仓库的完整 Markdown 版本；上游仓库保持只读，不再承载复制的生成脚本或生成文件。

目前覆盖：

- 深入理解 AI Agent：设计原理与工程实践
- [Awesome Agent Evals](markdown/ai/awesome-evals.md) 的智能体评测资料汇编
- `ai-infra-book` 的简体中文 AI Infra 教程
- `easy-rl` 的《蘑菇书EasyRL》强化学习教程
- `hello-agents` 的中文主教程
- `pumpkin-book` 的南瓜书（pumpkin-book）机器学习公式解析
- `whale-quant` 的量化金融与 Python 开发教程
- `all-in-rag` 的 All-in-RAG 大模型应用开发实战一：RAG 技术全栈指南
- `easy-vibe` 的简体中文 AI 编程教程
- `blockchain-guide` 的《区块链技术指南》
- `llm-cookbook` 的面向开发者大模型入门教程
- `happy-llm` 的《从零开始构建大模型》教程
- `self-llm` 的《开源大模型食用指南》
- `hands-on-modern-rl` 的现代强化学习与智能体系统教程
- 《Software Engineering at Google》（谷歌软件工程）的中英文对照译本
- `healthart/website` 中的 Huberman Lab 健康指南
- `lianglianglee-architecture` 的《从 0 开始学架构》专栏
- `lianglianglee-continuous-delivery` 的《持续交付36讲》专栏
- `lianglianglee-product-practice` 的《硅谷产品实战36讲》专栏
- `lianglianglee-blockchain-intro` 的《深入浅出区块链》专栏
- `lianglianglee-technology-leadership` 的《技术领导力实战笔记》专栏
- `lianglianglee-observability` 的《深入浅出可观测性》专栏
- `lianglianglee-distributed-finance` 的《分布式金融架构课》专栏
- 微信公众号“Python金融风控”的风控模型和风控策略文章合集
- `lianglianglee-linux-performance` 的《Linux性能优化实战》专栏
- `lianglianglee-mysql` 的《MySQL实战45讲》专栏
- `lianglianglee-instant-messaging` 的《即时消息技术剖析与实战》专栏
- `lianglianglee-high-concurrency` 的《高并发系统设计40问》专栏
- `lianglianglee-kafka` 的《Kafka核心技术与实战》专栏
- `lianglianglee-ai-tech-insider` 的《AI技术内参》专栏
- `lianglianglee-flutter` 的《Flutter核心技术与实战》专栏
- `lianglianglee-left-ear` 的《左耳听风》专栏
- `lianglianglee-recommendation-system` 的《推荐系统三十六式》专栏
- `lianglianglee-http` 的《透视HTTP协议》专栏
- `NxeedGoto/Refactoring2-zh` 的重构：改善既有代码的设计（第 2 版；上游许可副本见 [LICENSE](licenses/refactoring2-zh-LICENSE)）
- Google C++、Objective-C、Python、Shell、JavaScript、TypeScript、HTML/CSS 和 Java 风格指南（8 份独立文档）
- System Design Interview Notes（第 1、2 卷）


生成结果按主题放在 `markdown/<category>/`；每本书、课程或专题合集对应一个英文 kebab-case 文件名，具体路径由清单的 `output` 决定。`sources.lock.json` 锁定每份结果对应的上游提交、清单摘要和适配器版本，因此可以在任何时间重建同一版本。

本地使用：

若更新或重建 Google 风格指南，还需要在 PATH 中安装 Pandoc 3.1.8，以保持 RST 转换结果可复现。

```bash
python -m tools.update --all
python -m tools.update --all --locked
python -m tools.check --all
```

`--locked` 使用 `sources.lock.json` 里已有的提交重建文档，不追踪上游分支的新提交。

离线开发时，可明确指定清洁的同级源码目录；该模式只读取源码，不会写入源码仓库：

```bash
python -m tools.update --all --source-root .. --dry-run
```

GitHub Actions 每周日 10:20（北京时间）检查上游；有变化时仅提交 `sources.lock.json` 与 `markdown/`，通过受保护分支的 `validate` 检查后自动合并。仓库管理员需要配置 GitHub App 机密 `REFERENCE_SYNC_APP_ID` 和 `REFERENCE_SYNC_APP_PRIVATE_KEY`，并把 `validate` 设为默认分支的必需检查。

技术设计见 [doc/multi-repository-markdown-integration-and-auto-update-design.md](doc/multi-repository-markdown-integration-and-auto-update-design.md)。
