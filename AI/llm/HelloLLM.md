# [Hello LLM](https://datawhalechina.github.io/happy-llm/#/)
## NLP(Natural Language Processing)
### NLP任务
#### 中文分词
- 与英文分词（只需要按空格拆分）有显著区别
#### 子词切分
- 适用于词汇稀疏问题（当遇见罕见词或新词时，通过已知的子词单位来理解或生成词汇）
- 在处理拼写复杂、合成词多的语言（如德语）或在预训练模型（如BERT、GPT）中尤为重要
#### 词性标注
- 名词、动词、形容词
#### 文本分类
- 基于理解文本含义与上下文将文本映射到特定类别
- 核心在于选择合适的特征表示和分类算法（目前神经网络是主要趋势）
- 场景（情感分析、垃圾邮件检测、新闻分类、主题识别）
#### 实体识别
- 自动识别文本中具有特定意义的实体，并分类到预定义的类比（如人名、地点、时间）
- 场景（信息提取、知识图谱构建、问答系统、内容推荐）
#### 关系抽取
- 从文本中识别实体之间的语义关系（因果、拥有、亲属、地理位置）
#### 文本摘要
- 目的是生成一段简洁准确的摘要来概括原文的主要内容
- 抽取式摘要、生成式摘要
- 场景（信息检索、新闻推送、报告生成）
#### 机器翻译
- 源语言 → 目标语言
- 技术（Seq2Seq、Transformer）
#### 自动问答（高级任务）
- 模拟人类理解和回答问题的能力
- 涵盖从简单事实查询到复杂的推理和解释
- 涉及多个NLP子任务（信息检索、文本理解、知识表示和推理）
- 分类（检索式问答、知识库问答、社区问答）
#### 挑战
- 处理歧义性
- 理解抽象概念
- 处理隐喻和讽刺
### NLP发展历程
#### 1940s-1960s
- 早期探索（依赖字典查找和词序规则）
#### 1970s-1990s：
- 符号主义（形式语言与生成语法）
- 统计方法（统计与概率方法）
#### 2000s-|:
- 机器学习
- 深度学习（RNN、LSTM、Attention、Word2Vec、Bert、Tramsformer、GPT）
### 文本表示发展历程
#### 词向量
- 通过向量空间模型将文本转换为高维空间中的向量来实现文本的数学化表示
- 场景（文本相似度计算、文本分类、信息检索）
- 问题（数据稀疏性、维数灾难），表现为特征项数量庞大导致向量维度极高同时多数元素值为0
#### 语言模型（N-gram）
- 核心思想基于马尔可夫假设
- 广泛应用于语音识别、手写识别、拼写纠错等任务
#### Word2Vec
- 基于神经网络学习词与词之间的上下文关系生成词的密集向量表示
- 捕捉词之间的语义关系使语义相近的词在向量空间中距离相近
- 传统高维（One-hot）VS 低维（Word2Vec）通常几百维
- 国王 = 皇后-女人+男人
#### ELMo(Embeddings from Language Model)
- 在大型语料库上训练得到词向量模型，然后在特定任务上对模型微调，得到更适合该任务的词向量
## Transformer
### 传统神经网络架构
- 全连接网络
- 卷积神经网络
- 循环神经网络（无法并行计算）
### 注意力机制
#### 传统注意力机制
- query（查询值）、key（键值）、value（真值）
- $Attention(Q, K, V) = softmax(\frac{QK^T}{\sqrt{d_k}})V$
- 以在新闻报道中查询时间为例：
query（“时间”、“日期”）、key和value（整个文本）。
通过query和key计算得到权重（反映从query出发，对应每个token应该分布的注意力相对大小），
把权重和value计算（反映从query出发计算整个文本注意力得到的结果）
#### 自注意力机制
- Q、K、V都由同一个输入经过不同的矩阵计算得到，拟合输入语句中每个token对于其他所有token的关系
- Transformer Encoder使用的就是自注意力机制
#### 掩码自注意力
- 掩码的作用是遮盖一些特定位置的token
- 核心动机是让模型只能使用历史信息进行预测而不能看到未来信息
#### 多头注意力
- $$Attention(Q, K, V) = softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
- 注意力机制可以实现并行化与长期依赖关系拟合，但一次注意力计算只能拟合一种相关关系
- 多头注意力机制同时对一个语料进行多次注意力计算，
每次注意力计算都能拟合不同的关系，将最后的多次结果拼接起来作为最后的输出，即可更全面深入地拟合语言信息
### Encoder-Decoder
- Seq2Seq模型
- 前馈神经网络
- 层归一化
- 残差连接
- EncoderLayer(1多头注意力层+1前馈层)
- DecoderLayer(1掩码注意力层+1多头注意力层[q:掩码注意力层的输出,kv:Encoder的输出]+1前馈层)
### Transformer
- Token Embedding
- Position Embedding
## 预训练语言模型
### Encoder-only PLM
#### BERT(Bidirectional Encoder Representations from Transformers)
##### 思想沿承
- Transformer架构（堆叠Encoder扩大模型参数）
- 预训练+微调范式
##### 模型架构
- Encoder-only
- Gelu激活函数
- 可训练的Position Embedding
##### 预训练任务
###### MLM(Masked Language Model)
- 完形填空
- 让模型学会双向理解上下文
###### NSP(Next Sentence Prediction)
- 判断B是不是A的下一句
- 让模型理解句与句之间的关系
##### 微调任务
- [CLS] 提供全局视野的统一出口
#### RoBERTa
- MLM+NSP => MLM
- 训练阶段动态遮掩
- 十倍预训练数据量(160GB)
- 更大的Batch Size和Step
- 更大的BPE词表
#### ALBERT
- Embedding参数分解
- 跨层参数共享
- 增加 NSP 难度
### Encoder-Decoder PLM
#### T5(Text2Text Transfer Transformer)
- 将不同的NLP任务统一表示为输入文本到输出文本的转换
- 简化了模型设计、参数共享和训练过程
### Decoder-only PLM
#### GPT(Generative Pretrained Transformer)
- 堆叠Decoder层
- 预训练任务CLM(Casual Language Model)
- 体量即正义
- zero-shot零样本学习(即不微调)
#### LLAMA
- LLaMA-1（开源性、优异性能）
- LLaMA-2（分组查询注意力机制、更大力出奇迹）
- LLaMA-3（效率更高的tokenizer、更大力出奇迹）
#### GLM
- 智普开发的主流中文LLM之一
## 大语言模型
### LLM能力
- 涌现能力
- 上下文学习（提示词工程）
- 指令遵循
- 逐步推理
### LLM特点
- 多语言支持
- 长文本处理
- 拓展多模态
- 挥之不去的幻觉
### LLM训练
#### Pretrain
- 并行（数据、模型、张量）
- ZeRO
- 数据配比
- 数据处理（获取、过滤、去重）
#### SFT(Supervised Fine-Tuning)[指令对齐]
- 单任务(500~1000训练样本)
- {instruction,input,output}
- 本质上还是CLM（因果模型）训练
- output={input+output}
- 多轮对话
#### RLHF(Reinforcement Learning from Human Feedback)[价值观对齐]
##### RM(Reward Model)
- chosen_example
- rejected_example
##### PPO(Proximal Policy Optimization)
- 近端策略优化算法
- [Actor Model,Ref Model,Reward Model,Critic Model]
##### DPO(Direct Preference Optimization)
## 补充
### 奇异值分解
- 降低文本向量空间的维度，以更聚合的形式表示文本向量
- 举例：水果沙拉的制作过程经过降维（奇异值分解）后，
表示为（甜香单元、果香单元、口感单元），每个单元有不同的排序权重（奇异值），
现在假设有个制作草莓酸奶沙拉的任务（矩阵重组），
机器不需要考虑草莓、酸奶、沙拉的成分，
只需要考虑甜香单元、果香单元、口感单元的元素值即可[4,2,0.5]。
### 马尔可夫
- 马尔可夫假设：一个词的出现概率仅依赖于它前面的n-1个词
### ELMo(Embeddings from Language Model)
- 深度上下文相关的词嵌入模型