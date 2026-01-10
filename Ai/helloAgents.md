# [Hello Agents](https://datawhalechina.github.io/hello-agents/#/)
## 范式
- ReAct
- Plan-and-Solve
- Reflection
## 框架
- AutoGen
- AgentScope
- CAMEL
- LangGraph
## Tool
- Abstract the tool → Everything is a tool. It's tools all the way down. 🐢
## Memory
### Working Memory
### Episodic Memory
### Semantic Memory
### Perceptual Memory
## Rag
### Naive Rag
#### 检索
- 关键词匹配
- 词频&文档频率（TF-IDF）
#### 生成
- 不加处理地拼接
### Advanced Rag
#### 检索
- 稠密嵌入
- 语义检索
#### 生成
- 查询重写
- 文档分块
- 重排序
### Modular Rag
#### 检索
- 混合检索
- 多查询扩展
- 假设性文档嵌入
#### 生成
- 思维链推理
- 自我反思与修正
## Context
### GSSC 流水线
<!-- #### gather
#### select
#### structure
#### compress -->
### NoteTool
### TerminalTool
## Communication
### MCP(Model Context Protocol)
#### 目标
- 解决Agent如何访问工具
#### 架构
- Host：负责接收用户提问并于模型交互
- Client：与适当的MCP Server建立连接，处理请求与响应
- Server：执行具体的操作
#### 能力
- Tool（主动性）：可执行的功能，例如函数调用
- Resource（被动性）：可访问的数据，类似文件系统
- Prompt（指导性）：预定义的提示词模版
#### 流程
1. 工具发现
2. 上下文构建
3. 模型推理
4. 工具执行
5. 结果整合
#### 传输方式
- Memory
- Stdio
- Http
- SSE
- streamableHttp
#### vs Func Call
- 相辅相成而非竞争
- FC（学会如何打电话）
- MCP（全球统一的电话通信标准）
### A2A(Agent-to-Agent Protocol)
#### 目标
- 解决Agent之间如何对话
#### 设计
##### 概念
- Task、Artifact、Message、Part、Agent Card
##### 生命周期
- 创建、协商、代理、执行、完成、失败
### ANP(Agent Network Protocol)
#### 目标
- 解决如何在大规模网络中发现和连接其他智能体
#### 挑战
- 服务发现、智能路由、动态扩展
## Agentic RL
### LLM训练全景
#### 预训练阶段
- 自监督（因果语言建模）
- 数据量巨大、成本巨高
- 学习通用的语言理解和生成能力
#### 后训练阶段
##### SFT（监督微调）
- 数据量小、需要人工标注、快速见效
- 学习结构化和推理能力
- LoRA（参数高效微调）
##### RM（奖励建模）
- 给更好的回答打更高的分
##### 强化学习微调
- 最大化奖励
- 散度约束
- GPRO
#### 桥梁
- 预训练（输出混乱无结构）
- SFT（输出规范有步骤）
- RL（推理优化准确提升）
### 核心理念
- 将LLM视为可学习的策略并将其嵌入一个顺序决策循环中
- Agent持续与动态环境交互，执行多步行动完成复杂任务
- 通过中间反馈来指导后续决策，优化长期累积奖励而非单步奖励
### 核心能力
- 推理
- 工具使用
- 记忆
- 规划
- 自我改进
- 感知
### 奖励函数
#### 设计
- 准确率
- 长度
- 步骤
#### 组合
- 准确率+长度（适合问答场景）
- 准确率+步骤（适合教育场景）
- 三者组合
### 评估与分析
#### 评估
##### 准确性指标
- 准确率
- Top-K准确率
- 数值误差
##### 效率指标
- 平均长度
- 推理步骤数
- 推理时间
##### 质量指标
- 格式正确率
- 推理连贯性（人工或专门的评估模型）
- 可解释性
#### 错误分析
- 计算错误
- 推理错误
- 理解错误
- 格式错误
#### 改进方向
- 计算错误 -> 增强计算能力
- 推理错误 -> 增强多步推理
- 奖励问题 -> 改进奖励函数
- 整体不足 -> 扩大训练规模  
## 智能体性能评估
### 主流Benchmark
- 工具调用能力
- 通用能力（多步推理、知识运用、多模态理解）
- 多智能体协作能力（对话、社交）
### 常用评估指标
- 准确率、精确匹配、F1
- RT、Token usage
- Error rate、Failure Recovery
- communication、task completion
