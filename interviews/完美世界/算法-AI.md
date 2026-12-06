# 完美世界 · 算法/AI

> 共 **13** 条 ｜ [返回总目录](../../README.md)

---

## 完美世界 AI Agent开发 一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-04-20 ｜ [原文链接](https://www.nowcoder.com/discuss/875867092401078272)

1. 自我介绍 

 2. 介绍一下你的项目 

 3. Coze 新旧两种编排方式的差异是什么，你在设计节点时怎么取舍 

 拖拽式编排适合流程稳定、路径清晰、节点边界明确的场景，比如固定审批、FAQ 问答、标准化信息抽取。Agent 化编排更适合目标不稳定、路径动态变化、需要中间决策的场景，比如多轮任务执行、复杂信息搜集、跨工具协作。节点设计时不能按功能菜单式地乱拆，而要按状态边界和失败恢复边界去拆。一个节点如果既负责理解问题、又负责查知识、又负责生成结果，那一旦出错很难定位，也很难重试。真正稳的节点应该输入清晰、输出结构化、失败可恢复。 

 4. 你写过哪些 MCP 工具，设计一个 MCP 工具协议时最关键的是什么 

 MCP 工具本质上不是“给模型暴露一个函数”，而是定义一套可发现、可约束、可观测的能力接口。设计时最关键的是参数 schema、权限边界、错误语义和幂等性。比如一个“检索品牌舆情案例”的工具，输入必须明确到品牌、时间范围、语言范围和风险等级，输出不能只是一段自然语言，而应该带证据链接、来源可信度和时间戳。否则模型虽然能调工具，但拿到的返回结果无法稳定进入下一步推理。 

 tool_schema = {
 "name": "search_risk_case",
 "description": "检索相似品牌风险案例",
 "input_schema": {
 "type": "object",
 "properties": {
 "brand": {"type": "string"},
 "query": {"type": "string"},
 "days": {"type": "integer"}
 },
 "required": ["brand", "query"]
 }
}

print(tool_schema)
 
 5. 上下文管理是怎么做的，为什么不能只保留最近几轮对话 

 只保留最近几轮对话的前提是任务足够短，而且历史信息的价值随轮次快速衰减，但真实 Agent 场景通常不是这样。很多任务会跨多轮、多工具、多阶段执行，真正重要的是状态而不是原始聊天记录。比较稳的做法是把上下文拆成系统约束、当前目标、最近交互、长期记忆、工具结果和状态摘要六类，最近几轮只负责保留局部语义，状态摘要负责保留任务连续性。否则对话一长，模型就会把早期关键约束忘掉，或者把中间结果误认为最终结论。 

 6. ReAct 的几种模式差异是什么，为什么很多实现最后都要做成显式状态机 

 最原始的 ReAct 是 Thought、Action、Observation 交替，让模型边想边做，但这种方式在 demo 里很好看，到了生产环境就会遇到不可控问题，比如无限思考、乱调工具、观察结果污染后续推理。后面很多实现都在往显式状态机方向收敛，也就是把计划、执行、观察、重试、回退和终止条件写成系统运行时的一部分。这样模型负责局部决策，系统负责全局约束。真正工业可用的 ReAct，重点不是让模型“会思考”，而是让它每一步都在受控状态里思考。 

 7. 设计一个全自动 AI 漫剧创作 Agent，你会怎么搭 

 可以拆成世界观设定 Agent、剧情规划 Agent、角色一致性 Agent、分镜生成 Agent、对白润色 Agent 和评审 Agent。输入不是一句“帮我写个故事”就完了，而是题材、时长、角色设定、禁用内容、风格参考和目标受众。中间要维护一份显式 story state，包括角色关系、时间线、关键伏笔、已用设定和未回收线索。最难的是人物前后一致和长剧情闭环，系统不能只靠每轮 prompt 临时记忆，必须把角色卡和剧情状态外置，否则越写越飘。 

 8. 在这种创作型 Agent 里，人物前后一致怎么保证 

 人物一致性不能靠一句“请保持人物设定一致”解决。更有效的办法是把角色拆成不可变属性、弱可变属性和动态状态。不可变属性如年龄区间、世界观身份、说话风格底色；弱可变属性如好恶、互动方式、冲突偏好；动态状态则是当前情绪、目标和已知信息。每一轮生成前都先读取角色状态，再对输出做一致性校验。创作场景里最容易出问题的不是文采，而是角色知道了不该知道的东西，或者语言风格突然变人设。 

 9. 如果你觉得一个 Agent 流程设计里最大的问题有三个，通常会是哪三个 

 通常是状态不清、工具不稳、评测缺失。状态不清会导致模型忘记目标、重复做事或者把临时中间态当成长期事实；工具不稳会导致调用成功率低、错误语义混乱、参数填充不完整；评测缺失会让团队只看 demo 效果，根本不知道线上失败发生在哪一步。真正复杂的 Agent 项目，难点往往不是模型答得不漂亮，而是链路一长之后每一步的不确定性叠加起来，把最终成功率打穿。 

 10. 如果只发第一版，你会保留哪些最重要的功能 

 第一版不能追求“什么都能做”，而应该保留最能形成闭环的能力。对于复杂 Agent，通常最值得保留的是任务入口、状态管理、一个高价值主流程、少量稳定工具、审计日志和人工接管。像多角色风格细化、自反思、多轮自动重写、复杂记忆检索这类增强能力，第一版可以延后。因为真正决定系统能不能上线的，不是花样多不多，而是主链路是否可控、可追踪、可回滚。 

 11. 你用过

---

## 完美世界Ai agent开发一面 拷打

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-03-23 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/8e8f860e1a234bd683efe42e99f2ae83)

发一下问题给大家参考，攒攒人品！有面试过同岗的朋友欢迎评论区交流
1、实时生成的聊天代理模型，如果线上出现问题，你会怎么定位？

2、给一个电路板串联，每一段都有测试点，如何快速判断是哪一个点位出了问题？

3、模型回复速度慢可能有哪些原因？

4、两个地方访问同一个服务，法国返回速度正常，美国响应慢，可能哪里出了问题？

5、聊天代理为什么通常会拆成多个模块？

6、前端、后端和大模型三个模块一般是怎么协作的？

7、介绍一下你对 Docker 的理解。

8、Docker 的代码分治或模块化是怎么实现的？

9、如果从全栈角度思考，你会怎么构建一个生成式乙女游戏？

10、在现实生活中，有没有类似 deepseek 深度思考过程的例子？

11、RAG 是什么？

12、Function Calling 和 AI Agent 的关系是什么？

---

## 完美世界 AI-Agent开发 一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-03-15 ｜ [原文链接](https://www.nowcoder.com/discuss/862641985897631744)

1、实时生成的聊天代理模型，如果线上出问题了，怎么定位 

 这种问题一般先按链路拆。如果是实时生成类聊天代理，通常一条请求会经过网关、会话层、Prompt 拼装、模型推理、工具调用、结果后处理和流式返回几个阶段。线上出问题时，先判断是全量故障还是部分故障，是所有请求都失败，还是只有某一类请求延迟高、返回空、内容异常。 

 定位时先看监控和日志。监控上看 QPS、平均延迟、P95/P99、错误率、超时率、GPU 利用率、显存占用、容器重启次数。日志上重点看 request_id，把一次请求链路串起来，看是卡在 Prompt 构造、模型推理、下游工具调用，还是 SSE/流式返回阶段。如果是模型输出异常，要回看原始输入、系统提示词、采样参数和上下文长度。如果是服务异常，要看是不是线程池打满、连接池耗尽、GPU OOM、依赖接口超时或者限流。 

 常见处理顺序是先止损，再定位，再复盘。止损包括降级到小模型、关闭复杂工具链、限制最大上下文长度、切换备用服务或者直接熔断非核心功能。定位完之后再补监控项和告警阈值。 

 2、给一个电路板串联，每段有测试点，怎么快速判断哪个点位出了问题 

 这个题本质上考的是 二分定位思路 。如果多个模块串联，知道输入正常、输出异常，那最直接的方法不是一个点一个点顺序排查，而是优先找中间测试点。如果中间点正常，说明问题在后半段；如果中间点异常，说明问题在前半段。这样每次把排查范围缩小一半，效率比线性扫描更高。 

 如果一共有 6 个点位，可以先测中间，比如第 3 或第 4 个点。通过输入输出和中间点状态，不断缩小可疑区间。这和排查服务链路也很像，比如一条请求经过网关、业务层、检索层、推理层、后处理层，也可以用这种方式快速定位瓶颈或者故障段。 

 def find_first_bad(points):
 left, right = 0, len(points) - 1
 ans = -1
 while left <= right:
 mid = (left + right) // 2
 if points[mid] == "bad":
 ans = mid
 right = mid - 1
 else:
 left = mid + 1
 return ans

points = ["good", "good", "good", "bad", "bad", "bad"]
print(find_first_bad(points))
 
 3、模型回复速度慢的原因有哪些 

 模型回复慢一般分成三类原因。第一类是 推理前 的问题，比如 Prompt 太长、历史上下文太多、RAG 检索返回内容太多、请求排队严重。第二类是 推理中 的问题，比如模型参数量大、GPU 资源不足、batch 不合理、KV Cache 使用不佳、并发高导致显存抖动、量化和算子优化没做好。第三类是 推理后 的问题，比如工具调用链太长、结构化解析失败重试、流式输出实现不好、后处理逻辑过重。 

 如果从指标上看，首 token 慢通常更偏前处理和排队问题；如果首 token 正常但整体输出慢，更多是解码速度慢或者 max_tokens 过大。另外 temperature、top_p 这些采样参数不会决定性影响速度，但上下文长度、模型大小、并发数、显卡类型影响会非常明显。 

 4、聊天代理为什么会拆成多个模块 

 聊天代理拆模块主要是为了职责清晰、便于扩展和便于排障。单体式实现虽然一开始写起来快，但线上一复杂就很难维护。通常会拆成输入处理、会话管理、Prompt 构造、模型推理、工具调用、记忆管理、结果后处理几个模块。 

 比如输入处理负责清洗用户输入和多模态内容；会话管理负责上下文拼接和状态维护；Prompt 模块负责系统提示词、角色设定和工具描述；推理模块负责和大模型服务交互；工具模块负责搜索、数据库、知识库、业务接口；后处理模块负责格式化、敏感内容过滤和结果裁剪。拆开之后每一层都能单独监控、单独测试，也更适合服务化部署。 

 5、前端、后端、大模型三个模块一般怎么协作 

 前端主要负责用户交互、输入展示、流式渲染和多轮会话承接。后端主要负责业务编排、鉴权、日志、状态管理、工具调用和请求转发。大模型模块负责理解、生成、规划和必要时的函数调用决策。 

 常见架构是前端把请求发到后端，后端完成上下文组装、业务校验和工具注册，再调用模型服务。如果模型决定调工具，后端执行工具后把结果回填，再继续让模型生成最终答案。所以严格来说，前端不应该直接和大模型深度耦合，核心编排通常在后端。 

 一个极简流程可以写成这样： 

 def frontend_send(user_input):
 return backend_handle(user_input)

def backend_handle(user_input):
 prompt = f"用户问题: {user_input}"
 llm_result = call_llm(prompt)
 return llm_result

def call_llm(prompt):
 return f"模型返回: {prompt}"

print(frontend_send("帮我生成一个游戏 NPC 设定"))
 
 6、两个地方访问服务，法国返回速度正常，美国响应慢，可能哪里有问题 

 这种问题要从网络路径和服务负载两边一起看。如果法国正常、美国慢，先怀疑跨区域链路质量、DNS 解析、CDN/边缘节点策略、机房距离、出口带宽、TLS 握手延迟和中间代理转发问题。如果只有美国慢，而服务端资源整体正常，网络链路问题概率更高。如果美国请求量更大，也可能是某个区域入口负载不均、限流策略、WAF 或网关配置不同导致的。 

 排查一般看几个指标：客户端到服务端的 RTT、TCP 重传率、握手时间、DNS 时间、TTFB、区域流量分布、不同节点的错误率。再结合 traceroute、mtr、ping、curl 分阶段测。如果是应用层问题，还要看是不是美国区请求命中了某个慢节点或者缓存未命中。 

 7、介绍一下你对 Docker 的理解 

 Docker 本质上是一种容器化技术，用来把应用和它的运行环境一起封装，保证“开发环境能跑，测试环境也能跑，线上环境还一样能跑”。它不是虚拟机，不需要完整模拟一套操作系统，而是利用 Linux 的 namespace 和 cgroup 做资源隔离和限制，所以启动更快、资源更轻。 

 对 AI 服务来说，Docker 的价值很明显。一是能把 Python 版本、依赖库、CUDA 环境、推理框架一起打包，减少环境不一致问题；二是方便部署和扩容；三是适合和 Kubernetes 配合做弹性调度。不过 Docker 只是容器，不负责真正的集群治理，服务治理、滚动更新、自动扩缩容一般是编排系统负责。 

 一个简单的 Dockerfile 例子： 

 FROM python:3.10-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
CMD ["python", "app.py"]
 
 8、Docker 代码分治是怎么实现的 

 如果这里说的是 Docker 里的“分层”和“模块化构建”，本质上是通过镜像分层和多阶段构建来实现的。Docker 镜像不是一个整体大文件，而是一层一层叠起来的。比如基础环境一层、依赖安装一层、业务代码一层。这样如果代码改了但依赖没变，就只需要重建后面的层，前面的层可以复用缓存，加快构建速度。 

 如果是从服务设计角度理解“分治”，那就是把不同职责拆到不同容器。比如网关容器、Agent 编排容器、检索容器、推理容器、监控容器分别独立部署。这样某个模块出问题不会直接影响全部服务，也方便独立扩缩容。 

 一个多阶段构建例子： 

 FROM python:3.10 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --prefix=/install -r requirements.txt

FROM python:3.10-slim
WORKDIR /app
COPY --from=builder /install /usr/local
COPY . .
CMD ["python", "app.py"]
 
 9、全栈地思考，怎么构建生成式乙女游戏 

 这种题更偏业务架构理解。如果做生成式乙女游戏，不能只盯着大模型本身，要把内容生成、角色设定、剧情推进、用户状态、资产生成和前端交互一起考虑。 

 最上层是产品层，包括角色卡、世界观、剧情线、互动方式和付费点。中间是 AI 能力层，包括人物对话生成、情绪建模、长期记忆、剧情分支控制、语音合成、立绘或 3D 角色生成。下面是工程层，包括会话状态管理、Prompt 编排、剧情状态机、审核过滤、缓存、日志和推荐系统。如果是 3D 方向，还要有动作生成、表情驱动、场景资源管理和实时渲染。 

 这里最难的不是“能不能生成”，而是“生成内容是否稳定、角色是否一致、长期互动是否连续”。因为乙女游戏用户很在意角色设定一致性和情绪连续性，所以必须有角色记忆、剧情约束和人格设定，不能完全放任模型自由发挥。 

 10、在现实生活中，像 deepseek 那样的深度思考例子是什么 

 深度思考本质上不是回答得长，而是把复杂问题拆开，逐步验证，最后得出更可靠的结论。现实里比较像的例子是排查线上故障。比如服务突然变慢，不能直接拍脑袋说是模型不行，而是要先看监控，再拆链路，再看区域差异、上下游依赖、资源占用、日志异常，最后定位根因。这和大模型里的 reasoning 类过程很像，都是先分析，再推断，再验证。 

 再比如做技术选型。不是看到一个新框架火就直接上，而是先分析业务场景、团队能力、成本、维护复杂度、性能收益和迁移风险，再决定要不要用。这种“分解问题—列出假设—逐步验证”的过程，本质上就是深度思考。 

 11、RAG 是什么，核心问题有哪些 

 RAG 是 Retrieval-Augmented Generation，也就是检索增强生成。它的核心思想是先从外部知识库里检索相关内容，再把检索结果和用户问题一起喂给大模型，让模型基于证据回答问题。这样做的主要价值是补充模型参数里没有的知识、接入私有数据、降低幻觉、支持知识实时更新。 

 完整流程一般包括文档解析、分块、向量化、索引构建、检索、重排和生成。其中最容易出问题的地方有三个。第一是 chunk 切分不合理，信息被切碎或者上下文过长；第二是 embedding 模型不匹配，召回不准；第三是生成阶段约束不够，模型明明没检索到证据却还在编答案。 

 一个简化版检索示例： 

 documents = [
 "角色A是学院学生会会长，性格冷静。",
 "角色B擅长音乐，设定是温柔型人物。",
 "主线剧情发生在未来都市。"
]

def retrieve(query, docs):
 scored = []
 for doc in docs:
 score = sum(1 for ch in query if ch in doc)
 scored.append((score, doc))
 scored.sort(reverse=True)
 return [x[1] for x in scored[:2]]

query = "学生会会长是谁"
print(retrieve(query, documents))
 
 12、Function Calling 和 AI Agent 的关系是什么 

 Function Calling 是让模型先输出结构化的函数调用请求，比如函数名和参数，再由程序执行真实工具。AI Age

---

## 完美世界 图像算法 一面面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2024-08-28 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/0842d19d004f494f90f9008bfcdd8cd9)

30分钟
python web开发框架了解吗？比如fast api？
一致性蒸馏了解吗？
分数扩散模型了解吗？
代码：三数之和
 #完美世界# #秋招# #面经# #算法#

---

## 完美世界一面 暑期 推荐算法 4.3

来源：牛客网 ｜ 类型：面经 ｜ 发布：2024-04-03 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/acb9dcd6bc064f0aba043f65bd2acd9f)

1.code
最长公共子序列，不仅要求长度，还要求出其中任意一个序列是什么，秒了

2.项目
详细问项目，没有扣非常细的细节
有了解过双塔模型的结构吗
为什么不能user和item提前交叉，那这个缺点，有什么方式可以改进吗
双塔模型线上服务是怎样的

3.八股
Transformer架构，encoder和decoder有什么区别吗
NDCG指标知道吗
有了解wide & deep和deepfm吗，这俩有什么区别
MMOE了解吗，说一下架构以及改进历史
ESMM这个多任务了解吗，和MMOE的区别是啥
Adam优化器如何做的

4.反问
组里是做游戏社区的推荐和一个交友app的推荐，base北京，一共两轮技术，一轮领导，一轮hr面

——————————————————————————————————————
秒过，面完30分钟内收到二面通知

---

## 机器学习面试中常见问题整理

来源：掘金 ｜ 类型：面经 ｜ 发布：2024-03-11 ｜ [原文链接](https://juejin.cn/post/7344625552668196898)

机器学习（ML）作为目前一个比较火领域，提供了许多有趣且高薪的工作和机会。 无论你是刚刚踏入机器学习领域的新手，还是已经积累了一定经验的从业者，面试都是检验你技能和知识的重要环节。本文将梳理一些常见的

---

## 完美世界 算法工程师 一面凉经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-10-11 ｜ [原文链接](https://www.nowcoder.com/discuss/541569394246250496)

面试岗位：推荐算法

 面试时间：23/08/23

 面试时长：50min

 面试内容：

 自我介绍

 实习工作介绍

 推荐算法召回算法有哪些、精排算法有哪些

 attention介绍

 transformer结构，decoder和encoder的区别

 Adam优化器介绍

 编程题：最长公共子序列

 反问：对校招生要求：最好有推荐算法的实习经历

 

 总结：更看重经历的匹配，要求有推荐算法经历

---

## 完美世界推荐算法

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-09-27 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/6e46c660c0b34178adf83506d87f985f)

9月，一面即挂，女面试官
主要围绕实习和论文，
ndcg指标， mrr指标
adam优化器
deepfm 较wide& Deep 的升级，问除了lr替换成fm还有什么
mmoe、essm、ple、star 吟唱
谈谈attention
dssm缺点以及解决方案
bagging ， boosting
手撕1：两个字符串的最长公共子序列， 秒
手撕2：返回 array1和array2 中两个长度相同的非空子序列的最大点积和对应的子序列本身， 类似手撕1
反问问了一下业务

第二天起来：暂不匹配

---

## 完美世界 推荐算法 一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-09-20 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/d418e0a75a224eceba8596c3572fe9a8)

40分钟（因为手撕没复习到，直接做了几分钟就放弃了，所以算凉经）
自我介绍
两篇论文分别介绍（推荐和社交网络）
有没有考虑过结合推荐和社交网络的方向
推荐系统的双塔召回模型，Wide&Deep排序模型的原理
Attention和Transformer的原理
Adam优化器的原理
激活函数sigmoid和Relu的特点和区别
手撕：最长公共子序列（leetcode才开始没多久，后果自负）

---

## 完美世界推荐算法

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-09-16 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/ddaa16500f364aef9f310edc365602f8)

09.14一面即挂
聊得挺好的，是很温柔也是目前遇到的唯一一个女面试官
主要围绕项目，问得不算特别深入
手撕最长重复子序列撕了一半（只求了长度没求出来子序列具体是什么）
反问问了一下业务，用户量，还有怎么对于非科班有没有什么建议之类的，安慰我让我自信一点，代码还不错（？），基础知识也比较扎实（？）

第二天起来：暂不匹配

---

## 完美世界面试

来源：牛客网 ｜ 类型：面经 ｜ 发布：2022-10-18 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/723742a7016543d0816766da1e735e8d)

完美世界昨天约面，语音算法岗，不是自己投的也没有笔试，今天面完了，会是kpi吗 
 #校招# #秋招# #面经#

---

## 完美世界算法笔试

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-09-27 ｜ [原文链接](https://www.nowcoder.com/discuss/353155605433098240)

怎么没人讨论，我看连面经都没有？

---

## 【2017秋季校园招聘笔经面经专题汇总】

来源：牛客网 ｜ 类型：面经 ｜ 发布：2016-09-26 ｜ [原文链接](https://www.nowcoder.com/discuss/353153934367858688)

本文的知乎链接： https://www.zhihu.com/question/29693016/answer/130237090 

 
 下面活动也已经结束了，奖品都已经发放出去~

 
 

 
 2017秋招进行时，牛妹特意为大家开放2017秋招面经专栏，同时面经活动也正在进行中，欢迎大家参与~~活动详情戳： http://www.nowcoder.com/discuss/11873?type=0&order=0&pos=4&page=1 

 
 因为内容较多，牛妹不能一下子编辑完，部分链接可能点击不了，牛妹会持续更新~~~如果有符合要求的想被收录进来的留言帖子就好哦

 
 牛妹分别以公司和岗位来分类，方便大家查看~

 
 

 
 

 
 所有拿到offer的牛牛可以进群牛客牛人群 575651946

 
 

 
 以公司分类

 
 百度

 
 不忘技术初心，静候百度佳音 http://www.nowcoder.com/discuss/12455?type=0&order=0&pos=18&page=1 

 
 技术菜鸟进百度三面-测试开发 http://www.nowcoder.com/discuss/12634 

 
 百度二面 http://www.nowcoder.com/discuss/12614?type=0&order=3&pos=28&page=1 

 
 百度面经：谨以此纪念五挂百度 http://www.nowcoder.com/discuss/12527?type=0&order=3&pos=117&page=2 

 
 百度开发测试面经 http://www.nowcoder.com/discuss/12497?type=0&order=3&pos=156&page=1 

 
 新鲜的百度一二三面面经 http://www.nowcoder.com/discuss/12475?type=0&order=3&pos=176&page=1 

 
 西安百度软件研发面经 http://www.nowcoder.com/discuss/12420?type=0&order=3&pos=229&page=1 

 
 百度前端三面面经+百度外卖一二面面经（武汉） http://www.nowcoder.com/discuss/12392?type=0&order=3&pos=255&page=1 

 
 百度一面 机器学习/数据挖掘 http://www.nowcoder.com/discuss/12379?type=0&order=3&pos=268&page=1 

 
 百度三面，Android研发，求面经，求求求！！附一二面面经 http://www.nowcoder.com/discuss/12369?type=0&order=3&pos=280&page=1 

 
 百度面经 http://www.nowcoder.com/discuss/12239?type=0&order=3&pos=401&page=1 

 
 百度三面热乎的面经，之前京东和完美的面经有空再补吧 http://www.nowcoder.com/discuss/12194?type=0&order=3&pos=442&page=1 

 
 北京百度C++一面二面经验 http://www.nowcoder.com/discuss/12094?type=0&order=3&pos=531&page=1 

 
 百度机器学习岗位123面面经 http://www.nowcoder.com/discuss/12091?type=0&order=3&pos=534&page=1 

 
 霸面百度，热乎的测试工程师面经(一二技术面) http://www.nowcoder.com/discuss/11760?type=0&order=3&pos=833&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/11682?type=0&order=3&pos=910&page=1 

 
 百度基础平台研发面试题，一面 二面。 http://www.nowcoder.com/discuss/11596?type=0&order=3&pos=1001&page=1 

 
 百度客户端一面 http://www.nowcoder.com/discuss/11576?type=0&order=3&pos=1020&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/11507?type=0&order=3&pos=1084&page=1 

 
 百度123面面经 http://www.nowcoder.com/discuss/11492?type=0&order=3&pos=1099&page=1 

 
 百度面试题 http://www.nowcoder.com/discuss/11284?type=0&order=3&pos=1286&page=1 

 
 某度三面，给面试官里里外外摸了一个半小时！😂😂 http://www.nowcoder.com/discuss/11074?type=0&order=3&pos=1486&page=1 

 
 Andriod百度一面面经 http://www.nowcoder.com/discuss/11058?type=0&order=3&pos=1501&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/10952?type=0&order=3&pos=1592&page=1 

 
 百度一面面经 http://www.nowcoder.com/discuss/10939?type=0&order=3&pos=1605&page=1 

 
 新鲜出炉的百度校招数据库岗位面经 http://www.nowcoder.com/discuss/10893?type=0&order=3&pos=1651&page=1 

 
 百度一面已面完 面完的过来聊聊 http://www.nowcoder.com/discuss/10764?type=0&order=3&pos=1773&page=1 

 
 百度 北京 机器学习/数据挖掘 提前批 http://www.nowcoder.com/discuss/9970?type=0&order=3&pos=2482&page=1 

 
 百度一二面面筋以及视频面是什么状况？ http://www.nowcoder.com/discuss/8038?type=0&order=3&pos=4216&page=1 

 
 百度运维部门数据库岗位 http://www.nowcoder.com/discuss/7942?type=0&order=3&pos=4300&page=1 

 
 百度运维面经 http://www.nowcoder.com/discuss/7707?type=0&order=3&pos=4502&page=1 

 
 百度网页搜索部三次面试面经 http://www.nowcoder.com/discuss/7654?type=0&order=3&pos=4548&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 腾讯二面三面、百度二面三面面经 http://www.nowcoder.com/discuss/12083?type=0&order=3&pos=542&page=1 

 
 分享面试历程 -- 海康 百度 华为 http://www.nowcoder.com/discuss/11894?type=0&order=3&pos=712&page=1 

 
 前端面试经验分享 http://www.nowcoder.com/discuss/11930?type=0&order=3&pos=680&page=1 

 
 阿里、百度、腾讯、华为面经（阿里、百度已拿、华为待发） http://www.nowcoder.com/discuss/11495?type=0&order=3&pos=1096&page=3 

 
 2016秋招网易、百度、腾讯面经（更新中） http://www.nowcoder.com/discuss/11485?type=0&order=3&pos=1106&page=1 

 
 看了这么多面经，发一下我的腾讯百度一面面经 http://www.nowcoder.com/discuss/11271?type=0&order=3&pos=1300&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 百度开发测试（补招）面试经历 https://www.nowcoder.com/discuss/19675?type=2&order=3&pos=19&page=1 
 

 
 分享一波前端面经,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 
 

 
 我的2017校招总结+经验分享（巨长慎入） https://www.nowcoder.com/discuss/19487?type=2&order=3&pos=26&page=1 
 

 
 Android面试经验 https://www.nowcoder.com/discuss/19241?type=2&order=3&pos=36&page=1 
 

 
 我的秋招总结 https://www.nowcoder.com/discuss/18660?type=2&order=3&pos=49&page=1 
 

 
 前端妹子的秋招总结 https://www.nowcoder.com/discuss/18530?type=2&order=3&pos=55&page=1 
 

 
 我的2017年校招历程 https://www.nowcoder.com/discuss/17647?type=2&order=3&pos=74&page=1 
 

 
 【牛客访谈02期】a.out：面过15家，我搞懂了面试套路 https://www.nowcoder.com/discuss/17020?type=2&order=3&pos=85&page=2 
 

 
 百度机器学习数据挖掘 https://www.nowcoder.com/discuss/16025?type=2&order=3&pos=106&page=1 
 

 
 【一只渣硕算法菜鸟的面经】百度 +京东 offer https://www.nowcoder.com/discuss/15615?type=2&order=3&pos=112&page=1 
 

 
 百度软件开发面经 https://www.nowcoder.com/discuss/15462?type=2&order=3&pos=115&page=1 
 

 
 【数据挖掘面经】腾讯 +百度+华为（均拿到sp offer） https://www.nowcoder.com/discuss/15168?type=2&order=3&pos=117&page=3 
 

 
 回馈牛客，中兴 +华为+涂鸦+去哪儿网+百度外卖 https://www.nowcoder.com/discuss/15059?type=2&order=3&pos=119&page=1 
 

 
 Android面经-百度、腾讯、网易、360、去哪网面经 https://www.nowcoder.com/discuss/14852?type=2&order=3&pos=134&page=1 
 

 
 新鲜出炉的百度外卖面经 https://www.nowcoder.com/discuss/14679?type=2&order=3&pos=137&page=1 
 

 
 百度 +腾讯+华为+美团，已定TX https://www.nowcoder.com/discuss/14667?type=2&order=3&pos=138&page=1 
 

 
 拿到阿里、百度、美团、华为 offter后的一些想法 https://www.nowcoder.com/discuss/14443?type=2&order=3&pos=144&page=2 
 

 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 百度面经（已 get offer） https://www.nowcoder.com/discuss/13857?type=2&order=3&pos=160&page=1 
 

 
 找工作的一个半月（ B+T+猪厂+菊厂的面经） https://www.nowcoder.com/discuss/13881?type=2&order=3&pos=158&page=1 
 

 
 腾讯

 
 腾讯哈尔滨面经（MIG部门Android开发） http://www.nowcoder.com/discuss/12114?type=0&order=3&pos=513&page=1 

 
 腾讯一面面经 http://www.nowcoder.com/discuss/11427?type=0&order=3&pos=1157&page=1 

 
 腾讯TST内推2+4面 http://www.nowcoder.com/discuss/11242?type=0&order=3&pos=1326&page=1 

 
 腾讯一面，攒人品！ http://www.nowcoder.com/discuss/11197?type=0&order=3&pos=1369&page=1 

 
 又面了一次sng http://www.nowcoder.com/discuss/7862?type=0&order=3&pos=4360&page=1 

 
 腾讯二面三面、百度二面三面面经 http://www.nowcoder.com/discuss/12083?type=0&order=3&pos=542&page=1 

 
 Android开发 校招面试经验 2016 网易、阿里、腾讯 http://www.nowcoder.com/discuss/11817?type=0&order=3&pos=784&page=1 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 滴滴腾讯算法岗面经分享 http://www.nowcoder.com/discuss/11604?type=0&order=3&pos=993&page=1 

 
 滴滴，美团点评，腾讯一面面经 http://www.nowcoder.com/discuss/11584?type=0&order=3&pos=1013&page=1 

 
 阿里、百度、腾讯、华为面经（阿里、百度已拿、华为待发） http://www.nowcoder.com/discuss/11495?type=0&order=3&pos=1096&page=3 

 
 2016秋招网易、百度、腾讯面经（更新中） http://www.nowcoder.com/discuss/11485?type=0&order=3&pos=1106&page=1 

 
 看了这么多面经，发一下我的腾讯百度一面面经 http://www.nowcoder.com/discuss/11271?type=0&order=3&pos=1300&page=1 

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 一周来的面试面经 http://www.nowcoder.com/discuss/9330 

 
 数据挖掘/数据研发面经分享 http://www.nowcoder.com/discuss/8328?type=0&order=3&pos=3963&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 非 211本CS应届求职路 https://www.nowcoder.com/discuss/19902?type=2&order=3&pos=13&page=1 
 

 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 分享一波前端面经,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 我的2017校招总结+经验分享（巨长慎入） https://www.nowcoder.com/discuss/19487?type=2&order=3&pos=26&page=1 
 

 
 Android面试经验 https://www.nowcoder.com/discuss/19241?type=2&order=3&pos=36&page=1 
 

 
 腾讯 --阅文集团2017校招 android开发岗 https://www.nowcoder.com/discuss/18837?type=2&order=3&pos=45&page=1 
 

 
 我的秋招总结 https://www.nowcoder.com/discuss/18660?type=2&order=3&pos=49&page=1 
 

 
 前端妹子的秋招总结 https://www.nowcoder.com/discuss/18530?type=2&order=3&pos=55&page=1 
 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东+七牛云） https://www.nowcoder.com/discuss/12173?type=2&order=0&pos=15&page=1 
 

 
 网易腾讯华为深信服WAP面试经历 https://www.nowcoder.com/discuss/16309?type=2&order=3&pos=100&page=1 
 

 
 【数据挖掘面经】腾讯 +百度+华为（均拿到sp offer） https://www.nowcoder.com/discuss/15168?type=2&order=3&pos=117&page=3 
 

 
 【面经】阿里+腾讯+网易游戏面经（均已拿offer） https://www.nowcoder.com/discuss/14953?type=2&order=3&pos=127&page=1 
 

 
 Android面经-百度、腾讯、网易、360、去哪网面经 https://www.nowcoder.com/discuss/14852?type=2&order=3&pos=134&page=1 
 

 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 面经续： 360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 找工作的一个半月（ B+T+猪厂+菊厂的面经） https://www.nowcoder.com/discuss/13881?type=2&order=3&pos=158&page=1 
 

 
 阿里

 
 阿里JAVA开发校招笔试 很好很强大 http://www.nowcoder.com/discuss/9149?type=0&order=3&pos=3230&page=1 

 
 阿里校招笔试前端题目，你还记得吗？ http://www.nowcoder.com/discuss/8803?type=0&order=3&pos=3541&page=1 

 
 阿里四面面经 http://www.nowcoder.com/discuss/8343?type=0&order=3&pos=3950&page=1 

 
 记录一个学渣参加的面试 http://www.nowcoder.com/discuss/7770?type=0&order=3&pos=4446&page=1 

 
 蚂蚁金服C++一面 http://www.nowcoder.com/discuss/7708?type=0&order=3&pos=4501&page=1 

 
 校招季一路走来面经分享 http://www.nowcoder.com/discuss/12393?type=0&order=3&pos=254&page=1 

 
 Android开发 校招面试经验 2016 网易、阿里、腾讯 http://www.nowcoder.com/discuss/11817?type=0&order=3&pos=784&page=1 

 
 网易+阿里内推面经 http://www.nowcoder.com/discuss/11971?type=0&order=3&pos=643&page=1 

 
 2017秋招互联网内推面经（华为，搜狐，阿里，网易） http://www.nowcoder.com/discuss/12476 

 
 阿里、百度、腾讯、华为面经（阿里、百度已拿、华为待发） http://www.nowcoder.com/discuss/11495?type=0&order=3&pos=1096&page=3 

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 好未来(已拿offer)+ CVTE(3面通过) http://www.nowcoder.com/discuss/9855?type=0&order=3&pos=2589&page=2 

 
 数据挖掘/数据研发面经分享 http://www.nowcoder.com/discuss/8328?type=0&order=3&pos=3963&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 非 211本CS应届求职路 https://www.nowcoder.com/discuss/19902?type=2&order=3&pos=13&page=1 
 

 
 我的2016笔试面试经验(送给下一届的学弟学妹们) https://www.nowcoder.com/discuss/18460?type=2&order=3&pos=57&page=2 
 

 
 校招的一些面试经历希望对有需要的小伙伴一点帮助 https://www.nowcoder.com/discuss/20539?type=2&order=0&pos=8&page=1 
 

 
 校招季一路走来面经分享 https://www.nowcoder.com/discuss/12393?type=2&order=0&pos=13&page=1 【面经】阿里 +腾讯+网易游戏面经（均已拿offer） https://www.nowcoder.com/discuss/14953?type=2&order=3&pos=127&page=1 
 

 
 拿到阿里、百度、美团、华为 offter后的一些想法 https://www.nowcoder.com/discuss/14443?type=2&order=3&pos=144&page=2 
 

 
 
 

 
 京东

 
 iOS移动客户端开发 京东一二面面经 坐标上海 http://www.nowcoder.com/discuss/11392?type=0&order=3&pos=1189&page=1 

 
 京东 android 一二面面经 http://www.nowcoder.com/discuss/11340?type=0&order=3&pos=1235&page=1 

 
 京东Java研发（1面+2面） http://www.nowcoder.com/discuss/11185?type=0&order=3&pos=1380&page=1 

 
 武汉京东一面面经 http://www.nowcoder.com/discuss/11040?type=0&order=3&pos=1517&page=1 

 
 JD(北京)复试 http://www.nowcoder.com/discuss/9700?type=0&order=3&pos=2730&page=1 

 
 谈谈我那的京东面试，伤心 http://www.nowcoder.com/discuss/9673?type=0&order=3&pos=2755&page=1 

 
 京东一面经验分享 http://www.nowcoder.com/discuss/9497?type=0&order=3&pos=2909&page=1 

 
 京东校招一面 http://www.nowcoder.com/discuss/9311?type=0&order=3&pos=3081&page=1 

 
 京东一面面经 http://www.nowcoder.com/discuss/9270?type=0&order=3&pos=3115&page=1 

 
 内推京东金融算法工程师 http://www.nowcoder.com/discuss/7906?type=0&order=3&pos=4325&page=1 

 
 校招季一路走来面经分享 http://www.nowcoder.com/discuss/12393?type=0&order=3&pos=254&page=1 

 
 前端面试经验分享 http://www.nowcoder.com/discuss/11930?type=0&order=3&pos=680&page=1 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东+七牛云） https://www.nowcoder.com/discuss/12173?type=2&order=0&pos=15&page=1 
 

 
 我 的 求职总结 https://www.nowcoder.com/discuss/17746?type=2&order=3&pos=72&page=1 
 

 
 测试开发工程师面经 https://www.nowcoder.com/discuss/16476?type=2&order=3&pos=96&page=1 
 

 
 【一只渣硕算法菜鸟的面经】百度+京东 offer https://www.nowcoder.com/discuss/15615?type=2&order=3&pos=112&page=1 
 

 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 求职（实习 +校招），成也多疑，败也多疑 https://www.nowcoder.com/discuss/13993?type=2&order=3&pos=155&page=1 
 

 
 面经续：360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 58同城

 
 58测试面经 http://www.nowcoder.com/discuss/11256?type=0&order=3&pos=1313&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 前端面试经验分享 http://www.nowcoder.com/discuss/11930?type=0&order=3&pos=680&page=1 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 
 分享一波前端面经,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 58测试一二面视频面试 https://www.nowcoder.com/discuss/17579?type=2&order=3&pos=75&page=1 
 

 
 2017校招总结 https://www.nowcoder.com/discuss/13823?type=2&order=3&pos=163&page=1 
 

 
 深信服

 
 深信服一面面经 http://www.nowcoder.com/discuss/12217?type=0&order=3&pos=422&page=1 

 
 
 失败的深信服一面 https://www.nowcoder.com/discuss/19057?type=2&order=3&pos=40&page=1 
 

 
 真·学渣的秋招总结 https://www.nowcoder.com/discuss/18518?type=2&order=3&pos=56&page=2 
 

 
 我的 2017年校招历程 https://www.nowcoder.com/discuss/17647?type=2&order=3&pos=74&page=1 
 

 
 网易 腾讯 华为 深信服 WAP面试经历 https://www.nowcoder.com/discuss/16309?type=2&order=3&pos=100&page=1 
 

 
 网易互联网

 
 9.23 网易互联网--Android开发--成都 攒人品 http://www.nowcoder.com/discuss/11994?type=0&order=3&pos=620&page=1 

 
 网易秋招前端，面试问题分享！ http://www.nowcoder.com/discuss/11056?type=0&order=3&pos=1503&page=1 

 
 分享网易面试的几个题目 - iOS开发 http://www.nowcoder.com/discuss/10814?type=0&order=3&pos=1725&page=1 

 
 网易测试二面 http://www.nowcoder.com/discuss/8435?type=0&order=3&pos=3868&page=1 

 
 网易杭研，Java工程师，面经，已拿offer http://www.nowcoder.com/discuss/8340?type=0&order=3&pos=3953&page=1 

 
 网易前端 http://www.nowcoder.com/discuss/8309?type=0&order=3&pos=3981&page=1 

 
 网易杭研Android http://www.nowcoder.com/discuss/8080?type=0&order=3&pos=4178&page=1 

 
 新鲜出炉的网易乐得数据库岗位HR面 http://www.nowcoder.com/discuss/7797?type=0&order=3&pos=4422&page=1 

 
 网易Java研发面经 http://www.nowcoder.com/discuss/7765?type=0&order=3&pos=4450&page=1 

 
 面经】一面+二面+HR面【网易内推】【java开发工程师】 http://www.nowcoder.com/discuss/7601?type=0&order=3&pos=4599&page=1 

 
 【面经】8月19日网易内推 - 前端面经【已拿offer】 http://www.nowcoder.com/discuss/7600?type=0&order=3&pos=4600&page=2 

 
 网易互联网Java内推面试经验-19号 http://www.nowcoder.com/discuss/7565?type=0&order=3&pos=4629&page=1 

 
 网易杭研院Android开发二面已跪 http://www.nowcoder.com/discuss/7557?type=0&order=3&pos=4636&page=1 

 
 网易杭研院-互联网 iOS一面跪了 http://www.nowcoder.com/discuss/7547?type=0&order=3&pos=4643&page=1 

 
 网易测开面试经历 http://www.nowcoder.com/discuss/7544?type=0&order=3&pos=4645&page=1 

 
 网易内推测试岗面经 http://www.nowcoder.com/discuss/7534?type=0&order=3&pos=4652&page=1 

 
 网易内推测试开发岗面试经历 http://www.nowcoder.com/discuss/7531?type=0&order=3&pos=4655&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 Android开发 校招面试经验 2016 网易、阿里、腾讯 http://www.nowcoder.com/discuss/11817?type=0&order=3&pos=784&page=1 

 
 网易+阿里内推面经 http://www.nowcoder.com/discuss/11971?type=0&order=3&pos=643&page=1 

 
 2017秋招互联网内推面经（华为，搜狐，阿里，网易） http://www.nowcoder.com/discuss/12476 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 iOS，美团三面（跪），百度三面（希望有offer），成都 http://www.nowcoder.com/discuss/11597?type=0&order=3&pos=1000&page=1 

 
 2016秋招网易、百度、腾讯面经（更新中） http://www.nowcoder.com/discuss/11485?type=0&order=3&pos=1106&page=1 

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 美团，网易iOS随便说点 http://www.nowcoder.com/discuss/11072?type=0&order=3&pos=1488&page=1 

 
 数据分析师 网易/微店 已拿offer http://www.nowcoder.com/discuss/8482?type=0&order=3&pos=3827&page=1 

 
 数据挖掘/数据研发面经分享 http://www.nowcoder.com/discuss/8328?type=0&order=3&pos=3963&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 非 211本CS应届求职路 https://www.nowcoder.com/discuss/19902?type=2&order=3&pos=13&page=1 
 

 
 回馈牛客 - 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 非计算机专业的秋招之路 https://www.nowcoder.com/discuss/18612?type=2&order=3&pos=51&page=2 
 

 
 校招的一些面试经历希望对有需要的小伙伴一点帮助 https://www.nowcoder.com/discuss/20539?type=2&order=0&pos=8&page=1 
 

 
 我的求职总结 https://www.nowcoder.com/discuss/17746?type=2&order=3&pos=72&page=1 
 

 
 测试开发工程师面经 https://www.nowcoder.com/discuss/16476?type=2&order=3&pos=96&page=1 
 

 
 网易腾讯华为深信服WAP面试经历 https://www.nowcoder.com/discuss/16309?type=2&order=3&pos=100&page=1 
 

 
 【面经】阿里+腾讯+网易游戏面经（均已拿offer） https://www.nowcoder.com/discuss/14953?type=2&order=3&pos=127&page=1 
 

 
 Android面经-百度、腾讯、网易、360、去哪网面经 https://www.nowcoder.com/discuss/14852?type=2&order=3&pos=134&page=1 
 

 
 

 
 华为

 
 迟到的华为面经 http://www.nowcoder.com/discuss/9853?type=0&order=4&pos=15&page=2 

 
 2017年校招【京东面经】 哈尔滨站 http://www.nowcoder.com/discuss/12514?type=0&order=3&pos=137&page=1 

 
 武汉华为一面、二面心路历程 http://www.nowcoder.com/discuss/12011?type=0&order=3&pos=606&page=1 

 
 迟来的武汉华为面经 http://www.nowcoder.com/discuss/11836?type=0&order=3&pos=766&page=1 

 
 华为霸面的心路历程 http://www.nowcoder.com/discuss/11774 

 
 华为Android岗，第一次面试。攒人品。。 http://www.nowcoder.com/discuss/10695?type=0&order=3&pos=1835&page=1 

 
 华为28号粤港澳招聘面经 http://www.nowcoder.com/discuss/8051?type=0&order=3&pos=4204&page=1 

 
 【面经】技术面+综合面【华为内推】【IT应用软件开发】 http://www.nowcoder.com/discuss/7789?type=0&order=3&pos=4428&page=1 

 
 23号华为面经 http://www.nowcoder.com/discuss/7778?type=0&order=3&pos=4438&page=1 

 
 华为面试感觉有点坑啊 http://www.nowcoder.com/discuss/7768?type=0&order=3&pos=4448&page=2 

 
 迟到的华为技术岗面经 http://www.nowcoder.com/discuss/7681?type=0&order=3&pos=4524&page=2 

 
 华为优招面经—干货 http://www.nowcoder.com/discuss/7624?type=0&order=3&pos=4576&page=1 

 
 分享面试历程 -- 海康 百度 华为 http://www.nowcoder.com/discuss/11894?type=0&order=3&pos=712&page=1 

 
 前端面试经验分享 http://www.nowcoder.com/discuss/11930?type=0&order=3&pos=680&page=1 

 
 2017秋招互联网内推面经（华为，搜狐，阿里，网易） http://www.nowcoder.com/discuss/12476 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 阿里、百度、腾讯、华为面经（阿里、百度已拿、华为待发） http://www.nowcoder.com/discuss/11495?type=0&order=3&pos=1096&page=3 

 
 
 非211本CS应届求职路 https://www.nowcoder.com/discuss/19902?type=2&order=3&pos=13&page=1 
 

 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 
 

 
 Android面试经验 https://www.nowcoder.com/discuss/19241?type=2&order=3&pos=36&page=1 
 

 
 来自一个渣渣的求职之路，大神绕道 https://www.nowcoder.com/discuss/18794?type=2&order=3&pos=46&page=1 
 

 
 校招的一些面试经历希望对有需要的小伙伴一点帮助 https://www.nowcoder.com/discuss/20539?type=2&order=0&pos=8&page=1 
 

 
 华为 28号粤港澳招聘面经 https://www.nowcoder.com/discuss/8051?type=2&order=0&pos=12&page=1 
 

 
 校招总结~ https://www.nowcoder.com/discuss/17501?type=2&order=3&pos=77&page=1 
 

 
 【牛客访谈02期】a.out：面过15家，我搞懂了面试套路 https://www.nowcoder.com/discuss/17020?type=2&order=3&pos=85&page=2 
 

 
 测试开发工程师面经 https://www.nowcoder.com/discuss/16476?type=2&order=3&pos=96&page=1 
 

 
 网易 腾讯华为深信服WAP面试经历 https://www.nowcoder.com/discuss/16309?type=2&order=3&pos=100&page=1 
 

 
 华为 2017优招北京时间线 https://www.nowcoder.com/discuss/16230?type=2&order=3&pos=102&page=1 
 

 
 华为 offer https://www.nowcoder.com/discuss/16119?type=2&order=3&pos=104&page=1 
 

 
 【数据挖掘面经】腾讯 +百度+华为（均拿到sp offer） https://www.nowcoder.com/discuss/15168?type=2&order=3&pos=117&page=3 
 

 
 回馈牛客，中兴 +华为+涂鸦+去哪儿网+百度外卖 https://www.nowcoder.com/discuss/15059?type=2&order=3&pos=119&page=1 
 

 
 华为面经（拿到 offer）献给共同坚持的朋友 https://www.nowcoder.com/discuss/14981?type=2&order=3&pos=121&page=1 
 

 
 百度+腾讯+华为+美团，已定TX https://www.nowcoder.com/discuss/14667?type=2&order=3&pos=138&page=1 
 

 
 热腾腾的面经来了： 360、欢聚时代的测试开发 华为C++开发 https://www.nowcoder.com/discuss/14619?type=2&order=3&pos=139&page=1 
 

 
 拿到阿里、百度、美团、华为 offter后的一些想法 https://www.nowcoder.com/discuss/14443?type=2&order=3&pos=144&page=2 
 

 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 面经续：360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 搜狐

 
 2017秋招互联网内推面经（华为，搜狐，阿里，网易） http://www.nowcoder.com/discuss/12476 

 
 
 
 前端妹子的秋招总结 https://www.nowcoder.com/discuss/18530?type=2&order=3&pos=55&page=1 
 

 
 面经续：360华为阿里腾讯京东小米搜狐滴滴一点资讯微店 https://www.nowcoder.com/discuss/13902 
 

 
 

 
 
 人人
 

 
 
 Android面试经验 https://www.nowcoder.com/discuss/19241?type=2&order=3&pos=36&page=1 
 

 
 乐视

 
 新鲜出炉的乐视面经 http://www.nowcoder.com/discuss/12003?type=0&order=3&pos=613&page=1 

 
 乐视java（1面+2面） http://www.nowcoder.com/discuss/11960?type=0&order=3&pos=653&page=1 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 远景能源

 
 热乎的面经之“远景能源”2017校园招聘 http://www.nowcoder.com/discuss/9800?type=0&order=3&pos=2639&page=1 

 
 招行

 
 招行网络（应用软件开发） http://www.nowcoder.com/discuss/12262?type=0&order=3&pos=379&page=1 

 
 招银网络科技电话面 http://www.nowcoder.com/discuss/12063?type=0&order=3&pos=559&page=1 

 
 弱弱的发一下招银电面攒人品 http://www.nowcoder.com/discuss/11286?type=0&order=3&pos=1284&page=1 

 
 终于等到招行一面 http://www.nowcoder.com/discuss/11221?type=0&order=3&pos=1345&page=1 

 
 招银一面 http://www.nowcoder.com/discuss/11213?type=0&order=3&pos=1354&page=1 

 
 招银一面 http://www.nowcoder.com/discuss/11198?type=0&order=3&pos=1368&page=1 

 
 招银电面 http://www.nowcoder.com/discuss/11183?type=0&order=3&pos=1382&page=1 

 
 招银一面（Android开发） http://www.nowcoder.com/discuss/11168?type=0&order=3&pos=1396&page=1 

 
 招银网络科技一面，攒人品 http://www.nowcoder.com/discuss/11069?type=0&order=3&pos=1491&page=1 

 
 招银网络一面...（好像是按照成绩进行面试的..） http://www.nowcoder.com/discuss/11020?type=0&order=3&pos=1537&page=1 

 
 招银网络一面 http://www.nowcoder.com/discuss/11013?type=0&order=3&pos=1543&page=1 

 
 招银终于打电话来了，面经分享 http://www.nowcoder.com/discuss/10977?type=0&order=3&pos=1573&page=1 

 
 招行软银电话面经 http://www.nowcoder.com/discuss/10963?type=0&order=3&pos=1584&page=1 

 
 招银一面，海量数据排序根据第一列排序问题 http://www.nowcoder.com/discuss/10940 

 
 招银科技一面 c++ http://www.nowcoder.com/discuss/10901?type=0&order=3&pos=1643&page=1 

 
 招银科技一面 http://www.nowcoder.com/discuss/10884?type=0&order=3&pos=1658&page=1 

 
 招银网络一面 http://www.nowcoder.com/discuss/10879?type=0&order=3&pos=1663&page=1 

 
 招银科技电话一面面经 http://www.nowcoder.com/discuss/10425?type=0&order=3&pos=2081&page=2 

 
 网易游戏

 
 网易雷火线下笔试 http://www.nowcoder.com/discuss/10560?type=0&order=3&pos=1957&page=1 

 
 完美世界、网易游戏面经 http://www.nowcoder.com/discuss/12161?type=0&order=3&pos=473&page=1 

 
 

 
 

 
 
 今日头条
 

 
 
 我的实习 offer之路 https://www.nowcoder.com/discuss/20294?type=2&order=3&pos=7&page=1 
 

 
 今日头条测试工程师二面 https://www.nowcoder.com/discuss/19787?type=2&order=3&pos=14&page=1 
 

 
 回馈牛客 - 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 猎豹 &今日头条测试开发一面 https://www.nowcoder.com/discuss/19526?type=2&order=3&pos=25&page=1 
 

 
 我的 2017校招总结+经验分享（巨长慎入） https://www.nowcoder.com/discuss/19487?type=2&order=3&pos=26&page=1 
 

 
 头条美团 nlp方面面经 https://www.nowcoder.com/discuss/17306?type=2&order=3&pos=80&page=1 
 

 
 今日头条面试心里 0把握心想肯定会受挫 https://www.nowcoder.com/discuss/15815?type=2&order=3&pos=109&page=1 
 

 
 

 
 

 
 完美

 
 完美Java一面 http://www.nowcoder.com/discuss/12249?type=0&order=3&pos=389&page=1 

 
 完美世界、网易游戏面经 http://www.nowcoder.com/discuss/12161?type=0&order=3&pos=473&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 完美公司笔试编程题 https://www.nowcoder.com/discuss/15496?type=2&order=3&pos=113&page=1 
 

 
 有道

 
 一周来的面试面经 http://www.nowcoder.com/discuss/9330 

 
 美图

 
 美图一面，二面 http://www.nowcoder.com/discuss/11983?type=0&order=3&pos=632&page=1 

 
 去哪儿网

 
 09.21 去哪网面经，已拿书面offer http://www.nowcoder.com/discuss/11291?type=0&order=3&pos=1280&page=1 

 
 去哪儿校招现场面面经 http://www.nowcoder.com/discuss/9296?type=0&order=3&pos=3092&page=1 

 
 
 Android面经-百度、腾讯、网易、360、去哪网面经 https://www.nowcoder.com/discuss/14852?type=2&order=3&pos=134&page=1 
 

 
 去哪儿 2016.10.10在线笔试writeup https://www.nowcoder.com/discuss/14611?type=2&order=3&pos=141&page=1 
 

 
 秋招面经 ---个人一点经验积累 https://www.nowcoder.com/discuss/14099?type=2&order=3&pos=152&page=1 
 

 
 去哪网 https://www.nowcoder.com/discuss/13843?type=2&order=3&pos=162&page=1 
 

 
 2017校招总结 https://www.nowcoder.com/discuss/13823?type=2&order=3&pos=163&page=1 
 

 
 携程

 
 分享携程笔试两道编程，AC(java版) http://www.nowcoder.com/discuss/10301?type=0&order=3&pos=2189&page=1 

 
 蘑菇街

 
 蘑菇街一面面经（后台开发） http://www.nowcoder.com/discuss/8036?type=0&order=3&pos=4217&page=1 

 
 数据挖掘/数据研发面经分享 http://www.nowcoder.com/discuss/8328?type=0&order=3&pos=3963&page=1 

 
 
 我的2017校招总结+经验分享（巨长慎入） https://www.nowcoder.com/discuss/19487?type=2&order=3&pos=26&page=1 
 

 
 

 

 
 美团点评

 
 西安，美团面经 java http://www.nowcoder.com/discuss/11319?type=0&order=3&pos=1254&page=1 

 
 一直在牛客作伸手党这么久，发点这两天美团面试攒攒人品 http://www.nowcoder.com/discuss/11237?type=0&order=3&pos=1330&page=1 

 
 南京美团面试--机器学习岗 http://www.nowcoder.com/discuss/11231?type=0&order=3&pos=1336&page=1 

 
 美团遇到的奇葩三面面试官 http://www.nowcoder.com/discuss/11219?type=0&order=3&pos=1346&page=1 

 
 美团面经（3面技术+一面HR） http://www.nowcoder.com/discuss/11099?type=0&order=3&pos=1461&page=1 

 
 【攒人品】美团面经-机器学习 http://www.nowcoder.com/discuss/10723?type=0&order=3&pos=1811&page=1 

 
 新鲜的美团面经，机器学习岗 http://www.nowcoder.com/discuss/10634?type=0&order=3&pos=1891&page=1 

 
 兄弟我分享一面面经 http://www.nowcoder.com/discuss/10628?type=0&order=3&pos=1897&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 校招季一路走来面经分享 http://www.nowcoder.com/discuss/12393?type=0&order=3&pos=254&page=1 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 iOS，美团三面（跪），百度三面（希望有offer），成都 http://www.nowcoder.com/discuss/11597?type=0&order=3&pos=1000&page=1 

 
 滴滴，美团点评，腾讯一面面经 http://www.nowcoder.com/discuss/11584?type=0&order=3&pos=1013&page=1 

 
 美团，网易iOS随便说点 http://www.nowcoder.com/discuss/11072?type=0&order=3&pos=1488&page=1 

 
 
 美团补招 https://www.nowcoder.com/discuss/19994?type=2&order=3&pos=11&page=1 
 

 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 分享一波前端面经,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 
 

 
 年级倒数 TOP20%的求职经验 https://www.nowcoder.com/discuss/18855?type=2&order=3&pos=44&page=1 
 

 
 秋招总结 https://www.nowcoder.com/discuss/18162?type=2&order=3&pos=60&page=1 
 

 
 校招季一路走来面经分享 https://www.nowcoder.com/discuss/12393?type=2&order=0&pos=13&page=1 
 

 
 我的求职总结 https://www.nowcoder.com/discuss/17746?type=2&order=3&pos=72&page=1 
 

 
 校招总结：美团点评 /滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 2017滴滴、美团面经 https://www.nowcoder.com/discuss/17471?type=2&order=3&pos=78&page=1 
 

 
 头条美团nlp方面面经 https://www.nowcoder.com/discuss/17306?type=2&order=3&pos=80&page=1 
 

 
 美团大众点评面试经验——后台开发 https://www.nowcoder.com/discuss/16893?type=2&order=3&pos=88&page=1 
 

 
 美团面经（面的晚 ...发的晚） https://www.nowcoder.com/discuss/16853?type=2&order=3&pos=89&page=1 
 

 
 美团机器学习一轮失败经验 https://www.nowcoder.com/discuss/16668?type=2&order=3&pos=91&page=1 
 

 
 美团点评前端 3面总结 https://www.nowcoder.com/discuss/16576?type=2&order=3&pos=94&page=1 
 

 
 测试开发工程师面经 https://www.nowcoder.com/discuss/16476?type=2&order=3&pos=96&page=1 
 

 
 百度 +腾讯+华为+美团，已定TX https://www.nowcoder.com/discuss/14667?type=2&order=3&pos=138&page=1 
 

 
 拿到阿里、百度、美团、华为 offter后的一些想法 https://www.nowcoder.com/discuss/14443?type=2&order=3&pos=144&page=2 
 

 
 大数据开发美团点评 4面拿到OFFER https://www.nowcoder.com/discuss/14251?type=2&order=3&pos=148&page=1 
 

 
 奇虎360

 
 2017技术一面 http://www.nowcoder.com/discuss/7955?type=0&order=3&pos=4289&page=1 

 
 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 校招总结：美团点评/滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 热腾腾的面经来了：360、欢聚时代的测试开发 华为C++开发 https://www.nowcoder.com/discuss/14619?type=2&order=3&pos=139&page=1 
 

 
 面经续： 360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 滴滴

 
 滴滴二面部分题目，分享下攒人品吧 http://www.nowcoder.com/discuss/9240?type=0&order=3&pos=3145&page=1 

 
 滴滴面试小感(基础菜只能怪自己。。。) http://www.nowcoder.com/discuss/8845?type=0&order=3&pos=3503&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 校招季一路走来面经分享 http://www.nowcoder.com/discuss/12393?type=0&order=3&pos=254&page=1 

 
 滴滴腾讯算法岗面经分享 http://www.nowcoder.com/discuss/11604?type=0&order=3&pos=993&page=1 

 
 滴滴，美团点评，腾讯一面面经 http://www.nowcoder.com/discuss/11584?type=0&order=3&pos=1013&page=1 

 
 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 
 

 
 一直想着好好来写篇面经来着，面试官不给机会 (摊手) https://www.nowcoder.com/discuss/18900?type=2&order=3&pos=43&page=1 
 

 
 运气流选手的秋招面经总结 https://www.nowcoder.com/discuss/18328?type=2&order=3&pos=58&page=1 
 

 
 校招季一路走来面经分享 https://www.nowcoder.com/discuss/12393?type=2&order=0&pos=13&page=1 
 

 
 校招总结：美团点评/滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 2017滴滴、美团面经 https://www.nowcoder.com/discuss/17471?type=2&order=3&pos=78&page=1 
 

 
 滴滴测试开发一二面面经 https://www.nowcoder.com/discuss/15926?type=2&order=3&pos=107&page=1 
 

 
 滴滴面试面经（一面到 HR面） https://www.nowcoder.com/discuss/14040?type=2&order=3&pos=153&page=1 
 

 
 面经续： 360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 涂鸦移动

 
 涂鸦移动一面面经 http://www.nowcoder.com/discuss/10427?type=0&order=3&pos=2079&page=1 

 
 创新工厂涂鸦移动内推面经 http://www.nowcoder.com/discuss/9545?type=0&order=3&pos=2870&page=1 

 
 创新工场_涂鸦移动面经 http://www.nowcoder.com/discuss/8199?type=0&order=3&pos=4079&page=1 

 
 
 蚂蚁金服
 

 
 
 分享一波前端面经,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 
 W AP
 

 
 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724?type=2&order=3&pos=15&page=1 
 

 
 网易 腾讯 华为 深信服 WAP面试经历 https://www.nowcoder.com/discuss/16309?type=2&order=3&pos=100&page=1 
 

 
 2016年10月15日WAP面试经过 https://www.nowcoder.com/discuss/15491?type=2&order=3&pos=114&page=1 
 

 
 
 

 
 
 网宿
 

 
 
 运气流选手的秋招面经总结 https://www.nowcoder.com/discuss/18328?type=2&order=3&pos=58&page=1 
 

 
 
 小米
 

 
 
 回馈牛客- 2017 校招不完全记录 https://www.nowcoder.com/discuss/19724 
 

 
 小米金融面试 https://www.nowcoder.com/discuss/16340?type=2&order=3&pos=99&page=1 
 

 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 面经续： 360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 
 谷歌
 

 
 
 我的2017校招总结+经验分享（巨长慎入） https://www.nowcoder.com/discuss/19487?type=2&order=3&pos=26&page=1 
 

 
 酷家乐

 
 酷家乐面经（已收到offer) http://www.nowcoder.com/discuss/9862?type=0&order=3&pos=2582&page=1 

 
 CVTE

 
 cvte 电话一面c++ http://www.nowcoder.com/discuss/11107?type=0&order=3&pos=1453&page=1 

 
 cvte面试经验 http://www.nowcoder.com/discuss/10015?type=0&order=3&pos=2445&page=1 

 
 CVTE 西安 java面经 http://www.nowcoder.com/discuss/9955?type=0&order=3&pos=2497&page=1 

 
 cvte笔试面试 http://www.nowcoder.com/discuss/9924?type=0&order=3&pos=2527&page=1 

 
 CVTE 西安站 安卓 一面 二面 发个面经赞赞人品 http://www.nowcoder.com/discuss/9733?type=0&order=3&pos=2698&page=1 

 
 9.12cvte一面 http://www.nowcoder.com/discuss/9656?type=0&order=3&pos=2771&page=1 

 
 CVTE面试全过程 http://www.nowcoder.com/discuss/9425?type=0&order=3&pos=2978&page=1 

 
 cvte安卓一面 http://www.nowcoder.com/discuss/9159?type=0&order=3&pos=3221&page=1 

 
 CVTE内推校招第一个Offer好突然 http://www.nowcoder.com/discuss/7932?type=0&order=3&pos=4308&page=3 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 好未来(已拿offer)+ CVTE(3面通过) http://www.nowcoder.com/discuss/9855?type=0&order=3&pos=2589&page=2 

 
 一周来的面试面经 http://www.nowcoder.com/discuss/9330 

 
 我的 2016笔试面试经验(送给下一届的学弟学妹们) https://www.nowcoder.com/discuss/18460?type=2&order=3&pos=57&page=2 

 
 渣渣养成记（中兴 +腾讯+CVTE+乐视+京东+七牛云） https://www.nowcoder.com/discuss/12173?type=2&order=0&pos=15&page=1 

 
 

 
 
 猎豹
 

 
 
 猎豹&今日头条测试开发一面 
 

 
 https://www.nowcoder.com/discuss/19526?type=2&order=3&pos=25&page=1 
 

 
 中兴

 
 中兴面试（技面+综面） http://www.nowcoder.com/discuss/11003?type=0&order=3&pos=1550&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 好未来

 
 武汉：说好的好未来面经，吐槽坑爹的HR面 http://www.nowcoder.com/discuss/8023?type=0&order=3&pos=4227&page=1 

 
 好未来三面面试经验-数据挖掘岗-武汉现场面 http://www.nowcoder.com/discuss/8010?type=0&order=3&pos=4238&page=1 

 
 好未来(已拿offer)+ CVTE(3面通过) http://www.nowcoder.com/discuss/9855?type=0&order=3&pos=2589&page=2 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 真·学渣的秋招总结 https://www.nowcoder.com/discuss/18518?type=2&order=3&pos=56&page=2 
 

 
 

 

 
 
 KEEP
 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 
 vivo
 

 
 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 
 

 
 
 融360
 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 微店

 
 微店电面 http://www.nowcoder.com/discuss/7954?type=0&order=3&pos=4290&page=1 

 
 微店面经 http://www.nowcoder.com/discuss/7853?type=0&order=3&pos=4369&page=1 

 
 微店面经 http://www.nowcoder.com/discuss/7621?type=0&order=3&pos=4578&page=1 

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 数据分析师 网易/微店 已拿offer http://www.nowcoder.com/discuss/8482?type=0&order=3&pos=3827&page=1 

 
 刚刚的微店一面 http://www.nowcoder.com/discuss/8243?type=0&order=3&pos=4040&page=1 

 
 
 
 微店面经 (12月12更新，已经面完三面和HR面) https://www.nowcoder.com/discuss/19476?type=2&order=3&pos=28&page=1 
 

 
 校招总结：美团点评/滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 面经续：360华为阿里腾讯京东小米搜狐滴滴一点资讯微店…… https://www.nowcoder.com/discuss/13902?type=2&order=3&pos=157&page=1 
 

 
 
 新浪
 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 
 有赞
 

 
 
 非211本CS应届求职路 https://www.nowcoder.com/discuss/19902?type=2&order=3&pos=13&page=1 
 

 
 爱奇艺

 
 爱奇艺笔试题——草原坝上滑梯 http://www.nowcoder.com/discuss/7975?type=0&order=3&pos=4271&page=1 

 
 
 校招的一些面试经历希望对有需要的小伙伴一点帮助 https://www.nowcoder.com/discuss/20539?type=2&order=0&pos=8&page=1 
 

 
 海康威视

 
 分享面试历程 -- 海康 百度 华为 http://www.nowcoder.com/discuss/11894?type=0&order=3&pos=712&page=1 

 
 挖财

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 多益

 
 写个多益的面经，攒点人品 http://www.nowcoder.com/discuss/8512?type=0&order=3&pos=3798&page=1 

 
 一周来的面试面经 http://www.nowcoder.com/discuss/9330 

 
 珍爱网

 
 今天珍爱网面经 http://www.nowcoder.com/discuss/12181?type=0&order=3&pos=455&page=1 

 
 趋势科技

 
 趋势科技面试问题 http://www.nowcoder.com/discuss/11137?type=0&order=3&pos=1427&page=1 

 
 金山

 
 金山内推电话面试 http://www.nowcoder.com/discuss/8012?type=0&order=3&pos=4237&page=1 

 
 

 
 

 
 
 其他
 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 真·学渣的秋招总结 https://www.nowcoder.com / discuss/18518?type=2&order=3&pos=56&page=2 
 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东+七牛云） https://www.nowcoder.com/discuss/12173?type=2&order=0&pos=15&page=1 
 

 
 【牛客访谈】饼神：靠这些项目经验我拿到了十多个 offer https://www.nowcoder.com/discuss/17669?type=2&order=3&pos=73&page=0 
 

 
 校招总结：美团点评/滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 校招总结~ https://www.nowcoder.com/discuss/17501?type=2&order=3&pos=77&page=1 
 

 
 挖财网面试 https://www.nowcoder.com/discuss/17239?type=2&order=3&pos=81&page=1 
 

 
 小红书二面、 https://www.nowcoder.com/discuss/17030?type=2&order=3&pos=84&page=1 
 

 
 【牛客访谈 02期】a.out：面过15家，我搞懂了面试套路 https://www.nowcoder.com/discuss/17020?type=2&order=3&pos=85&page=2 
 

 
 招行信用卡 -开发工程师-面试总结 https://www.nowcoder.com/discuss/16647?type=2&order=3&pos=92&page=1 
 

 
 唯品会 -上海-前端面试总结 https://www.nowcoder.com/discuss/16585?type=2&order=3&pos=93&page=1 
 

 
 2017校招面试总结 https://www.nowcoder.com/discuss/16573?type=2&order=3&pos=95&page=1 
 

 
 小硕菜鸟，半路出家， Java（中兴、中移物联网、海信、中航） https://www.nowcoder.com/discuss/16423?type=2&order=3&pos=97&page=1 
 

 
 招银现场面试 https://www.nowcoder.com/discuss/16254?type=2&order=3&pos=101&page=1 
 

 
 今日收到携程特写面经一篇 https://www.nowcoder.com/discuss/15340?type=2&order=3&pos=116&page=1 
 

 
 武汉斗鱼大数据开发面经拿到 OFFER https://www.nowcoder.com/discuss/14538?type=2&order=3&pos=143&page=1 
 

 
 以岗位分类

 
 Java开发

 
 2017年校招【京东面经】 哈尔滨站 http://www.nowcoder.com/discuss/12514?type=0&order=3&pos=137&page=1 

 
 秋招面经分享，赠人玫瑰，手留余香~ http://www.nowcoder.com/discuss/12451?type=0&order=3&pos=200&page=1 

 
 完美Java一面 http://www.nowcoder.com/discuss/12249?type=0&order=3&pos=389&page=1 

 
 乐视java（1面+2面） http://www.nowcoder.com/discuss/11960?type=0&order=3&pos=653&page=1 

 
 西安，美团面经 java http://www.nowcoder.com/discuss/11319?type=0&order=3&pos=1254&page=1 

 
 一直在牛客作伸手党这么久，发点这两天美团面试攒攒人品 http://www.nowcoder.com/discuss/11237?type=0&order=3&pos=1330&page=1 

 
 招银一面 http://www.nowcoder.com/discuss/11198?type=0&order=3&pos=1368&page=1 

 
 京东Java研发（1面+2面） http://www.nowcoder.com/discuss/11185?type=0&order=3&pos=1380&page=1 

 
 招银电面 http://www.nowcoder.com/discuss/11183?type=0&order=3&pos=1382&page=1 

 
 招银网络科技一面，攒人品 http://www.nowcoder.com/discuss/11069?type=0&order=3&pos=1491&page=1 

 
 武汉京东一面面经 http://www.nowcoder.com/discuss/11040?type=0&order=3&pos=1517&page=1 

 
 招银网络一面...（好像是按照成绩进行面试的..） http://www.nowcoder.com/discuss/11020?type=0&order=3&pos=1537&page=1 

 
 招银科技一面 http://www.nowcoder.com/discuss/10884?type=0&order=3&pos=1658&page=1 

 
 招银网络一面 http://www.nowcoder.com/discuss/10879?type=0&order=3&pos=1663&page=1 

 
 兄弟我分享一面面经 http://www.nowcoder.com/discuss/10628?type=0&order=3&pos=1897&page=1 

 
 分享携程笔试两道编程，AC(java版) http://www.nowcoder.com/discuss/10301?type=0&order=3&pos=2189&page=1 

 
 CVTE 西安 java面经 http://www.nowcoder.com/discuss/9955?type=0&order=3&pos=2497&page=1 

 
 热乎的面经之“远景能源”2017校园招聘 http://www.nowcoder.com/discuss/9800?type=0&order=3&pos=2639&page=1 

 
 JD(北京)复试 http://www.nowcoder.com/discuss/9700?type=0&order=3&pos=2730&page=1 

 
 谈谈我那的京东面试，伤心 http://www.nowcoder.com/discuss/9673?type=0&order=3&pos=2755&page=1 

 
 创新工厂涂鸦移动内推面经 http://www.nowcoder.com/discuss/9545?type=0&order=3&pos=2870&page=1 

 
 京东校招一面 http://www.nowcoder.com/discuss/9311?type=0&order=3&pos=3081&page=1 

 
 京东一面面经 http://www.nowcoder.com/discuss/9270?type=0&order=3&pos=3115&page=1 

 
 阿里JAVA开发校招笔试 很好很强大 http://www.nowcoder.com/discuss/9149?type=0&order=3&pos=3230&page=1 

 
 网易杭研，Java工程师，面经，已拿offer http://www.nowcoder.com/discuss/8340?type=0&order=3&pos=3953&page=1 

 
 华为28号粤港澳招聘面经 http://www.nowcoder.com/discuss/8051?type=0&order=3&pos=4204&page=1 

 
 百度一二面面筋以及视频面是什么状况？ http://www.nowcoder.com/discuss/8038?type=0&order=3&pos=4216&page=1 

 
 微店电面 http://www.nowcoder.com/discuss/7954?type=0&order=3&pos=4290&page=1 

 
 CVTE内推校招第一个Offer好突然 http://www.nowcoder.com/discuss/7932?type=0&order=3&pos=4308&page=3 

 
 微店面经 http://www.nowcoder.com/discuss/7853?type=0&order=3&pos=4369&page=1 

 
 华为面试感觉有点坑啊 http://www.nowcoder.com/discuss/7768?type=0&order=3&pos=4448&page=2 

 
 网易Java研发面经 http://www.nowcoder.com/discuss/7765?type=0&order=3&pos=4450&page=1 

 
 华为优招面经—干货 http://www.nowcoder.com/discuss/7624?type=0&order=3&pos=4576&page=1 

 
 面经】一面+二面+HR面【网易内推】【java开发工程师】 http://www.nowcoder.com/discuss/7601?type=0&order=3&pos=4599&page=1 

 
 网易互联网Java内推面试经验-19号 http://www.nowcoder.com/discuss/7565?type=0&order=3&pos=4629&page=1 

 
 校招季一路走来面经分享 http://www.nowcoder.com/discuss/12393?type=0&order=3&pos=254&page=1 

 
 网易+阿里内推面经 http://www.nowcoder.com/discuss/11971?type=0&order=3&pos=643&page=1 

 
 渣渣养成记（中兴+腾讯+CVTE+乐视+京东） http://www.nowcoder.com/discuss/12173?type=0&order=3&pos=463&page=1 

 
 怕是要来回报一下牛客网了 https://www.nowcoder.com/discuss/20218?type=2&order=3&pos=8&page=1 

 
 回馈牛客，校招总结（从一心想进银行到最后选择了互联网） https://www.nowcoder.com/discuss/19589?type=2&order=3&pos=24&page=1 

 
 
 120道java面试常考题目（附答案） https://www.nowcoder.com/discuss/19479?type=2&order=3&pos=27&page=1 
 

 
 [java后端]线下笔试及面试复习资料[一]——数据库 https://www.nowcoder.com/discuss/18563?type=2&order=3&pos=53&page=1 
 

 
 [java后端]线下笔试及面试复习资料[一] https://www.nowcoder.com/discuss/18544?type=2&order=3&pos=54&page=1 
 

 
 华为28号粤港澳招聘面经 https://www.nowcoder.com/discuss/8051?type=2&order=0&pos=12&page=1 
 

 
 我的 2017年校招历程 https://www.nowcoder.com/discuss/17647?type=2&order=3&pos=74&page=1 
 

 
 校招总结：美团点评/滴滴/360/微店/小红书/有赞 https://www.nowcoder.com/discuss/17552?type=2&order=3&pos=76&page=1 
 

 
 校招总结 ~ https://www.nowcoder.com/discuss/17501?type=2&order=3&pos=77&page=1 
 

 
 挖财网面试 https://www.nowcoder.com/discuss/17239?type=2&order=3&pos=81&page=1 
 

 
 2017年秋招Java后台的学习与面试经验 https://www.nowcoder.com/discuss/16124?type=2&order=3&pos=103&page=1 
 

 
 技术渣渣的面经 https://www.nowcoder.com/discuss/15821?type=2&order=3&pos=108&page=1 
 

 
 去哪网 offer面试总结（java开发） https://www.nowcoder.com/discuss/15014?type=2&order=3&pos=120&page= 1 
 

 
 欢聚时代 Java开发工程师 https://www.nowcoder.com/discuss/14962?type=2&order=3&pos=124&page=1 
 

 
 2016秋招面经 https://www.nowcoder.com/discuss/13982?type=2&order=3&pos=156&page=1 
 

 
 C++

 
 百度三面热乎的面经，之前京东和完美的面经有空再补吧 http://www.nowcoder.com/discuss/12194?type=0&order=3&pos=442&page=1 

 
 北京百度C++一面二面经验 http://www.nowcoder.com/discuss/12094?type=0&order=3&pos=531&page=1 

 
 弱弱的发一下招银电面攒人品 http://www.nowcoder.com/discuss/11286?type=0&order=3&pos=1284&page=1 

 
 腾讯一面，攒人品！ http://www.nowcoder.com/discuss/11197?type=0&order=3&pos=1369&page=1 

 
 趋势科技面试问题 http://www.nowcoder.com/discuss/11137?type=0&order=3&pos=1427&page=1 

 
 cvte 电话一面c++ http://www.nowcoder.com/discuss/11107?type=0&order=3&pos=1453&page=1 

 
 招银科技一面 c++ http://www.nowcoder.com/discuss/10901?type=0&order=3&pos=1643&page=1 

 
 网易雷火线下笔试 http://www.nowcoder.com/discuss/10560?type=0&order=3&pos=1957&page=1 

 
 涂鸦移动一面面经 http://www.nowcoder.com/discuss/10427?type=0&order=3&pos=2079&page=1 

 
 CVTE面试全过程 http://www.nowcoder.com/discuss/9425?type=0&order=3&pos=2978&page=1 

 
 普通学校找工作总结，不进来看看？ http://www.nowcoder.com/discuss/9166 

 
 关于面试的一点感触 http://www.nowcoder.com/discuss/8429?type=0&order=3&pos=3874&page=5 

 
 阿里四面面经 http://www.nowcoder.com/discuss/8343?type=0&order=3&pos=3950&page=1 

 
 金山内推电话面试 http://www.nowcoder.com/discuss/8012?type=0&order=3&pos=4237&page=1 

 
 记录一个学渣参加的面试 http://www.nowcoder.com/discuss/7770?type=0&order=3&pos=4446&page=1 

 
 蚂蚁金服C++一面 http://www.nowcoder.com/discuss/7708?type=0&order=3&pos=4501&page=1 

 
 微店面经 http://www.nowcoder.com/discuss/7621?type=0&order=3&pos=4578&page=1 

 
 腾讯二面三面、百度二面三面面经 http://www.nowcoder.com/discuss/12083?type=0&order=3&pos=542&page=1 

 
 分享面试历程 -- 海康 百度 华为 http://www.nowcoder.com/discuss/11894?type=0&order=3&pos=712&page=1 

 
 
 
 是要来回报一下牛客网了 https://www.nowcoder.com/discuss/20218?type=2&order=3&pos=8&page=1 
 

 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 失败的深信服一面 https://www.nowcoder.com/discuss/19057?type=2&order=3&pos=40&page=1 
 

 
 真·学渣的秋招总结 
 

 
 https://www.nowcoder.com/discuss/18518?type=2&order=3&pos=56&page=2 
 

 
 我的 2016笔试面试经验(送给下一届的学弟学妹们) https://www.nowcoder.com/discuss/18460?type=2&order=3&pos=57&page=2 
 

 
 热腾腾的面经来了：360、欢聚时代的测试开发 华为C++开发 https://www.nowcoder.com/discuss/14619?type=2&order=3&pos=139&page=1 
 

 
 去哪儿2016.10.10在线笔试writeup https://www.nowcoder.com/discuss/14611?type=2&order=3&pos=141&page=1 
 

 
 十一回馈大礼包——一大波面经在靠近 https://www.nowcoder.com/discuss/14022?type=2&order=3&pos=154&page=1 
 

 
 

 
 
 python
 

 
 
 我的实习offer之路 https://www.nowcoder.com/discuss/20294?type=2&order=3&pos=7&page=1 
 

 
 机器学习，数据挖掘，算法

 
 百度面经：谨以此纪念五挂百度 http://www.nowcoder.com/discuss/12527?type=0&order=3&pos=117&page=2 

 
 百度机器学习岗位123面面经 http://www.nowcoder.com/discuss/12091?type=0&order=3&pos=534&page=1 

 
 华为霸面的心路历程 http://www.nowcoder.com/discuss/11774 

 
 南京美团面试--机器学习岗 http://www.nowcoder.com/discuss/11231?type=0&order=3&pos=1336&page=1 

 
 百度一面面经 http://www.nowcoder.com/discuss/10939?type=0&order=3&pos=1605&page=1 

 
 【攒人品】美团面经-机器学习 http://www.nowcoder.com/discuss/10723?type=0&order=3&pos=1811&page=1 

 
 新鲜的美团面经，机器学习岗 http://www.nowcoder.com/discuss/10634?type=0&order=3&pos=1891&page=1 

 
 招银科技电话一面面经 http://www.nowcoder.com/discuss/10425?type=0&order=3&pos=2081&page=2 

 
 百度 北京 机器学习/数据挖掘 提前批 http://www.nowcoder.com/discuss/9970?type=0&order=3&pos=2482&page=1 

 
 关于面试的一点感触 http://www.nowcoder.com/discuss/8429?type=0&order=3&pos=3874&page=5 

 
 好未来三面面试经验-数据挖掘岗-武汉现场面 http://www.nowcoder.com/discuss/8010?type=0&order=3&pos=4238&page=1 

 
 内推京东金融算法工程师 http://www.nowcoder.com/discuss/7906?type=0&order=3&pos=4325&page=1 

 
 2017秋招互联网内推面经（华为，搜狐，阿里，网易） http://www.nowcoder.com/discuss/12476 

 
 滴滴腾讯算法岗面经分享 http://www.nowcoder.com/discuss/11604?type=0&order=3&pos=993&page=1 

 
 阿里、百度、腾讯、华为面经（阿里、百度已拿、华为待发） http://www.nowcoder.com/discuss/11495?type=0&order=3&pos=1096&page=3 

 
 数据挖掘/数据研发面经分享 http://www.nowcoder.com/discuss/8328?type=0&order=3&pos=3963&page=1 

 
 
 2016年面试总结（c++，机器学习），希望给同学们一点帮助 https://www.nowcoder.com/discuss/20184?type=2&order=3&pos=9&page=1 
 

 
 非 CS专业小硕的机器学习/数据挖掘岗位秋招经验 https://www.nowcoder.com/discuss/19379?type=2&order=3&pos=30&page=1 
 

 
 美团机器学习一轮失败经验 https://www.nowcoder.com/discuss/16668?type=2&order=3&pos=91&page=1 
 

 
 百度机器学习数据挖掘 https://www.nowcoder.com/discuss/16025?type=2&order=3&pos=106&page=1 
 

 
 非CS专业小硕的机器学习/数据挖掘岗位秋招经验 https://www.nowcoder.com/discuss/19379?type=2&order=3&pos=30&page=1 
 

 
 美团面经（面的晚...发的晚） https://www.nowcoder.com/discuss/16853?type=2&order=3&pos=89&page=1 
 

 
 百度机器学习数据挖掘 https://www.nowcoder.com/discuss/16025?type=2&order=3&pos=106&page=1 
 

 
 【数据挖掘面经】腾讯 +百度+华为（均拿到sp offer） https://www.nowcoder.com/discuss/15168?type=2&order=3&pos=117&page=3 
 

 
 大数据

 
 终于等到招行一面 http://www.nowcoder.com/discuss/11221?type=0&order=3&pos=1345&page=1 

 
 招银一面 http://www.nowcoder.com/discuss/11213?type=0&order=3&pos=1354&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/10952?type=0&order=3&pos=1592&page=1 

 
 2017技术一面 http://www.nowcoder.com/discuss/7955?type=0&order=3&pos=4289&page=1 

 
 刚刚的微店一面 http://www.nowcoder.com/discuss/8243?type=0&order=3&pos=4040&page=1 

 
 软件开发

 
 百度二面 http://www.nowcoder.com/discuss/12614?type=0&order=3&pos=28&page=1 

 
 美团遇到的奇葩三面面试官 http://www.nowcoder.com/discuss/11219?type=0&order=3&pos=1346&page=1 

 
 招银网络一面 http://www.nowcoder.com/discuss/11013?type=0&order=3&pos=1543&page=1 

 
 中兴面试（技面+综面） http://www.nowcoder.com/discuss/11003?type=0&order=3&pos=1550&page=1 

 
 招银一面，海量数据排序根据第一列排序问题 http://www.nowcoder.com/discuss/10940 

 
 酷家乐面经（已收到offer) http://www.nowcoder.com/discuss/9862?type=0&order=3&pos=2582&page=1 

 
 去哪儿校招现场面面经 http://www.nowcoder.com/discuss/9296?type=0&order=3&pos=3092&page=1 

 
 滴滴二面部分题目，分享下攒人品吧 http://www.nowcoder.com/discuss/9240?type=0&order=3&pos=3145&page=1 

 
 蘑菇街一面面经（后台开发） http://www.nowcoder.com/discuss/8036?type=0&order=3&pos=4217&page=1 

 
 爱奇艺笔试题——草原坝上滑梯 http://www.nowcoder.com/discuss/7975?type=0&order=3&pos=4271&page=1 

 
 又面了一次sng http://www.nowcoder.com/discuss/7862?type=0&order=3&pos=4360&page=1 

 
 【面经】技术面+综合面【华为内推】【IT应用软件开发】 http://www.nowcoder.com/discuss/7789?type=0&order=3&pos=4428&page=1 

 
 23号华为面经 http://www.nowcoder.com/discuss/7778?type=0&order=3&pos=4438&page=1 

 
 迟到的华为技术岗面经 http://www.nowcoder.com/discuss/7681?type=0&order=3&pos=4524&page=2 

 
 百度网页搜索部三次面试面经 http://www.nowcoder.com/discuss/7654?type=0&order=3&pos=4548&page=1 

 
 滴滴，美团点评，腾讯一面面经 http://www.nowcoder.com/discuss/11584?type=0&order=3&pos=1013&page=1 

 
 看了这么多面经，发一下我的腾讯百度一面面经 http://www.nowcoder.com/discuss/11271?type=0&order=3&pos=1300&page=1 

 
 好未来(已拿offer)+ CVTE(3面通过) http://www.nowcoder.com/discuss/9855?type=0&order=3&pos=2589&page=2 

 
 软件研发

 
 西安百度软件研发面经 http://www.nowcoder.com/discuss/12420?type=0&order=3&pos=229&page=1 

 
 百度面经 http://www.nowcoder.com/discuss/12239?type=0&order=3&pos=401&page=1 

 
 百度基础平台研发面试题，一面 二面。 http://www.nowcoder.com/discuss/11596?type=0&order=3&pos=1001&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/11507?type=0&order=3&pos=1084&page=1 

 
 某度三面，给面试官里里外外摸了一个半小时！😂😂 http://www.nowcoder.com/discuss/11074?type=0&order=3&pos=1486&page=1 

 
 滴滴面试小感(基础菜只能怪自己。。。) http://www.nowcoder.com/discuss/8845?type=0&order=3&pos=3503&page=1 

 
 运维研发

 
 百度123面面经 http://www.nowcoder.com/discuss/11492?type=0&order=3&pos=1099&page=1 

 
 2017技术一面 http://www.nowcoder.com/discuss/7955?type=0&order=3&pos=4289&page=1 

 
 百度运维面经 http://www.nowcoder.com/discuss/7707?type=0&order=3&pos=4502&page=1 

 
 
 2017校招运维岗总结 腾讯+百度+京东+华为+小米... https://www.nowcoder.com/discuss/14118?type=2&order=3&pos=151&page=1 
 

 
 开发测试

 
 不忘技术初心，静候百度佳音 http://www.nowcoder.com/discuss/12455?type=0&order=0&pos=18&page=1 

 
 技术菜鸟进百度三面-测试开发 http://www.nowcoder.com/discuss/12634 

 
 百度开发测试面经 http://www.nowcoder.com/discuss/12497?type=0&order=3&pos=156&page=1 

 
 霸面百度，热乎的测试工程师面经(一二技术面) http://www.nowcoder.com/discuss/11760?type=0&order=3&pos=833&page=1 

 
 58测试面经 http://www.nowcoder.com/discuss/11256?type=0&order=3&pos=1313&page=1 

 
 网易测试二面 http://www.nowcoder.com/discuss/8435?type=0&order=3&pos=3868&page=1 

 
 网易测开面试经历 http://www.nowcoder.com/discuss/7544?type=0&order=3&pos=4645&page=1 

 
 网易内推测试岗面经 http://www.nowcoder.com/discuss/7534?type=0&order=3&pos=4652&page=1 

 
 网易内推测试开发岗面试经历 http://www.nowcoder.com/discuss/7531?type=0&order=3&pos=4655&page=1 

 
 一波测试面经（来自一个技术不牛，但是比较努力的girl） http://www.nowcoder.com/discuss/12191?type=0&order=3&pos=445&page=1 

 
 完美世界、网易游戏面经 http://www.nowcoder.com/discuss/12161?type=0&order=3&pos=473&page=1 

 
 写写面经，攒攒人品--测试岗 http://www.nowcoder.com/discuss/11638?type=0&order=3&pos=951&page=1 

 
 
 百度开发测试（补招）面试经历 https://www.nowcoder.com/discuss/19675?type=2&order=3&pos=19&page=1 
 

 
 前端

 
 百度前端三面面经+百度外卖一二面面经（武汉） http://www.nowcoder.com/discuss/12392?type=0&order=3&pos=255&page=1 

 
 网易秋招前端，面试问题分享！ http://www.nowcoder.com/discuss/11056?type=0&order=3&pos=1503&page=1 

 
 阿里校招笔试前端题目，你还记得吗？ http://www.nowcoder.com/discuss/8803?type=0&order=3&pos=3541&page=1 

 
 网易前端 http://www.nowcoder.com/discuss/8309?type=0&order=3&pos=3981&page=1 

 
 前端面筋 http://www.nowcoder.com/discuss/8035?type=0&order=3&pos=4218&page=1 

 
 【面经】8月19日网易内推 - 前端面经【已拿offer】 http://www.nowcoder.com/discuss/7600?type=0&order=3&pos=4600&page=2 

 
 前端面试经验分享 http://www.nowcoder.com/discuss/11930?type=0&order=3&pos=680&page=1 

 
 互联网前端面试面经（网易/腾讯等） http://www.nowcoder.com/discuss/11270?type=0&order=3&pos=1301&page=1 

 
 
 分享一波前端面经 ,有需要的自取 https://www.nowcoder.com/discuss/19662?type=2&order=3&pos=21&page=1 
 

 
 前端妹子的秋招总结 https://www.nowcoder.com/discuss/18530?type=2&order=3&pos=55&page=1 
 

 
 安卓

 
 百度三面，Android研发，求面经，求求求！！附一二面面经 http://www.nowcoder.com/discuss/12369?type=0&order=3&pos=280&page=1 

 
 招行网络（应用软件开发） http://www.nowcoder.com/discuss/12262?type=0&order=3&pos=379&page=1 

 
 今天珍爱网面经 http://www.nowcoder.com/discuss/12181?type=0&order=3&pos=455&page=1 

 
 腾讯哈尔滨面经（MIG部门Android开发） http://www.nowcoder.com/discuss/12114?type=0&order=3&pos=513&page=1 

 
 招银网络科技电话面 http://www.nowcoder.com/discuss/12063?type=0&order=3&pos=559&page=1 

 
 9.23 网易互联网--Android开发--成都 攒人品 http://www.nowcoder.com/discuss/11994?type=0&order=3&pos=620&page=1 

 
 美图一面，二面 http://www.nowcoder.com/discuss/11983?type=0&order=3&pos=632&page=1 

 
 百度一面 http://www.nowcoder.com/discuss/11682?type=0&order=3&pos=910&page=1 

 
 百度客户端一面 http://www.nowcoder.com/discuss/11576?type=0&order=3&pos=1020&page=1 

 
 京东 android 一二面面经 http://www.nowcoder.com/discuss/11340?type=0&order=3&pos=1235&page=1 

 
 09.21 去哪网面经，已拿书面offer http://www.nowcoder.com/discuss/11291?type=0&order=3&pos=1280&page=1 

 
 百度面试题 http://www.nowcoder.com/discuss/11284?type=0&order=3&pos=1286&page=1 

 
 腾讯TST内推2+4面 http://www.nowcoder.com/discuss/11242?type=0&order=3&pos=1326&page=1 

 
 招银一面（Android开发） http://www.nowcoder.com/discuss/11168?type=0&order=3&pos=1396&page=1 

 
 美团面经（3面技术+一面HR） http://www.nowcoder.com/discuss/11099?type=0&order=3&pos=1461&page=1 

 
 Andriod百度一面面经 http://www.nowcoder.com/discuss/11058?type=0&order=3&pos=1501&page=1 

 
 百度一面已面完 面完的过来聊聊 http://www.nowcoder.com/discuss/10764?type=0&order=3&pos=1773&page=1 

 
 华为Android岗，第一次面试。攒人品。。 http://www.nowcoder.com/discuss/10695?type=0&order=3&pos=1835&page=1 

 
 cvte笔试面试 http://www.nowcoder.com/discuss/9924?type=0&order=3&pos=2527&page=1 

 
 Android知识点总结分享 http://www.nowcoder.com/discuss/9867?type=0&order=3&pos=2578&page=1 

 
 CVTE 西安站 安卓 一面 二面 发个面经赞赞人品 http://www.nowcoder.com/discuss/9733?type=0&order=3&pos=2698&page=1 

 
 9.12cvte一面 http://www.nowcoder.com/discuss/9656?type=0&order=3&pos=2771&page=1 

 
 京东一面经验分享 http://www.nowcoder.com/discuss/9497?type=0&order=3&pos=2909&page=1 

 
 cvte安卓一面 http://www.nowcoder.com/discuss/9159?type=0&order=3&pos=3221&page=1 

 
 网易杭研Android http://www.nowcoder.com/discuss/8080?type=0&order=3&pos=4178&page=1 

 
 武汉：说好的好未来面经，吐槽坑爹的HR面 http://www.nowcoder.com/discuss/8023?type=0&order=3&pos=4227&page=1 

 
 网易杭研院Android开发二面已跪 http://www.nowcoder.com/discuss/7557?type=0&order=3&pos=4636&page=1 

 
 Android开发 校招面试经验 2016 网易、阿里、腾讯 http://www.nowcoder.com/discuss/11817?type=0&order=3&pos=784&page=1 

 
 
 Android校招复习资料整理 https://www.nowcoder.com/discuss/19340?type=2&order=3&pos=31&page=1 
 

 
 Android面试经验 https://www.nowcoder.com/discuss/19241?type=2&order=3&pos=36&page=1 
 

 
 腾讯--阅文集团2017校招 android开发岗 https://www.nowcoder.com/discuss/18837?type=2&order=3&pos=45&page=1 
 

 
 秋招总结 https://www.nowcoder.com/discuss/18162?type=2&order=3&pos=60&page=1 
 

 
 秋招历程 https://www.nowcoder.com/discuss/17866?type=2&order=3&pos=70&page=1 
 

 
 Android面经-百度、腾讯、网易、360、去哪网面经 https://www.nowcoder.com/discuss/14852?type=2&order=3&pos=134&page=1 
 

 
 面试 yy的Android岗 https://www.nowcoder.com/discuss/14549?type=2&order=3&pos=142&page=1 
 

 
 找工作的一个半月（ B+T+猪厂+菊厂的面经） https://www.nowcoder.com/discuss/13881?type=2&order=3&pos=158&page=1 
 

 
 ios

 
 iOS移动客户端开发 京东一二面面经 坐标上海 http://www.nowcoder.com/discuss/11392?type=0&order=3&pos=1189&page=1 

 
 分享网易面试的几个题目 - iOS开发 http://www.nowcoder.com/discuss/10814?type=0&order=3&pos=1725&page=1 

 
 网易杭研院-互联网 iOS一面跪了 http://www.nowcoder.com/discuss/7547?type=0&order=3&pos=4643&page=1 

 
 iOS，美团三面（跪），百度三面（希望有offer），成都 http://www.nowcoder.com/discuss/11597?type=0&order=3&pos=1000&page=1 

 
 美团，网易iOS随便说点 http://www.nowcoder.com/discuss/11072?type=0&order=3&pos=1488&page=1 

 
 
 非科班水硕的秋招之旅 https://www.nowcoder.com/discuss/19635?type=2&order=3&pos=23&page=1 
 

 
 客户端开发面经（ iOS方向） https://www.nowcoder.com/discuss/14164?type=2&order=3&pos=150&page=1 
 

 
 数据库

 
 新鲜出炉的百度校招数据库岗位面经 http://www.nowcoder.com/discuss/10893?type=0&order=3&pos=1651&page=1 

 
 百度运维部门数据库岗位 http://www.nowcoder.com/discuss/7942?type=0&order=3&pos=4300&page=1 

 
 新鲜出炉的网易乐得数据库岗位HR面 http://www.nowcoder.com/discuss/7797?type=0&order=3&pos=4422&page=1 

 
 2016秋招网易、百度、腾讯面经（更新中） http://www.nowcoder.com/discuss/11485?type=0&order=3&pos=1106&page=1 

 
 数据分析师

 
 数据分析师 网易/微店 已拿offer http://www.nowcoder.com/discuss/8482?type=0&order=3&pos=3827&page=1 

 
 
 写点东西留给下一届的师弟师妹 https://www.nowcoder.com/discuss/17371?type=2&order=3&pos=79&page=1 
 

 
 
 

 
 游戏开发工程师

 
 写个多益的面经，攒点人品 http://www.nowcoder.com/discuss/8512?type=0&order=3&pos=3798&page=1 

 
 创新工场_涂鸦移动面经 http://www.nowcoder.com/discuss/8199?type=0&order=3&pos=4079&page=1 

 
 完美世界、网易游戏面经 http://www.nowcoder.com/discuss/12161?type=0&order=3&pos=473&page=1 

 
 云计算，网络安全

 
 深信服一面面经 http://www.nowcoder.com/discuss/12217?type=0&order=3&pos=422&page=1 

 
 视频图像方向

 
 迟到的华为面经 http://www.nowcoder.com/discuss/9853?type=0&order=4&pos=15&page=2 

 
 文本类 情感分析

 
 新鲜的百度一二三面面经 http://www.nowcoder.com/discuss/12475?type=0&order=3&pos=176&page=1

---
