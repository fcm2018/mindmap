# DeerFlow
## 方法论
### 复杂提示词的定义
1. 定义输出结构(Pydantic模型)
2. 模版化输出（Markdown+Jinja2）
3. 迭代化开发（从简单到复杂）
4. 基于失败案例优化（添加防御性约束）
5. 多维度指导（What/Why/How/When）
6. 重复关键指令（3次以上）
7. 提供完整示例（正例+反例）
8. 版本控制（Git）
## 架构
### 核心组件
1. LLM（basic/reasoning/vision/code）
2. WorkFlow（LangGraph）
3. Prompt（Jinja2 + Markdown + Enhance）
4. Tool（LangChain Tools）
5. State（TypeDict + MessageState）
6. Memory（InMemoryStore + DB）
7. Config/Log/Factory/...
## 实现
### LLMs
- 统一抽象（不同厂商的API）
- 灵活配置（yaml + env）
- 错误防护（最大重试 + token limit）
- 性能优化（LLM实例缓存）
- 扩展性强（插件化拓展新厂商）
### Prompt
- 动态渲染
- 国际化支持
- 智能回退
### Rag
- 统一抽象（自建 + 第三方）
- 领域建模（Resource/Document/Chunk）
- 智能资源定位
### Tools
- 日志装饰
- 多工具（爬虫/代码执行/本地检索/网络搜索/...）
### Agent
- 人机协作