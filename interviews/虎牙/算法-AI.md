# 虎牙 · 算法/AI

> 共 **21** 条 ｜ [返回总目录](../../README.md)

---

## 虎牙直播秋招一面面经 50min

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-03-06 ｜ [原文链接](https://www.nowcoder.com/discuss/859438472694669312)

自我介绍

 **的性能优化是你自己实现的，还是跟别人一起合作做出来的？

 讲一下**性能优化的整套设计机制是什么样的？

 为什么不从Redis本身的自身监控里面去统计热点？

 热点识别的组件是怎么解决分数衰减问题的？

 你这个不是按小时维度的，或者什么？是一直累加吗？

 你简历中提到的知识库是什么样类型的知识库？这个知识库主要用来做什么？是给哪些用户群体用的？

 知识库怎么做更新？数据更新后怎么去同步？怎么自动化去做数据更新的一些策略？

 你是用的什么平台去建立知识库？是**内部平台还是市面上的？

 你提到用算法去识别代码中的循环调用，为什么没有考虑用AI大模型去做？

 二级缓存是什么实现的？数据是什么类型的？

 缓存命中率怎么样？有监控吗？

 缓存穿透问题是怎么解决的？展开讲一下。

 布隆过滤器是怎么实现的？

 场馆预定平台是真实上线使用的吗？

 Excel解析性能优化从11秒降到毫秒级别具体是怎么做的？

 使用消息队列怎么保证数据不丢？怎么保证数据不重复？

 动态规划和多叉树搜索算法，具体是做啥的？

 延时任务你是怎么实现的？用消息队列了吗？

 如果延时任务要求高可用，怎么弄？

 消息队列的延时任务底层逻辑是怎么实现的？

 你了解Java 21的一些新特性吗？

 Java的ZGC垃圾回收策略和传统的G1策略有什么区别？

 Java中内存屏障的概念你有了解吗？具体是怎么样一个机制？有几种？

 如果出现死锁或者OOM（内存溢出），一般要怎么去排查？

 主从同步延迟一般会是什么原因造成的？要怎么优化？

 讲一下MySQL的事务机制是怎么样的？怎么实现事务的？

 缓存和数据库的数据一致性一般怎么实现？

 用Canal（监听binlog）的话，你觉得最大的问题是什么？

 【反问】

 我想问一下，就是组内的话主要是做什么的业务？

 还有一个问题，就是您对我学习有什么建议吗？经过这场面试，可能会看到一些不足的地方。

---

## 虎牙一面面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2025-04-14 ｜ [原文链接](https://www.nowcoder.com/discuss/741323279301869568)

👜面试岗位： AIGC大模型算法工程师 

 面了大概75分钟 

 📖面试问题：

 讲论文项目实习

 视频方面的大模型有了解吗？

 你觉得它们是怎么做的？

 DiT和UNet的区别

 如果想特定更改视频里人物的衣服颜色，可以怎么做？（回答了Control-Net，但是面试官感觉不太行）

 手撕力扣 796.旋转字符串（只想到暴力，没想到可以复制一次原本的字符串，后来面试官提醒了之后写出来了，还分析了一下时间空间复杂度什么的）

 

 上周五面的，这周一约了周二二面

 有没有大佬可以说下虎牙怎么样？加班会不会挺多的？一面还是晚上7点半开始面的，感觉他们加班是不是有点晚？

---

## 虎牙直播机器学习算法/冬招一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-12-21 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/a84eee70d5e4471994471df6016c20ce)

🕒 岗位/面试时间
12.21 下午三点半到四点半
👥 面试题目
自我介绍
︎●八股文：BN 层原理 输出维度 计算步骤/ BN 和 LN 的区别/L1 正则和 L2 正则/过拟合怎么解决/梯度消失的原因和解决
︎●项目：样本不平衡怎么解决/Focal Loss 是怎么计算的/增量学习的过程/知识蒸馏是怎么更新的/😇BN 层的缺点/为什么视觉不怎么用 LN?（我猜测是因为图像通道数目的原因，不确定等会查查原因是 ln 是以样本为单位对所有特征归一化，好长....）/😄为什么不对 bias 进行正则化（因为它对输入参数不敏感 公式上看就是它对所有的输入一视同仁，不贡献模型的曲率，求导的时候 bias 没多大作用）
︎●算法题
岛屿数量（emmm 典中典 可惜我短路了不好意思）
换了一道二叉树的右视图
反问：视觉和业务的契合度，回答说主要搞多模态的推荐搜索，不是纯纯 cv😌 
🤔 面试感受
面试官很年轻 感觉和我差不多大 中途会议有延迟的时候大家可以试试重新开始会议 

问机器学习的比较少，应该还是做多模态的深度学习🥰🤨面试完好饿🤤

---

## 虎牙 机器学习平台 更新终面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-12-13 ｜ [原文链接](https://www.nowcoder.com/discuss/564478980431024128)

一面

 约35min

 自我介绍

 项目内容

 项目内mysql和redis的应用

 BERT细节

 data collator相关

 八股

 python 协程、线程、进程

 go与python最大的不同点

 python实现单例模式

 mysql慢查询怎么优化

 ddp有没用过

 

 二面：

 约35min

 自我介绍

 项目内容

 流程介绍、数据集、指标

 分布式gpu资源管理、任务调度。（真不会...）

 八股

 pytorch和tensorflow区别...

 http介绍（讲了http方法，报文，https，http2.0，tcp）

 transformer结构，残差连接的思想

 

 三面（终面）：

 15min

 自我介绍

 项目重点

 场景题：100TB int数组，内存256GB机器 排序思路

---

## 虎牙 语音识别算法一面面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2022-09-15 ｜ [原文链接](https://www.nowcoder.com/discuss/400070157522030592)

先自我介绍，面试官人特别好，因为他是做语音识别的，我是做声纹识别，问我项目的时候很谦虚，问我语音识别相关的知识和模型时又特别包容，。因为我比较菜语音识别了解的确实不多。 首先是问声纹的项目，然后问了我一些比较简单的八股，如：CNN的pooling有啥用，RNN的梯度消失如何解决，LSTM什么结构，为什么会缓解梯度消失，transformer中multi-head的作用。

 然后问了C++ class和struct的区别，malloc和free

 问我用python一般用来做什么

 模型的部署是用C++吗

 因为是语音识别组所以问我对以后做识别这一块感不感兴趣，我说感兴趣，现在在打一个中英混合语音识别的比赛，问我用的什么工具，什么网络。

 顺带问了我HMM，RNN-T，还有RNN-T和CTC的区别，回答的不是很好，面试官比较包容说没事因为你是做声纹，我对声纹也不太了解，感觉有点暖心。

 问了一些linux的指令，awk什么的

 问我用kaldi做过一些什么

 
 

 然后反问环节：

 问了下虎牙语音组的主营业务，感觉他们在这一块业务做的还蛮不错的，也很有意义。

 
 

 全程50分钟，无手撕算法题

 
 

 ———————————————

 9.16收到二面通知

---

## 计算机视觉面经之虎牙直播、Bigo和欢聚时代

来源：牛客网 ｜ 类型：面经 ｜ 发布：2022-01-19 ｜ [原文链接](https://www.nowcoder.com/discuss/353150185968705536)

广州三大直播企业， 虎牙直播 ，bigo和欢聚时代。

 之前欢聚时代的提前批技术终面挂了，不是能力不足，是跟面试官互动不起来，所以面试真的是看缘分了。不过还投了正式批，做完笔试了，等捞。

 虎牙直播 (9.11面完终面，等反馈) 

 一、笔试

 笔试相对简单，就是 机器学习 的基本知识，好像还有一道编程吧。

 二、第一轮技术面

 1、首先问了简历中的项目和实习。

 2、给了个场景题：假定训练了一个logo的检测模型，如果来了新的logo，应该怎么样操作，使得模型能够识别新的logo。

 3、介绍下BN的训练和测试的操作，我顺便把IN/LN/GN也说了下

 三、第二轮技术面

 1、首先问了简历中的项目和实习，然后问了具体的指标和怎么提高性能。

 2、就竞赛中我作为队长，怎么布置任务啥的，主要看统帅能力吧。扯了很多，其实我更想回答：我一个人也能单干的。

 四、总监面

 1、还是围绕简历

 2、在人像分割中，针对头发这种区域的分割，往往处理不是很好，怎么改进

 3、竞赛中冠军的方案

 五、hr面

 问了面试过程觉得怎样啊，有什么offer，为啥有xx的offer还选择虎牙啊，期望薪资。

 bigo（9.11面完终面，等反馈） 

 一、笔试

 笔试还是简单，还是 机器学习 基础，还有编程是求两个无环 链表 的公共节点的个数

 二、第一轮技术面

 贼难！真的难啊

 1、python2跟python3的区别

 2、python3中基类怎么运作的

 3、“==”的具体实现机制

 4、还有一堆python的语法，忘记了

 5、SVM的具体实现机制，整个流程

 6、讲讲简历的，介绍了一些新方法，估计是面试官对这个感兴趣，才给过了一面吧。

 三、第二轮技术面

 1、简历中项目的各种细节，画图，各种点的原因

 2、各种分类网络简述，mobilenet具体实现

 3、概率题

 4、视频分割

 四、总监面

 1、RCNN→Fast RCNN→Faster RCNN的内容

 2、多任务学习中每部分损失函数的权重确定

 3、 在人像分割中，针对头发这种区域的分割，往往处理不是很好，怎么改进

 4、如何在分割中利用周围像素点进行建模，提高分割结果

 五、hr面

 常规套路，面试过程怎么样，面试官怎么样，拿了什么offer，期望薪资

 欢聚时代提前批（二面挂 ）

 一、第一轮技术面

 主要围绕简历

 二、第二轮技术面

 问问题都是随便挑着问，然后答完说我介绍得不好。一般介绍问题，我都是从背景、难点、解决方案去阐述，但是这种直接问问题，我就直接回答问题，反过来被说没有介绍好。

 有些面试还是现场面嗨一点，方便画图，视频面只能靠手比划，难受。

 分享不易， 如果你觉得文章还不错，你的转发、分享、 、留言就是对我最大的鼓励。感谢您的阅读！

---

## 计算机视觉面经之虎牙直播、Bigo和欢聚时代

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-12-21 ｜ [原文链接](https://www.nowcoder.com/discuss/353150089541656576)

广州三大直播企业， 虎牙直播 ，bigo和欢聚时代。

 之前欢聚时代的提前批技术终面挂了，不是能力不足，是跟面试官互动不起来，所以面试真的是看缘分了。不过还投了正式批，做完笔试了，等捞。

 虎牙直播 (9.11面完终面，等反馈) 

 一、笔试

 笔试相对简单，就是 机器学习 的基本知识，好像还有一道编程吧。

 二、第一轮技术面

 1、首先问了简历中的项目和实习。

 2、给了个场景题：假定训练了一个logo的检测模型，如果来了新的logo，应该怎么样操作，使得模型能够识别新的logo。

 3、介绍下BN的训练和测试的操作，我顺便把IN/LN/GN也说了下

 三、第二轮技术面

 1、首先问了简历中的项目和实习，然后问了具体的指标和怎么提高性能。

 2、就竞赛中我作为队长，怎么布置任务啥的，主要看统帅能力吧。扯了很多，其实我更想回答：我一个人也能单干的。

 四、总监面

 1、还是围绕简历

 2、在人像分割中，针对头发这种区域的分割，往往处理不是很好，怎么改进

 3、竞赛中冠军的方案

 五、hr面

 问了面试过程觉得怎样啊，有什么offer，为啥有xx的offer还选择虎牙啊，期望薪资。

 bigo（9.11面完终面，等反馈） 

 一、笔试

 笔试还是简单，还是 机器学习 基础，还有编程是求两个无环 链表 的公共节点的个数

 二、第一轮技术面

 贼难！真的难啊

 1、python2跟python3的区别

 2、python3中基类怎么运作的

 3、“==”的具体实现机制

 4、还有一堆python的语法，忘记了

 5、SVM的具体实现机制，整个流程

 6、讲讲简历的，介绍了一些新方法，估计是面试官对这个感兴趣，才给过了一面吧。

 三、第二轮技术面

 1、简历中项目的各种细节，画图，各种点的原因

 2、各种分类网络简述，mobilenet具体实现

 3、概率题

 4、视频分割

 四、总监面

 1、RCNN→Fast RCNN→Faster RCNN的内容

 2、多任务学习中每部分损失函数的权重确定

 3、 在人像分割中，针对头发这种区域的分割，往往处理不是很好，怎么改进

 4、如何在分割中利用周围像素点进行建模，提高分割结果

 五、hr面

 常规套路，面试过程怎么样，面试官怎么样，拿了什么offer，期望薪资

 欢聚时代提前批（二面挂 ）

 一、第一轮技术面

 主要围绕简历

 二、第二轮技术面

 问问题都是随便挑着问，然后答完说我介绍得不好。一般介绍问题，我都是从背景、难点、解决方案去阐述，但是这种直接问问题，我就直接回答问题，反过来被说没有介绍好。

 有些面试还是现场面嗨一点，方便画图，视频面只能靠手比划，难受。

 分享不易， 如果你觉得文章还不错，你的转发、分享、 、留言就是对我最大的鼓励。感谢您的阅读！

---

## 虎牙视觉算法岗面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-08-21 ｜ [原文链接](https://www.nowcoder.com/discuss/353158311463821312)

一面40min 

 1. 自我介绍 

 2. 先两道算法，链表环节点入口，01背包问题，问二维dp，初始化，遍历顺序，如何优化成一维dp，初始化，遍历顺序。 

 3. 接下来就全是项目内容和比赛内容，不具有参考意义，都是围绕项目去展开问的。项目或比赛中遇到的问题如何去做解决，都是发散性的问题。 

 4. 反问，问业务，虎牙视觉这块主要做直播流审核，视频审核，虚拟数字人，貌似还有一些视觉特效？ 

 下周三二面 

 
 

 二面30min 

 这一面更短，问的东西感觉还没有一面问的深，可能面试官不想面了吧。技术问题问的少，纯粹是在聊项目，围绕项目去问问题。项目和比赛聊完了就问我对这个岗位工作内容的期许，问我感不感兴趣，就是内容审核这一块。然后问我工作地点的意向什么的，家在哪里，blabla。 

 反问有几轮面试，告知三轮技术面一轮HR面，心想这一轮貌似也没有问技术呀，差不多结束面试，互相谢谢后听到对面长长的叹息声，意思是无了？

---

## 虎牙 算法工程师 一面二面三面hr面(已意向)

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-08-18 ｜ [原文链接](https://www.nowcoder.com/discuss/353158285744349184)

虎牙一面 8.16 30min 

 one-hot encoding和label encoding 

 分别适用于什么模型，树模型呢 

 xgboost 和gbdt区别 

 xgboost和随机森林 

 讲讲偏差和方差，rf和gbdt 

 rnn和lstm区别 

 如何解决梯度消失梯度爆炸 

 缓解过拟合的方式 

 有哪些评估指标 

 类别不平衡用什么指标 

 accuracy和precision的区别 

 样本不平衡解决方式 

 做题：判断是否是回文串 

 约了下周二面 

 
 

 两个方向 1.用户增长 2.推荐，面试官做UG的 

 
 

 二面 8.25 30min 

 自我介绍 

 问实习，问项目，为什么不同的图采用不同的算法 

 讲一下self-attention，讲一下对齐 
 

 抛硬币，两面概率都是1/2，求两面都出现的次数期望 

 按照权重随机抽样，二分查找怎么做 

 反向传播时不可导怎么做，使用左导数或者右倒数能保证收敛么 

 
 

 三面 8.30 

 部门负责人面试，大概10min 

 自我介绍，介绍一个项目， 

 问LR损失函数 

 反问 

 
 

 
 

 hr面 9.10 

 问实习转正 

 问城市选择 

 问公司选择，大小公司，大公司 vs 虎牙 

 问现有面试，offer等等 

 都是常规问题

---

## 虎牙机器学习算法一面面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-08-17 ｜ [原文链接](https://www.nowcoder.com/discuss/353158270888124416)

1. 自我介绍 

 2. 直接上笔试题，中等难度，最长回文串 

 3. one-hot编码和label-encoder编码区别，分不同情况怎么选择？树模型用哪种？ 

 4. 说一下常见缺失值处理办法 

 5. 说一下过拟合和欠拟合，以及如何解决过拟合（至少三个） 

 6. 简单介绍一下XGB,GBDT和RF的原理和区别 

 7. 深度学习梯度消失的原因有哪些，如何解决？梯度爆炸呢？ 

 8. 常见的评估指标有哪些，回归、分类、图像以及你擅长的项目中。 

 9. 数据不平衡的处理办法以及如何在评估指标中选择？ 

 10. XGB的常见参数以及它防止过拟合的办法？ 

 11. LSTM和RNN了解吗，简单说一下二者的区别和联系？LSTM除了在门上有改进以外，还有哪些策略值得关注？ 

 12. Spark和scala用过吗，说一下RDD和Dataframe的区别，RDD有数据展示吗？ 

 13. 常见的损失函数以及优化器了解哪些？说一下训练时配置的过程。 

 14. 说一下你实习的推荐相关的经历，大致流程是怎样的，实现什么目标？ 

 15. 反问：虎牙机器学习算法主要业务方向和技术栈？ 

 答：第一个业务：已有用户的直播界面视频推荐以及直播间的短视频推荐；第二个业务：用户增长广告算法，对僵尸用户和新用户拉活，投放广告和安排等。 

 
 

 总结：一面整体偏基础，基本上都回答上了，深度学习板块的RNN和LSTM了解不深因此说的比较浅，还有就是spark框架也没接触多少，只说了自己在使用过程中的感受。

---

## 校招速报7.26| 虎牙直播等6家即将截止，完美世界等新开启

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-07-26 ｜ [原文链接](https://www.nowcoder.com/discuss/353158140977946624)

前方预警：
 

 
 21届 春招 补招，22届秋招、暑期实习的小伙伴们请注意，2021年 秋招及提前批战鼓已经正式敲响了
 

 
 所以各位需要参加笔试的朋友们一定一定注意：看好自己投递公司的笔试时间！
 

 
 另外也要注意多 刷题 库，多看 面经 哟~
 

 
 
 

 

 
 听说，看 校招速报 又 回帖 的朋友们

 
 面试都会 过过过！offer多多哟 ~[告辞] 

 
 网申提醒：

 
 近期已开始网申的企业： 

 
 
 
 完美世界(即日起- 新 )： https://www.nowcoder.com/school/schedule/160 
 

 
 莉莉丝游戏(即日起- 新 )： https://www.nowcoder.com/school/schedule/1648 
 

 
 图森未来(即日起- 新 )： https://www.nowcoder.com/school/schedule/801 
 

 
 搜狐畅游(即日起- 新 )： https://www.nowcoder.com/school/schedule/814 
 

 
 贝壳找房(即日起- 新 )： https://www.nowcoder.com/school/schedule/1008 
 

 
 红杉资本成员企业(即日起- 新 )： https://www.nowcoder.com/school/schedule/2708 
 

 
 陌陌(即日起)： https://www.nowcoder.com/school/schedule/180 
 

 
 药明康德(即日起)： https://www.nowcoder.com/school/schedule/6675 
 

 
 虹软(即日起)： https://www.nowcoder.com/school/schedule/949 
 

 
 ZOOM(即日起)： https://www.nowcoder.com/school/schedule/1051 
 

 
 新浪微博(即日起)： https://www.nowcoder.com/school/schedule/812 
 

 
 哈啰出行(即日起)： https://www.nowcoder.com/school/schedule/1235 
 

 
 海信集团(即日起)： https://www.nowcoder.com/school/schedule/1129 
 

 
 虹软(即日起)： https://www.nowcoder.com/school/schedule/949 
 

 
 奇安信(即日起)： https://www.nowcoder.com/school/schedule/2227 
 

 
 高途(即日起)： https://www.nowcoder.com/school/schedule/1065 
 

 
 达实智能(即日起)： https://www.nowcoder.com/school/schedule/3047 
 

 
 新和成(即日起)： https://www.nowcoder.com/school/schedule/12758 
 

 
 星宸科技(即日起)： https://www.nowcoder.com/school/schedule/3157 
 

 
 赢彻科技(即日起)： https://www.nowcoder.com/school/schedule/4234 
 

 
 联想(即日起)： https://www.nowcoder.com/school/schedule/958 
 

 
 寒武纪(即日起)： https://www.nowcoder.com/school/schedule/1082 
 

 
 阿里巴巴(即日起)： https://www.nowcoder.com/school/schedule/134 
 

 
 平安产险科技中心(即日起)： https://www.nowcoder.com/school/schedule/2197 
 

 
 亿联网络(即日起)： https://www.nowcoder.com/school/schedule/1901 
 

 
 爱奇艺(即日起)： https://www.nowcoder.com/school/schedule/166 
 

 
 思特威(即日起)： https://www.nowcoder.com/school/schedule/6686 
 

 
 老板电器(即日起)： https://www.nowcoder.com/school/schedule/10695 
 

 
 紫光展锐(即日起)： https://www.nowcoder.com/school/schedule/1180 
 

 
 祖龙娱乐(即日起)： https://www.nowcoder.com/school/schedule/1085 
 

 
 第四范式(即日起)： https://www.nowcoder.com/school/schedule/918 
 

 
 广汽丰田(即日起)： https://www.nowcoder.com/school/schedule/4402 
 

 
 网易互娱(即日起)： https://www.nowcoder.com/school/schedule/1063 
 

 
 网易游戏综合类(即日起)： https://www.nowcoder.com/school/schedule/149 
 

 
 信捷电气(即日起)： https://www.nowcoder.com/school/schedule/7964 
 

 
 万得(即日起)： https://www.nowcoder.com/school/schedule/2342 
 

 
 大华股份(即日起)： https://www.nowcoder.com/school/schedule/948 
 

 
 畅捷通(即日起)： https://www.nowcoder.com/school/schedule/9059 
 

 
 精测电子(即日起)： https://www.nowcoder.com/school/schedule/7025 
 

 
 海康威视(即日起)： https://www.nowcoder.com/school/schedule/795 
 

 
 BIGO(即日起)： https://www.nowcoder.com/school/schedule/1019 
 

 
 百度(即日起)： https://www.nowcoder.com/school/schedule/139 
 

 
 全志科技(即日起)： https://www.nowcoder.com/school/schedule/5744 
 

 
 字节跳动(即日起)： https://www.nowcoder.com/school/schedule/665 
 

 
 大疆(即日起)： https://www.nowcoder.com/school/schedule/708 
 

 
 明略科技(即日起)： https://www.nowcoder.com/school/schedule/2754 
 

 
 深信服(即日起)： https://www.nowcoder.com/school/schedule/711 
 

 
 OPPO(即日起)： https://www.nowcoder.com/school/schedule/676 
 

 
 招商银行信用卡中心(即日起)： https://www.nowcoder.com/school/schedule/767 
 

 
 中科创达(即日起)： https://www.nowcoder.com/school/schedule/1156 
 

 
 SmartX(即日起)： https://www.nowcoder.com/school/schedule/2815 
 

 
 中望软件(即日起)： https://www.nowcoder.com/school/schedule/3186 
 

 
 传音控股(即日起)： https://www.nowcoder.com/school/schedule/2494 
 

 
 美团(即日起)： https://www.nowcoder.com/school/schedule/179 
 

 
 多益网络(即日起)： https://www.nowcoder.com/school/schedule/800 
 

 
 德邦快递(即日起)： https://www.nowcoder.com/school/schedule/771 
 

 
 猿辅导(即日起)： https://www.nowcoder.com/school/schedule/758 
 

 
 中国航天(即日起)： https://www.nowcoder.com/school/schedule/2999 
 

 
 中兴(即日起)： https://www.nowcoder.com/school/schedule/664 
 

 
 基恩士(即日起)： https://www.nowcoder.com/school/schedule/4295 
 

 
 星际荣耀(即日起)： https://www.nowcoder.com/school/schedule/3783 
 

 
 沃尔玛(即日起)： https://www.nowcoder.com/school/schedule/4282 
 

 
 盛趣游戏(即日起)： https://www.nowcoder.com/school/schedule/155 
 

 
 吉利(即日起)： https://www.nowcoder.com/school/schedule/1164 
 

 
 安踏(即日起)： https://www.nowcoder.com/school/schedule/4339 
 

 
 拜耳中国(即日起)： https://www.nowcoder.com/school/schedule/2941 
 

 
 网易游戏雷火事业群(即日起)： https://www.nowcoder.com/school/schedule/895 
 

 
 宁波银行(即日起)： https://www.nowcoder.com/school/schedule/1002 
 

 
 联想(即日起)： https://www.nowcoder.com/school/schedule/958 
 

 
 平安银行(即日起)： https://www.nowcoder.com/school/schedule/908 
 

 
 乐学教育(即日起)： https://www.nowcoder.com/school/schedule/10410 
 

 
 360(即日起)： https://www.nowcoder.com/school/schedule/157 
 

 
 博世(即日起)： https://www.nowcoder.com/school/schedule/1751 
 

 
 众安保险(即日起)： https://www.nowcoder.com/school/schedule/2101 
 

 
 三一重工(即日起)： https://www.nowcoder.com/school/schedule/3023 
 

 
 商汤科技(即日起)： https://www.nowcoder.com/school/schedule/802 
 

 
 联发科技(即日起)： https://www.nowcoder.com/school/schedule/1741 
 

 
 SHEIN希音(即日起)： https://www.nowcoder.com/school/schedule/2639 
 

 
 美的(即日起)： https://www.nowcoder.com/school/schedule/913 
 

 
 Shopee(即日起)： https://www.nowcoder.com/school/schedule/1049 
 

 
 上汽大众(即日起)： https://www.nowcoder.com/school/schedule/1064 
 

 
 麒麟软件(即日起)： https://www.nowcoder.com/school/schedule/5572 
 

 
 TCL(即日起)： https://www.nowcoder.com/school/schedule/785 
 

 
 浙江大华(即日起)： https://www.nowcoder.com/school/schedule/948 
 

 
 旷视(即日起)： https://www.nowcoder.com/school/schedule/936 
 

 
 达能(即日起)： https://www.nowcoder.com/school/schedule/2963 
 

 
 小米(即日起)： https://www.nowcoder.com/school/schedule/147 
 

 
 蔚来汽车(即日起)： https://www.nowcoder.com/school/schedule/961 
 

 
 英特尔(即日起)： https://www.nowcoder.com/school/schedule/650 
 

 
 拼多多(即日起)： https://www.nowcoder.com/school/schedule/732 
 

 
 华为(即日起)： https://www.nowcoder.com/school/schedule/239 
 

 
 先声药业(即日起)： https://www.nowcoder.com/school/schedule/6877 
 

 
 歌尔声学(即日起)： https://www.nowcoder.com/school/schedule/1067 
 

 
 京东方(即日起)： https://www.nowcoder.com/school/schedule/1244 
 

 
 
 

 
 

 
 
 近期即将截止网申的企业： 
 

 
 
 
 虎牙直播(7月30日网申截止)： https://www.nowcoder.com/school/schedule/890 
 

 
 一点资讯(7月30日网申截止)： https://www.nowcoder.com/school/schedule/982 
 

 
 长鑫存储(7月31日网申截止)： https://www.nowcoder.com/school/schedule/5758 
 

 
 鼎信通讯(7月31日网申截止)： https://www.nowcoder.com/school/schedule/7144 
 

 
 用友(7月31日网申截止)： https://www.nowcoder.com/school/schedule/782 
 

 
 乐鑫(7月31日网申截止)： https://www.nowcoder.com/school/schedule/1986 
 

 
 
 

 
 

 
 

 
 

 

 
 笔试提醒：7月26日（今日）
 

 
 
 
 阿里巴巴 07月26日19:00 - 20:00
 

 
 

 
 笔试提醒：7月27日（明日）
 

 
 
 
 乐鑫科技 07月27日20:00 - 21:30
 

 
 

 
 
 
 

 
 
 笔试准备：历年校招真题练习
 

 

 
 
 
 猿辅导(算法)： https://www.nowcoder.com/test/29855908/summary 
 

 
 用友(web前端)： https://www.nowcoder.com/test/17091353/summary 
 

 
 美图网(客户端)： https://www.nowcoder.com/test/6159919/summary 
 

 
 德邦(Java工程师)： https://www.nowcoder.com/test/6090147/summary 
 

 
 美团(编程)： https://www.nowcoder.com/test/28665343/summary 
 

 
 网易游戏实习(客户端)： https://www.nowcoder.com/test/10780537/summary 
 

 
 联合利华(分析)： https://www.nowcoder.com/test/21776698/summary 
 

 
 平安科技(编程)： https://www.nowcoder.com/test/21256789/summary 
 

 
 360(服务端开发)： https://www.nowcoder.com/test/30558139/summary 
 

 
 360(测试开发)： https://www.nowcoder.com/test/30558102/summary 
 

 
 商汤科技(Android开发)： https://www.nowcoder.com/test/11962573/summary 
 

 
 一汽大众(制动系设计)： https://www.nowcoder.com/test/22082999/summary 
 

 
 Shopee(编程)： https://www.nowcoder.com/test/28761331/summary 
 

 
 浙江大华： https://www.nowcoder.com/test/42874/summary 
 

 
 旷视(算法研究员)： https://www.nowcoder.com/test/17764811/summary 
 

 
 触宝科技(客户端前端)： https://www.nowcoder.com/test/11330758/summary 
 

 
 小米(开发方向)： https://www.nowcoder.com/test/31126126/summary 
 

 
 英特尔(软件类研发)： https://www.nowcoder.com/test/283383/summary 
 

 
 拼多多(笔试编程)： https://www.nowcoder.com/test/30579184/summary 
 

 
 华为(研发编程)： https://www.nowcoder.com/test/1088888/summary 
 

 
 猿辅导(技术)： https://www.nowcoder.com/test/29855730/summary 
 

 
 金山办公(运维)： https://www.nowcoder.com/test/21500207/summary 

 

 
 京东(算法)： https://www.nowcoder.com/test/16778566/summary 
 

 
 
 

 
 

 
 

 

 
 更多企业历年校招真题： https://www.nowcoder.com/contestRoom 
 
 
 面经 推荐：每日优质 面经 推荐
 

 
 
 
 蔚来一二三面-校招提前批-Java： https://www.nowcoder.com/discuss/686990 

 

 
 字节跳动测试开发提前批一面凉经： https://www.nowcoder.com/discuss/683307 

 

 
 同花顺测试岗提前批 ： https://www.nowcoder.com/discuss/679199 

 

 
 字节住小帮一二面凉经： https://www.nowcoder.com/discuss/688542 

 

 
 春招银行笔试面试经验 ： https://www.nowcoder.com/discuss/670597 

 

 
 美团社招(上海)Java开发面经： https://www.nowcoder.com/discuss/676206 

 

 
 多益网络研发春招： https://www.nowcoder.com/discuss/630096 

 

 
 德邦快递市场规划秋招面经： https://www.nowcoder.com/discuss/557692 

 

 
 非科班小硕转码之路 ： https://www.nowcoder.com/discuss/541303 

 

 
 用友后台开发岗社招面经： https://www.nowcoder.com/discuss/673381 

 

 
 美图网/2144游戏网php工程师校招面经分享： https://www.nowcoder.com/discuss/441745 

 

 
 长鑫存储面试： https://www.nowcoder.com/discuss/499447 
 

 
 【网易雷火】游戏文案策划暑期实习面经（已offer）： https://www.nowcoder.com/discuss/655468 

 

 
 网易雷火前端实习面经(1、2、3、HR)： https://www.nowcoder.com/discuss/652583 

 

 
 安踏财务管培生校招面经： https://www.nowcoder.com/discuss/586392 

 

 
 联想前端暑假实习面经(已offer)： https://www.nowcoder.com/discuss/642961 

 

 
 平安银行java岗社招五面面经（三四五面）： https://www.nowcoder.com/discuss/663443 

 

 
 宁波银行金融科技测试方向终面凉经： https://www.nowcoder.com/discuss/553454 

 

 
 2020 诺瓦科技 面经（已拿offer 测试工程师）： https://www.nowcoder.com/discuss/261550 

 

 
 9.17 众安保险测试开发面经汇总： https://www.nowcoder.com/discuss/522308 

 

 
 商汤科技战略协同部战略分析实习面经： https://www.nowcoder.com/discuss/653212 

 

 
 shein希音前端2021春招： https://www.nowcoder.com/discuss/617345 

 

 
 360测试开发面经： https://www.nowcoder.com/discuss/545798 

 

 
 2021 Shopee前端提前批校招 面经： https://www.nowcoder.com/discuss/590211 

 

 
 TCL数字化转型中心产品经理面经： https://www.nowcoder.com/discuss/638591 

 

 
 小米社招Java开发一面面经： https://www.nowcoder.com/discuss/673975 

 

 
 2022届浙江大华嵌入式软件实习电话面试： https://www.nowcoder.com/discuss/668142 

 

 
 【已offer】一点资讯一二三面面经+HR面： https://www.nowcoder.com/discuss/494629 

 

 
 蔚来汽车算法一面面经： https://www.nowcoder.com/discuss/672216 

 

 
 触宝算法一二三四面面经： https://www.nowcoder.com/discuss/479320 

 

 
 英特尔 Intel SWE 面经： https://www.nowcoder.com/discuss/524507 

 

 
 拼多多一二三面（Java暑期实习 已offer）： https://www.nowcoder.com/discuss/662330 
 

 
 京东数据分析工程师暑期实习面经： https://www.nowcoder.com/discuss/641139 
 

 
 京东方BOE 计算机视觉算法面经： https://www.nowcoder.com/discuss/591288 
 

 
 
 

 

 
 更多优质 面经 ： https://www.nowcoder.com/discuss?type=2&order=0 
 
 
 
 

 
 
 
 牛客 校招速报 ｜第一时间了解最新校招资讯
 

 
 求职信息早知道，offer快人一步！

---

## 许愿虎牙二面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-05-20 ｜ [原文链接](https://www.nowcoder.com/discuss/353157948778160128)

今天面了虎牙，本来以为是一个简单的后端岗位，结果没想到他又问了后端，又问了机器学习相关的东西😅搞得我还挺慌的，问了一下，还要写前端… 希望自己有二面吧，听说牛客网许愿挺灵的 那我也来许愿一下吧🛫

[考得全会][蒙的全对][面试必过][顺利签约][明天发offer][成功上岸][锦鲤附体][大厂offer][offer+1][顺利实习][大厂捞我][万事顺利]

---

## 许愿贴，虎牙算法

来源：牛客网 ｜ 类型：面经 ｜ 发布：2020-08-31 ｜ [原文链接](https://www.nowcoder.com/discuss/353156862713470976)

上周二面，答的不是太好，概率题做错了，但是还是许愿！！！！！！！！！ 

 虎牙是我第一想去的公司！！！！！！ 

 [面试必过][面试必过][面试必过][面试必过][面试必过][面试必过][面试必过][面试必过]

---

## WXG，机器学习，开发平台基础部，面经（五分钟变灰）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2020-08-24 ｜ [原文链接](https://www.nowcoder.com/discuss/353156823584808960)

机器学习岗，面试的应该是个小哥哥，年纪不大 

 上来给一个白板，上面三道题 

 1 实现一下attention，不准使用任何库函数 

 
 

 2 一个M的空间，对其采样（采样有误差），在2范数的情况下，映射到N维空间，输出N维正交基（我理解成写PCA了，但是面试官说其实不用那么复杂）； 

 （1）写出损失函数 

 （2） pytorch或TF实现
 

 
 

 3 二选一 

 （1）对于两个预测结果（不太记得清了，人已经恍惚了），计算检测指标w的方差是否相等（我没太懂题目） 

 （2）实现多元变量回归，不准使用库函数。。 

 
 

 写完一个小时了，我人已经虚脱了。 

 几个问题： 

 1 L1的形状，无穷范数的形状 

 2 实现过GCN吗，我说没有，但是能推导过程； 

 面试官说，我指的是底层实现，答曰没有。 

 3 特征值的大小有什么含义，为什么PCA中分解协方差矩阵要按特征值排序。 

 4 反问 

 
 

 WXG我真的配不上，基础太差了，感觉在准备高考题，面试官抽了一张奥赛卷子甩我脸上。 

 回广州的希望只能all in虎牙了。。。。

---

## 虎牙秋招直通车面经（已意向书）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2020-08-19 ｜ [原文链接](https://www.nowcoder.com/discuss/353156785219510272)

春招虎牙面经： https://www.nowcoder.com/discuss/396855?source_id=profile_create&channel=666 

 C++后端研发，春招拿了虎牙实习offer但没去，研发类秋招有直通车的优待，好像算法岗没有直通车hhh

 正好阿里这边转正答辩结束了，可以开始热身准备秋招了

 终面

 8.5 50min 牛客视频

 终面还是那张熟悉的笑脸，还是熟悉得黑色幕布背景，还是熟悉的无代码编辑框的牛客面试间（不用手撕代码，我还是很有自信的哈哈哈哈

 50min全程聊实习经历。。

 挖的很深

 分布式也在深究，感觉面试官对分布式也很熟悉，还好之前看了ddia（设计数据密集型应用，好书，后端强推）

 可以看出来面试官对于后端技术栈了如指掌，对后端系统可能出现的热点问题也有了解，问的问题还真有点深度，如果对需求的背景不够了解的话，还真有可能被问倒，所幸组内文档有好几年的沉淀，发挥得还算满意

 过了几天，hr小姐姐跟我说给了一个不错的校招评级，要加面一轮

 终面后的交叉面

 8.14 30min电话

 当时正好是周五，下午的时候师兄说要跟主管过一遍转正答辩ppt，所以把面试时间延后了点，正好在准备实习答辩ppt，于是晚上面试的时候，我脑袋里全是答辩的台词，从背景入手，讲需求内容，再说遇到的困难以及解决方法，最后说收获。

 末了面试官说：你这两个月干了挺多事的啊

 简单说了下腾讯的工作

 腾讯和阿里的文化？更倾向于哪家？（这就HR面了嘛？）

 反问：

 您是做啥的 腾讯有意撮合虎牙和斗鱼，您怎么看（面试官说利好虎牙 虎牙和斗鱼哪家体量更大（面试官说从二季度财报上可以看出，虎牙MAU是1.7亿，斗鱼少几千万，虎牙利润27亿，斗鱼利润25亿 总的来说，虎牙的面试体验还是很不错的，期待oc

 （btw：最近也在面字节，因为前三面发挥得还行，想给个不错的评级，所以加了第四面，但第四面发挥一般，于是再给了个第五面的机会，四面之后一度以为自己凉凉，一周之后才接到hr电话说有第五面，周日面，期待能有个好结果，之后也会把面经发上来回馈牛客的

 

 （话说我也是牛客网红了哇咔咔咔

 更新

 虎牙hr面

 当时在外面玩，还下雨了，在一个电话亭里面电话面试的，听得出来，面试官是春招时同一个面试官，问题还挺常规的，没有特别难的，主要问了城市、offer、兴趣、家庭等等，反问时具体结果得等2-3周

---

## 求虎牙直播计算机视觉面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-06-11 ｜ [原文链接](https://www.nowcoder.com/discuss/353155077068234752)

啊啊，有没有好心人来分享一下呀

---

## 虎牙深度学习训练平台开发工程师面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-05-15 ｜ [原文链接](https://www.nowcoder.com/discuss/353155041848664064)

一份迟到的面经

已经05.15了。可我还在面试，一份出道的面经。03.30投的虎牙深度学习训练平台，笔试完之后再没消息，早就以为凉凉了，谁知道05月12日突然收到一个虎牙小哥哥的短信，让我加他微信，然后就约了电话面试。一面：

 
 
 惯例的自我介绍
 

 
 项目
 

 
 
 
 第一个是推荐系统，一个基于协同过滤的电影推荐系统，里面用到了一个文本卷积网络进行电影名称的语义提取。面试官让我着重讲了一下这部分的内容，还好面试前对项目又熟悉了一遍。熟悉项目真的很重要。
 

 
 第二个是一个django应用，实际上是数据库课设。。太菜了，没有拿得出手的项目， [抱抱]，一个仿12306的购票系统。虽然说没有什么亮点，我还是强拉硬扯出一些不同的地方，比如nginx+uwsgi+django. 比如爬虫，比如MTV模式，也算蒙混过关吧。。
 

 
 
 然后就是问题了：

 
 

 
 1. 你熟悉Docker的使用？

 
 用过一点 用来部署一些web应用，配置深度学习环境

 
 2. 为什么使用Docker？

 
 方便啊。。（其实我对docker仅限于能用。。）可以快速便捷的进行服务部署，环境搭建，资源隔离...(想说微服务，但是知识盲区，没敢挖坑)

 
 3. 做过有关视觉的东西吗？

 
 4. 讲一下文本卷积与图像卷积的区别？

 
 5. 介绍一下这个基于ECG的房颤检测系统？是基于图像吗？

 
 不是，基于信号的，然后balala一大堆什么信号处理，分类方法....这个小哥可能偏视觉，而我刚好对视觉没什么研究，所以就没问太多，不过小哥人超好。

 
 

 
 然后就是我提问了：

 
 1. 请问您所在的部门主要工作，或者说这个训练平台是用来做什么的？

 
 现在的主要工作有tagging（直播平台），实习生的话主要是后台以及一些业务的处理；我们的平台是要做一个深度学习的一站式解决方案。（听起来太强了。。）

 
 从环境部署，模型搭建到应用，一站式解决。。

 
 

 
 然后，小哥感觉我没听太懂，就详细又解释了一番，小哥哥人超级nice，我也趁机做了一把舔狗：“你们做的工作很有意义啊！”。

 
 

 
 最后，小哥直接说，感觉你基础不错，之后会有二面面试官和你联系。啊！太感动了！[哭笑] 

 
 

 
 然后昨天下午另一个面试官加了我微信，今天下午二面。

 
 
 
 自我介绍
 

 
 项目进一步了解
 

 
 由于我提到了最近正在实现的Transformer模型（改bug到头秃），然后就详细问了 tf.estimator 的用法，需要定义的函数，以及实现的部分。。最重要的是要我描述一下一个深度学习模型实现的具体过程，

我就从数据预处理，模型搭建，训练，evaluation等方面讲。不过面试官好像对我的答案不够满意。。
 

 
 然后提到了数据处理，为什么要把原有的文本格式，转换为TFRecord？一开始我答了点什么加快io，数据shuffle，也没在点上[懵逼] ，（只顾着用API，对于原理了解的太少啊。。。）
 

 
 然后又是Docker，问了一下我部署应用的网络模式，我一脸懵逼。。确实是知识盲区了，问我什么时候接触docker，快一年了，只能解释道平时用的不多，只限

基础使用。还是挖了大坑
 

 
又问还用过什么云服务的工具，确实没有了（直说知道k8s，但没有使用场景。。减分项）

 
 最后让我提问都没有，说之后联系我。啊，最后的实习机会了，希望虎牙爸爸留我一命！

---

## 虎牙机器学习实习生面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-04-28 ｜ [原文链接](https://www.nowcoder.com/discuss/353155011372851200)

虎牙实习面经

一面（4.26）

1.自我介绍

2.来做个题吧：后验概率计算 极大似然估计手推（一个掷硬币问题，求正面概率）

3. SQL语句（跪）

4. 建模题（没过，面试官说那你跟我讲讲CNN，balabala然后就问了一个问题，给定kernel padding stride算特征图维度）

面试官很nice，一步步引导你回答问题

技术复面（4.26复试面试官好严肃……）

讲讲你熟悉的机器学习算法吧。

LR

lr是凸问题吗？

梯度下降怎么选择学习率（Adam原理）

极大似然估计和梯度下降区别？

lr作为线性分类器怎么引入非线性？

有没有问题问我的？

技术定级（4.28）

谈了一些项目的问题

过拟合问题怎么解决

朴素贝叶斯和XGBoost适用场景

推荐框架你会哪些

有什么问题想问我的吗

HR（4.28）

讲一下你研究生阶段的项目吧

哪里人？

以后工作接受在广州吗？

有没有其他offer？

有没有问题？

---

## 虎牙直播一面面经 算法岗

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-04-12 ｜ [原文链接](https://www.nowcoder.com/discuss/353154965482971136)

(3.31号现场面)逻辑回归可以用在线性不可分吗？(我说，不能)那怎么才能让逻辑回归能用？

SVM为啥映射到高维空间就能线性可分了？

解决过拟合的方法

这个项目为啥用CNN和RNN,CNN有几层，效果怎么样？为啥不用机器学习的方法？会有所提高吗？有了解textcnn,textrnn么？

梯度消失和梯度爆炸说一下，怎么解决？

rf为啥泛化能力好？

说一下决策树

写一下tfidf公式，含义是？

说一下nltk

你这个项目做多久了，到哪一步了，有实现吗？你觉得bert一定比Word2vec好吗？为什么？你怎么做特定领域的分词？

说一下nlp的文本分类流程？(余弦距离，卡方检验，互信息区别)

Java什么arraylist和linklist的区别

Python生成器和迭代器，几个数据结构的区别，垃圾回收机制

---

## 虎牙 机器学习数据挖掘 现场一面二面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-03-30 ｜ [原文链接](https://www.nowcoder.com/discuss/353154928174637056)

面试官：你的初试和复试我一次面完了，可以回去了(눈_눈)

 
 

 
 1.决策树熟吗？说说ID3 C4.5和CART

 
 

 
 2.说说RF和GBDT的区别

 
 

 
 3.给你一个数据，字段有uid，city，gender，amount（充值金额），选取出一个城市充值金额top5的uid，可以用sql或者Python

 
 

 
 4.推荐算法了解吗？比如有用户的信息，怎么做点击预估（回答：将信息嵌入成向量，做分类任务）

 
 

 
 5.怎么根据弹幕来给主播打标签？（回答：数据清洗，词嵌入，多分类任务（所以lr，svm不适合），增量学习）

 
 

 
 6.SVD了解吗？

 
 

 
 7.内向还是外向（？？？）

---

## 虎牙视频算法实习面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2019-03-29 ｜ [原文链接](https://www.nowcoder.com/discuss/353154925666443264)

虎牙面试：

 
 说一下项目具体操作

 信号处理滤波方法了解

 了解质量评价的分类（有参无参）

 具有平移、旋转、尺度缩放不变性的传统图像特征
图像的hu矩是一种具有平移、旋转和尺度不变性的图像特征。SIFT具有旋转、尺度不变性。LBP特征旋转不变性和灰度不变性。ORB特征具有旋转不变性。

 Faster RCNN与Fast RCNN的区别，Faster RCNN具体原理

 YOLO与SSD原理

 对于小目标检测有什么了解与方法
FPN、DSSD、DenSenet、RON算法等等

 正则化L1,L2区别，适用于什么不同的场景
某些功能之间是否存在共线性？在这种情况下，L2正则化可以提高预测质量，正如其替代名称“岭回归”所暗示的那样。然而，一般来说，任何形式的正则化都将改善样本外的预测，无论是否存在多重共线性以及是否存在不相关的特征，仅仅因为正则化估计器的收缩特性。L1正则化无助于多重共线性; 它只会选择与结果具有最大相关性的特征。
L1正则化无助于多重共线性。L2正则化无法帮助进行特征选择

 深度学习的模型压缩与优化加速有了解吗
https://blog.csdn.net/nature553863/article/details/81083955

 图像分割目标识别的了解

 模型优化过程（数据，学习速率，优化器，层的设计）

 分布式系统了解

 对操作系统和数据结构了解，项目中用了哪些数据结构。

 Adaboost与随机森林原理与区别，适用于什么不同的场景
RF：适合处理多分类问题及类别不平衡的分类问题、对缺失值异常值不敏感、能够有效地处理大的数据集和高维数据集、无须进行特征选择有袋外数据OOB、不用再单独划分交叉验证集、能够给出特征重要性程度、不容易过拟合容易并行化，训练和预测速度快。
Adaboost：对异常值更敏感。Adaboost是一种有很高精度的分类器。可以使用各种方法构建子分类器，Adaboost算法提供的是框架。当使用简单分类器时，计算出的结果是可以理解的，并且弱分类器的构造极其简单。简单，不用做特征筛选。不容易发生overfitting。

 开放题：对于整个视频，想要分割出质量好的序列与质量差的序列，有什么想法。

 开放题：对于一张图像，想要提取质量好与质量差的区域，有什么想法。

 自己职业规划，地点，实习时长

---
