# 中国平安 · 算法/AI

> 共 **7** 条 ｜ [返回总目录](../../README.md)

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

## 校招速报6.25｜平安壹钱包今晚笔试！网易互娱校招开启！

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-06-25 ｜ [原文链接](https://www.nowcoder.com/discuss/353155094487179264)

校招提醒：近期开启校招的企业 

 网易互娱： https://www.nowcoder.com/school/schedule/1063 

 腾讯： https://www.nowcoder.com/school/schedule/138 

 大疆： https://www.nowcoder.com/school/schedule/708 

 小鹏汽车： https://www.nowcoder.com/school/schedule/1645 

 

 更多校招日程时间表汇总： https://www.nowcoder.com/school/schedule 

 
 

 笔试提醒：6月25日（今日） 

 1、平安壹钱包 

 
 

 Linux运维工程师 

 2019年6月24日 19:00 - 21:00 

 
 数据库工程师 

 2019年6月24日 19:00 - 21:00 

 
 大数据开发工程师 

 2019年6月24日 19:00 - 21:00 

 
 IOS工程师 

 2019年6月24日 19:00 - 21:00 

 
 Android工程师 

 2019年6月24日 19:00 - 21:00 

 
 测试工程师 

 2019年6月24日 19:00 - 21:00 

 
 信息安全工程师 

 2019年6月24日 19:00 - 21:00 

 
 JAVA方向 

 2019年6月24日 19:00 - 21:00 

 
 前端工程师 

 2019年6月24日 19:00 - 21:00 

 
 智能运维 

 2019年6月24日 19:00 - 21:00 

 
 产品经理
 

 2019年6月24日 19:00 - 21:00 

 

 
 

 笔试提醒：6月26日（明日） 

 暂无笔试安排 
 

 
 

 笔试准备：历年校招真题练习 

 腾讯： https://www.nowcoder.com/contestRoom?mutiTagIds=138 

 百度： https://www.nowcoder.com/contestRoom?mutiTagIds=139 

 字节跳动： https://www.nowcoder.com/contestRoom?mutiTagIds=665 

 京东： https://www.nowcoder.com/contestRoom?mutiTagIds=151 

 网易游戏： https://www.nowcoder.com/contestRoom?mutiTagIds=737 

 

 

 更多企业历年校招真题： https://www.nowcoder.com/contestRoom 
 

 面经推荐：每日优质面经推荐 

 【总结】零基础学习一年拿到BAT三家offer： https://www.nowcoder.com/discuss/188241 

 实习算法岗血泪面经，商汤，旷世，阿里，字节跳动： https://www.nowcoder.com/discuss/192689 

 Java程序员的校招笔记——求职如梦： https://www.nowcoder.com/discuss/192487 

 腾讯移动客户端上岸，来写一份面经回馈牛客： https://www.nowcoder.com/discuss/192208 

 总结一下自己两个月来找实习的经历，base产品岗： https://www.nowcoder.com/discuss/195374 
 

 

 更多优质面经： https://www.nowcoder.com/discuss?type=2&order=0 
 

 ------------------------------- 

 求个回帖鸭！！！ 
 

 
 

 牛客校招速报，第一时间了解最新校招资讯 

 求职信息早知道，offer快人一步！

---
