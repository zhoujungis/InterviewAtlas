# 中国平安 · 算法/AI

> 共 **8** 条 ｜ [返回总目录](../../README.md)

---

## 中国平安 Agent应用开发(实习) 一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-09-10 ｜ [原文链接](https://www.nowcoder.com/discuss/927643502077317120)

1. 请做一下自我介绍 

 2. 你设计的Agent 怎么划分模块的 

 3. RAG 系统中，如何处理多语言文档和跨语言检索 

 文档入库时保留原文、语言、国家、渠道、版本和生效时间。切分不能只按照固定字符数，还需要识别标题、条款、表格和 FAQ 的语义边界。 

 查询阶段可以采用两路召回： 

 原语言向量召回
 +
统一语义空间向量召回
 +
关键词检索
 -> 融合排序
 
 对于中文问题查询英文政策，先抽取业务实体和限定条件，再生成跨语言查询向量。排序时增加国家、渠道、商品类型和政策生效时间的过滤，避免语义相似但适用范围错误的文档被召回。 

 最终上下文必须携带来源语言和原文片段。生成结果涉及金额、时效和资格条件时，优先引用原始条款，不应仅根据翻译后的摘要回答。 

 4. PDF 中同时存在正文、表格和扫描图片时，如何建立解析流程 

 先判断 PDF 是文本型还是扫描型。文本型文件直接提取字符、字体坐标和版面结构；扫描型文件先转图片，再进行 OCR。表格不能简单按换行拼接，需要根据坐标聚类恢复行列关系。 

 PDF 类型识别
 -> 文本层提取
 -> 页面布局分析
 -> 表格检测
 -> 图片区域 OCR
 -> 页眉页脚清洗
 -> 章节与条款重建
 -> 结构化切分
 -> 质量抽检
 
 表格内容建议同时保存 Markdown 和结构化 JSON 两份结果。对于低置信度 OCR，应记录页码、坐标和置信度，进入人工校验队列。解析后的内容还要和原 PDF 页码建立映射，便于回答时返回可定位引用。 

 5. 知识库如何处理政策版本更新和历史有效期 

 知识库不能只保存一份最新文本。每个文档需要有版本号、生效时间、失效时间、适用国家、业务渠道和来源地址。 

 检索时将用户问题中的业务时间作为过滤条件： 

 SELECT chunk_id, content, version
FROM policy_chunk
WHERE country = ?
 AND effective_at ?);
 
 如果用户没有明确时间，可以默认使用当前有效版本，但回答中要避免暗示历史政策同样适用。更新流程应先完成新版本解析、质量检查和离线评测，再切换索引别名。切换失败时保留旧索引，不能出现索引已经切换但元数据仍指向旧版本的状态。 

 6. 如何判断一次 RAG 回答到底错在召回还是生成 

 需要把链路拆成独立评测阶段。召回阶段看目标证据是否进入候选集合，生成阶段看模型是否正确使用了已召回证据。 

 可以记录： 

 
 Recall@K 

 证据覆盖率 

 证据排序位置 

 引用准确率 

 结论与证据的蕴含关系 

 无证据回答比例 

 
 如果正确条款没有出现在前 K 个结果中，问题主要在查询改写、切分、索引或排序；如果正确条款已经召回，但模型仍然编造或误读，则问题在上下文组织、模型能力或生成约束。 

 高风险场景可以要求模型输出结构化结论： 

 {
 "decision": "需要人工审核",
 "evidence": [
 {
 "document_id": "policy-2026-03",
 "page": 12,
 "quote": "..."
 }
 ],
 "missing_conditions": ["商品签收时间"]
}
 
 7. 如何给 Agent 工具设计幂等和重试机制 

 每次工具调用生成稳定的操作 ID，并将工具名称、用户 ID、业务参数摘要和任务 ID 纳入幂等键。工具服务需要记录执行状态： 

 INIT -> RUNNING -> SUCCEEDED
 -> FAILED
 -> UNKNOWN
 
 UNKNOWN 表示请求超时，但无法确认对端是否已经成功，不能直接重试副作用操作。应先通过查询接口确认结果。 

 def execute_once(operation_id, action):
 record = store.get(operation_id)

 if record and record.status == "SUCCEEDED":
 return record.result

 if record and record.status == "UNKNOWN":
 return reconcile(operation_id)

 store.create_if_absent(operation_id, status="RUNNING")

 try:
 result = action(operation_id)
 store.mark_success(operation_id, result)
 return result
 except TimeoutError:
 store.mark_unknown(operation_id)
 raise
 
 对于查询类工具可以有限重试；对于退款、取消和改址类工具，必须先确认幂等能力和最终状态。 

 8. 大模型输出 JSON 经常不完整，如何提高解析成功率 

 不能只依赖 prompt 要求模型输出 JSON。服务端应该使用结构化输出或 JSON Schema 约束，并设置最大字段长度、枚举值和必填字段。 

 解析失败时先尝试从响应中提取代码块或首尾 JSON，但不能用宽松正则替代真正的 JSON 解析。修复请求只发送解析错误和 Schema，不把整段历史再次重复拼接。 

 from pydantic import BaseModel, Field, ValidationError

class Action(BaseModel):
 name: str
 arguments: dict
 confidence: float = Field(ge=0, le=1)

def parse_action(text: str) -> Action:
 try:
 return Action.model_validate_json(text)
 except ValidationError as exc:
 raise ValueError(f"invalid structured output: {exc}") from exc
 
 如果多次修复仍失败，应切换到人工处理或固定模板，而不是无限调用模型。 

 9. Agent 如何实现权限控制，防止模型越权 

 权限判断必须在工具服务端完成，不能只写在系统提示词里。每个工具声明资源范围、操作类型、风险等级和所需权限。 

 读取订单信息：用户本人订单
修改收货地址：订单未发货且用户二次确认
退款：满足退款条件且需要支付权限
导出数据：禁止模型直接调用
 
 模型请求中携带的用户 ID、租户 ID 和权限上下文应由服务端注入，不能信任

---

## 中国平安春招二面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-04-07 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/4b0bc7cb57d941ffa05a46cb36873fe7)

#春招# 
4.7
时间：40min
1.自我介绍
2.六级，英语现在水平
3.实习怎么是测开？
4.项目的背景，团队成员，你负责什么
5.项目是否从0到1，较为复杂的功能是什么？
6.视频续播怎么优化？
7.分布式锁是否能够防止超发，如果两个线程就是同时抢，能锁的住吗？
8.探讨优惠券超发的场景，结合12306等等
9.项目中的AI功能是什么模型，版本是多少？
10.实习过程中怎么调用大模型的，要翻墙吗？
11.平时还会什么语言
12.在这个专业你的特长是什么？
13.AI工具的使用频率，怎么用的？
14.研究生最有价值的事

---

## 秋招总结

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-12-02 ｜ [原文链接](https://www.nowcoder.com/discuss/353159005889568768)

历时两三个月，终于签约，记录一下此次秋招情况。原本打算找算法岗，但五月份没有找到合适的算法岗实习，最终找到了一个研发岗的实习，也因此，在七月份左右，开始转开发岗，java选手，由于根基浅薄，从九月中旬左右开始投简历，国庆后开始海投，一下是秋招情况 

 互联网 

 1、鼎桥通信，一面技术面，二面综合面，已拿到offer，由于听说加班比较多，所以没有签约 

 2、亚控科技，只有一面，不问技术，进去后转C++，已拿到offer，因为加班多，放弃 

 3、平安科技， 一面挂 

 4、建信金科，一面挂 

 5、北森云，一面技术面，二面也是技术面，二面挂 

 6、thoughtworks，二面挂（自我感觉挺好，最终收到感谢信） 

 7、去哪儿， 二面挂 

 8、广联达，一面通过，因为工作地点，放弃二面 

 9、亚信安全，一面技术面，二面也是技术面，无hr面，已获得offer 

 10、东方财富，二面后没有消息 

 
 

 国企 

 1、人寿研发中心，一面后至今没有消息 

 2、人寿财险研发中心， 电话通知通过面试 

 3、中国中化，因意外情况放弃面试 

 4、咪咕，二面通过，终面为群面，放弃面试 

 5、中移杭研，已签约 

 6、上交所技术，邮件通知通过面试 

 7、 中科院成都信息技术股份有限公司，一面后没有消息 

 8、中国系统，因为最开始不熟悉牛客网的排队面试系统，错过面试 

 证券 

 1、申万宏源，面试通过，需要实习两周，转正答辩后才给发offer 

 2、光大证券，面试通过，需要实习一个月以上，转正答辩通过后才给发offer 

 3、西南证券，初面通过，需要实习两个月以上，需要转正答辩 

 
 

 银行 

 1、中信银行，一面是无领导小组群面，放弃 

 2、兴业银行，分行初面无消息，总行最近才给安排终面，拒绝 

 3、兴业数金，已获得offer 

 4、民生科技，已获得offer 

 其它银行笔试后没有消息 

 
 

 其它还有一些小公司

---

## 平安科技| 算法部门直招，其余也可内推，速度给反馈

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-06-22 ｜ [原文链接](https://www.nowcoder.com/discuss/353158031292702720)

我们是 平安科技 旗下 金融壹账通 的加马平台，三个岗位可部门直招，分别是nlp团队，cv团队和ai工程化团队，发送简历到CHENJIAHAO637@pingan.com.cn 即可，会速度反馈，安排面试，面试进度的事情私聊我就行。校招生也ok，我们没那么看中工作经验(仅限于其中的nlp岗位，其他是别人招聘的，我不知道)。

 PS:目前如果是校招，直接去平安招聘官网，我的内推码是PADKbOE3，目前直接我决定的名额都是社招了。

 

 工作地点在上海或深圳，上班时间965，绝对没有加班。

 此外如果对平安旗下其余岗位感兴趣

 可参考 中国平安招聘 ，简历也可以发我邮箱，我帮内推😁。

 

 简历名备注姓名➕岗位

 

 直接给链接吧https://wetalent.pingan.com/3e4515cd64c838ad990afdbe48f9cda2/search

 

 招聘要求

---

## 一年经验总结贴

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-06-05 ｜ [原文链接](https://www.nowcoder.com/discuss/353157997318840320)

考公

 
 
 
 行测看完，申论 
 

 

 
 ***佛山市高明区委组织部

佛山高新技术产业开发区南海园管理局

***深圳市南山区委组织部

 
 国考

 
 广东选调生，浙江选调

 
 

 
 公司招聘

 
 

cyc 2018和java guide

工作攻略： https://1o24bbs.com/t/topic/8336 

 
 
 
 

 

 
 11月4日下午1点半 平安普惠 算法 
 

 
 10月29日 的南方电网 
 

 
 10月29日14:00-22:00 三七互娱65分钟笔试 
 

 
 10月24 日 19点 上交所技术 
 

 
 中信银行 实际考试 10月26日14：00到16：00 
 

 
 10月26日招商银行 笔试9点半到12点 
 

 
 10月24日 14点到15点 推荐算法一面 TCL 
 

 
 10月22 联易融 16：00-24：00 
 

 
 10 21号奇安信 算法岗 
 

 
 10月21日 海康威视 大数据 
 

 
 10月21日 拼多多 算法 
 

 
 10月20号上午 9点40-10点招商银行 信息科技岗 
 

 
 10月20号上午 11点10-11点20 安信证券 开发 算法 
 

 
 10月18 14：00到16：00 招商银行 
 

 
 10月17号 中国人寿 20点 
 

 
 10月17号富途一面 
 

 
 10月17号 招联金融 
 

 
 10月17中信银行 
 

 
 10月17号 10点 到12点招商金科 
 

 
 中信银行 信息科技已经应聘 
 

 
 10月5号已投递IBM 开发岗位 
 

 
 招商证券 金融科技 
 

 
 南方基金 
 

 
 三七互娱 机器学习开发工程师 
 

 
 10号14：00 富途 C后台 
 

 
 11号 10点 字节跳动 客户端 
 

 
 10月14号 工商银行 
 

 
 10月15号 中国移动 14：00-16：00 
 

 
 工商银行 9 26日 
 

 
 9月26农业银行 早上 9点到11点55 
 

 
 9月26迈瑞医疗 晚上19点 
 

 
 安信证券 9-23开发 算法 
 

 
 商汤科技 
 

 
 晚上9月18号，7点到8点 
 

 
 平安科技 8点到9点30 
 

 
 平安产险 
 

 
 21号 晚上 腾讯微保 
 

 
 字节 9月20日笔试 
 

 
 网易 8月23日 深度学习算法工程师 
 

 
 招银网络：9月6日 14：00-16：00 
 

 
 字节跳动：9月6日 10：00 
 

 
 腾讯微保 视觉+后台 
 

 
 中国移动 8月21日 AI 开发 
 

 
 9月17 云从科技 C++开发 
 

 
 9月17 欢聚时代 C++开发 
 

 
 虎牙 9月17 C++ 后台 
 

 
 Bigo C++ 9月17日 
 

 
 快手 8月24 计算机视觉&& C++ 
 

 
 招商银行卡中心 8月27日 研发岗 
 

 
 依图科技 9月3日 算法 
 

 
 迈瑞 9月4日 医疗图像处理 
 

 
 顺丰 机器学习工程师 9月4号 
 

 
 越秀金控 
 

 
 vivo 算法岗位 
 

 
 oppo 算法岗位 
 

 
 平安产险总部 8月30日 产品 or 算法 
 

 
 深信服 算法+开发 9月7号 
 

 
 招商银行 9月7号 
 

 
 鹏华基金：助理量化研究员 9月7日 
 

 
 微众银行 9月7号 风险算法 和策略分析岗位 
 

 
 TP-Link 算法已投递 
 

 
 CVTE 
 

 
 招联金融9月17号软件开发

---

## 每日社招岗位推荐3.24（适合0-3年）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-03-24 ｜ [原文链接](https://www.nowcoder.com/discuss/353157705638551552)

每日站内社招消息汇总

 
 ------------------------

 
 
 平安科技-资深开发工程师

 https://www.nowcoder.com/fulltime/42343?jobIds=50780&ncsr= 

深信服-大数据开发工程师

 https://www.nowcoder.com/fulltime/48066?jobIds=44522&ncsr= 

启林投资-量化开发工程师

 https://www.nowcoder.com/job/42921?jobIds=39206 

涂鸦智能-高级Java开发工程师-OS业务平台

 https://www.nowcoder.com/fulltime/48505?jobIds=45990&ncsr= 

深信服-软件测试工程师

 https://www.nowcoder.com/fulltime/48066?jobIds=44523&ncsr= 

渤海银行-Java 开发工程师

 https://www.nowcoder.com/fulltime/25753?jobIds=39517&ncsr= 

深圳蓝贝科技有限公司-Android工程师

 https://www.nowcoder.com/fulltime/37766?jobIds=42332&ncsr= 

用友-高级Java开发工程师

 https://www.nowcoder.com/fulltime/53413?jobIds=50702&ncsr= 

百度-后端系统开发工程师Python方向

 https://www.nowcoder.com/fulltime/52412?jobIds=49665&ncsr= 

陌陌-H5前端开发工程师

 https://www.nowcoder.com/fulltime/32294?jobIds=37197&ncsr= 

美团团好货-高级java工程师
 

 
 https://www.nowcoder.com/fulltime/52899?jobIds=50256&ncsr= 
 

 
 百融云创科技股份有限公司-数据分析师

 https://www.nowcoder.com/fulltime/48509?jobIds=46932&ncsr= 

帆软软件-数据分析师

 https://www.nowcoder.com/fulltime/25602?jobIds=38745&ncsr= 

中智诚科技产业发展有限公司-高级数据产品开发工程师

 https://www.nowcoder.com/fulltime/47472?jobIds=43489&ncsr= 

字节跳动-数据分析师【短视频】

 https://www.nowcoder.com/fulltime/29714?jobIds=50751&ncsr= 

深圳致星科技有限公司-产品经理/专家（安全方向）

 https://www.nowcoder.com/fulltime/28573?jobIds=40674&ncsr= 

北京所思信息科技有限责任公司-产品经理（北京/上海）

 https://www.nowcoder.com/fulltime/46032?jobIds=47992&ncsr= 

北京琥珀创想科技有限公司-产品经理（海外市场）

 https://www.nowcoder.com/fulltime/35432?jobIds=49328&ncsr= 

帆软软件-SEO运营

 https://www.nowcoder.com/fulltime/25602?jobIds=47999&ncsr= 

网易-海外游戏运营（日语）

 https://www.nowcoder.com/fulltime/47222?jobIds=50257&ncsr= 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 
 

 
 ------------------------
 

 
 

 
 点击链接私聊岗位发布者，与内推人直接沟通！

-更多社招职位： https://www.nowcoder.com/fulltime/center 

 
 

 
 
 欢迎关注【牛客职盐】，查看最新社招面经合集！
 

 
 
 

 
 
 

 
 欢迎加入牛客社招交流群，一起交流社招相关信息~每天还有社招岗位推荐哦~

---

## 春招求职记录（数据岗为主）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2020-03-21 ｜ [原文链接](https://www.nowcoder.com/discuss/353156183315914752)

楼主背景

 秋招情况：当时想找美国的工作，所以秋招都没有好好投，简历乱七八糟，没有公司捞
学校背景：211本+海外硕，统计专业读了5年半，
技术背景：代码也在学习中，目前使用的python, R, SQL, SAS, Java，JavaScript，感觉学的有点杂
春招期望：希望数据岗吧，内心其实还是挺喜欢统计的

 投递岗位

 这里慢慢介绍投了哪些岗位吧， 先开个头，之后慢慢补 

 1. 互联网

 字节（数据分析）
进展：一面凉
问题： 

 自我介绍 实习经历（楼主在携程做过销售运营实习生，所以问了一下这个经历） 喜欢什么app （答：新浪微博） 怎么用数据分析新浪微博广告多带来的用户流失？
（面试官希望听到你怎么去设立指标，怎么关联相关指标） 美团
进展：测评完

 腾讯 （机器学习方面的）
进展： 无

 携程
进展：测评完

 快手 （数据分析）
进展：笔试完， 面试（4/6）
问题：

 你的职业规划怎么样 自我介绍 介绍一个做过的项目 机器学习了解吗，能说一个算法吗（我说的SVM） 随机森林了解吗，能说一下吗 AUC了解吗，能说一下吗 怎么看热门视频收看占比越高，新用户流失率越低？
答：因果倒置，新用户接触的一开始都是热门视频，而且占比是个相对值，也要考虑绝对值 怎么分析用户留存率下降，前提是数据准确无误
答：可以从新老用户，渠道分析，功能分析去考虑 ps这个可以看人人都是产品经理的文章 了解ABTest吗，能说一下怎么实现的吗
答： 按照这几个步骤来 https://zhuanlan.zhihu.com/p/68019926 ，分析指标可以从以下几个点考虑 https://www.zhihu.com/question/25410333/answer/38300514 sql题，求每组加总之后的最大值 搜狐
进展： 无

 360
进展： 测评完

 一加科技
进展：无

 虎牙
进展：无

 2. 快消

 宝洁
进展：凉（3/21）

 优衣库
进展：AI测评完， 人才测评（3/27）， 面试预通知（4/3）

 3. 金融、银行

 平安科技（算法工程师-数据挖掘方向）
进展：笔试完

 平安金融（数据分析）
进展：无

 太平洋产险（数据应用）
进展：测评一（3/24），测评二，睡过了笔试，凉

 广发（管培生-数据方向）
进展： 无

 广东南粤银行（管培）
进展：笔试完

 4. 其他

 核桃编程 （管培生）
进展：面试完（3/27）

 新东方 （管培生）
进展： 测评，小作文没写完，凉

 步步高教育
进展：测评

 时代中国
进展； 测评（3/27）

 ==== 啰哩啰嗦一下 ====
最近帮一个startup干活中，近一周都挺忙的，可能看的少，大家一起加油！！！
欠了好几个测评，挤着时间在做。。。

---

## 2020算法岗面经集合

来源：牛客网 ｜ 类型：面经 ｜ 发布：2020-02-27 ｜ [原文链接](https://www.nowcoder.com/discuss/353147746544721920)

【商汤】实习经验分享｜商汤公司CV岗 
【BIGO】Bigo算法面经（顺便求建议） https://www.nowcoder.com/discuss/350733 
【百度、字节跳动】算法面经：百度，字节跳动 https://www.nowcoder.com/discuss/350817 
【微软】微软苏州面经 https://www.nowcoder.com/discuss/350440 
【小米】小米视觉算法面经 https://www.nowcoder.com/discuss/350587 
【百度】百度大搜VS(垂搜)面经回馈牛客 https://www.nowcoder.com/discuss/349847 
【华为、多益网络、29所、寒武纪、中兴、云从科技、追一科技、海康、趋势科技、星环科技、BIGO、京东、小米、农行、招银网络、VIVO、百度】推荐系统算法岗秋招个人总结，整理面经和心得，感谢回馈牛油 https://www.nowcoder.com/discuss/349454 
【小红书、科大讯飞、58、滴滴、马蜂窝、百信银行】我的秋招记录——（面经+感悟） https://www.nowcoder.com/discuss/348316 
【美团、快手、Keep、小米、OPPO、贝壳】秋招总结帖 https://www.nowcoder.com/discuss/342038 
【快看漫画、AiBee、新浪、慧科、新东方、联通、华为、】秋招面经——干货不多 https://www.nowcoder.com/discuss/339289 
【奥比中光、顺丰科技、中信、苏宁、TCL、蜂巢】非科班算法2020秋招经历总结 https://www.nowcoder.com/discuss/338172 
【美团】美团算法岗面经 https://www.nowcoder.com/discuss/338662 
【美团】美团算法岗面经 https://www.nowcoder.com/discuss/338662 
【百度，顺丰，依图，阿里，京东】总结一下自己的秋招吧 附带面经。 https://www.nowcoder.com/discuss/337100 
【智加科技、之江实验室、虹软】秋招小结 https://www.nowcoder.com/discuss/335637 
【百度、华为、拼多多、字节、小米、航天三院】2019秋招总结（算法工程师，非科班） https://www.nowcoder.com/discuss/331793 
【搜狗、拼多多、猿辅导、贝壳、滴滴、京东、好未来、招行信用卡、华为】秋招结束，算法面经总结帖 https://www.nowcoder.com/discuss/332004 
【智加科技】最后，还是选择了智加科技Plusai(秋招总结，长文) https://www.nowcoder.com/discuss/334857 
【字节跳动】回报牛客：发一下字节算法工程师面经，时间久了只能发个大概。 https://www.nowcoder.com/discuss/330565 
【华为】华为算法面经 https://www.nowcoder.com/discuss/328242 
【微软、阿里、腾讯、百度、快手、字节跳动、美团、拼多多、京东】微软阿里腾讯百度快手头条美团拼多多京东等面经 https://www.nowcoder.com/discuss/328114 
【思科、平安科技、快手、字节跳动、英特尔、华为、TP_LINK、寒武纪】个人秋招面经汇总，和大家交流分享一下 https://www.nowcoder.com/discuss/323813 
【乐贝】乐贝电商面经 https://www.nowcoder.com/discuss/324717 
【顺丰】顺丰同城算法面试经验 https://www.nowcoder.com/discuss/324588 
【VIVO、TP_LINK、字节跳动、百度、华为】秋招总结：非机器学习科班学生漫长的算法工程师上岸之旅 https://www.nowcoder.com/discuss/326300 
【字节跳动】十面字节跳动，老哥们节日快乐 https://www.nowcoder.com/discuss/324100 
【字节跳动】字节跳动——机器人算法工程师（视频面试） https://www.nowcoder.com/discuss/323272 
【联影】联影——算法面经 https://www.nowcoder.com/discuss/323292 
【明略】明略——科学院算法工程师 https://www.nowcoder.com/discuss/323279 
【阿里】阿里算法岗面经 https://www.nowcoder.com/discuss/318821 
【中国移动】中国移动人工智能研究院 电信-广州深圳面经 https://www.nowcoder.com/discuss/322005 
【滴滴、虎牙、星环科技、盛大游戏、百度】机器学习算法岗秋招面试总结 https://www.nowcoder.com/discuss/***402 
【阿里】阿里算法岗面经 https://www.nowcoder.com/discuss/318821 
【寒武纪】寒武纪深度学习框架研发工程师面经 https://www.nowcoder.com/discuss/***673 
【云从科技、美团、百度、网易、京东、阿里、华为、依图】菜鸡的算法岗面筋 https://www.nowcoder.com/discuss/***551 
【蚂蚁，滴滴，百度，浦发，携程，paypal，欢聚时代，巨人网络】上海算法秋招总结(只考虑上海的同学可以参考) https://www.nowcoder.com/discuss/318508 
【阿里、华为、海康威视、滴滴、大华、欢聚时代、网易雷火】秋招基本结束，回馈牛油，算法精华面经 https://www.nowcoder.com/discuss/315179 
【中兴】秋招总结 前后15天 已签中兴 （感觉心态又强大了些） https://www.nowcoder.com/discuss/315149 
【华为】华为厦门地区还愿，附面经 https://www.nowcoder.com/discuss/316134 
【科大讯飞】渣渣的艰难的科大讯飞 https://www.nowcoder.com/discuss/315658 
【农行】农行上研还愿，附上秋招总结和农行笔面体检经！ https://www.nowcoder.com/discuss/315584 
【TP_LINK、拼多多、欢聚时代、旷视、美团、字节跳动】回馈牛客，发一波2019算法秋招面经 https://www.nowcoder.com/discuss/313708 
【有赞、快手、阿里、华为、美团、搜狗】秋招算法面经 https://www.nowcoder.com/discuss/315670 
【云从】云从cv面经, 攒人品, 许愿求上岸 https://www.nowcoder.com/discuss/314544 
【作业帮、京东、BIGO、科大讯飞、快手】秋招上岸，感谢快手，回馈牛客 https://www.nowcoder.com/discuss/315174 
【360、微博、百度、字节跳动】广告算法秋招总面经 https://www.nowcoder.com/discuss/312020 
【京东】京东算法工程师补招面经 https://www.nowcoder.com/discuss/311573 
【字节跳动】字节跳动效率工程团队 算法实习生 一面凉经 https://www.nowcoder.com/discuss/311673 
【爱奇艺】爱奇艺机器学习算法远程面经 https://www.nowcoder.com/discuss/309558 
【拼多多、触宝、字节跳动、快手、阿里、趋势科技、新浪微博、同花顺、VIVO、百度】秋招面试总结 https://www.nowcoder.com/discuss/310079 
【依图】依图算法面经 https://www.nowcoder.com/discuss/309753 
【滴滴】滴滴金融二面面经+拼多多对话一面（NLP） https://www.nowcoder.com/discuss/308182 
【京东】京东AI面经（凉经） https://www.nowcoder.com/discuss/308660 
【招银网络】招银网络 算法 面经 https://www.nowcoder.com/discuss/308783 
【百度】百度知识图谱nlp日常实习一面凉 https://www.nowcoder.com/discuss/304019 
【贝壳】贝壳算法面经 https://www.nowcoder.com/discuss/305401 
【华为】华为面经-算法工程师-上海无线 https://www.nowcoder.com/discuss/305463 
【拼多多】拼多多正式批上海凉经 https://www.nowcoder.com/discuss/303648 
【招银】招银（深圳）NLP算法实习到转正经历 https://www.nowcoder.com/discuss/303355 
【招银】招银算法面经-杭州 https://www.nowcoder.com/discuss/301991 
【字节跳动、百度、依图、拼多多、海康、美团】算法上岸，特别回馈一下牛客上，发一波面经，祝各位前途似锦 https://www.nowcoder.com/discuss/302700 
【58】58同城算法面经 https://www.nowcoder.com/discuss/301186 
【拼多多、腾讯、阿里、科大讯飞、大疆、地平线、追一科技】2020届算法岗秋招已到尾声，在此记录全部历程（有面经） https://www.nowcoder.com/discuss/301668 
【电信】上海电信研究院算法一面凉经 https://www.nowcoder.com/discuss/297212 
【拼多多】拼多多算法面经 https://www.nowcoder.com/discuss/299369 
【新浪】新浪算法一面凉经 https://www.nowcoder.com/discuss/298607 
【依图科技】依图算法工程师已签约，秋招完整面经回馈牛客 https://www.nowcoder.com/discuss/297368 
【友塔游戏】友塔游戏算法一面面经 https://www.nowcoder.com/discuss/299556 
【阿里、OPPO、VIVO、海康、旷视科技、华为、拼多多、依图科技】秋招上岸，经验分享 https://www.nowcoder.com/discuss/293565 
【OPPO】OPPO机器学习算法工程师面经 https://www.nowcoder.com/discuss/294164 
【大疆、华为、海康、图森、小马智行、地平线、momenta、滴滴】SLAM秋招面经 https://www.nowcoder.com/discuss/294308 
【阿里、腾讯、pony、华为、图森未来、地平线、百度、滴滴、快手】非CS科班面经 https://www.nowcoder.com/discuss/294495 
【腾讯】图像处理、计算机视觉算法面经 https://www.nowcoder.com/discuss/294435 
【腾讯、京东、百度、星环科技、小米】offer call 还愿，也总结下秋招吧 https://www.nowcoder.com/discuss/294270 
【媒智科技】媒智科技CV算法面经 https://www.nowcoder.com/discuss/295411 
【商汤科技】商汤凉经 https://www.nowcoder.com/discuss/291250 
【顺丰，滴滴，快手，依图，腾讯，远景，百度，搜狗，oppo，58同城，华为】转行渣硕的算法路，记录走过的坑和一些笔经面经给转行算法的同学 https://www.nowcoder.com/discuss/295287 
【小米】小米一二面面经。cv图像 https://www.nowcoder.com/discuss/291307 
【招银网络】招银网络两面凉经(算法+开发) https://www.nowcoder.com/discuss/291314 
【VIVO】写一下vivo的面经贡献给牛油吧（sp已拒） https://www.nowcoder.com/discuss/289941 
【VIVO】vivo算法提前批面经(已拿offer) https://www.nowcoder.com/discuss/289716 
【大疆】我的大疆(Dji)2019校招经验分享 https://www.nowcoder.com/discuss/288230 
【阿里】阿里 算法岗意向书 还愿附面经 https://www.nowcoder.com/discuss/288226 
【阿里，百度，腾讯，美团，网易】阿里，百度，腾讯，美团，网易互娱等公司算法面经 https://www.nowcoder.com/discuss/290749 
【虎牙、商汤、字节跳动、海康、VIVO、腾讯、华为、中兴】秋招经历，顺便OFFER求比较 https://www.nowcoder.com/discuss/288991 
【科大讯飞】科大讯飞算法提前批凉经 https://www.nowcoder.com/discuss/289720 
【旷视科技】旷视五面挂经 https://www.nowcoder.com/discuss/290118 
【依图科技】【依图科技】 还愿面经 https://www.nowcoder.com/discuss/289488 
【云从】云从科技cv岗北京视频面上岸面经 https://www.nowcoder.com/discuss/290772 
【招银网络】招银一面凉经（投的算法） https://www.nowcoder.com/discuss/290742 
【追一科技、华为、蘑菇街、云从、科大讯飞】2020算法上岸路-附面经 https://www.nowcoder.com/discuss/289916 
【百度】百度面经 https://www.nowcoder.com/discuss/286628 
【云从】云从视觉面经，三面 https://www.nowcoder.com/discuss/286221 
【字节跳动】字节cv一面凉经 https://www.nowcoder.com/discuss/285880 
【快手】快手cv-面经 https://www.nowcoder.com/discuss/283619 
【平安】平安寿险算法工程师现场面面经(西安场) https://www.nowcoder.com/discuss/284310 
【携程】携程算法一二面面经 https://www.nowcoder.com/discuss/285002 
【猿辅导】2020猿辅导面经 https://www.nowcoder.com/discuss/284924 
【云从】2020秋招个人总结帖 https://www.nowcoder.com/discuss/284917 
【招银】招银网络科技算法岗面经 https://www.nowcoder.com/discuss/283768 
【中国电信】许愿电信云算法offer（附面经） https://www.nowcoder.com/discuss/283721 
【依图】依图三面凉经-【算法工程师-上海/杭州/北京】 https://www.nowcoder.com/discuss/279984 
【远景】远景一二三面面经 https://www.nowcoder.com/discuss/280938 
【字节跳动、华为、哔哩哔哩、深信服、中兴】非科班的秋招总结 https://www.nowcoder.com/discuss/280974 
【百度】百度CV面经 https://www.nowcoder.com/discuss/279827 
【百度】百度机器学习/数据挖掘一面面经（60min 上海）： https://www.nowcoder.com/discuss/278973 
【阿里】阿里巴巴面经-NLP https://www.nowcoder.com/discuss/279013 
【海康】海康 研究院 图像算法 面经 https://www.nowcoder.com/discuss/279216 
【小红书】小红书收到oc，算法岗，base上海，前来还愿 https://www.nowcoder.com/discuss/279278 
【新浪】新浪微博凉经 https://www.nowcoder.com/discuss/279934 
【依图】依图三面凉经-【算法工程师-上海/杭州/北京】 https://www.nowcoder.com/discuss/279984 
【招银网络】复盘一下招银网络科技笔试-算法岗 https://www.nowcoder.com/discuss/279563 
【招银网络】分享招银网络科技面经，希望好运来 https://www.nowcoder.com/discuss/277363 
【中兴】中兴一面面经 https://www.nowcoder.com/discuss/279807 
【字节跳动、华为】【面经】字节跳动/华为 算法实习面试 https://www.nowcoder.com/discuss/275818 
【BIGO】Bigo北京场，三轮技术+一轮HR面经(计算机视觉算法岗) https://www.nowcoder.com/discuss/273695 
【百度】百度现场面一二面面经（二面挂） https://www.nowcoder.com/discuss/273633 
【百度】百度算法面经 https://www.nowcoder.com/discuss/273306 
【华为、OPPO、科大讯飞、农行】面经分享 https://www.nowcoder.com/discuss/273581 
【京东、小米、腾讯、华为、VIVO、深信服】终于上岸，总结一波秋招 https://www.nowcoder.com/discuss/273692 
【明略科技】明略算法凉经 https://www.nowcoder.com/discuss/272722 
【招银网络】招银网络算法岗面经 https://www.nowcoder.com/discuss/273584 
【中科星图】中科星图面经 https://www.nowcoder.com/discuss/272772 
【58】58同城 算法一二面 https://www.nowcoder.com/discuss/269190 
【VIVO】vivo 机器学习算法工程师（互联网方向）面经 https://www.nowcoder.com/discuss/269995 
【中新赛克】中新赛克笔试面试 https://www.nowcoder.com/discuss/270313 
【大华】大华一面凉经 https://www.nowcoder.com/discuss/267387 
【京东】京东算法上海现场面经(9.18-9.19) https://www.nowcoder.com/discuss/267488 
【京东】热乎的京东算法岗面经 https://www.nowcoder.com/discuss/267177 
【美团】美团一面凉经 https://www.nowcoder.com/discuss/267490 
【拼多多】拼多多算法oc https://www.nowcoder.com/discuss/266617 
【商汤】热乎的商汤面筋，大家不来一碗？ https://www.nowcoder.com/discuss/267852 
【明略科技】明略科技算法工程师现场面面经 https://www.nowcoder.com/discuss/265795 
【依图科技】依图科技CV算法现场面 三面凉经 https://www.nowcoder.com/discuss/266137 
【旷视科技】旷视计算机视觉算法工程师二面挂经 https://www.nowcoder.com/discuss/261742 
【乐信】乐信AI工程师二面水经 https://www.nowcoder.com/discuss/261746 
【明略】明略算法岗面经 https://www.nowcoder.com/discuss/261529 
【阿里】阿里巴巴 饿了么 算法一面 https://www.nowcoder.com/discuss/260752 
【招银】热乎的招银网络科技算法岗面经 https://www.nowcoder.com/discuss/260851 
【百度、寒武纪、作业帮、科大讯飞、追一科技、腾讯】NLP and 机器学习面经，回馈牛客 https://www.nowcoder.com/discuss/257607 
【百度、腾讯、美团、拼多多】百度、腾讯、美团、pdd面经 https://www.nowcoder.com/discuss/256725 
【旷视科技】旷世二面凉经，算法 https://www.nowcoder.com/discuss/258479 
【美团】美团算法岗面经 https://www.nowcoder.com/discuss/256642 
【图森】图森未来-感知算法工程师-面经 https://www.nowcoder.com/discuss/258292 
【小米】分享一个nlp算法小米二面凉经 https://www.nowcoder.com/discuss/258211 
【云从】云从cv凉面 https://www.nowcoder.com/discuss/257748 
【360】360算法面经：一面轻松，二面开始基本就挂了。 https://www.nowcoder.com/discuss/255303 
【拼多多】pdd一面凉经 https://www.nowcoder.com/discuss/255299 
【小米】小米 nlp 算法二面 https://www.nowcoder.com/discuss/255486 
【小米】小米算法岗凉的透透的凉经 https://www.nowcoder.com/discuss/254970 
【小米】热乎的小米机器学习面经奉上，攒一波人品求面试过 https://www.nowcoder.com/discuss/254923 
【华为】华为面试 https://www.nowcoder.com/discuss/252105 
【招银】招银凉经——算法 https://www.nowcoder.com/discuss/252842 
【广发】广发研发中心面试记录 https://www.nowcoder.com/discuss/250660 
【华为】2020华为面经-西安站 https://www.nowcoder.com/discuss/251302 
【拼多多】收到拼多多offer call和意向书，贡献一波面经 https://www.nowcoder.com/discuss/250434 
【中兴】中兴图像算法面经（哈尔滨） https://www.nowcoder.com/discuss/250532 
【百度】百度 算法实习 https://www.nowcoder.com/discuss/248199 
【寒武纪】寒武纪深度学习解决方案工程师 https://www.nowcoder.com/discuss/248823 
【寒武纪】九月份首面：寒武纪 深度学习框架研发工程师（一面） https://www.nowcoder.com/discuss/248781 
【美团】美团点评机器学习面经，发面经求offer！！ https://www.nowcoder.com/discuss/249723 
【拼多多】拼多多oc + 面经 + 一些感想 https://www.nowcoder.com/discuss/247965 
【依图、海康、商汤、大疆、字节跳动】秋招小结：感受+面经（CV算法岗） - 09.07 https://www.nowcoder.com/discuss/248664 
【有赞】有赞 算法 一面 https://www.nowcoder.com/discuss/248772 
【有赞】有赞一面凉经（机器学习算法） https://www.nowcoder.com/discuss/247866 
【中兴】中兴算法工程师现场面面经 https://www.nowcoder.com/discuss/249596 
【ThoughtWork】Thoughtworks面经分享 https://www.nowcoder.com/discuss/246188 
【大华】大华提前批面经(offer) https://www.nowcoder.com/discuss/246171 
【竞技世界】竞技世界面经 https://www.nowcoder.com/discuss/247099 
【农行】陕西农行ABC 一面 https://www.nowcoder.com/discuss/246535 
【商汤科技】商汤二面凉经，赞人品 https://www.nowcoder.com/discuss/246626 
【小米】小米面经 https://www.nowcoder.com/discuss/247482 
【百度】手百feed流推荐算法工程师三面面经 https://www.nowcoder.com/discuss/245284 
【大华】大华算法面经 https://www.nowcoder.com/discuss/245023 
【京东】京东算法岗面经 https://www.nowcoder.com/discuss/245037 
【腾讯】腾讯wxg推荐算法工程师三面面经 https://www.nowcoder.com/discuss/245257 
【作业帮】作业帮 20届毕业生 已经面完HR面 https://www.nowcoder.com/discuss/245347 
【BIGO】BIGO 计算机视觉一面 https://www.nowcoder.com/discuss/244080 
【拼多多、依图、云从科技、美团、海康、欢聚时代、百度、追一科技、字节跳动】非科班渣硕秋招面经和总结 https://www.nowcoder.com/discuss/243926 
【依图、科大讯飞】最近两个NLP面经(依图+讯飞) https://www.nowcoder.com/discuss/244412 
【网易、浦发、360、小米、猿辅导】总结下这段时间的面经，算法岗，同时许愿offer https://www.nowcoder.com/discuss/243252 
【360、陌陌、字节跳动】【360/陌陌/字节跳动面试复盘】总结不足，继续向前！ https://www.nowcoder.com/discuss/242808 
【广联达】广联达面筋双手奉上！！！ https://www.nowcoder.com/discuss/242943 
【猿辅导】猿辅导CV上岸面经 https://www.nowcoder.com/discuss/242340 
【拼多多】pdd开奖 https://www.nowcoder.com/discuss/242325 
【BIGO】BIGO计算机视觉一面凉经8.30 https://www.nowcoder.com/discuss/239639 
【哔哩哔哩】b站算法凉经 https://www.nowcoder.com/discuss/239826 
【百度，有道，腾讯】一些算法面经（百度，有道，腾讯） https://www.nowcoder.com/discuss/240136 
【海康】海康威视面经 https://www.nowcoder.com/discuss/239336 
【京东】京东算法一面凉经 https://www.nowcoder.com/discuss/241230 
【字节跳动】字节跳动 ai lab cv工程师 https://www.nowcoder.com/discuss/239350 
【字节跳动】字节跳动三面（凉） https://www.nowcoder.com/discuss/241121 
【360】360算法岗面经 https://www.nowcoder.com/discuss/238749 
【360】360商业化广告8.28面经 https://www.nowcoder.com/discuss/238403 
【BIGO】bigo NLP算法工程师面试贴 https://www.nowcoder.com/discuss/238781 
【虹软】虹软-视觉算法-面经 https://www.nowcoder.com/discuss/238556 
【云从科技】云从科技-机器学习岗-2技术面+1hr面 https://www.nowcoder.com/discuss/238351 
【字节跳动】还愿，顺便附上头条面筋 https://www.nowcoder.com/discuss/238718 
【滴滴】滴滴算法面经 https://www.nowcoder.com/discuss/237408 
【阿里】面试体验极其难受的阿里算法岗面经 https://www.nowcoder.com/discuss/237667 
【拼多多】拼多多武汉开奖了（NLP面经） https://www.nowcoder.com/discuss/237513 
【百度、滴滴、阿里】互联网公司算法面经（希望给大家提供一点帮助） https://www.nowcoder.com/discuss/236441 
【京东】京东 面经cv方向 https://www.nowcoder.com/discuss/235437 
【小米】小米搜索算法转正面试 https://www.nowcoder.com/discuss/235165 
【字节跳动】字节跳动 头条 算法 面经 已拿offer意向书 https://www.nowcoder.com/discuss/235500 
【作业帮】作业帮1,2,3面面经（不包含hr面） https://www.nowcoder.com/discuss/235791 
【360】360机器学习工程师面经 https://www.nowcoder.com/discuss/234803 
【小米】小米-机器学习算法工程师-一面面经 https://www.nowcoder.com/discuss/234961 
【360】360 搜索广告算法工程师一面凉经 https://www.nowcoder.com/discuss/234108 
【华为】华为 人工智能 面经 https://www.nowcoder.com/discuss/233633 
【拼多多】拼多多算法 一 二面经 https://www.nowcoder.com/discuss/233828 
【百度、网易】【百度】三面+【网易】二面 算法面经 https://www.nowcoder.com/discuss/231327 
【华为】华为面经 粤港澳地区优招 https://www.nowcoder.com/discuss/232187 
【深信服】【深信服算法工程师一面-复盘】-希望能有二面 https://www.nowcoder.com/discuss/232192 
【有钻】有赞算法面经 https://www.nowcoder.com/discuss/232844 
【字节跳动、蘑菇街】字节跳动，蘑菇街凉面 https://www.nowcoder.com/discuss/23***8 
【寒武纪、作业帮、百度、腾讯、拼多多、蘑菇街】算法工程师面经+少量后端内容 2019年8月 BAT面经都有 https://www.nowcoder.com/discuss/231656 
【地平线】2020地平线提前批算法面经（凉经） https://www.nowcoder.com/discuss/230211 
【旷视科技】旷视2020校招-提前批-算法面经 https://www.nowcoder.com/discuss/229537 
【猿辅导】猿辅导 计算机视觉算法岗一面面经（发面精，攒人品） https://www.nowcoder.com/discuss/229500 
【作业帮、腾讯】作业帮NLP面试+腾讯NLP面试 https://www.nowcoder.com/discuss/230234 
【百度】百度搜索岗视频内容搜索算法一面二面面试记录 https://www.nowcoder.com/discuss/228452 
【贝壳】贝壳 算法凉经 https://www.nowcoder.com/discuss/228774 
【阿里】阿里 机器学习算法岗 一面 https://www.nowcoder.com/discuss/228866 
【欢聚时代】欢聚时代二面整体GG，但貌似还有第三面 https://www.nowcoder.com/discuss/228449 
【美团】20届秋招美团算法凉经 https://www.nowcoder.com/discuss/228890 
【星环科技】星环科技NLP电话面试 https://www.nowcoder.com/discuss/228772 
【云从科技】2020提前批云从面经 https://www.nowcoder.com/discuss/229326 
【云从科技】计算机视觉面经之云从科技(offer) https://www.nowcoder.com/discuss/229031 
【云从科技】计算机视觉面经之tplink(offer) https://www.nowcoder.com/discuss/229028 
【追一科技】追一科技一二面凉凉经 算法 对抗样本 https://www.nowcoder.com/discuss/228765 
【字节跳动】字节跳动-ailab-视觉算法面经 https://www.nowcoder.com/discuss/229358 
【百度】百度 深度学习平台部 凉经 https://www.nowcoder.com/discuss/227906 
【美团】美团机器学习一面面经 https://www.nowcoder.com/discuss/228061 
【浦发】浦发面经-上海 https://www.nowcoder.com/discuss/227818 
【商汤科技】【面试】商汤科技 - CV研究员 https://www.nowcoder.com/discuss/227554 
【深信服】深信服一面面经 https://www.nowcoder.com/discuss/228067 
【腾讯】腾讯后台一面面(liang)经 https://www.nowcoder.com/discuss/227601 
【网易】网易云音乐面经？？？ https://www.nowcoder.com/discuss/227605 
【网易】网易游戏互娱，人工智能岗(Cv方向)一面面经 https://www.nowcoder.com/discuss/227344 
【云从科技】云从上海计算机视觉面经 https://www.nowcoder.com/discuss/228102 
【云从科技】云从科技-计算机视觉算法工程师-面经 https://www.nowcoder.com/discuss/227716 
【追一科技】追一科技 知识图谱算法岗 凉经 https://www.nowcoder.com/discuss/227904 
【追一科技】追一 NLP凉经 https://www.nowcoder.com/discuss/227752 
【字节跳动】字节跳动算法岗一二面面经 https://www.nowcoder.com/discuss/227743 
【作业帮】作业帮NLP面经 https://www.nowcoder.com/discuss/227552 
【地平线】地平线面经 https://www.nowcoder.com/discuss/226965 
【拼多多】拼多多 2020.08.17 算法岗面经 https://www.nowcoder.com/discuss/226906 
【字节跳动】字节跳动算法工程师岗一二三面经 https://www.nowcoder.com/discuss/226960 
【百度】百度提前批机器学习算法二面面经 https://www.nowcoder.com/discuss/226065 
【百度,字节跳动,美团】秋招上岸，回馈牛友一波面经 https://www.nowcoder.com/discuss/226526 
【阿里】阿里一面 https://www.nowcoder.com/discuss/225972 
【海康】8月17 20:30 海康威视 算法一面凉经 34分钟 https://www.nowcoder.com/discuss/226298 
【虎牙】虎牙多媒体算法视频一面 https://www.nowcoder.com/discuss/225339 
【拼多多】拼多多图像算法凉经 https://www.nowcoder.com/discuss/225968 
【深信服】2020深信服提前批面经（凉经） https://www.nowcoder.com/discuss/226440 
【网易】网易云机器学习一面36min https://www.nowcoder.com/discuss/225454 
【依图科技】依图科技-算法-计算机视觉【面经】 https://www.nowcoder.com/discuss/225571 
【优酷】阿里优酷机器学习岗位一面面经，虽然希望不要凉，但是估计已凉 https://www.nowcoder.com/discuss/225737 
【猿辅导】猿辅导二面面经 https://www.nowcoder.com/discuss/225338 
【字节跳动】字节跳动算法二面凉经 https://www.nowcoder.com/discuss/226706 
【字节跳动】字节二面凉经 https://www.nowcoder.com/discuss/226657 
【字节跳动】字节跳动面试一面凉凉 https://www.nowcoder.com/discuss/226622 
【字节跳动】字节跳动算法岗一面凉经 https://www.nowcoder.com/discuss/226619 
【作业帮】2020作业帮提前批面经（凉经） https://www.nowcoder.com/discuss/226439 
【大华】浙江大华凉凉凉面经，我不配学算法 https://www.nowcoder.com/discuss/224604 
【华为】华为，愉快的面经 https://www.nowcoder.com/discuss/224977 
【拼多多】PDD图像算法一面凉经 https://www.nowcoder.com/discuss/224360 
【依图科技】依图科技SP专场算法岗面经 https://www.nowcoder.com/discuss/224757 
【阿里】阿里云机器学习岗一面面经 https://www.nowcoder.com/discuss/223799 
【蘑菇街】蘑菇街算法一面 https://www.nowcoder.com/discuss/222765 
【拼多多】拼多多一面 https://www.nowcoder.com/discuss/222772 
【腾讯】腾讯 一面 面经 https://www.nowcoder.com/discuss/222541 
【依图】依图 算法 二面凉经 https://www.nowcoder.com/discuss/222710 
【猿辅导】猿辅导算法一面面经 https://www.nowcoder.com/discuss/222638 
【京东】【面经】京东零售 - 搜索与推荐平台部 - 算法岗 https://www.nowcoder.com/discuss/221822 
【旷视科技】旷视提前批（算法研究员，3轮技面+HR面+终面） https://www.nowcoder.com/discuss/222073 
【美团】美团机器学习视频面试一面面经(提前批) https://www.nowcoder.com/discuss/222018 
【阿里】阿里大文娱算法一面凉经 https://www.nowcoder.com/discuss/221185 
【猿辅导】猿辅导算法岗一面凉经 https://www.nowcoder.com/discuss/221479 
【Shopee】shopee 一二面经 https://www.nowcoder.com/discuss/220443 
【滴滴】滴滴出行 提前批SP专场 算法工程师 三面面经 https://www.nowcoder.com/discuss/220938 
【格力】格力人工智能岗位提前批电话面试 https://www.nowcoder.com/discuss/219493 
【京东】京东 提前批 推荐与搜索平台 算法三面 面经 https://www.nowcoder.com/discuss/219957 
【科大讯飞】科大讯飞AI研究院内推一面凉经 https://www.nowcoder.com/discuss/219638 
【旷视】旷视面经 https://www.nowcoder.com/discuss/221103 
【旷视科技】旷视slam岗秋招面经 https://www.nowcoder.com/discuss/219601 
【旷视科技】旷视提前批算法面经（3技术面+1交叉技术面+hr面+终面） https://www.nowcoder.com/discuss/220004 
【拼多多】拼多多算法一面面经 https://www.nowcoder.com/discuss/220011 
【拼多多】拼多多 提前批算法岗 南京现场面三轮面经！！！ https://www.nowcoder.com/discuss/220591 
【拼多多】拼多多学霸批 算法工程师面经 https://www.nowcoder.com/discuss/220587 
【拼多多】武汉拼多多算法工程师面经 https://www.nowcoder.com/discuss/220959 
【拼多多】拼多多武汉现场面经 https://www.nowcoder.com/discuss/220921 
【腾讯】腾讯一面来了。 https://www.nowcoder.com/discuss/220529 
【猿辅导】【猿辅导】深度学习算法工程师-秋招首面-过 https://www.nowcoder.com/discuss/221035 
【字节跳动】头条提前批算法面经（2技术面+1leader面） https://www.nowcoder.com/discuss/220966 
【百度】百度推荐技术平台一面凉经 https://www.nowcoder.com/discuss/218722 
【图森未来】图森未来感知组计算机视觉算法面经 https://www.nowcoder.com/discuss/218937 
【追一科技】【追一科技】视觉算法二面和CTO面 https://www.nowcoder.com/discuss/218919 
【字节跳动】头条南京后端上岸 https://www.nowcoder.com/discuss/218650 
【顺丰科技】顺丰 机器学习一面 https://www.nowcoder.com/discuss/218219 
【作业帮】【作业帮NLP】成功面筋 https://www.nowcoder.com/discuss/218590 
【作业帮】作业帮 视觉算法工程师 面经 https://www.nowcoder.com/discuss/218362 
【作业帮】作业帮 机器学习算法面经 https://www.nowcoder.com/discuss/218216 
【OPPO】扔出面经求offer https://www.nowcoder.com/discuss/217402 
【百度】百度提前批NLP算法三面面经 https://www.nowcoder.com/discuss/217396 
【欢聚时代】欢聚时代-视频编解码算法工程师（一面） https://www.nowcoder.com/discuss/217204 
【快手】快手2020届提前批面经--推荐算法工程师 https://www.nowcoder.com/discuss/217487 
【诺瓦】诺瓦软件开发SP专场凉经 https://www.nowcoder.com/discuss/217753 
【拼多多】拼多多学霸批NLP面经 https://www.nowcoder.com/discuss/217515 
【追一科技】追一科技机器学习算法工程师面经 https://www.nowcoder.com/discuss/217585 
【字节跳动】收到头条意向书，分享一点面经 https://www.nowcoder.com/discuss/217326 
【阿里】阿里 达摩院 cv 算法 面经 https://www.nowcoder.com/discuss/216797 
【拼多多】拼多多提前批算法工程师面经 https://www.nowcoder.com/discuss/216469 
【字节跳动】字节跳动ailab面经 https://www.nowcoder.com/discuss/216993 
【字节跳动】字节跳动 算法 已拿意向书 https://www.nowcoder.com/discuss/216672 
【阿里、百度、京东】20校招AI算法岗（目前阿里+百度+京东offer）持续更新 https://www.nowcoder.com/discuss/216117 
【寒武纪】寒武纪深度学习三面面经 https://www.nowcoder.com/discuss/216007 
【欢聚时代】欢聚时代机器学习算法工程师一面 https://www.nowcoder.com/discuss/215792 
【京东】京东广告部 一面面经 https://www.nowcoder.com/discuss/215667 
【拼多多】拼多多提前批算法工程师面经 https://www.nowcoder.com/discuss/216469 
【依图、旷视】[面经] 依图-旷视cv算法面经 https://www.nowcoder.com/discuss/215800 
【优酷】阿里优酷算法工程师电话一面面经 https://www.nowcoder.com/discuss/215907 
【云从科技】云从机器学习面经 https://www.nowcoder.com/discuss/215651 
【字节跳动】字节跳动算法岗提前批面经 https://www.nowcoder.com/discuss/215883 
【字节跳动】字节跳动提前批ailab面经 https://www.nowcoder.com/discuss/215858 
【作业帮】作业帮CV一面 https://www.nowcoder.com/discuss/215679 
【作业帮】作业帮一面凉经 https://www.nowcoder.com/discuss/216131 
【作业帮】作业帮nlp面经 https://www.nowcoder.com/discuss/215140 
【快手】快手提前批 商业化部门三面 机器学习算法 广告算法 面经 https://www.nowcoder.com/discuss/213940 
【腾讯】腾讯CDG社交广告一面头条Data四面 面经 https://www.nowcoder.com/discuss/213960 
【作业帮】作业帮一面 https://www.nowcoder.com/discuss/214657 
【北京智云视图】北京智云视图算法工程师面试经历 https://www.nowcoder.com/discuss/213750 
【顺丰】顺丰科技视觉算法岗面经 https://www.nowcoder.com/discuss/213290 
【顺丰】顺丰视频面经——视觉算法 https://www.nowcoder.com/discuss/213283 
【顺丰】顺丰 运筹优化算法工程师 一面经 https://www.nowcoder.com/discuss/213263 
【顺丰】顺丰科技人工智能机器学习算法视频面经 https://www.nowcoder.com/discuss/213259 
【顺丰】顺丰科技人工智能机器学习算法视频面经 https://www.nowcoder.com/discuss/213820 
【顺丰】AI&机器学习突击面试【顺丰科技】 https://www.nowcoder.com/discuss/213816 
【字节跳动】头条算法提前批三面面经 https://www.nowcoder.com/discuss/213671 
【字节跳动】字节跳动AI lab 三面记录 https://www.nowcoder.com/discuss/213726 
【百度】百度 推荐技术平台 算法 凉经 https://www.nowcoder.com/discuss/212861 
【字节跳动】字节跳动，二面问题 https://www.nowcoder.com/discuss/212922 
【字节跳动】字节跳动，提前批一面问题 https://www.nowcoder.com/discuss/212913 
【巨人网络】巨人网络-算法岗-一面 https://www.nowcoder.com/discuss/212554 
【字节跳动】还愿，收到字节跳动提前批算法岗offer了 https://www.nowcoder.com/discuss/212439 
【字节跳动】回馈牛客，字节算法三面许愿求offer https://www.nowcoder.com/discuss/211763 
【作业帮】深夜-作业帮NLP凉面 https://www.nowcoder.com/discuss/211426 
【作业帮】作业帮_北京_算法岗_sp https://www.nowcoder.com/discuss/212220 
【百度】百度凤巢广告算法提前批三面面经 https://www.nowcoder.com/discuss/211954 
【图森】图森_北京_感知算法研究员_技术面 https://www.nowcoder.com/discuss/211262 
【中兴】中兴_南京_计算机视觉算法_技术面 https://www.nowcoder.com/discuss/211261 
【追一科技】追一科技_深圳_视觉算法工程师面经 https://www.nowcoder.com/discuss/211258 
【字节跳动】深圳抖音图像图形算法三面面经(已获意向书) https://www.nowcoder.com/discuss/211382 
【字节跳动】字节AiLab CV 面经，感觉凉透了 https://www.nowcoder.com/discuss/211352 
【字节跳动】字节跳动 AILab 二面记录 https://www.nowcoder.com/discuss/211174 
【作业帮】作业帮 机器学习算法 面经 https://www.nowcoder.com/discuss/211326 
【乐鑫】乐鑫通信算法一面hr面面经 https://www.nowcoder.com/discuss/210961 
【字节跳动】字节跳动提前批后端，刚拿意向书，分享一下面经 https://www.nowcoder.com/discuss/210872 
【字节跳动】字节跳动计算机视觉算法面经 https://www.nowcoder.com/discuss/210829 
【百度】百度提前批算法岗四小时面试记录 https://www.nowcoder.com/discuss/210313 
【百度】百度nlp一面 https://www.nowcoder.com/discuss/210299 
【阿里】阿里文娱提前批 视觉算法岗 https://www.nowcoder.com/discuss/209671 
【科大讯飞】【科大讯飞】计算机视觉一面面经 https://www.nowcoder.com/discuss/210056 
【快手】0723快手 Openday社区科学部 算法工程师面经 https://www.nowcoder.com/discuss/210333 
【旷视科技】旷视算法研究员一面凉经 https://www.nowcoder.com/discuss/210569 
【商汤科技】商汤20校招CV算法研究员面经【三面+HR面】 https://www.nowcoder.com/discuss/209857 
【依图】依图一面 https://www.nowcoder.com/discuss/210550 
【追一科技】【追一科技】视觉算法一面凉经 https://www.nowcoder.com/discuss/210063 
【字节跳动】[字节跳动/头条] 算法提前批三轮面经，前来回馈广大牛油们 https://www.nowcoder.com/discuss/210036 
【字节跳动】字节跳动2020届提前批 AI Lab cv 三面视频面 https://www.nowcoder.com/discuss/210508 
【OPPO】OPPO西安 机器学习凉凉经 https://www.nowcoder.com/discuss/206792 
【戴尔】Dell EMC数据保护部门实习生面试 https://www.nowcoder.com/discuss/207579 
【多益网络】多益面试（人工智能） https://www.nowcoder.com/discuss/208550 
【多益网络】多益算法奇经 https://www.nowcoder.com/discuss/209251 
【阿里】阿里大文娱 机器学习面经 https://www.nowcoder.com/discuss/209171 
【阿里】阿里一面 https://www.nowcoder.com/discuss/209000 
【阿里】阿里算法面经 https://www.nowcoder.com/discuss/209306 
【图森】2-图森未来@Beijing 凉经-攒人品 https://www.nowcoder.com/discuss/208586 
【字节跳动】字节跳动 图像图像一面面经 https://www.nowcoder.com/discuss/207221 
【字节跳动】字节跳动算法岗三面面经 https://www.nowcoder.com/discuss/207105 
【字节跳动】字节跳动提前批算法工程师面经 https://www.nowcoder.com/discuss/207092 
【字节跳动】OPPO视频面（NLP算法），凉经 https://www.nowcoder.com/discuss/206740 
【字节跳动】头条抖音互娱-图形图像一二三面 https://www.nowcoder.com/discuss/207369 
【字节跳动】字节跳动头条研发算法一面 https://www.nowcoder.com/discuss/207317 
【字节跳动】算法岗提前批凉经【字节跳动+京东】 https://www.nowcoder.com/discuss/207287 
【字节跳动】字节跳动一面凉经！ https://www.nowcoder.com/discuss/207749 
【字节跳动】头条 机器学习算法一面 https://www.nowcoder.com/discuss/207712 
【字节跳动】头条AILab一面面经 https://www.nowcoder.com/discuss/208289 
【字节跳动】头条后台二面面经 https://www.nowcoder.com/discuss/208881 
【字节跳动】字节跳动算法工程师面经+个人疑问 https://www.nowcoder.com/discuss/209478 
【作业帮】作业帮一面，二面。估计二面已凉 https://www.nowcoder.com/discuss/208777 
【作业帮】两次作业帮凉经 https://www.nowcoder.com/discuss/208481 
【作业帮】作业帮nlp面经 https://www.nowcoder.com/discuss/208986 
【京东】京东提前批算法工程师电面面经 https://www.nowcoder.com/discuss/206186 
【字节跳动】字节跳动 AILab提前批算法工程师面经(已收到offer) https://www.nowcoder.com/discuss/206226 
【字节跳动】字节跳动CV算法一面凉经 https://www.nowcoder.com/discuss/206593 
【字节跳动】今日头条 多媒体开发(视频架构)面经 https://www.nowcoder.com/discuss/206578 
【OPPO】oppo提前批 机器学习 一面凉经 https://www.nowcoder.com/discuss/205699 
【OPPO】oppo提前批机器学习岗面经 https://www.nowcoder.com/discuss/205955 
【OPPO】成都oppo机器学习算法工程师面经 https://www.nowcoder.com/discuss/205841 
【OPPO】OPPO 视觉算法一二三面 https://www.nowcoder.com/discuss/205472 
【OPPO】OPPO--提前批--机器学习--面经 https://www.nowcoder.com/discuss/205467 
【多益网络】多益网络-人工智能岗面试 https://www.nowcoder.com/discuss/205848 
【字节跳动】【字节跳动算法岗提前批1+2视频面】趁热分享 https://www.nowcoder.com/discuss/205964 
【字节跳动】头条图形图像一面面筋 https://www.nowcoder.com/discuss/205864 
【字节跳动】字节跳动ai lab cv算法面经（我来反馈攒人品了） https://www.nowcoder.com/discuss/205843 
【字节跳动】字节跳动 Data 算法工程师 广告/AML 提前批3面面经 https://www.nowcoder.com/discuss/205736 
【字节跳动、百度、京东、滴滴、】菜鸡总结暑期实习求职经历（附部分面经 https://www.nowcoder.com/discuss/205718 
【字节跳动】说说自己的字节跳动EE部门一面凉经，以及面试官给我的三连击！ https://www.nowcoder.com/discuss/206106 
【腾讯】腾讯光子技术中心 日常实习CV方向面筋 https://www.nowcoder.com/discuss/206089 
【字节跳动】头条算法最新凉经 https://www.nowcoder.com/discuss/206065 
【字节跳动】【字节跳动算法岗提前批1+2视频面】趁热分享 https://www.nowcoder.com/discuss/205964 
【OPPO】oppo提前批机器学习岗面经 https://www.nowcoder.com/discuss/205955 
【Tplink】2020届视觉算法菜鸡的秋招求职之路(面经，持续更新) https://www.nowcoder.com/discuss/205231 
【百度】2019.7.5百度生态搜索质量部 提前批 面试题回忆 https://www.nowcoder.com/discuss/203473 
【百度】百度搜索部提前批一面 https://www.nowcoder.com/discuss/204597 
【多益网络】多益网络面经 https://www.nowcoder.com/discuss/204628 
【多益网络】多益面经（人工智能） https://www.nowcoder.com/discuss/205251 
【多益网络】多益网络，2019年人工智能与大数据研发岗位面试 https://www.nowcoder.com/discuss/204993 
【阿里】阿里NLP面经 https://www.nowcoder.com/discuss/205021 
【映客直播】已拿提前批offer 映客笔经加面经 https://www.nowcoder.com/discuss/204240 
【中兴】中兴通讯2020届校园招聘提前批面经（算法工程师） https://www.nowcoder.com/discuss/203584 
【字节跳动】记一次十分惨烈的头条一面 https://www.nowcoder.com/discuss/203454 
【字节跳动】头条机器学习算法岗面试记录 https://www.nowcoder.com/discuss/205260 
投资拓展岗
【保利】保利发展-投资拓展岗-校招经验分享 https://www.nowcoder.com/discuss/351495 
【华发】华发股份投资拓展岗校招面经 https://www.nowcoder.com/discuss/351516

---
