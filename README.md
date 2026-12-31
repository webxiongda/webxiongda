<div align="center">
  <img src="assets/banner.svg?v=9" alt="polarBear · AI Agent Engineer · AI Full-stack Engineer" width="100%" />
  <h1>polarBear</h1>
  <p><strong>AI Agent Engineer · AI Full-stack Engineer · 8+ years</strong></p>
  <p><samp>把 AI Agent 做成能编排、能验收、能上线的工程。</samp></p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/AI%20Agent-7C5CFF?style=for-the-badge&logo=probot&logoColor=white" alt="AI Agent" />
  <img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/DeepSeek%20%2F%20OpenAI%20API-412991?style=for-the-badge" alt="DeepSeek / OpenAI API" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Vue%203-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D" alt="Vue 3" />
  <img src="https://img.shields.io/badge/Taro-6134E7?style=for-the-badge" alt="Taro" />
</p>

---

## 我在做什么

- **AI Agent 工程**：多 Agent 分工与交接、上下文工程（规则 / Skills / 结构索引 / 调用链）、Tool Calling 与 MCP 工具接入、Human-in-the-loop 门禁、正例 / 反例验收。
- **AI 全栈**：模型接入、提示词与知识约束、SSE 流式接口、降级与可观测、页面与上线，一个人闭环。
- **三栈都能打**：Java（Spring Boot）、Python（FastAPI / LangGraph）、TypeScript（React / Next.js / Taro），按场景选栈，不靠单一语言硬撑。

## 我怎么搭 Agent

```mermaid
flowchart LR
  REQ[需求] --> PLAN[规划 Agent<br/>方案 + 验收命令]
  PLAN --> CODE[实现 Agent<br/>worktree 隔离]
  CODE --> REVIEW[审查 Agent<br/>只读不改]
  REVIEW --> VERIFY[验收<br/>命令 + 实际输出]
  VERIFY --> LEARN[沉淀<br/>规则 / Skills / 测试]
  LEARN -.回流.-> PLAN
  CTX[(上下文<br/>AGENTS.md · Skills · 调用链)] --> PLAN & CODE
  TOOLS[(工具<br/>MCP · Git · 浏览器 · 文档)] --> CODE & VERIFY
  HUMAN{{人工确认}} --> PLAN & VERIFY
```

## 三栈能力

| 栈 | 我用它做什么 | 证据 |
| --- | --- | --- |
| **Java** | Spring Boot 接口与权限、接口契约与 JUnit 契约测试、大模型调用与流式输出 | [resumeTemplateWebsite](https://github.com/webxiongda/resumeTemplateWebsite) 的 Spring Boot 后端（与 Node 后端同一契约）；[fullstack-365](https://github.com/webxiongda/fullstack-365) 里 330+ 个 Java 文件在 JDK 21 上实跑 |
| **Python** | FastAPI 服务、LangGraph 状态图 Agent、安装与集成自动化脚本 | [fullstack-365](https://github.com/webxiongda/fullstack-365) 的 LangGraph / StateGraph 示例（130+ 个 Python 文件在 Python 3.12 上实跑）；[ai-workstation](https://github.com/webxiongda/ai-workstation) 的集成安装脚本 |
| **TypeScript / 前端** | React 19 / Next.js 16 全栈、Taro 一套代码五端（微信 / 支付宝 / mPaaS 小程序、H5、鸿蒙 App）、Vue 3 中后台 | 哈啰小哈换电 C 端五端合一；[resumeTemplateWebsite](https://github.com/webxiongda/resumeTemplateWebsite)（Next.js 16 + TypeScript strict） |

## 代表项目

| 项目 | 做了什么 | 看哪里 |
| --- | --- | --- |
| **团队级 Coding Agent 研发工作流** | PRD 分析 → 技术方案 → 任务拆解 → AI Coding → 测试补全 → CR 报告 → 发布复盘七步链路；规划、实现、审查分给不同 Agent，CodeGraph 提供调用链上下文，测试与 CR 报告做门禁 | 哈啰出行（公司项目） |
| **[简历知识问答 AI 全栈应用](https://github.com/webxiongda/resumeTemplateWebsite)** | Next.js 16 + Spring Boot 双后端；解析 DeepSeek SSE 只转发最终答案，以简历为唯一数据源防幻觉，live → fallback → demo 三级降级，限流 + zod + Server-Timing；e2e 用真实构建 + 双实例 + mock 上游 | [仓库](https://github.com/webxiongda/resumeTemplateWebsite) · [在线](http://47.93.15.207:8085/) |
| **[一键复刻的 AI Agent 开发机](https://github.com/webxiongda/ai-workstation)** | OpenCode V2 + Orca + Magpie 模型网关 + 68 Skills + 18 子代理 + 6 MCP；五角色多 Agent 工程闭环；bootstrap 支持 dry-run、幂等、备份与卸载，selftest 跑正例与反例，CI 跑 shellcheck | [仓库](https://github.com/webxiongda/ai-workstation) · `./bootstrap.sh --yes` |
| **[Java × Python × AI 应用研发 365](https://github.com/webxiongda/fullstack-365)** | Spring AI、RAG、LangGraph、可控 Agent、Evals 与 Trace 的系统化工程训练；每天图解 + 可运行代码，代码在 JDK 21 / Python 3.12 / Node 24 上实跑 | [仓库](https://github.com/webxiongda/fullstack-365) · [在线](http://47.93.15.207:8090/) |
| **小哈换电 C 端多端合一** | 一套代码跑五端；统一多端适配层与支付封装，前后端共用状态枚举，契约先行 | 哈啰出行（公司项目） |

## 工程原则

- **先自测，再交付**：每个改动附命令和实际输出；测试必须带反例，能证明检查真的会失败。
- **一份规则，多 Agent 共享**：规则和 Skills 只有一个源头，Agent 的行为可预期、可复现。
- **可回滚**：覆盖前先备份，安装脚本能预演、能卸载。

## 联系

- 邮箱：17671724747@163.com
- 履历站：<http://47.93.15.207:8085/>

欢迎开 Issue 或提 PR。
