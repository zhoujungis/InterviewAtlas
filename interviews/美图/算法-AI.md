# 美图 · 算法/AI

> 共 **24** 条 ｜ [返回总目录](../../README.md)

---

## 27届 秋招浅浅记录 （普博）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-11-27 ｜ [原文链接](https://www.nowcoder.com/discuss/955819770706657280)

这个帖子简单记录一下秋招，具体的面经后续offer落地了再详细讲。

 背景：9本海硕博，成果很一般，主要做图像，low/high-level,顶会投了被冲昏追着杀中不了，27年春预计毕业

 主投：手机厂和图像算法

 简历挂：美图，腾讯，虹软，oppo，荣耀，vivo，阿里（每个子公司只能投一次，简历挂不能再投）

 笔试挂：百度（没怎么准备，难度感觉是中上），华为ai岗（ hr捞了一下说撤销之前的投递重投到ai算法。 笔试是树的动态构建和一个动态规划，主要写了动态规划，没有初始化a[0]数组没通过。挂了之后说只有一次机会，不能再投。）

 反复浸泡：字节 11211。 五次约面，感恩字节，让我进入面试状态。只有第一次是手撕没做出来，后续手撕/问答答出来了也挂。

 进面：

 大疆二面，等流程推进。

 小米五面，等推进。

---

## 美图多模态算法面经（二编）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-09-14 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/2ceab76f02034ccfb530ee55be35a089)

🎓学历背景：28届双非本
👨‍💻意向职位：多模态算法
📍求职类型：日常实习
🔑问题：
1、自我介绍
2、实习拷打（b站视频生成业务）
3、视频局部重新生成流程
4、反问：业务、每周实习时间、学校放实习吗

无八股无手撕，无深度学习内容

9.14一面，等后续
9.18告知横向，前面有一个高优先级

---

## 妙鸭相机爆款增长叙事已经彻底终结：第一代 C 端 AIGC 产品为什么留不住用户？

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-06-30 ｜ [原文链接](https://www.nowcoder.com/discuss/901572070314688512)

写在前面

 

 
 【WeThinkIn出品】栏目专注于分享Rocky的认知思考与经验感悟，范围涵盖但不限于AI行业。

 
 
 干货AIGC、AI Agent、LLM算法工程师/开发工程师面试面经秘籍分享（持续更新）： WeThinkIn/AIGC-Interview-Book 欢迎大家Star～

 

 大家好，我是Rocky。

 妙鸭相机又一次被推回了 AI 圈的视野。

 这一次，不是因为它又生成了什么惊艳写真，而是因为一组关于“团队解散”“最低程度运营”的截图开始流传。截图里提到，虎鲸文娱旗下妙鸭相机团队疑似已于 2025 年 9 月底解散，产品不再进行升级和运营推广，只保留最低程度运营；最初带队的产品负责人张月光，也早已离开原项目，转向新的 AI 创业。

 

 这件事真正值得讨论的，并不是“一个 App 是不是还活着”，而是第一代 C 端 AIGC 爆款为什么没能把热度变成长期产品。

 把它理解为爆款增长叙事终结、团队创业状态结束、产品不再拥有清晰第二曲线，那么妙鸭相机实际上的产品生命周期已经进入尾声。

 Rocky认为，妙鸭相机不是简单“做不下去了”，而是第一代 C 端 AIGC 爆款完成了它的历史任务，却没能长成一个能跨周期延续的产品。 

 它不是因为 AI 不够强而走到尾声，而是因为 AI 变强太快；不是因为完全没有用户，而是因为用户没有足够强的理由回来；不是因为没有商业化，而是因为商业化结构太薄，薄到只能支撑一次性尝鲜。

 在本文中，Rocky将深入浅出本质讲解分析，妙鸭相机为什么能在 2023 年迅速爆红，为什么又会在热度过去之后迅速失速，以及这件事对 C 端 AIGC工具和 AI 产业意味着什么。

 一、妙鸭的高光：9.9 元买一次“AI 照相馆革命”

 从现在回头看，妙鸭相机在 2023 年 7 月的爆红不是偶然。

 妙鸭相机于 2023 年 6 月 30 日开始邀请制内测，7 月 17 日正式上线；用户上传 20 张以上包含人脸的照片，支付 9.9 元，选择模板和造型后，就能生成自己的“数字分身”和写真作品。在当年 8 月的多家媒体采访报道中也提到，妙鸭来自阿里大文娱内部项目，由张月光带队，早期以小程序形态存在，内测主要从同事和身边朋友开始。

 这个产品踩中了 2023 年中国 C 端 AIGC 的三个情绪点。

 第一，用户第一次感到“AI 不是只能写段文字、画张图，而是真的能生产一个和自己有关的消费品”。AI 写真不是抽象能力展示，而是可晒朋友圈、可做头像、可被亲友评价的社交货币。

 第二，9.9 元的定价击穿了线下写真价格锚点。它不需要真的替代海马体或天真蓝，只要让用户觉得“花一杯奶茶钱试试也不亏”，裂变就能启动。

 第三，AIGC图像创作技术在那个时间点刚好从研究论文、极客工具和AI行业探索破圈，进入普通人的消费界面。Stable Diffusion 已经把文生图带到大众视野，LoRA、ControlNet、Adapter等可控生成技术让“给模型看几张自己的照片，它就能在新场景里画出自己的写真”变得可理解，LoRA 又让个性化微调的成本和门槛明显下降。 妙鸭不是这些技术的发明者，但它把复杂技术包装成了一个极其简单的消费动作：上传照片，付款，等待出片 。

 这就是妙鸭的历史意义。它让很多中国用户第一次意识到，AIGC 不只是内容平台的新滤镜，而可能是一个新的内容工厂。

 问题在于，这类产品的价值曲线天然是陡峰低谷，爆红越快，衰减也越快。 

 二、它不是不够 AI，而是太像一个 AI 魔术

 Rocky认为，妙鸭的核心体验可以概括为八个字：个体保持，模板生成。 

 用户提供多张自拍，系统学习这个人的面部特征，再把这个“人”放进不同风格的写真模板中。技术上，它接近基于少量参考图像的主体驱动生成和个性化扩散模型能力。DreamBooth 论文提出的方向，正是让模型通过少量主体图片，在新场景、新姿态、新光照中生成保持主体特征的图像；IP-Adapter 则代表了另一类更轻量的图像提示控制路线；LoRA 作为低秩适配方法，也成为后来图像模型个性化和风格化微调的重要工具之一。

 这些技术在 2023 年足够惊艳，但它们的缺陷也非常明显：一旦底层模型、控制工具和开源工作流快速成熟，应用层的单点能力就会迅速商品化，剩下的只会是更难复制的工作流、分发和信任。

 Rocky认为这就是妙鸭增长叙事松动的第一层原因：技术震撼没有沉淀成技术壁垒。 

 一个 AI 应用真正的护城河，通常不在“我能不能生成这张图”，而在更靠后的地方：我是否拥有足够高频的用户入口，是否拥有独特数据，是否沉淀用户资产，是否嵌入不可替代的工作流，是否能持续供应审美，是否有渠道和品牌信任。

 妙鸭的答案并不理想。

 它有生成能力，但没有形成足够强的后续工作流。用户做完一套写真后，并不会自然每天打开它。它有数字分身，但这个分身没有成为用户长期身份资产。它有模板供给，但模板很容易被竞品、开源工作流和平台型影像工具复制。它有社交传播，但没有自己的强关系链，传播发生在微信和朋友圈，用户心智却不一定留在妙鸭。

 所以妙鸭最尴尬的地方在于：它越像魔术，用户越容易在看完第一场后离开。魔术的价值在“第一次不敢相信”，产品的价值却在“第十次仍然需要”。 

 三、C 端 AI 写真的商业悖论：传播很高频，需求很低频

 妙鸭早期最有争议、也最有前瞻性的选择，是上线第一天就收费。

 据证券时报报道，张月光当时解释过商业化前置的逻辑： AIGC 改变的是生产方式，AI 像工厂，如果第一天收不到用户钱，后面也很难收到 。 Rocky认为这个判断在大方向上并不幼稚 。AI 应用的确很难完全照搬移动互联网“先免费圈用户、再靠广告或增值服务变现”的路径，因为每一次生成都对应算力、模型、审核和客服成本。

 但妙鸭的困境也恰恰在这里：它证明了用户愿意为第一次惊艳付费，却没有证明用户愿意为长期使用持续付费。 

 AI 写真天然高传播、低频次。它适合刷屏，适合炫耀，适合“你也来试试”，但它不天然适合复购。一个用户可能愿意花 9.9 元看看 AI 眼中的自己，甚至愿意再买几套风格模板；但当头像、朋友圈九宫格和社交新鲜感都被满足后，下一次强需求什么时候到来？

 **这里有一个看似反常、实际很核心的矛盾：**AI 写真越便宜，越不像“人生纪念”；越像本人，越引发隐私焦虑；越不像本人，越失去产品价值；越模板化，越容易规模化；越规模化，越容易审美疲劳。

 妙鸭其实同时面对三类成本，而这三类成本都不是一次性发生的：

 
 生成成本 ：算力、推理、模板和内容审核。

 留存成本 ：用户做完一次以后，为什么还回来。

 信任成本 ：用户愿不愿意把人脸照片继续交给你。

 
 供给侧也没有想象中轻。妙鸭爆红时，有媒体曾报道过用户等待时间过长、算力扩容、成本可控但盈亏状态未披露等问题。AI 生成不是传统互联网里复制一份内容的边际成本，它至少包含推理成本、个性化训练或适配成本、素材与模板成本、内容安全成本，以及用户不满意时的客服和退款压力。

 2023 年，妙鸭 iOS 端曾登上应用榜高位，但 8 月中旬后排名下滑，截至 11 月 13 日，其 iOS“社交”榜单排名降至 64 位。这个数据来自第三方榜单，不能当作官方经营数据， 但它揭示了一个朴素事实：爆款传播曲线和长期留存曲线是两回事 。

 朋友圈刷屏解决的是“知道你这个产品”，不是“需要你这个产品”。C 端 AI 应用最难的不是让用户来一次，而是让用户持续回来。

 

 四、真正让增长叙事松动的，是定位摇摆

 妙鸭并不是没有意识到“尝鲜式产品”的风险。

 在 2023 年 8 月的一个媒体采访中，张月光提到，妙鸭希望成为“基于 AI 的摄影摄像美学平台”，并强调并非要替代海马体、天真蓝等，而是希望与摄影摄像行业共生，甚至计划推出面向 B 端的工作站，邀请设计师参与模板设计内测。

 这个方向逻辑并不差。问题是，它同时指向了三个完全不同的产品物种：

 面向 C 端，它像一个 AI 写真玩具，核心是低价、惊艳、分享。

 面向 B 端，它需要像生产力工具，核心是稳定、可控、可批量交付、能融入摄影机构和设计师流程。

 面向社交和时尚，它又想变成一个“变美社区”，核心是内容供给、关系链、达人生态和日常使用频次。

 这三个方向都能讲故事，但很难由同一个小团队同时打穿 。更现实地说，三条线任何一条只要没做成稳定用户/客户留存，另外两条就只能不断补洞，而补洞本身并不能生成新的护城河。

 Rocky认为，定位摇摆不是“想做的太多”，而是“没有一个场景真正完成从试用到持续用户留存的闭环”。 

 App Store 的版本历史很有意思。2025 年以后，妙鸭的更新记录里出现了视频写真、AI 美颜、传图面板、色彩测试、灵感社区、好运日推、数字分身免费版和专业版等功能。2026 年 1 月的版本说明甚至把产品描述推向“AI 时尚社交新阵地”，强调色彩测试、穿搭方案、灵感社区和视觉焕新。

 这说明妙鸭不是没有迭代。相反，它在努力寻找第二曲线。

 但这也说明，原来的“AI 写真”已经不够了。产品不得不从写真生成扩展到美颜、社区、穿搭、运势、视频和会员。这些功能未必错，却暴露了一个更深的问题： 妙鸭再也没有找到一个比“第一次生成写真”更强的核心场景 。

 AI 产品最怕的不是功能少，而是主场景松松的 。一旦主场景松了，迭代就容易变成外延堆叠：今天加社区，明天加测试，后天加会员，最后用户反而更难说清它到底是什么。

 妙鸭不是没有升级，而是没有把升级变成新的必需品。

 五、组织问题：大厂内部创业项目的天然尴尬

 妙鸭的故事还有一个重要背景：它不是纯独立创业公司，而是阿里大文娱内部孵化出的项目。

 大厂内部创业的优点很明显：能拿到品牌背书、技术支持、算力资源、合规能力和组织协同。妙鸭爆红初期，算力扩容和数据安全回应背后，阿里大文娱体系的支持显然是重要资源。

 但大厂内部创业也有天然尴尬。爆红之后，一个项目需要快速完成独立产品、增长、运营、商业化、内容供给、合规治理和品牌公关的全链条建设。它既要像创业公司一样快，又要像大厂项目一样稳；既要承担公众关注，又要服从组织优先级；既要自我证明，又很难完全掌握资源调度。

 2023 年 11 月，有多家媒体报道称，妙鸭相关人士确认产品负责人张月光离职，同时回应“项目本身照常”。

 这不是说张月光离职直接导致妙鸭进入尾声。一个成熟产品不应该把命运完全绑定在单个产品经理身上。

 但对一个刚刚爆红、还没有完成产品定义和商业闭环的内部创业项目来说，核心产品叙事的原始推手离开，必然会增加组织惯性。尤其是当产品从“爆款”进入“苦活”阶段，后面要做的不是开发布会，而是修留存、降成本、扩模板、做复购、扛合规、找第二曲线。 这些事都不性感，却决定产品能不能活 。

 Rocky认为，很多 AI 应用不是突然停止的。它们往往是先失去叙事，再失去资源，最后只剩最低程度的系统维护。 

 六、为什么美图能活得更稳：AI 影像不是不能商业化，是一次性写真太薄

 妙鸭增长叙事终结，不等于 AI 影像赛道不行。恰恰相反，AI 影像仍然是最容易被普通用户理解、最容易产生付费冲动的 AI 场景之一。

 关键差别在于：你卖的是一次性惊喜，还是长期工作流？

 美图是一个很好的对照组。根据美图公司 2026 年 3 月发布的 2025 年度业绩，2025 年美图持续经营业务收入 38.6 亿元，经调整归母净利润 9.65 亿元；影像与设计产品收入 29.5 亿元，占总收入 76.6%；截至 2025 年底，全球付费订阅用户数达到 1691 万。

 这组数据说明两件事，或者更准确地说，说明了两种完全不同的产品命运。

 
 
 
 维度 
 妙鸭相机 
 美图 
 
 
 
 
 核心价值 
 单次 AI 写真、数字分身 
 影像编辑、设计、视频、订阅 
 
 
 使用频次 
 低频尝鲜 
 中高频工作流 
 
 
 付费逻辑 
 一次性门票 
 持续订阅与增值 
 
 
 护城河 
 爆款传播和模板创意 
 用户入口、编辑习惯、产品矩阵 
 
 
 为什么能活 
 解决一次新鲜感 
 嵌入长期视觉工作流 
 
 
 
 第一，AI 影像不是没有商业化 。用户愿意为变美、修图、视频、设计、电商素材和生产力场景付费。

 第二，能持续商业化的不是“生成一张好看的人脸写真”，而是“用户能够持续根据需要处理图像、视频和视觉内容” 。美图有长期用户、有编辑习惯、有订阅体系、有全球化产品矩阵，也有电商设计、口播视频、线下门店等生产力场景。AI 对它来说不是单点魔术，而是嵌进高频入口和付费体系的能力升级。

 2026 年发布的全球消费级生成式 AI 应用榜单也提到，AI-first 与传统软件的边界正在变模糊。CapCut、Canva、Notion、Picsart、Grammarly 等传统或平台型产品，都在把生成式 AI 变成核心体验的一部分。 换句话说，未来的赢家未必是最早喊出“AI 原生”的应用，而可能是那些已经掌握用户入口、工作流和付费关系的产品 。

 这对妙鸭尤其残酷。

 妙鸭代表的是第一代 C 端 AIGC 爆款：一个清晰、惊艳、可分享的 AI 单点能力。美图、Canva、CapCut 代表的是另一条路：把 AI 变成成熟产品体系里的生产力部件。前者像烟花，后者像电力。

 烟花很亮，但电力才会进入日常生活。

 

 七、妙鸭给 C 端 AI 创业者的 5 个提醒

 Rocky认为，妙鸭相机的爆款增长叙事终结，不是一个产品被简单否定，而是 2023 年那批“AI 套壳爆款”的成人礼。 

 它提醒所有 C 端 AI 创业者，今天做 AI 应用，不能只问“这个能力够不够惊艳”，还要问五个更硬的问题。

 第一，用户为什么持续长期回来？

 Rocky认为，如果答案只是“因为生成效果好”，那就很危险 。生成效果会被基础大模型持续抬高，今天惊艳，明天就是标配。产品必须有复用场景、资产沉淀或工作流依赖。

 第二，用户为什么付第二次钱？

 一次性付费可以验证新鲜感，复购和订阅才能验证价值。AI 应用要么解决高频问题，要么解决高价值问题，最怕的是低频又低价值，只能靠热点续命。

 第三，通用大模型的迭代优化为什么不能顺手吃掉你？

 当多模态大模型、图像编辑大模型和手机系统级 AI 越来越强，单点生成能力会越来越难独立存在。应用层必须拥有场景、数据、分发、品牌或行业流程，否则迟早被基础设施吞掉。

 第四，组织是否愿意陪你过冷启动后的苦日子？

 AI 爆款最容易获得掌声，也最容易在掌声之后暴露真实问题：成本、留存、客服、审核、合规、供给、迭代节奏。产品真正难的部分往往发生在热搜之后，而不是热搜当天。

 妙鸭相机不是一个笑话。相反，它是中国 C 端 AIGC 早期最值得复盘的样本之一。它找到了足够好的破圈场景，也证明了普通用户愿意为 AI 生成内容付费；它失败的地方不在“没有价值”，而在“价值没有长成习惯”。

 所以讨论妙鸭相机真正要说的，不是某个 App 消失了，而是一个阶段结束了。

 Rocky认为，那个阶段里，AI 应用只要把一个能力包装得足够新奇，就能刷屏、融资、拿到用户和媒体关注。下一个阶段里，AI 应用必须证明自己不只是会表演魔法，而是能进入用户生活和产业流程。 

 妙鸭相机不是输在 AI 不够强，而是卡在 AI 变强太快。当魔法变成基础设施，卖魔法表演的人必须变成真正的服务商。

 如果把这件事放到更长周期看，Rocky的判断是： 工具红利会退潮，认知红利会抬头。 谁能把单点能力做成工作流，谁就更容易穿过一轮又一轮大模型换代。

 更具体一点说，妙鸭的价值不在于它曾经火过，而在于它把一件事讲得很清楚： AIGC 中场之后，单点工具会被更强的基础大模型吸收，能留下来的只有工作流、分发渠道和用户信任。 

 所以，妙鸭相机的真正意义不在于它是不是一个被否定的案例，而在于它把行业分水岭提前摆在了桌面上： 能被复制的功能会被复制，能沉淀下来的习惯、分发和信任才会最终留下。 

 给不同人群的思考和经验

 
 对产品经理 ：不要把“能出图”当成“有产品价值”，真正要设计的是复购、留存和资产沉淀。

 对创业者 ：不要只盯着第一次传播，要尽早想清楚第二次、第三次为什么还会发生。

 对投资人 ：凡是靠单次惊艳起家的 AI 应用，都要优先问它的留存、单位经济模型和合规成本，而不是只看前期热度。

 对研发工人 ：技术能力会被平台和基础大模型吸收，最后留下来的，是对场景和业务的深度理解。

 
 妙鸭相机已经不再是那个值得每天追热点的产品，但它仍然是理解 C 端 AIGC 早期为什么会热、后来为什么会冷的一把很好的尺子。

---

## 美图北斗大模型算法岗面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-05-24 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/97060296dbfb4957908062b4bd898aba)

1️⃣一面
1. 介绍第一篇论文，reward model怎么设计。
2. 过程监督的信号具体是怎么设计的。过程监督的信号还能应用在哪些地方。
3. 如何保证强化学习的训练效率（平衡效率和稳定），grpo训练过程中出现了全0或者全1怎么解决。
4. 混合推理是怎么做的（OpenAI GPT-5），大模型在增强推理的时候如何保证通用数据不遗忘。
5. 现在大模型还有那些能力值得增强。
6. 介绍第二篇论文
7. 介绍第一段实习，介绍落地的场景。
8. 写题，非hot100的模拟
 
2️⃣二面
1. 介绍第二段实习，中间会打断提问，问看过qwen2.5‑vl的报告了吗，问具体业务细节，强化学习数据集的构建方法，问部门几个人
2. 介绍第一段实习，主包这一段实习是基座的，问了很多部门的情况，包括后训练、预训练、数据生成等等
3. 介绍第一篇论文，介绍背景和方法
4. 面试官感觉很真诚，共享屏幕介绍他们组的业务
 
3️⃣三面
1. 问是保研的吗，论文是研究生阶段发的吗，大四在干什么，研究生的毕业论文写好了吗，两篇论文是一个领域的吗
2. 介绍第一篇论文，中途打断，说不了解你们这个领域，针对强化学习的底层设计，怎么去设计的，强化学习能解决什么问题，强化学习每一轮用的数据是多少，模型用的多大的，用小模型做强化学习效果会好吗，实验室里有多少张卡，训练的时候都用了几张。
3. 研究生阶段在做科研时遇到了什么困难，花费时间最长的是哪个阶段，研究生有什么成功的经验，有没有失败的经历，发现某条技术路线不行。
4. 你认为未来会有什么新技术，还会有强化学习这种路线吗，agent调用工具时工具需要很多参数，幻觉现象很严重，未来可能会有什么解决方案
 
4️⃣四面
1. 共享屏幕介绍论文，面试官听不懂，打开word讲述，问论文的创新点，输入输出是什么。
2. 介绍第二篇论文。你的方法有泛化性吗，可以泛化到垂直领域吗
3. 介绍第一段实习，问有什么经验，有哪些失败的尝试
4. 介绍第二段实习，觉得我的介绍太平铺直叙了，说可以后面做个PPT

📳对于想求职算法岗的同学，如果想参加高质量项目辅导，提升面试能力，欢迎后台联系。

---

## 美图 AIGC算法实习一面分享

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-04-11 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/e9c3a25c100e402a91f34376b351c629)

发一下问题给大家参考，攒攒人品！有面试过同岗的朋友欢迎评论区交流
实习+项目拷打
1. 解决过拟合的方法有哪些
2. 你知道哪些归一化方法
3. 介绍一下自注意力的计算方法
4. 介绍一下LoRA的原理
5. 介绍一下ControlNet的原理

---

## 【无论文无实习面实习】美图（不是美团）cv算法一面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2026-01-29 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/e7089725feef4e1793878f041beb515c)

45min
拷打项目
你的项目实现原理，你提到的多智能体写作项目的多模态是什么架构
你对图像质量的效果如何量化，为什么这么量化
我们这边业务方向偏艺术图像生成 扩散模型你了解多少，原理是什么样，尝试过打mask后生成和语义分割+CNN哪个效果更好么？ 为什么？
你觉得自己项目中哪个方面最值得一提？

做题，面试官人很好，先问你刷题咋样，我说不太行，给了道重排链表（刚好这几天在着重看链表，但其实还是没撕完，就把思路讲了下然后能写多少写多少，十分钟 对不起面试官）
反问：
要去做什么？在开发一个艺术类图像生成，感觉要朝着nano banana那种方面努力？
我的面试缺点及努力方向？ 如果要做生成，而非图像质量调优，应当对最近新技术有更深入了解和实践。

总结：面试官人真的真的很好，面试还是在牛客上面的233 我之前总是感觉准备不充分就去面试是不是不太尊重人家，但现在就把面试当来聊天 认识不同企业不同方向的陌生大佬然后聊聊技术 当然复盘和自我改进还是要做的

---

## 美图AIGC效果设计面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2025-10-20 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/7c5b07df23ac47b5887587208fdbcdf5)

讲述一次你在美术绘画中克服困难完成满意作品的经历和收获。
如何利用扎实美术功底为AIGC效果设计提供更优质的视觉基础?
当面对多种画风融合需求时，你会怎样进行插画风格的创新与融合?
说说你使用AI工具进行设计创作时，遇到过哪些挑战及解决办法?
在精通的设计软件中，如何运用其功能提升AIGC效果设计效率?
假如项目时间紧迫，具有强烈执行力的你会如何安排工作流程?
怎样在团队合作中发挥积极主动精神，促进AIGC项目顺利推进?
谈谈你对通过数据观察分析总结来优化设计方案的县体思路。
本科艺术类专业学习中，哪些课程对AIGC效果设计实践帮助最大?
如何看待海外效果项目经验在美图公司AIGC业务发展中的作用?
若有海外留学背景，讲讲在国外学习对设计审美和理念的提升。
负责AIGC效果落地，怎样建立有效的质量反馈机制以保障效果?
产出视觉创意制定规范时，怎样确保规范能在不同项目中有效执行?
参与全球化项目创意策划，如何与不同文化背景团队成员高效沟通?
分享一个你运用想象力将普通创意转化为精彩设计的实际案例。
扎实美术功底在应对AIGC快速变化的设计需求时有哪些优势?
当项目要求紧跟潮流画风时，你怎样快速学习并应用新风格
谈谈你对利用AI工具拓展AIGC效果设计创意边界的看法和实践

---

## 美图公司AIGC效果设计面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2025-10-12 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/86dce6e6c8724c6ea7c717861d5a659d)

1. 请先做个简单的自我介绍？重点介绍一下自己在美术绘画及相关领域的经历
2. 你最近5年的职业规划是什么，能否详细谈谈未来在AIGC效果设计方面的规划？
3. 你应聘这个岗位的优势是什么？劣势是什么？请各列举三点并详细说明
4. 为什么选择应聘我们美图公司的AIGC效果设计实习生岗位？说说你的想法
5. 能不能谈谈对我们美图公司产品以及AIGC所在行业的了解程度？
6. 你期望的薪酬是多少，对于实习生薪酬标准你有怎样的预期和考虑？
7. 大学期间最喜欢哪一门专业课程？为什么喜欢这一门对AIGC效果设计有帮助的课程？
8. 用三个词，总结一下这几年自己大学的经历，并且阐述为何选这三个词
9. 大学期间都参加过哪些社团或者学生组织?可否详细谈谈在其中的收获与体会？
10. 平时有什么兴趣爱好？有什么特长吗？这些对AIGC效果设计工作会有怎样助力？
11. 若负责AIGC相关效果落地，面对质量把控难题你会采取什么具体措施？
12. 在产出视觉创意时，怎样确保制定的相关项目设计规范符合公司要求？
13. 参与全球化项目创意脑暴及策划，如何精准抓取当地用户图像素材使用趋势？
14. 谈谈你对扎实美术绘画功底在AIGC效果设计工作中重要性的理解。
15. 举例说明你如何凭借丰富想象力在美术创作中展现独特风格。
16. 当项目要求不同插画风格时，你会怎样快速确定并实现相应风格绘制？

---

## 美图AIGC算法面试-社招

来源：牛客网 ｜ 类型：面经 ｜ 发布：2024-08-17 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/72164bc673a5418481cacd332307bfca)

你们美图算法面试一面结束多久能收到反馈的结果已。
已经等待了一个星期，是不是已经凉凉了 #算法# #AIGC# #美图算法# #美图面经# #社招#

---

## 美图 AIGC视觉算法 一面 30分钟

来源：牛客网 ｜ 类型：面经 ｜ 发布：2024-05-21 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/db7befcb438b4a93818c4121945be2e9)

5.6面的，是面试体验最差的一次，面试官的面相不是很好，而且我每次说完或者说不会都得等面试官10s说出他的下一个问题。。。 
介绍Controlnet ？它是怎么引导的
介绍DDPM？他预测的是什么？为什么可以直接预测噪声？讲一下那个公式
重参化知道吗
GAN和扩散模型区别？为什么扩散模型效果好
文本控制是怎么嵌入的？
注意力机制公式为什么除以根号d?如果不除会变成什么？
介绍VAE
VAE和AE的区别？
介绍LoRA
DDIM和DDPM区别
位置编码了解过吗？绝对的加在什么地方，qkv映射前还是映射后
旋转位置编码了解过吗？
无算法题，差不多30分钟结束
 #面经# #计算机视觉岗# #算法# #实习# #我的实习求职记录#

---

## 美图秀秀（北京）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-08-21 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/9c7462bf0f344069b8f4ea6fce440d01)

计算机视觉：
一面40min:项目+手写自注意力+快排
二面30min:项目+八股+排序数组的两数之和
HR面8min
问题都很简单，HR口头offer

---

## CV算法工程师求职复盘

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-10-26 ｜ [原文链接](https://www.nowcoder.com/discuss/353158816990699520)

总览 

 本人秋招于8月21日开始投递，于10月22日尘埃落定，经历了整整两个月的时间，虽然拿到的offer不及大佬们，但是水平如此，也无太多遗憾。下面总结一下自己的秋招历程，也是写给自己的。祝愿仍在求职的同行者们都能拿到满意的offer，共勉。 

 基本情况：985本硕，研究方向为目标检测，项目经历两个，无论文无实习，offer四个[大厂只有小米一个，一个中厂以及其他行业的CV岗]。 

 面试是不断完善自己的过程 

 每一次面试后都应当及时复盘并查漏补缺。在我的另一篇帖子中，记录了一些面试知识点，这些知识点考察了不只一次，而我在求职前期对于不会的问题并没有做到下一次我一定能回答完美的程度，在遇到同一道题多次回答不出之后才意识到这点。 Coding很重要。回顾自己的面试流程，Coding不出来的无一例外全部挂掉。第一次面试时只刷了四五十道题，面试官出的题目是K反转链表，代码想半天还有错误。后续不断改进，对于CodeTop前100题代码能够做到全部背下来的程度（虽然也很菜）。但是如果是面试官自己出题没见过的就还是很难做出来，忍痛被挂掉。 保持良好的心态。虽然在这个过程中也会因0offer焦虑，也会因面试的完美发挥而得意。但是我相信自己最终是一定会拿到一个offer的，相信努力的准备笔试面试一定会有回馈的，所以自己也都沉浸在学习里，努力多背一个知识点，多刷一道题。 面试大类 

 

 对于很多公司（APP）来说，算法落地是首要目的。所以考察的知识点会涉及轻量化模型和模型压缩，还会考察你是否有模型部署的经验，c++代码能力等。[美图，小米，Soul] 一些公司直接接触图像端，会考察图像处理的知识。[一些公司的OCR部门，医疗行业] 一些面试官对你的论文项目进行深入探讨以及交流相关论文。[大厂面试官] 面试官大类 

 

 既是面试，也是交流。这类面试官对于你不会的问题会引导你回答、教给你答案，让你在面试后获益匪浅，很喜欢这类面试官。[基本上大厂面试官都如此] 纯为面试，单纯出题。这些面试官说出一个题目让你回答，对你的回答不做回应，你不会也不会有回应，毫无面试体验。 遗憾 

 

 最遗憾的面试应该就是百度了，一面过了但是因为时间冲突没有参与当天后续面试，结果再去联系已经泡池子了。 

 Note：百度是连环面，面试的同学应当把握好时间。 

 
 

 祝愿仍在路上的各位都能有满意的offer！！！

---

## 厦门美图之家科技有限公司2022届校园招聘

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-10-24 ｜ [原文链接](https://www.nowcoder.com/discuss/353158802189000704)

公司招聘动态、名企内推、笔面试题库及面经攻略

 
 请认准2021名企校招日程汇总： https://www.nowcoder.com/school/schedule 

 
 

 
 
 青春当燃，美“途”不凡
 

 
 美图2022届秋季校园招聘正式启动
 

 
 招聘对象：
 

 
 2022届毕业生

毕业时间（国内/海外）：（2021年11月—2022年10月）
 

 
 招聘岗位：
 

 
 技术研发类：iOS研发工程师、Android研发工程师、C++研发工程师、PHP研发工程师、测试工程师
 

 
 AI、数据类：计算机视觉工程师、算法工程师、大数据开发工程师、数据分析师
 

 
 设计类：效果设计师、素材设计师、视频特效设计师、3D效果设计师
 

 
 产品运营类：产品专员、运营专员
 

 
 工作地点：
 

 
 北京、厦门、深圳
 

 
 校招流程安排：
 

 
 在线网申 在线笔试 面试 offer发放
 

 
 9月1日开始 部分岗位需要 9月15日开始 面试通过后
 

 
 
 

 
 投递方式：
 

 
 方式一：网申地址：Meitu.hotjob.cn
 

 
 方式二：关注 “美图公司招聘” 微信公众号，点击“校园招聘”投递简历，了解美图公司更多详情
 

 
 
 

 
 
 

 
 关于美图：
 

 
 美图公司成立于2008年10月，是一家以“美”为内核、以人工智能为驱动的科技公司，通过影像产品和颜值管理服务帮助用户全方位变美，通过SaaS服务助力美丽产业数字化升级。2016年12月15日，美图公司在香港联合交易所（“联交所”）主板挂牌上市，股票代码1357。
 

 
 用户规模：
 

 
 月活近3亿 用户突破23.4亿 图片保存量60亿/月
 

 
 技术实力：
 

 
 ² 算法领先——在影像处理领域，美图的机器学习、计算机视觉、AI、AR等算法研究与产品应用能力始终保持行业领导地位；
 

 
 ² 核心技术——覆盖人脸识别、人脸检测、人体技术、图像识别、图像处理、图像生成、音视频技术等多个方面；
 

 
 ² 数据智能——行业领先的基于NLP和CV算法的内容理解、用户画像、推荐算法、搜索、push、反作弊、数据分析等大数据和智能计算能力；
 

 
 ² 注册专利——影像技术、计算机视觉领域注册超过451项专利，且专利数量仍在逐年提升；国际冠军——连年斩获计算机视觉领域多项国际顶级赛事及会议冠军，包括CVPR-NTIRE 2019图像增强赛道冠军，IC-CV-DeepFashion2 2019服饰关键点估计任务冠军，EC-CV-PIRM 2018图像增强技术比赛冠军，MICCAI-ISIC 2018皮肤癌病灶分割任务冠军等

---

## 内推--美图秀秀--数据挖掘工程师（北京）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-06-01 ｜ [原文链接](https://www.nowcoder.com/discuss/353157984517824512)

内推~~ 简历直达面试官 

 
 

 美图秀秀是一款广受欢迎的图片处理软件，全球累计超过10亿用户，月活超过1.2亿，在摄影图像类应用中长期保持领先优势，目前美图秀秀已从单一的图片处理工具转型成为让用户变美为核心的社区平台。 

 
 

 美图秀秀--数据挖掘工程师（北京） 
 

 岗位职责： 

 1. 针对具体业务需求场景，分析和研究数据，挖掘用户分类、用户生命周期、用户流失、用户价值、用户行为预测、用户兴趣、人群包挖掘等。 
 
 任职要求： 

 1. 有2年以上工作经验。 

 2. 熟练掌握数据挖掘、机器学习的基础理论和方法； 

 3. 了解Hive/Hadoop/MapReduce/Spark等常用大数据处理工具优先； 

 4. 熟练掌握至少一种编程语言:Java/Scala/Python，熟悉Linux系统及常用Shell命令； 

 5. 有互联网公司有大规模用户画像实践经验,参与过用户画像建模； 

 6. 有良好的数据直觉，善于协调数据信息资源 
 

 
 

 工作地点：北京市海淀区-五道口-优盛大厦B座7层 

 
 

 简历可投递邮箱：hml2@meitu.com

---

## 【技术类】2019校招技术类岗位面经汇总

来源：牛客网 ｜ 类型：面经 ｜ 发布：2018-12-05 ｜ [原文链接](https://www.nowcoder.com/discuss/353154782175109120)

校招季进入尾声 

 
 这里我们例行整理了这一季秋招的面经 并按岗位进行了分类 

 
 

 

 
 【包括Java、C++、算法、前端、安卓、iOS、测试、大数据、服务端、后台开发、PHP、python、安全、嵌入式、游戏研发、运维】 

 
 

 

 
 希望能对大家有所帮助~ 

 

 
 p.s：PC用户可以键盘Ctrl+F搜寻浏览你想找的面经哦~( ﾟ▽ﾟ)/ ❤
 
 
 喜欢可以 收藏点赞留言 三连支持一下！

 
 

 
 本帖为技术类专贴，非技术类： https://www.nowcoder.com/discuss/146657 

 
 以公司维度分类的面经汇总： https://www.nowcoder.com/discuss/90907 

 
 
 

 
 J ava 

 
 【java】招银网络科技java面经： https://www.nowcoder.com/discuss/139236 

 
 【Java】招银网络java软开面经： https://www.nowcoder.com/discuss/128821 

 
 【Java】招银网络java面经： https://www.nowcoder.com/discuss/120970 

 
 【java】凉经-招银科技： https://www.nowcoder.com/discuss/113040 

 
 【java】招银网络面试： https://www.nowcoder.com/discuss/110687 

 
 【java】招银网络后台开发电话面经： https://www.nowcoder.com/discuss/108588 

 
 【java】4399一面技术面+HR面凉经： https://www.nowcoder.com/discuss/111487 

 
 【java】斗鱼面经： https://www.nowcoder.com/discuss/111472 

 
 【java】百词斩一面9.17： https://www.nowcoder.com/discuss/111305 

 
 【java】有赞面经（详细）： https://www.nowcoder.com/discuss/141451 

 
 【java】百度三面。。。。： https://www.nowcoder.com/discuss/113406 

 
 【java】百度Java开发一面面经： https://www.nowcoder.com/discuss/111454 

 
 【java】百度一面面经： https://www.nowcoder.com/discuss/111099 

 
 【java】百度java一面面经： https://www.nowcoder.com/discuss/109127 

 
 【java】百度DuerOS部门面经，凉凉 https://www.nowcoder.com/discuss/89094 

 
 【java】三七互娱补招技术二面： https://www.nowcoder.com/discuss/137849 

 
 【java】三七互娱一面面经，通过，明天二面不知是HR面还是二轮技术面： https://www.nowcoder.com/discuss/137549 

 
 【java服务端】三七互娱秋招提前批java服务端 https://www.nowcoder.com/discuss/85510 

 
 【java】京东三面面经： https://www.nowcoder.com/discuss/113076 

 
 【java】京东面经： https://www.nowcoder.com/discuss/111943 

 
 【java】京东9月16日北京JAVA研发工程师一面： https://www.nowcoder.com/discuss/110887 

 
 【java】jd一面： https://www.nowcoder.com/discuss/108837 

 
 【java工程师】 京东提前批面试 https://www.nowcoder.com/discuss/91413 

 
 【java】谈谈我那的京东面试，伤心 https://www.nowcoder.com/discuss/9673 

 
 【Java】java京东一面，凉凉 https://www.nowcoder.com/discuss/92447 

 
 【java】阿里一面感受【补面经】： https://www.nowcoder.com/discuss/113050 

 
 【java】阿里巴巴淘宝新制造java后台开发岗一面凉经： https://www.nowcoder.com/discuss/112007 

 
 【java】阿里云Java研发三面技术+HR面： https://www.nowcoder.com/discuss/108343 

 
 【Java】 阿里菜鸟内推/java/一面（电话） https://www.nowcoder.com/discuss/96453 

 
 【java后台】阿里秋招内推1.2.3面面经（Java后台） https://www.nowcoder.com/discuss/87473 

 
 【java】阿里7.24号java开发一面 电话面 https://www.nowcoder.com/discuss/88759 

 
 【java】阿里菜鸟Java简历评估面 https://www.nowcoder.com/discuss/91149 

 
 【JAVA开发 】阿里电面---java开发 https://www.nowcoder.com/discuss/91051 

 
 【java】阿里菜鸟一面经验 https://www.nowcoder.com/discuss/89975 

 
 【java开发】阿里钉钉凉面 https://www.nowcoder.com/discuss/89956 

 
 【Java】阿里技术开发（java）一面面经 https://www.nowcoder.com/discuss/89653 

 
 【Java】 阿里巴巴java 1+2+3+hr面 https://www.nowcoder.com/discuss/94656 

 
 【Java】腾讯java web开发 三面 https://www.nowcoder.com/discuss/97440 

 
 【java】阿里巴巴java开发北美on campus面经（10.27）： https://www.nowcoder.com/discuss/137599 

 
 【java】苏宁面试Java岗（西安站）： https://www.nowcoder.com/discuss/112064 

 
 【java】苏宁南京9.05现场面： https://www.nowcoder.com/discuss/109213 

 
 【Java】华为 成渝IT软件开发java方向： https://www.nowcoder.com/discuss/99229 

 
 【java】小红书凉经，很详细，攒人品： https://www.nowcoder.com/discuss/116085 

 
 【Java】2018年9月28日顺丰java远程一面： https://www.nowcoder.com/discuss/120367 

 
 【java】顺丰面经： https://www.nowcoder.com/discuss/113396 

 
 【java开发】顺丰提前批java开发视频面 一面 https://www.nowcoder.com/discuss/88758 

 
 【java开发】顺丰科技一面面经(内推-Java开发岗) https://www.nowcoder.com/discuss/88782 

 
 【java开发】顺丰Java一面面经 https://www.nowcoder.com/discuss/88786 

 
 【java开发】顺丰科技一面面经（说好的问的少呢。。。） https://www.nowcoder.com/discuss/88851 

 
 【java开发】顺丰内推面Java研发 https://www.nowcoder.com/discuss/88909 

 
 【java】顺丰科技Java技术面面经 https://www.nowcoder.com/discuss/90043 

 
 【Java】顺丰java一面面经 https://www.nowcoder.com/discuss/90726 

 
 【java】顺丰科技面经(HR面) https://www.nowcoder.com/discuss/90564 

 
 【java】58到家 面经 一面挂： https://www.nowcoder.com/discuss/116113 

 
 【Java】【蚂蚁金服】一面挂经，大数据开发java岗 https://www.nowcoder.com/discuss/94574 

 
 【java开发】蚂蚁金服面经 https://www.nowcoder.com/discuss/88079 

 
 【java开发】 蚂蚁三面面经，java开发岗 https://www.nowcoder.com/discuss/92118 

 
 【java】cvte一面： https://www.nowcoder.com/discuss/114028 

 
 【java】cvte 7.26一面面经(电话面) https://www.nowcoder.com/discuss/88476 

 
 【java工程师】cvte面经 挂在hr https://www.nowcoder.com/discuss/91277 

 
 【java后台】CVTE Java后台电话一面 https://www.nowcoder.com/discuss/89961 

 
 【java】CVTE Java后台开发一面二面,攒人品和运气! https://www.nowcoder.com/discuss/92317 

 
 【java】美团点评西安站凉面筋： https://www.nowcoder.com/discuss/113872 

 
 【java】美团 西安9.20求个offer： https://www.nowcoder.com/discuss/117440 

 
 【java】美团点评西安站凉面筋： https://www.nowcoder.com/discuss/113872 

 
 【java】美团 西安9.20求个offer： https://www.nowcoder.com/discuss/117440 

 
 【java】美团123面+hr面： https://www.nowcoder.com/discuss/111179 

 
 【java】美团一面： https://www.nowcoder.com/discuss/110274 

 
 【java】美团3面面经： https://www.nowcoder.com/discuss/109567 

 
 【java】发个周一深圳美团电话面经： https://www.nowcoder.com/discuss/109255 

 
 【java】美团 后台Java研发 三面： https://www.nowcoder.com/discuss/108805 

 
 【java】美团java后台 哈尔滨现场面试面经： https://www.nowcoder.com/discuss/108195 

 
 【Java后台】热腾腾的腾讯java后台一面面经 https://www.nowcoder.com/discuss/90649 

 
 【java web开发】腾讯java web开发 一面 https://www.nowcoder.com/discuss/90542 

 
 【java web开发】腾讯java web开发 二面 https://www.nowcoder.com/discuss/93465 

 
 【java】 腾讯IEG运营开发2面java方向 https://www.nowcoder.com/discuss/92180 

 
 【java】南京小米二面 全程58分钟： https://www.nowcoder.com/discuss/126502 

 
 【Java】小米秋招软件开发(java方向)面经： https://www.nowcoder.com/discuss/125991 

 
 【java服务端】记一次小米一面面经。 https://www.nowcoder.com/discuss/91449 

 
 【java】中兴技术面被怼面经： https://www.nowcoder.com/discuss/113126 

 
 【java】中兴一面凉经，热乎的： https://www.nowcoder.com/discuss/109192 

 
 【java】vivo一面凉经： https://www.nowcoder.com/discuss/112192 

 
 【java开发】 【Vivo二面】新鲜出炉的面经～(Java开发) https://www.nowcoder.com/discuss/90739 ‘

 
 【java开发】vivo面经 https://www.nowcoder.com/discuss/92381 

 
 【java】科大讯飞java二面面经： https://www.nowcoder.com/discuss/110025 

 
 【java】科大讯飞二面面经： https://www.nowcoder.com/discuss/109544 

 
 【java】海康威视，面试： https://www.nowcoder.com/discuss/113293 

 
 【java】海康专业面+综合面（南京面的）： https://www.nowcoder.com/discuss/111923 

 
 【java】海康威视Java面经~（西安站）： https://www.nowcoder.com/discuss/111444 

 
 【Java】网易考拉java凉面面经 https://www.nowcoder.com/discuss/97738 

 
 【Java】网易考拉java三面面经（好多忘了） https://www.nowcoder.com/discuss/97479 

 
 【java】网易Java面经： https://www.nowcoder.com/discuss/111888 

 
 【java】网易刚出炉面经~（秋招批次）： https://www.nowcoder.com/discuss/111005 

 
 【Java】网易java开发面经： https://www.nowcoder.com/discuss/99217 

 
 【Java】java网易考拉面经： https://www.nowcoder.com/discuss/98113 

 
 【Java】网易考拉java凉面面经： https://www.nowcoder.com/discuss/97738 

 
 【java】从零基础到拿到网易Java实习offer，我做对了哪些事： https://www.nowcoder.com/discuss/141176 

 
 【java】运满满面试(9.15)： https://www.nowcoder.com/discuss/110425 

 
 【java】星环科技(JAVA后端)二面凉经： https://www.nowcoder.com/discuss/117530 

 
 【Java】商汤java实习生一面： https://www.nowcoder.com/discuss/142821 

 
 【java】头条2018.9.22一面与二面与三面凉经： https://www.nowcoder.com/discuss/115824 

 
 【java】头条三面透心凉： https://www.nowcoder.com/discuss/109937 

 
 【java后台】头条java后台一面凉经： https://www.nowcoder.com/discuss/142537 

 
 【java】头条好人卡get，一面面经： https://www.nowcoder.com/discuss/142201 

 
 【java】平安银行java后台面经： https://www.nowcoder.com/discuss/115587 

 
 【java】依图一面面经（感觉凉）： https://www.nowcoder.com/discuss/109523 

 
 【java】欢聚时代yy现场java一面热经： https://www.nowcoder.com/discuss/114114 

 
 【java】欢聚时代yy现场java二面凉经： https://www.nowcoder.com/discuss/114672 

 
 【java】重庆360企业安全凉经： https://www.nowcoder.com/discuss/114170 

 
 【java】360公司服务器端软件开发面经： https://www.nowcoder.com/discuss/108604 

 
 【Java】远景能源java现场面面经： https://www.nowcoder.com/discuss/100630 

 
 【Java】远景能源java电面面经 https://www.nowcoder.com/discuss/97406 

 
 【java】好未来面经： https://www.nowcoder.com/discuss/110782 

 
 【java】好未来一面凉经： https://www.nowcoder.com/discuss/110440 

 
 【java】珍爱网java现场一面： https://www.nowcoder.com/discuss/110223 

 
 【java】快手二三面+ hr面： https://www.nowcoder.com/discuss/108707 

 
 【Java】猫眼java岗面经： https://www.nowcoder.com/discuss/100366 

 
 【Java】猫眼java开发一面面经： https://www.nowcoder.com/discuss/99821 

 
 【java】热乎乎的猫眼面经： https://www.nowcoder.com/discuss/106579 

 
 【java】用友凉面_面经： https://www.nowcoder.com/discuss/110232 

 
 【java】贝壳JAVA三面面经： https://www.nowcoder.com/discuss/110486 

 
 【Java】贝壳北京现场面java（等结果）： https://www.nowcoder.com/discuss/99174 

 
 【java】贝壳面试体验真心好： https://www.nowcoder.com/discuss/114037 

 
 【java】蘑菇街玄学一面，凉凉……： https://www.nowcoder.com/discuss/107037 

 
 【java】蘑菇街JAVA后台一面： https://www.nowcoder.com/discuss/106633 

 
 【java】keep面经： https://www.nowcoder.com/discuss/113559 

 
 【java】keep面经，动手能力太差啊啊啊啊： https://www.nowcoder.com/discuss/111050 

 
 【java】keep面经，积累人品。： https://www.nowcoder.com/discuss/110915 

 
 【java】回馈牛客，keep面经： https://www.nowcoder.com/discuss/109972 

 
 【java】途牛微信视频面试一面： https://www.nowcoder.com/discuss/106598 

 
 【Java】宜信大数据中心java研发岗面经： https://www.nowcoder.com/discuss/105875 

 
 【java】宜信java面经： https://www.nowcoder.com/discuss/111611 

 
 【java】阴差阳错的虎牙面试： https://www.nowcoder.com/discuss/105838 

 
 【java】爱奇艺java实习生一面： https://www.nowcoder.com/discuss/141277 

 
 【java后端】爱奇艺java后端一面、二面面经： https://www.nowcoder.com/discuss/142301 

 
 【java】喜马拉雅 西安9.18： https://www.nowcoder.com/discuss/117406 

 
 【java】9月18日武汉去哪儿面经： https://www.nowcoder.com/discuss/113038 

 
 【java】9月18日武汉去哪儿面经： https://www.nowcoder.com/discuss/113038 

 
 【java】迅雷面经： https://www.nowcoder.com/discuss/117002 

 
 【java】迅雷一面面筋： https://www.nowcoder.com/discuss/116185 

 
 【java】居然之家设计一面二面： https://www.nowcoder.com/discuss/116750 

 
 【java】完美世界4面面经（已拿口头offer）： https://www.nowcoder.com/discuss/116547 

 
 【Java】新浪java后台开发工程师一面面经： https://www.nowcoder.com/discuss/119507 

 
 【Java】途家java开发岗凉经： https://www.nowcoder.com/discuss/123403 

 
 【java】中信信用卡面经。感觉过了，等消息。： https://www.nowcoder.com/discuss/143463 

 
 【java】面经继续写 高思集团java后台一面二面面经： https://www.nowcoder.com/discuss/142889 

 
 【java】高思教育视频面： https://www.nowcoder.com/discuss/142727 

 
 【Java】java后端-软通/华微/华为-一面~口头offer： https://www.nowcoder.com/discuss/130954 

 
 【Java】皮一下，java开发菜鸡结束秋招： https://www.nowcoder.com/discuss/129499 

 
 【java】阿里，京东，好未来，水滴面经（含实习）： https://www.nowcoder.com/discuss/113993 

 
 【java】我的秋招之路 ： https://www.nowcoder.com/discuss/117423 

 
 【java】顺丰科技、去哪儿网面经： https://www.nowcoder.com/discuss/113837 

 
 【java】纪念日男票拿offer了(秀波男票，并回馈一波牛友攒人品)： https://www.nowcoder.com/discuss/115517 

 
 【java】一家外包的面经，顺便求助。： https://www.nowcoder.com/discuss/115332 

 
 【java】回馈一波，凉经……大家想看可以参考一下： https://www.nowcoder.com/discuss/114783 

 
 【java/C++】春招到秋招27面面筋总结 ： https://www.nowcoder.com/discuss/113997 

 
 【java】海康和37现场凉面面经： https://www.nowcoder.com/discuss/113543 

 
 【java】秋招几家公司的面经： https://www.nowcoder.com/discuss/112142 

 
 【java】百度，阿里，腾讯，网易面经 ： https://www.nowcoder.com/discuss/108927 

 
 【java】【Java后台开发面经】阿里|网易|头条|腾讯|华为 ： https://www.nowcoder.com/discuss/108655 

 
 【java】完美世界，中兴，新大陆支付面经： https://www.nowcoder.com/discuss/108748 

 
 【java】【回馈】超详细，助你秋招逆袭！： https://www.nowcoder.com/discuss/111311 

 
 【java】贝壳一面凉经+keep三面： https://www.nowcoder.com/discuss/108192 

 
 【java】听说发面经可以拿offer： https://www.nowcoder.com/discuss/110259 

 
 【java】从春招到秋招，经验总结（收获AT）： https://www.nowcoder.com/discuss/106396 

 
 【java】阿里美团京东面经： https://www.nowcoder.com/discuss/106805 

 
 【java】我的秋招经验分享（已拿百度，阿里，网易，头条，华为）： https://www.nowcoder.com/discuss/106619 

 
 【java】非科班渣硕JAVA面经（京东华为小米海康去哪百度美团阿里等）： https://www.nowcoder.com/discuss/138000 

 
 【java】秋招总结，看了这么多相亲贴，是时候来股清流了： https://www.nowcoder.com/discuss/137695 

 
 【java】发一波笔经面经，鼓励自己(大家)坚持走下去： https://www.nowcoder.com/discuss/137613 

 
 【java】非科班秋招面试总结： https://www.nowcoder.com/discuss/143224 

 
 【java】双非的秋招，感谢牛客： https://www.nowcoder.com/discuss/142181 

 
 【java】自己及同学的一些面经整理： https://www.nowcoder.com/discuss/141703 

 
 【java后台开发】跨专业转CS拿下百度java后台开发的干货分享（6000字）： https://www.nowcoder.com/discuss/141507 

 
 【Java】java复***纲（精华版）： https://www.nowcoder.com/discuss/120267 

 
 【Java】回馈牛客！各大公司java面试整理对应问题博客整理！： https://www.nowcoder.com/discuss/120239 

 
 【java】说说两个月的秋招之路和经常碰到的面试题，顺便offer求建议： https://www.nowcoder.com/discuss/117077 

 
 【Java】java并发 面经： https://www.nowcoder.com/discuss/97942 

 
 

 
 C++ 

 
 【C++】南京场，招银网络科技面经： https://www.nowcoder.com/discuss/125087 

 
 【C++】热乎乎的长沙招银网络面经： https://www.nowcoder.com/discuss/118473 

 
 【C++】招银软开（C++）三面面经： https://www.nowcoder.com/discuss/115204 

 
 【C++】 多益网络视频面 https://www.nowcoder.com/discuss/96283 

 
 【C++】深信服面筋回馈牛油： https://www.nowcoder.com/discuss/119868 

 
 【C++】刚出炉的深信服二面凉经： https://www.nowcoder.com/discuss/118237 

 
 【C++】深信服霸面： https://www.nowcoder.com/discuss/116845 

 
 【C++】深信服C++开发 一、二、HR面： https://www.nowcoder.com/discuss/116694 

 
 【C++】深信服面经(中秋居然还面试，牛逼。。。)： https://www.nowcoder.com/discuss/116689 

 
 【C++】深信服C++面经 攒人品： https://www.nowcoder.com/discuss/116634 

 
 【C++】2018深信服C++面经： https://www.nowcoder.com/discuss/116569 

 
 【C++云计算岗】水硕的深信服一面，C++云计算岗 https://www.nowcoder.com/discuss/85058 

 
 【C++】百度三面面经： https://www.nowcoder.com/discuss/136247 

 
 【C++】百度一二三面面经： https://www.nowcoder.com/discuss/129433 

 
 【C++】百度凉径： https://www.nowcoder.com/discuss/126809 

 
 【C++】度小满金融面经： https://www.nowcoder.com/discuss/115577 

 
 【C++】百度三面面经，攒人品！！！： https://www.nowcoder.com/discuss/114896 

 
 【C++】百度三面： https://www.nowcoder.com/discuss/114792 

 
 【C++】百度C++面试 一/二面 面经： https://www.nowcoder.com/discuss/113601 

 
 【C++】百度一面二面经历（体验极差）： https://www.nowcoder.com/discuss/112003 

 
 【C++】百度一面凉面面经： https://www.nowcoder.com/discuss/111058 

 
 【C++】百度一面： https://www.nowcoder.com/discuss/109958 

 
 【C++】来自小白的百度一面面经： https://www.nowcoder.com/discuss/109318 

 
 【C++】秋招第一次面试->百度（c++后台岗位） https://www.nowcoder.com/discuss/90069 

 
 【C++】提前批面经C/C++后台开发岗位(持续更新) https://www.nowcoder.com/discuss/94734 

 
 【C++】 百度 提前批C++一面 二面 三面（GG） https://www.nowcoder.com/discuss/96139 

 
 【C++】大佬们新鲜出炉的度秘面经，了解一下~~ https://www.nowcoder.com/discuss/96056 

 
 【C++】京东二面凉面筋： https://www.nowcoder.com/discuss/112228 

 
 【C++】 京东提前批C++面试 https://www.nowcoder.com/discuss/91590 

 
 【C++】有幸被菜鸟开奖，结束秋招，回馈牛油： https://www.nowcoder.com/discuss/110317 

 
 【C++】阿里、C++三面技术面+ hr面面筋~： https://www.nowcoder.com/discuss/100946 

 
 【C/C++】阿里-面经-研发工程师（C/C++）： https://www.nowcoder.com/discuss/101607 

 
 【Java】阿里国际事务部挂经，Java岗 https://www.C ++nowcoder.com/discuss/96464

 
 【后端c++】DJI+阿里巴巴ICBU一面面经（后端C++） https://www.nowcoder.com/discuss/87621 

 
 【C++】阿里-面经-研发工程师（C/C++）： https://www.nowcoder.com/discuss/101607 

 
 【c++】阿里一面面经C++，攒个人品 https://www.nowcoder.com/discuss/88501 

 
 【c++】新鲜热乎的百度一面面筋(C++)，攒人品 https://www.nowcoder.com/discuss/88852 

 
 【C++】阿里飞猪一面凉经 https://www.nowcoder.com/discuss/94080 

 
 【C++后台开发】 阿里巴巴新零售 一面凉凉（C++后台开发） https://www.nowcoder.com/discuss/90335 

 
 【C++】华为凉经： https://www.nowcoder.com/discuss/121852 

 
 【C++】华为优招-长沙-一二面面经（感觉用处不大） https://www.nowcoder.com/discuss/96528 

 
 【C++】 华为优招面经8.20 https://www.nowcoder.com/discuss/96410 

 
 【c++开发】蚂蚁金服中间件一面和二面面筋（C++开发） https://www.nowcoder.com/discuss/87810 

 
 【C++】 秋招提前批面试记录小结 https://www.nowcoder.com/discuss/97474 

 
 【C++】CVTE武汉面经： https://www.nowcoder.com/discuss/113462 

 
 【C++】CVTE一面二面+HR面 https://www.nowcoder.com/discuss/89764 

 
 【C++】CVTE提前批c++开发一面 https://www.nowcoder.com/discuss/89534 

 
 【C++】CVTE的电话两面面经 https://www.nowcoder.com/discuss/91635 

 
 【C++】美团二面凉经： https://www.nowcoder.com/discuss/108186 

 
 【C++】腾讯面经(一面，二面，hr面）： https://www.nowcoder.com/discuss/118386 

 
 【C++开发】腾讯面筋 https://www.nowcoder.com/discuss/89707 

 
 【C++】腾讯内推面试 https://www.nowcoder.com/discuss/93770 

 
 【C++】 腾讯IEG凉经 https://www.nowcoder.com/discuss/96731 

 
 【C++】一脸懵逼的腾讯面试 https://www.nowcoder.com/discuss/96355 

 
 【C++】腾讯云补录一面面经： https://www.nowcoder.com/discuss/140442 

 
 【C++】小米云存储面经： https://www.nowcoder.com/discuss/111718 

 
 【C++】小米面经： https://www.nowcoder.com/discuss/108813 

 
 【C++】中兴武汉面经一面： https://www.nowcoder.com/discuss/112960 

 
 【C++】vivo开发( c++)一面面经： https://www.nowcoder.com/discuss/118539 

 
 【C++】8.10 vivo C++软件开发工程师一面面经 https://www.nowcoder.com/discuss/93137 

 
 【C++】金山WPS C++岗一面： https://www.nowcoder.com/discuss/118302 

 
 【C++】金山WPS，C++，二面面筋 https://www.nowcoder.com/discuss/95219 

 
 【C++】金山C++研发工程师 一面 https://www.nowcoder.com/discuss/96606 

 
 【C++】金山 凉经 https://www.nowcoder.com/discuss/96286 

 
 【C++】wps一面面经 https://www.nowcoder.com/discuss/97704 

 
 【C++】金山wps一面 https://www.nowcoder.com/discuss/97425 

 
 【C++】金山WPS，C++研发工程师，一面 https://www.nowcoder.com/discuss/92322 

 
 【Java】银联应用开发面经（我是Java，他们也有C++） 西安站 https://www.nowcoder.com/discuss/93155 

 
 【C++】8月底的拼多多学霸批面经： https://www.nowcoder.com/discuss/112238 

 
 【C++】拼多多面经： https://www.nowcoder.com/discuss/109638 

 
 【C++】迈瑞面经--C++工程师 https://www.nowcoder.com/discuss/90442 

 
 【C++】中国电信it研发中心面筋： https://www.nowcoder.com/discuss/114075 

 
 【C++】今日海康面试体验： https://www.nowcoder.com/discuss/112148 

 
 【C++】海康威视面经： https://www.nowcoder.com/discuss/111844 

 
 【C++】滴滴面经～回忆版： https://www.nowcoder.com/discuss/136818 

 
 【C++】网易雷火平台开发工程师一面： https://www.nowcoder.com/discuss/120667 

 
 【C++】网易互娱面经： https://www.nowcoder.com/discuss/114820 

 
 【C++】网易雷火一面（估计已经凉了）： https://www.nowcoder.com/discuss/113819 

 
 【C++】网易互娱-我为自己耽误了面试官的时间而愧疚： https://www.nowcoder.com/discuss/113550 

 
 【C++】很难受的网易互娱研发面经 https://www.nowcoder.com/discuss/96710 

 
 【C++】网易初游研面经 https://www.nowcoder.com/discuss/96793 

 
 【C++】网易互娱游戏研发面经（两面）： https://www.nowcoder.com/discuss/111976 

 
 【C++】网易互娱校招面经： https://www.nowcoder.com/discuss/111018 

 
 【C++】网易互娱1面 （）经【括号里的字不确定于是先空着】： https://www.nowcoder.com/discuss/106443 

 
 【C++】字节跳动后端一面被一个巨水的面试官给毙了： https://www.nowcoder.com/discuss/128236 

 
 【C++】今日头条三面面经： https://www.nowcoder.com/discuss/109167 

 
 【C++】头条1 2 3面经： https://www.nowcoder.com/discuss/99287 

 
 【C++】今日头条三面面经： https://www.nowcoder.com/discuss/102612 

 
 【C++】 头条三面（攒一波人品） https://www.nowcoder.com/discuss/93423 

 
 【C++】今日头条c++后台开发 一二面，二面gg https://www.nowcoder.com/discuss/95939 

 
 【C++】平安科技一面又懵逼凉经： https://www.nowcoder.com/discuss/113464 

 
 【C++】2019校招盛大游戏cocos凉经： https://www.nowcoder.com/discuss/109360 

 
 【C++】趋势windows platform developer： https://www.nowcoder.com/discuss/111933 

 
 【后台C++】360后台C++ 2面凉： https://www.nowcoder.com/discuss/103844 

 
 【C++】360面筋！！： https://www.nowcoder.com/discuss/98392 

 
 【C++】360面经： https://www.nowcoder.com/discuss/97830 

 
 【C++】360一面二面，估计凉 https://www.nowcoder.com/discuss/96670 

 
 【C++】刚刚出炉的360一面二面挂经 https://www.nowcoder.com/discuss/96310 

 
 【C++】360一面凉经C++ https://www.nowcoder.com/discuss/97182 

 
 【C++】360面经 https://www.nowcoder.com/discuss/97830 

 
 【C++】360面经 https://www.nowcoder.com/discuss/97741 

 
 【C++】360奇葩挂经 https://www.nowcoder.com/discuss/98188 

 
 【C++】贡献一波知乎面经。。： https://www.nowcoder.com/discuss/120463 

 
 【C++】快手提前批面经： https://www.nowcoder.com/discuss/112954 

 
 【C++】美图C++研发工程师（算法落地）面经~： https://www.nowcoder.com/discuss/103212 

 
 【C++研发岗】贝壳三面面经。： https://www.nowcoder.com/discuss/102429 

 
 【C++】米哈游引擎渲染挂面： https://www.nowcoder.com/discuss/120197 

 
 【C++】微软面经： https://www.nowcoder.com/discuss/136414 

 
 【C++】研发工程师面经（C++）： https://www.nowcoder.com/discuss/126102 

 
 【C++】秋招结束，春招再战！（附面经）： https://www.nowcoder.com/discuss/125248 

 
 【C++】offer选择，随便附上秋招面筋头条百度贝壳电信IT研发华为： https://www.nowcoder.com/discuss/123320 

 
 【C++】某菜鸡的头条+百度菜鸡实习面试记录： https://www.nowcoder.com/discuss/118629 

 
 【C++】秋招的面经：百度+中兴+链家+烽火： https://www.nowcoder.com/discuss/123214 

 
 【C++】写个秋招总结C++开发岗： https://www.nowcoder.com/discuss/124174 

 
 【C++】秋招结束，整理一下。内含面筋 ： https://www.nowcoder.com/discuss/124030 

 
 【C++】一个失败者的秋招面经： https://www.nowcoder.com/discuss/123798 

 
 【C++】2018年秋招游戏公司面经+面试准备心得： https://www.nowcoder.com/discuss/123714 

 
 【C++】结束秋招，总结自己的秋招之旅，回馈牛客（面经大礼包）： https://www.nowcoder.com/discuss/123111 

 
 【C++】弱鸡的游戏秋招之路： https://www.nowcoder.com/discuss/123043 

 
 【C++】2018面经总结： https://www.nowcoder.com/discuss/122973 

 
 【C++】终于轮到我了——来自非科班渣硕的秋招之路： https://www.nowcoder.com/discuss/122105 

 
 【C++】非科班985水硕秋招经历： https://www.nowcoder.com/discuss/122056 

 
 【C++】总结一下到目前为止的秋招，发C++面经攒人品： https://www.nowcoder.com/discuss/121780 

 
 【C++】秋招结束，回馈牛友~（建议和面经）： https://www.nowcoder.com/discuss/121478 

 
 【C++】和女朋友都已完成秋招，发出面经回馈牛客： https://www.nowcoder.com/discuss/120275 

 
 【C++】总结一个菜鸡的秋招之路，望博牛油们一乐： https://www.nowcoder.com/discuss/120185 

 
 【C++】C++开发渣硕妹纸BAT春招秋招面经： https://www.nowcoder.com/discuss/117644 

 
 【C++】不一样的面经（攒人品）： https://www.nowcoder.com/discuss/116175 

 
 【C++】回馈牛客，渣本的秋招总结（BAT）： https://www.nowcoder.com/discuss/114087 

 
 【C++】腾讯、网易互娱面经： https://www.nowcoder.com/discuss/111543 

 
 【C++后台研发工程师】C++后台研发工程师2018年BAT华为网易等面经总结： https://www.nowcoder.com/discuss/103939 

 
 【C++】美团，快手面经~： https://www.nowcoder.com/discuss/101667 

 
 【C++】贝壳现场面（C++）+京东技术管培生专业面： https://www.nowcoder.com/discuss/99274 

 
 【C++/后端】2019秋招C++/后端 今日头条等公司面经 ： https://www.nowcoder.com/discuss/137145 

 
 【C++】2018年秋招面试经验总结 ： https://www.nowcoder.com/discuss/140814 

 
 【C++】秋招总结-奋斗没有结束，这只是一个开始： https://www.nowcoder.com/discuss/138258 

 
 【C++】前来还愿啦，一波面经给需要的人： https://www.nowcoder.com/discuss/137775 

 
 【C++】全凉经： https://www.nowcoder.com/discuss/142903 

 
 【C++】一个非科班普通211硕士如何拿到腾讯、百度等offer： https://www.nowcoder.com/discuss/142151 

 
 【C++】致下一级毕业生：如何将自身强化到斩获国内大厂Offer的水平： https://www.nowcoder.com/discuss/141516 

 
 【C++】非计算机专业苦逼的秋招路： https://www.nowcoder.com/discuss/128187 

 
 【C++】秋招结束，总结一下，说下个人经验： https://www.nowcoder.com/discuss/127797 

 
 【C++】秋招over，回馈牛客网的帮助 ： https://www.nowcoder.com/discuss/122760 

 
 【C++】秋招总结与技巧，回馈与感谢： https://www.nowcoder.com/discuss/122640 

 
 【C++】(C++向)从零开始，游戏程序员学习之路(还愿贴)： https://www.nowcoder.com/discuss/121834 

 
 【C++】2018年9月秋招个人总结 ： https://www.nowcoder.com/discuss/121665 

 
 【C++】秋招结束，回馈牛客一波！： https://www.nowcoder.com/discuss/118716 

 
 【C++】C++面试题目总结： https://www.nowcoder.com/discuss/124724 

 
 【C++】秋招总结（C++）： https://www.nowcoder.com/discuss/124525 

 
 

 
 算法 

 
 人工智能 

 
 【算法】招银信用卡中心AI面试： https://www.nowcoder.com/discuss/120676 

 
 【算法工程师】百度AIG一、二面面筋： https://www.nowcoder.com/discuss/98541 

 
 【AI算法】美团2019校招AI算法提前批面经（已拿两部门offer） https://www.nowcoder.com/discuss/88679 

 
 【游戏产品策划】网易雷火AI游戏产品策划 面经： https://www.nowcoder.com/discuss/124169 

 
 【算法】网易游戏AI研究员面经 https://www.nowcoder.com/discuss/98305 

 
 【算法】网易互娱一二三面（AI工程师）： https://www.nowcoder.com/discuss/112298 

 
 【AI游戏研究员】【网易游戏】雷火&盘古&伏羲AI游戏研究员笔试题型面经分享： https://www.nowcoder.com/discuss/110706 

 
 【AI研究员】网易游戏AI研究员面经： https://www.nowcoder.com/discuss/98305 

 
 【AI】平安人寿AI研发团队算法面经 https://www.nowcoder.com/discuss/92701 

 
 【人工智能岗】热乎乎的招银成都面经： https://www.nowcoder.com/discuss/118423 

 
 【人工智能】顺丰提前批人工智能岗技术面面经【这回大概真的凉了？】 https://www.nowcoder.com/discuss/92370 

 
 【算法】vivo人工智能语音算法工程师面经： https://www.nowcoder.com/discuss/115049 

 
 【算法岗】【vivo人工智能语音算法岗】一面(技术面)面经 https://www.nowcoder.com/discuss/92260 

 
 【算法】【vivo人工智能语音算法岗】二面HR面面经 https://www.nowcoder.com/discuss/95197 

 
 【人工智能岗】中国银联面试经历分享 https://www.nowcoder.com/discuss/91333 

 
 【算法工程师】银联武汉人工智能开发刚面完，热乎着 https://www.nowcoder.com/discuss/91879 

 
 【人工智能】广州网易游戏-人工智能岗 https://www.nowcoder.com/discuss/97818 

 
 【人工智能】网易互娱人工智能研究工程师一面 https://www.nowcoder.com/discuss/97689 

 
 【人工智能】记一次难忘的面试，网易伏羲人工智能研究员5面面经 https://www.nowcoder.com/discuss/97427 

 
 【人工智能研究工程师】网易互娱人工智能研究工程师一面： https://www.nowcoder.com/discuss/97689 

 
 

 
 机器学习 

 
 【学习算法工程师】深信服机器学习算法工程师一面面经 https://www.nowcoder.com/discuss/87545 

 
 【算法】百度-机器学习（已offer-手百推荐feed流）： https://www.nowcoder.com/discuss/121233 

 
 【算法】百度算法岗（机器学习）酱油o.o： https://www.nowcoder.com/discuss/111758 

 
 【算法】秋招面试--百度机器学习面经--更新至二面： https://www.nowcoder.com/discuss/111385 

 
 【算法】秋招面试--百度机器学习一面： https://www.nowcoder.com/discuss/109158 

 
 【算法】华为算法工程师（机器学习）面经：： https://www.nowcoder.com/discuss/121790 

 
 【算法】华为-海外提前批-1技术，2综合，3boss-机器学习算法： https://www.nowcoder.com/discuss/95240 

 
 【算法】华为-海外留学生提前比-机器学习算法 https://www.nowcoder.com/discuss/95240 

 
 【人工智能与机器学习】顺丰科技内推提前批人工智能与机器学习HR面，凉凉面经 https://www.nowcoder.com/discuss/88906 

 
 【机器学习】顺丰科技机器学习 https://www.nowcoder.com/discuss/89042 

 
 【机器学习与人工智能工程师】顺丰机器学习与人工智能工程师面经 https://www.nowcoder.com/discuss/91192 

 
 【机器学习】[阿里蚂蚁]IOT实验室-机器学习算法-一面面经 https://www.nowcoder.com/discuss/92851 

 
 【机器学习算法】阿里蚂蚁金服-机器学习算法-二面 https://www.nowcoder.com/discuss/93959 

 
 【算法】阿里蚂蚁-机器学习算法工程师-三面 https://www.nowcoder.com/discuss/95225 

 
 【算法】美团点评机器学习算法工程师面筋： https://www.nowcoder.com/discuss/111220 

 
 【算法】实习面试--腾讯机器学习面经： https://www.nowcoder.com/discuss/111388 

 
 【算法】小米机器学习算法工程师面经： https://www.nowcoder.com/discuss/128590 

 
 【算法】vivo机器学习面经： https://www.nowcoder.com/discuss/113367 

 
 【算法】vivo机器学习算法工程师视频一面面经 https://www.nowcoder.com/discuss/93329 

 
 【算法】秋招第一次走完全程，vivo机器学习面经 https://www.nowcoder.com/discuss/93521 

 
 【机器学习算法岗】菜鸟的面试：科大讯飞和作业帮 https://www.nowcoder.com/discuss/90245 

 
 【算法】网易互娱面经数据挖掘/机器学习算法（10.9更新二面）： https://www.nowcoder.com/discuss/121338 

 
 【算法】网易云音乐机器学习面经： https://www.nowcoder.com/discuss/99349 

 
 【机器学习算法】360手机卫士-机器学习算法研发工程师 面经 https://www.nowcoder.com/discuss/97260 

 
 【算法】虹软机器学习算法工程师初面面经【貌似没什么用】 https://www.nowcoder.com/discuss/97154 

 
 【算法】快手【机器学习】记录~： https://www.nowcoder.com/discuss/102265 

 
 【算法】快手机器学习算法工程师凉面（经）： https://www.nowcoder.com/discuss/101927 

 
 【机器学习】快手【机器学习】记录~： https://www.nowcoder.com/discuss/102265 

 
 【机器学习】快手机器学习算法工程师凉面（经）： https://www.nowcoder.com/discuss/101927 

 
 【算法】贝壳机器学习算法面经： https://www.nowcoder.com/discuss/124931 

 
 【算法】【数据挖掘】贝壳找房三轮现场面（机器学习/数据挖掘岗）8.26： https://www.nowcoder.com/discuss/99190 

 
 【算法】贝壳-机器学习面经： https://www.nowcoder.com/discuss/99153 

 
 【算法/机器学习】【春招+秋招】个人多厂面经分享： https://www.nowcoder.com/discuss/126457 

 
 【机器学习岗】2018年机器学习岗面试干货(京东／华为／美图／招银)： https://www.nowcoder.com/discuss/108820 

 
 【算法】2018春招秋招算法机器学习岗面经（阿里、腾讯、美团、携程）： https://www.nowcoder.com/discuss/106725 

 
 【机器学习/数据挖掘岗】机器学习/数据挖掘岗2019秋招总结： https://www.nowcoder.com/discuss/138721 

 
 【算法】机器学习相关面经总结，可自查： https://www.nowcoder.com/discuss/102895 

 
 

 
 计算机视觉 

 
 【计算机视觉】透心凉的百度-计算机视觉-一面面经 https://www.nowcoder.com/discuss/90591 

 
 【算法开发工程师】OPPO2019提前批计算机视觉算法开发工程师凉经： https://www.nowcoder.com/discuss/138577 

 
 【算法】计算机视觉算法岗面经：两万字啊你确定不看看： https://www.nowcoder.com/discuss/128148 

 
 

 
 视觉计算 

 
 【视觉计算】CVTE研究院视觉计算一面玄学挂 https://www.nowcoder.com/discuss/88751 

 
 【视觉计算】CVTE视觉计算一面面经 https://www.nowcoder.com/discuss/88856 

 
 

 
 数据分析 

 
 【数据分析】京东数据分析二面： https://www.nowcoder.com/discuss/120618 

 
 【数据分析】58数据分析面经，0offer攒人品！！！！： https://www.nowcoder.com/discuss/121791 

 
 【数据分析】10.8杭州vivo数据分析经理面经： https://www.nowcoder.com/discuss/124269 

 
 【数据分析】10.8vivo数据分析经理面经： https://www.nowcoder.com/discuss/124157 

 
 【数据分析】【攒人品】VIVO面经 互联网数据分析经理： https://www.nowcoder.com/discuss/111542 

 
 【数据分析】银联面经： https://www.nowcoder.com/discuss/102382 

 
 【数据分析岗】西安中国银联数据分析岗2019内推面试 https://www.nowcoder.com/discuss/92555 

 
 【数据分析师】终于收到意向书，回报大家一份拼多多数据分析师的面经： https://www.nowcoder.com/discuss/121091 

 
 【数据分析】网易数据分析面经： https://www.nowcoder.com/discuss/121329 

 
 【数据分析】网易考拉数据分析面经： https://www.nowcoder.com/discuss/119724 

 
 【数据分析+算法】网易数据分析+算法面经： https://www.nowcoder.com/discuss/118891 

 
 【数据分析】网易互联网邮件事业部数据分析面经： https://www.nowcoder.com/discuss/114797 

 
 【数据分析】网易考拉数据分析三面面筋： https://www.nowcoder.com/discuss/98892 

 
 【数据分析岗】今日头条/字节跳动 数据分析岗情况： https://www.nowcoder.com/discuss/128911 

 
 【数据分析】头条数据分析一面凉经： https://www.nowcoder.com/discuss/110037 

 
 【数据分析】8.26头条/字节跳动数据分析面试面经： https://www.nowcoder.com/discuss/105828 

 
 【数据分析】迟到的头条数据分析凉面： https://www.nowcoder.com/discuss/99812 

 
 【数据分析】欢聚YY，数据分析一面凉筋： https://www.nowcoder.com/discuss/119838 

 
 【数据分析】珍爱网数据分析一面面经： https://www.nowcoder.com/discuss/99606 

 
 【数据分析】【19数据分析面经】网易、拼多多、58、vivo笔经面经~： https://www.nowcoder.com/discuss/128127 

 
 【数据分析/产品/项目管理】神策-数据分析&WPS-产品-一面凉经&网易游戏-项目管理： https://www.nowcoder.com/discuss/123125 

 
 【数挖/数据分析】微众（数挖）+京东+拼多多数据分析面经： https://www.nowcoder.com/discuss/122060 

 
 【数据分析】2019数据分析求职经验贴【持续更新】： https://www.nowcoder.com/discuss/123711 

 
 【数据分析】数据分析秋招总结：虽然offer少，但是有我就很开心了： https://www.nowcoder.com/discuss/122992 

 
 【数据分析】实名感谢杨超越小姐姐哈哈哈~： https://www.nowcoder.com/discuss/113279 

 
 【数据分析】秋招面试总结（数据分析岗）： https://www.nowcoder.com/discuss/101014 

 
 【数据分析岗】人力数据分析岗一面二面三面hr面分享： https://www.nowcoder.com/discuss/142169 

 
 【数据分析】你是数据分析吗？我也是！不过我们可能不是同一岗。。。： https://www.nowcoder.com/discuss/127928 

 
 

 
 数据开发 

 
 【数据开发】京东两次面试面经(数据开发)： https://www.nowcoder.com/discuss/124998 

 
 【数据开发】京东内推数据开发岗面经 https://www.nowcoder.com/discuss/93956 

 
 【数据开发】美团上海现场面数据开发面经： https://www.nowcoder.com/discuss/100586 

 
 【数据开发】网易数据仓库开发面试经验： https://www.nowcoder.com/discuss/103215 

 
 【数据开发】携程上海现场面数据开发岗： https://www.nowcoder.com/discuss/100974 

 
 【数据开发】快手数据开发面经： https://www.nowcoder.com/discuss/100512 

 
 

 
 数据挖掘 

 
 【数据挖掘岗】京东数据挖掘岗一面 https://www.nowcoder.com/discuss/87973 

 
 【数据挖掘】CVTE研究院数据挖掘岗三轮面经： https://www.nowcoder.com/discuss/91678 

 
 

 
 图像处理 

 
 【图像算法】被阿里锤爆的一天 https://www.nowcoder.com/discuss/89517 

 
 【图像算法工程师】阿里图像算法工程师内推电话面试记录 https://www.nowcoder.com/discuss/88050 

 
 【图像】Ali aiLab图形图像 凉经 https://www.nowcoder.com/discuss/92698 

 
 【算法岗】新鲜vivo图像面经 https://www.nowcoder.com/discuss/91979 

 
 【算法】海康威视提前批一面（电话面）（图像方向） https://www.nowcoder.com/discuss/92896 

 
 【算法】百度阿里图像算法岗面经（已拿offer）： https://www.nowcoder.com/discuss/122670 

 
 

 
 云计算 

 
 【云计算产品经理】19秋招-腾讯-云计算产品经理-复盘&总结（初试挂）： https://www.nowcoder.com/discuss/123260 

 
 【SRE虚拟化与云计算方向】网易游戏SRE虚拟化与云计算方向面试记录： https://www.nowcoder.com/discuss/140613 

 
 【云计算/信息科技/系统开发】面经：银联、浦发、交行： https://www.nowcoder.com/discuss/101644 

 
 

 
 前端 

 
 【前端】绿盟科技实习面经： https://www.nowcoder.com/discuss/113284 

 
 【前端】百信银行校园招聘： https://www.nowcoder.com/discuss/112972 

 
 【前端】2018.9.29招银网络电话面： https://www.nowcoder.com/discuss/121326 

 
 【前端】招银网络科技面经： https://www.nowcoder.com/discuss/121287 

 
 【前端】【有赞2019秋招前端内推面经】一面顺利通过 https://www.nowcoder.com/discuss/90535 

 
 【前端】【有赞前端2019二面凉凉】一次凉凉的二面 https://www.nowcoder.com/discuss/92033 

 
 【前端】有赞前端一面 https://www.nowcoder.com/discuss/93642 

 
 【前端】有赞前端js面经一面 https://www.nowcoder.com/discuss/93681 

 
 【前端】多益前端一面 https://www.nowcoder.com/discuss/96296 

 
 【前端】百度秋招一面面经，武汉区： https://www.nowcoder.com/discuss/111446 

 
 【智能云前端】百度智能云前端面经 https://www.nowcoder.com/discuss/91112 

 
 【前端】百度前端面经 https://www.nowcoder.com/discuss/97957 

 
 【前端】百度fex面经： https://www.nowcoder.com/discuss/103817 

 
 【前端】百度前端面经： https://www.nowcoder.com/discuss/97957 

 
 【前端】码一篇京东历程： https://www.nowcoder.com/discuss/122088 

 
 【前端】京东广州场前端初试、复试面经： https://www.nowcoder.com/discuss/120128 

 
 【前端】京东前端面试恕我难以洞察您老人家的心： https://www.nowcoder.com/discuss/112872 

 
 【前端】京东前端一面还不知道结果： https://www.nowcoder.com/discuss/111883 

 
 【前端】京东北京前端1面： https://www.nowcoder.com/discuss/110831 

 
 【前端】京东前端一面面筋，已过，18号二面。： https://www.nowcoder.com/discuss/110828 

 
 【前端】认真写下阿里的面筋，祝福大家收到满意的offer（前端向）： https://www.nowcoder.com/discuss/102509 

 
 【前端】阿里前端2面面经[已回绝]写个面经攒攒人品 https://www.nowcoder.com/discuss/95295 

 
 【前端】阿里前端内推一面-电话面试，在线编程 https://www.nowcoder.com/discuss/95215 

 
 【前端】阿里前端一面凉经 https://www.nowcoder.com/discuss/92808 

 
 【前端】阿里前端一面面经 https://www.nowcoder.com/discuss/93672 

 
 【前端】阿里二面凉透经 https://www.nowcoder.com/discuss/94724 

 
 【前端】阿里前端面经 https://www.nowcoder.com/discuss/96781 

 
 【前端】阿里天猫前端一面 https://www.nowcoder.com/discuss/90347 

 
 【前端】阿里菜鸟前端一面 https://www.nowcoder.com/discuss/92272 

 
 【前端】时隔26天后的阿里菜鸟二面 https://www.nowcoder.com/discuss/94106 

 
 【前端】发下阿里三面凉经 https://www.nowcoder.com/discuss/94400 

 
 【前端】前端阿里二面（彻底凉凉血泪教训无参考价值） https://www.nowcoder.com/discuss/97247 

 
 【未知】阿里天猫前端js面经一面 https://www.nowcoder.com/discuss/93504 

 
 【前端】曾很喜欢华为现在不知道说什么： https://www.nowcoder.com/discuss/114010 

 
 【前端】顺丰前端面试： https://www.nowcoder.com/discuss/112130 

 
 【前端】顺丰前端一面凉凉攒人品 https://www.nowcoder.com/discuss/90509 

 
 【前端】顺丰前端视频一面 https://www.nowcoder.com/discuss/90447 

 
 【前端】阿里蚂蚁金服前端一面 https://www.nowcoder.com/discuss/90133 

 
 【前端】阿里一面 https://www.nowcoder.com/discuss/93483 

 
 【前端】阿里前端体验技术部二面 https://www.nowcoder.com/discuss/96496 

 
 【前端】9-14广州CVTE现场前端一面（已凉）： https://www.nowcoder.com/discuss/111510 

 
 【前端】CVTE前端一面 https://www.nowcoder.com/discuss/88493 

 
 【前端】CVTE前端电话一面 https://www.nowcoder.com/discuss/88561 

 
 【前端】CVTE前端开发一面面经 https://www.nowcoder.com/discuss/88607 

 
 【前端】CVTE前端一面面经 https://www.nowcoder.com/discuss/88621 

 
 【前端】cvte前端一面 https://www.nowcoder.com/discuss/88627 

 
 【前端】CVTE前端一面面经 https://www.nowcoder.com/discuss/88897 

 
 【前端】CVTE一面+二面 https://www.nowcoder.com/discuss/90334 

 
 【前端】CVTE HR面 https://www.nowcoder.com/discuss/92649 

 
 【前端】CVTE终面 https://www.nowcoder.com/discuss/93549 

 
 【前端】成都美团前端面试： https://www.nowcoder.com/discuss/118580 

 
 【前端】西安美团前端一面： https://www.nowcoder.com/discuss/112861 

 
 【前端】美团点评前端面经（二三面+hr面）： https://www.nowcoder.com/discuss/103755 

 
 【前端】西安美团前端一面： https://www.nowcoder.com/discuss/112861 

 
 【前端】美团一面： https://www.nowcoder.com/discuss/101449 

 
 【前端】美团前端一、二面面经： https://www.nowcoder.com/discuss/99954 

 
 【前端】美团前端二面： https://www.nowcoder.com/discuss/99736 

 
 【前端】美团前端一面： https://www.nowcoder.com/discuss/99519 

 
 【前端】美团前端一面凉面： https://www.nowcoder.com/discuss/99289 

 
 【前端】美团前端面经： https://www.nowcoder.com/discuss/97562 

 
 【前端】美团前端一面 https://www.nowcoder.com/discuss/97847 

 
 【前端】美团前端面经 https://www.nowcoder.com/discuss/97562 

 
 【前端】美团一面： https://www.nowcoder.com/discuss/101449 

 
 【前端】美团前端意向书get奉上面经： https://www.nowcoder.com/discuss/106576 

 
 【前端】腾讯前端提前批两面+正式批三面（持续更新中）： https://www.nowcoder.com/discuss/120047 

 
 【前端】成都腾讯一面： https://www.nowcoder.com/discuss/120035 

 
 【前端】腾讯凉面： https://www.nowcoder.com/discuss/118723 

 
 【前端】腾讯云前端一面凉经： https://www.nowcoder.com/discuss/101093 

 
 【前端】腾讯前端一面凉经： https://www.nowcoder.com/discuss/98475 

 
 【前端】记十分坎坷的腾讯深圳前端面试经历 https://www.nowcoder.com/discuss/96602 

 
 【前端】昨天投今天面，令人窒息的腾讯前端一面(二面待更新) https://www.nowcoder.com/discuss/88698 

 
 【前端】腾讯MIG前端一面 https://www.nowcoder.com/discuss/96724 

 
 【前端】腾讯前端一面凉经 https://www.nowcoder.com/discuss/91201 

 
 【前端】腾讯前端一面 https://www.nowcoder.com/discuss/90243 

 
 【前端】腾讯wxg前端一面面经 https://www.nowcoder.com/discuss/92679 

 
 【前端】腾讯前端一面（好凉好冷） https://www.nowcoder.com/discuss/93079 

 
 【前端】小米前端视频一面： https://www.nowcoder.com/discuss/109130 

 
 【前端】小米前端电话一面： https://www.nowcoder.com/discuss/108736 

 
 【前端】小米一面面筋： https://www.nowcoder.com/discuss/108694 

 
 【前端】thoughtworks前端技术面+ hr面 https://www.nowcoder.com/discuss/90531 

 
 【前端】金山WPS前端凉面筋 https://www.nowcoder.com/discuss/97137 

 
 【前端】拼多多前端二面： https://www.nowcoder.com/discuss/98470 

 
 【web前端研发岗】拼多多2019提前批web前端研发岗笔试 https://www.nowcoder.com/discuss/90910 

 
 【Web前端】拼多多Web前端面经——一面+二面（等结果中~）： https://www.nowcoder.com/discuss/143035 

 
 【前端】菜是原罪，可是今天真的是被气到了： https://www.nowcoder.com/discuss/115265 

 
 【前端】9.14科大讯飞前端工程师岗位面经： https://www.nowcoder.com/discuss/109356 

 
 【前端】网易前端二面： https://www.nowcoder.com/discuss/103229 

 
 【前端】网易考拉前端开奖啦~分享一波面筋： https://www.nowcoder.com/discuss/102838 

 
 【前端】记网易杭研（教育文漫）前端面试 https://www.nowcoder.com/discuss/96587 

 
 【前端】网易前端面经 https://www.nowcoder.com/discuss/97233 

 
 【前端】网易前端校招一面凉经 https://www.nowcoder.com/discuss/97212 

 
 【前端】广州网易邮件事业部前端一面二面凉面（面经） https://www.nowcoder.com/discuss/97459 

 
 【前端】网易前端一面挂经 https://www.nowcoder.com/discuss/97442 

 
 【前端】网易前端二面： https://www.nowcoder.com/discuss/103229 

 
 【前端】网易考拉前端开奖啦~分享一波面筋： https://www.nowcoder.com/discuss/102838 

 
 【前端】网易有道前端凉经好冷： https://www.nowcoder.com/discuss/100555 

 
 【前端】网易考拉前端面经： https://www.nowcoder.com/discuss/99069 

 
 【头条】前端视频三面+详解： https://www.nowcoder.com/discuss/128106 

 
 【前端】头条凉经： https://www.nowcoder.com/discuss/119796 

 
 【前端】字节跳动笔试面经： https://www.nowcoder.com/discuss/109068 

 
 【前端】头条一面凉经 https://www.nowcoder.com/discuss/92523 

 
 【前端】头条前端面经： https://www.nowcoder.com/discuss/141443 

 
 【前端】猿辅导前端一面： https://www.nowcoder.com/discuss/97744 

 
 【前端】猿辅导前端面筋 https://www.nowcoder.com/discuss/93354 

 
 【前端】猿辅导前端一面 https://www.nowcoder.com/discuss/97744 

 
 【前端】【2019秋招杭州帷幄科技前端面经】一面 https://www.nowcoder.com/discuss/95983 

 
 【前端】老虎证券前端： https://www.nowcoder.com/discuss/113599 

 
 【前端】【老虎证券前端一面】等二面通知： https://www.nowcoder.com/discuss/99625 

 
 【前端】老虎证券前端一面： https://www.nowcoder.com/discuss/99056 

 
 【前端】携程前端一面面筋 https://www.nowcoder.com/discuss/97545 

 
 【前端】远景能源一面： https://www.nowcoder.com/discuss/101479 

 
 【前端】搜狗校招专场三面： https://www.nowcoder.com/discuss/114070 

 
 【前端】知乎提前批前端面经： https://www.nowcoder.com/discuss/103707 

 
 【前端】快手前端视频一、二面： https://www.nowcoder.com/discuss/101914 

 
 【前端】【快手一到四面前端开发面经】口头offer： https://www.nowcoder.com/discuss/99160 

 
 【前端】快手前端视频一、二面： https://www.nowcoder.com/discuss/101914 

 
 【前端】猫眼前端面试，一面～三面，不知道，能通过不： https://www.nowcoder.com/discuss/101321 

 
 【前端】猫眼前端面筋…回馈牛客攒点人品…怕是凉了： https://www.nowcoder.com/discuss/106647 

 
 【前端】猫眼前端北京备胎面： https://www.nowcoder.com/discuss/139117 

 
 【前端】用友前端一面： https://www.nowcoder.com/discuss/108776 

 
 【前端】贝壳开到奖了，发一波面筋吧： https://www.nowcoder.com/discuss/122044 

 
 【前端】贝壳前端一面二面hr面凉面筋： https://www.nowcoder.com/discuss/99003 

 
 【前端】很幸运，结束秋招。面筋奉上。： https://www.nowcoder.com/discuss/106577 

 
 【前端】纷享销客前端一二面： https://www.nowcoder.com/discuss/103876 

 
 【前端】追一科技前端凉经： https://www.nowcoder.com/discuss/102875 

 
 【前端】富途前端线下面试： https://www.nowcoder.com/discuss/110345 

 
 【前端】虎牙前端一面： https://www.nowcoder.com/discuss/110250 

 
 【前端】虎牙前端一面： https://www.nowcoder.com/discuss/110250 

 
 【前端】shopee技术终面+HR面： https://www.nowcoder.com/discuss/125422 

 
 【前端】shopee二面： https://www.nowcoder.com/discuss/119657 

 
 【前端】码一篇千千音乐面经： https://www.nowcoder.com/discuss/126732 

 
 【前端岗】涂鸦智能电话面试,前端岗： https://www.nowcoder.com/discuss/143275 

 
 【前端】分享一波前端面筋，共勉，加油吧： https://www.nowcoder.com/discuss/128497 

 
 【前端】前端面经：途牛，米哈游： https://www.nowcoder.com/discuss/127436 

 
 【前端】从0offer到一天谈完薪资，几乎结束秋招，前端面经回馈牛客： https://www.nowcoder.com/discuss/127134 

 
 【前端】前端秋招面经汇总： https://www.nowcoder.com/discuss/126617 

 
 【前端】秋招结束，9 offer，面经分享一波，加油骚年们！： https://www.nowcoder.com/discuss/125303 

 
 【前端面经】硕渣百度阿里腾讯美团京东爱奇艺58面经~已签华为： https://www.nowcoder.com/discuss/122178 

 
 【前端】百度阿里网易大疆等大小厂前端校招面筋： https://www.nowcoder.com/discuss/123161 

 
 【前端】2019校招前端面试总结： https://www.nowcoder.com/discuss/125842 

 
 【前端】前端不完全面经： https://www.nowcoder.com/discuss/122366 

 
 【前端】码一篇知乎面经： https://www.nowcoder.com/discuss/122076 

 
 【前端】码一篇知乎面经： https://www.nowcoder.com/discuss/122076 

 
 【前端】一波前端面经，回馈牛客~： https://www.nowcoder.com/discuss/119115 

 
 【前端】几个公司的前端面经： https://www.nowcoder.com/discuss/117653 

 
 【回馈牛客】腾讯+网易前端面经： https://www.nowcoder.com/discuss/117490 

 
 【前端】链家&贝壳找房凉经： https://www.nowcoder.com/discuss/114795 

 
 【前端】吉比特&雷霆游戏凉经： https://www.nowcoder.com/discuss/114837 

 
 【前端】不带劲的前端烤面筋： https://www.nowcoder.com/discuss/114699 

 
 【前端】分享下暑期实习到现在的秋招经历，顺便求offer比较，谢谢~： https://www.nowcoder.com/discuss/112117 

 
 【前端】腾讯，百度，京东，美团，VIVO，VIPKID面经和一些感想： https://www.nowcoder.com/discuss/109055 

 
 【前端】快手/头条/BIGO前端面经： https://www.nowcoder.com/discuss/111688 

 
 【前端】百度&多益一面： https://www.nowcoder.com/discuss/110475 

 
 【前端工程师】9月第一天 总结了一下八月份的提前批面试： https://www.nowcoder.com/discuss/101938 

 
 【前端】前端校招提前批，8月收尾： https://www.nowcoder.com/discuss/100430 

 
 【前端】大厂面试经验小汇总（2018秋招）： https://www.nowcoder.com/discuss/100224 

 
 【前端】拿到了几个自己比较满意的offer，特来牛客还愿。： https://www.nowcoder.com/discuss/98417 

 
 【前端】（打怪升级中）炮灰的前端面经（美团、网易有道、小米）： https://www.nowcoder.com/discuss/137094 

 
 【前端岗】秋招结束，感恩牛客： https://www.nowcoder.com/discuss/140716 

 
 【前端】秋招面经合集—前端大作战！： https://www.nowcoder.com/discuss/142989 

 
 【前端】麻烦给前端菜鸡一条活路[狗头]： https://www.nowcoder.com/discuss/142305 

 
 【前端】秋招总结，来自山区的双非本科少年（超长待机！）： https://www.nowcoder.com/discuss/141877 

 
 【未知】前端渣本的打怪历程： https://www.nowcoder.com/discuss/122813 

 
 【未知】一篇还算正规的前端面经： https://www.nowcoder.com/discuss/122092 

 
 【前端】从春招到秋招的个人经历，前端岗： https://www.nowcoder.com/discuss/122960 

 
 【前端】前端基础面试题总结： https://www.nowcoder.com/discuss/136331 

 
 

 
 Android 

 
 【Android】百词斩Android一二三面面经： https://www.nowcoder.com/discuss/129764 

 
 【Android】Android-深信服： https://www.nowcoder.com/discuss/116752 

 
 【Android】百度-Android开发工程师面经： https://www.nowcoder.com/discuss/135682 

 
 【Android】Android-深圳百度： https://www.nowcoder.com/discuss/115186 

 
 【Android】百度深圳Android一二面面经： https://www.nowcoder.com/discuss/114761 

 
 【Android应用工程师】OPPO校招提前批Android应用工程师面经 https://www.nowcoder.com/discuss/86113 

 
 【android】京东Android三分钟测验挂经： https://www.nowcoder.com/discuss/110645 

 
 【Android】2018.8.1大疆Android研发校招二面 https://www.nowcoder.com/discuss/89600 

 
 【Android】2018.7.28大疆Android校招一面面经 https://www.nowcoder.com/discuss/88815 

 
 【后台】菜鸟网络-一面（Android转后台） https://www.nowcoder.com/discuss/95957 

 
 【Android】10月11日：华为面经分享，就一点点迷吧： https://www.nowcoder.com/discuss/126426 

 
 【Android】顺丰科技秋招： https://www.nowcoder.com/discuss/118838 

 
 【Android】58集团-Android面经： https://www.nowcoder.com/discuss/124946 

 
 【android】CVTE-Android校招面经： https://www.nowcoder.com/discuss/110388 

 
 【Android】2019腾讯校招广州Android面试凉经： https://www.nowcoder.com/discuss/119901 

 
 【Android】腾讯 一二面 安卓开发 攒人品： https://www.nowcoder.com/discuss/98822 

 
 【Android】小米Android面经，了解一下： https://www.nowcoder.com/discuss/130795 

 
 【Android】断断续续的1小时小米一面： https://www.nowcoder.com/discuss/103057 

 
 【Android】金山WPS Android提前批面经： https://www.nowcoder.com/discuss/100786 

 
 【Android】金山WPS安卓一面面经： https://www.nowcoder.com/discuss/99918 

 
 【Android】金山安卓一面，拿到口头二面： https://www.nowcoder.com/discuss/99799 

 
 【Android开发工程师】金山WPS，Android开发工程师，一面,攒人品 https://www.nowcoder.com/discuss/92648 

 
 【安卓】网易北京传媒部Android面试8.31： https://www.nowcoder.com/discuss/101668 

 
 【android】Android面经-网易邮件事业部： https://www.nowcoder.com/discuss/111480 

 
 【Android】回馈牛客：网易互娱-Android面经： https://www.nowcoder.com/discuss/102515 

 
 【Android】网易北京传媒部Android面试8.31： https://www.nowcoder.com/discuss/101668 

 
 【Android】网易云音乐 杭州Android面经： https://www.nowcoder.com/discuss/99771 

 
 【Android】字节跳动Android工程师秋招面筋： https://www.nowcoder.com/discuss/127009 

 
 【Android】android头条三面面经,攒人品,求offer： https://www.nowcoder.com/discuss/128017 

 
 【Android】字节跳动一二面： https://www.nowcoder.com/discuss/136687 

 
 【Android】头条视频三面面经-Android岗： https://www.nowcoder.com/discuss/140609 

 
 【Android】头条现场3+1Android面试： https://www.nowcoder.com/discuss/138407 

 
 【Android】字节跳动/今日头条2019秋招Android开发面经： https://www.nowcoder.com/discuss/137124 

 
 【Android】头条-Android-offer： https://www.nowcoder.com/discuss/143381 

 
 【Android】再见二次元，不能为爱发电了。B站Android一面凉经。： https://www.nowcoder.com/discuss/121491 

 
 【Android】欢聚/广州-Android一面筋： https://www.nowcoder.com/discuss/113434 

 
 【Android】猫眼-Android面经： https://www.nowcoder.com/discuss/124943 

 
 【Android】贝壳安卓面筋，攒人品求offer： https://www.nowcoder.com/discuss/98858 

 
 【Android】Android-蘑菇街面经： https://www.nowcoder.com/discuss/115195 

 
 【Android】美丽联合校招Android面经： https://www.nowcoder.com/discuss/138952 

 
 【Android】富途移动端面经： https://www.nowcoder.com/discuss/98537 

 
 【Android】触宝广州Android面经： https://www.nowcoder.com/discuss/140836 

 
 【Android】Android面经：京东、美团、猫眼： https://www.nowcoder.com/discuss/128516 

 
 【Android】秋招结束，一点个人感想+头条面经回馈： https://www.nowcoder.com/discuss/125167 

 
 【Android】安卓求职者的秋招总结，感谢牛客网，感谢牛友们： https://www.nowcoder.com/discuss/122421 

 
 【Android】秋招Android面经（武汉）： https://www.nowcoder.com/discuss/120282 

 
 【Android】阿里菜鸟-客户端Android开发面经： https://www.nowcoder.com/discuss/120295 

 
 【Android客户端】阿里Android客户端一面经历 https://www.nowcoder.com/discuss/88869 

 
 【Android】回馈牛客，一个月的秋招之旅： https://www.nowcoder.com/discuss/100796 

 
 【Android】双非Android秋招总结，压轴头条offer： https://www.nowcoder.com/discuss/140596 

 
 【Android】懒渣秋招之路- android -杂谈： https://www.nowcoder.com/discuss/136116 

 
 【安卓】大疆非正经安卓开发一面 https://www.nowcoder.com/discuss/88647 

 
 【安卓工程师】顺丰hr面 https://www.nowcoder.com/discuss/90743 

 
 【安卓】顺丰安卓技术一面 https://www.nowcoder.com/discuss/90183 

 
 【android】2019秋招——CVTE安卓一面面经： https://www.nowcoder.com/discuss/110000 

 
 【安卓】cvte安卓一面失败 https://www.nowcoder.com/discuss/88486 

 
 【安卓】CVTE安卓二面面经 https://www.nowcoder.com/discuss/88500 

 
 【安卓】cvte安卓二面 https://www.nowcoder.com/discuss/88503 

 
 【安卓】cvte安卓岗一面+二面+hr面 https://www.nowcoder.com/discuss/90954 

 
 【android】美团安卓北京二面： https://www.nowcoder.com/discuss/108689 

 
 【安卓】鹅厂安卓一面面经 https://www.nowcoder.com/discuss/90268 

 
 【安卓】腾讯移动端面经 https://www.nowcoder.com/discuss/91873 

 
 【安卓】金山wps一面凉经 https://www.nowcoder.com/discuss/93348 

 
 【安卓】360一二面 金山wps二面 安卓 攒人品 https://www.nowcoder.com/discuss/96364 

 
 【安卓】网易(广州)安卓开发凉经 https://www.nowcoder.com/discuss/98306 

 
 【安卓】聊聊网易校招内推面试 https://www.nowcoder.com/discuss/97296 

 
 【安卓】360提前批面经 https://www.nowcoder.com/discuss/97142 

 
 

 
 IOS 

 
 【IOS】今日头条面试秀出新智商： https://www.nowcoder.com/discuss/128211 

 
 【IOS】头条IOS三面，有点小神奇： https://www.nowcoder.com/discuss/128110 

 
 【IOS】2019秋招面经大汇总 ： https://www.nowcoder.com/discuss/122402 

 
 测试 

 
 【测开】招银测开面经： https://www.nowcoder.com/discuss/130888 

 
 【测开】招银网络科技烫手面经： https://www.nowcoder.com/discuss/120264 

 
 【测开】【实习-百度测开】： https://www.nowcoder.com/discuss/137970 

 
 【测开】发一波百度测开面经，攒一波人品吧~： https://www.nowcoder.com/discuss/128249 

 
 【测开】百度提前批测开面经： https://www.nowcoder.com/discuss/125206 

 
 【测开】百度测开一面-深圳： https://www.nowcoder.com/discuss/114202 

 
 【测开】百度测开面经（二面凉凉）： https://www.nowcoder.com/discuss/111815 

 
 【测开】百度测开面筋(更新一下二面)： https://www.nowcoder.com/discuss/110218 

 
 【测开】百度测开面经： https://www.nowcoder.com/discuss/109630 

 
 【测开】阿里测开面经~~： https://www.nowcoder.com/discuss/111661 

 
 【测开】阿里测开岗（有且只有一面） https://www.nowcoder.com/discuss/96264 

 
 【测开】阿里测开一面面经 https://www.nowcoder.com/discuss/97445 

 
 【测开】美团测开面经： https://www.nowcoder.com/discuss/117556 

 
 【测开】美团测开四面面筋： https://www.nowcoder.com/discuss/114631 

 
 【Java】刚出炉的美团Java面经： https://www.nowcoder.com/discuss/103038 【测开】美团测开面经： https://www.nowcoder.com/discuss/117556 

 
 【测开】美团测开四面面筋： https://www.nowcoder.com/discuss/114631 

 
 【测开】小米测开一二面面经： https://www.nowcoder.com/discuss/130468 

 
 【测开】10月15小米新鲜测开面经 一面凉： https://www.nowcoder.com/discuss/128944 

 
 【测开】中国电信IT研发中心 测开两面面筋： https://www.nowcoder.com/discuss/109998 

 
 【测开】实习-滴滴测开 一二面： https://www.nowcoder.com/discuss/141367 

 
 【测开】网易有道测开一面凉经（北京）： https://www.nowcoder.com/discuss/125264 

 
 【测开】网易测开面经攒人品，等的快秃头了！更新：不秃头了，开奖了： https://www.nowcoder.com/discuss/121300 

 
 【测开】网易测开攒人品： https://www.nowcoder.com/discuss/120569 

 
 【测开】网易互娱测开面经： https://www.nowcoder.com/discuss/114659 

 
 【测开】网易互娱测开一面凉面 https://www.nowcoder.com/discuss/93995 

 
 【测开】网易互娱测开一面，凉凉 https://www.nowcoder.com/discuss/93941 

 
 【测开】网易互娱测开一面凉经 https://www.nowcoder.com/discuss/92672 

 
 【测开】>网易互娱 测开三面 https://www.nowcoder.com/discuss/97251 

 
 【测开】网易传媒（北京）面经～： https://www.nowcoder.com/discuss/103944 

 
 【测开】今天头条分享一波凉凉的测开面经： https://www.nowcoder.com/discuss/119297 

 
 【测开】实习-抖音测开 三面凉： https://www.nowcoder.com/discuss/141370 

 
 【测开】头条测开： https://www.nowcoder.com/discuss/139339 

 
 【测开岗】头条实习测开岗三面面筋： https://www.nowcoder.com/discuss/143387 

 
 【测开】依图科技测开面经 https://www.nowcoder.com/discuss/96323 

 
 【测开】360北京现场面试测开一面挂面经 https://www.nowcoder.com/discuss/97707 

 
 【测开】搜狗测开一面面经(顺便求二面面经)： https://www.nowcoder.com/discuss/122513 

 
 【测开】贝壳测开面经： https://www.nowcoder.com/discuss/109032 

 
 【测开】去哪儿网测开面经： https://www.nowcoder.com/discuss/113387 

 
 【测开】去哪儿网测开面经： https://www.nowcoder.com/discuss/113387 

 
 【测开】融360测开面经： https://www.nowcoder.com/discuss/136552 

 
 【测开】总结一下自己的面试经验，主要是测开： https://www.nowcoder.com/discuss/126407 

 
 【测开】秋招面经分享（测开和开发都有）： https://www.nowcoder.com/discuss/119016 

 
 【测开】英特尔，京东，百度，阿里面经： https://www.nowcoder.com/discuss/112175 

 
 【测开，c++】秋招到现在的面经（测开，c++）： https://www.nowcoder.com/discuss/109051 

 
 【测开】测开秋招求职面经： https://www.nowcoder.com/discuss/138408 

 
 【测开】兜兜转转还是要去北京了，附上测开面经~： https://www.nowcoder.com/discuss/135632 

 
 【软件测试】深信服一面+二面+HR面（软件测试）： https://www.nowcoder.com/discuss/119990 

 
 【测试】深信服测试面经--武汉地区（没见到HR,应该是凉了）： https://www.nowcoder.com/discuss/117567 

 
 【测试】深信服-测试面经： https://www.nowcoder.com/discuss/117337 

 
 【测试开发】百度测试开发工程师二面凉经： https://www.nowcoder.com/discuss/126171 

 
 【测试开发】百度测试开发面经： https://www.nowcoder.com/discuss/113802 

 
 【测开】百度测试开发一面（凉凉）： https://www.nowcoder.com/discuss/110721 

 
 【开发测试岗】百度开发测试岗送人头一面凉经： https://www.nowcoder.com/discuss/109505 

 
 【测试开发】京东测试开发二面： https://www.nowcoder.com/discuss/118249 

 
 【测试开发】京东测试开发一面： https://www.nowcoder.com/discuss/117320 

 
 【测开】京东测试开发一面 https://www.nowcoder.com/discuss/92253 

 
 【测开】京东提前批测试开发面试 https://www.nowcoder.com/discuss/92806 

 
 【测试岗】大疆一面：测试岗 https://www.nowcoder.com/discuss/89085 

 
 【测试岗】大疆测试岗：二面 https://www.nowcoder.com/discuss/90667 

 
 【测试工程师】美的测试工程师一面： https://www.nowcoder.com/discuss/110554 

 
 【测试开发】腾讯阿里3+1面经，岗位测试开发： https://www.nowcoder.com/discuss/101602 

 
 【测试开发】阿里一二面面经，测开岗 https://www.nowcoder.com/discuss/87692 

 
 【测试开发工程师】秋招第一战：测试开发工程师阿里一面 https://www.nowcoder.com/discuss/88060 

 
 【测试开发】阿里测开凉经 https://www.nowcoder.com/discuss/90707 

 
 【测试开发】顺丰测试岗提前批一面 https://www.nowcoder.com/discuss/90692 

 
 【测试开发】阿里测试开发5面面经 攒人品 https://www.nowcoder.com/discuss/91278 

 
 【测试】阿里测试二面凉凉面经 https://www.nowcoder.com/discuss/89691 

 
 【测试】华为测试岗的面经分享： https://www.nowcoder.com/discuss/113432 

 
 【测试】秋招第一场面试华为测试南研所 https://www.nowcoder.com/discuss/96279 

 
 【测试岗】顺丰测试岗面经： https://www.nowcoder.com/discuss/118823 

 
 【测试开发】顺丰科技测试开发HR面 https://www.nowcoder.com/discuss/90946 

 
 【测试岗】顺丰测试岗提前批一面 https://www.nowcoder.com/discuss/90660 

 
 【测试岗】顺丰科技测试岗提前批面攒人品 https://www.nowcoder.com/discuss/93682 

 
 【测试工程师】顺丰提前批测试一面技术二面HR https://www.nowcoder.com/discuss/90386 

 
 【测试岗】华为优招测试面经 https://www.nowcoder.com/discuss/94741 

 
 【测开】9.14 CVTE测试开发凉面T^T： https://www.nowcoder.com/discuss/111580 

 
 【测开】美团-测试开发-一面经验： https://www.nowcoder.com/discuss/101142 

 
 【测开】2018.8.29美团点评测试开发面经（坐标上海）： https://www.nowcoder.com/discuss/100650 

 
 【测开】腾讯一面面经系统测试岗： https://www.nowcoder.com/discuss/97858 

 
 【测试】腾讯一面面经系统测试岗 https://www.nowcoder.com/discuss/97858 

 
 【测试开发】腾讯阿里3+1面经，岗位测试开发： https://www.nowcoder.com/discuss/101602 

 
 【测试】思特沃克测试面经： https://www.nowcoder.com/discuss/113807 

 
 【测试工程师】vivo。26号测试工程师面试： https://www.nowcoder.com/discuss/118721 

 
 【软件测试】vivo软件测试岗面经，努力过，等结果，攒人品： https://www.nowcoder.com/discuss/113598 

 
 【软件测试】金山-软件测试工程师-一面 https://www.nowcoder.com/discuss/96750 

 
 【测试开发】vipkid测试开发面经(吐槽)： https://www.nowcoder.com/discuss/128791 

 
 【游戏测试开发】网易游戏测试开发面经： https://www.nowcoder.com/discuss/121343 

 
 【测试】网易测试面经： https://www.nowcoder.com/discuss/113795 

 
 【游戏测试】网易互娱游戏测试面经求offer！ https://www.nowcoder.com/discuss/98123 

 
 【游戏测试】网易互娱游戏测试工程师一二三面 https://www.nowcoder.com/discuss/98045 

 
 【测开】网易游戏，测试开发面经 https://www.nowcoder.com/discuss/93917 

 
 【测开】网易游戏测试开发一面面筋 https://www.nowcoder.com/discuss/93639 

 
 【测试】网易游戏测试面试分享 https://www.nowcoder.com/discuss/94213 

 
 【测开】网易游戏测试开发二面凉经 https://www.nowcoder.com/discuss/96401 

 
 【测开】网易互娱测试开发工程师二面 https://www.nowcoder.com/discuss/96333 

 
 【测试】网易游戏测试二面凉凉帖 https://www.nowcoder.com/discuss/97392 

 
 【未知】网易互娱测试岗，一面，面凉的经 https://www.nowcoder.com/discuss/94008 

 
 【测试岗】透心凉的网易面筋测试： https://www.nowcoder.com/discuss/111908 

 
 【Java】广州网易有道Java开发工程师一二三面面经：【测开】网易考拉 测试 三面面筋： https://www.nowcoder.com/discuss/100178 

 
 【测试工程师】网易游戏测试工程师面经： https://www.nowcoder.com/discuss/100644 

 
 【游戏测试】网易互娱游戏测试三轮面经： https://www.nowcoder.com/discuss/102147 

 
 【游戏测试】网易游戏互娱游戏测试面经： https://www.nowcoder.com/discuss/100836 

 
 【游戏测试】网易互娱游戏测试面经求offer！： https://www.nowcoder.com/discuss/98123 

 
 【游戏测试】网易互娱游戏测试工程师一二三面： https://www.nowcoder.com/discuss/98045 

 
 【测试开发】网易游戏测试开发三轮面经（10.26面完）： https://www.nowcoder.com/discuss/137600 

 
 【测试岗】商汤科技，测试岗二面凉： https://www.nowcoder.com/discuss/116028 

 
 【测试开发岗】今日头条测试开发岗面经（一二面，GG）： https://www.nowcoder.com/discuss/139374 

 
 【测试开发】今日头条/字节跳动补招测试开发凉径： https://www.nowcoder.com/discuss/143070 

 
 【测试开发】字节跳动/今日头条 测试开发三面： https://www.nowcoder.com/discuss/142739 

 
 【测试开发】依图测试开发岗面经： https://www.nowcoder.com/discuss/122754 

 
 【测试开发】360测开一面凉经： https://www.nowcoder.com/discuss/104008 

 
 【测开】360测试岗位面筋： https://www.nowcoder.com/discuss/103913 

 
 【测开】360视频面试 测试开发 一面凉凉 https://www.nowcoder.com/discuss/97203 

 
 【测试】360很失败的面经 https://www.nowcoder.com/discuss/97157 

 
 【测开】搜狗测试开发岗凉面经： https://www.nowcoder.com/discuss/110809 

 
 【测开】知乎测试开发面经～～： https://www.nowcoder.com/discuss/102047 

 
 【测开】快手秋招面经,测试工程师： https://www.nowcoder.com/discuss/101945 

 
 【测试工程师】快手秋招面经,测试工程师： https://www.nowcoder.com/discuss/101945 

 
 【测开】猫眼测试开发一面凉经(内推)： https://www.nowcoder.com/discuss/111702 

 
 【测试】猫眼电话复面面经【测试岗】： https://www.nowcoder.com/discuss/115486 

 
 【测开】贝壳+测试开发面经： https://www.nowcoder.com/discuss/108573 

 
 【测试开发】贝壳测试开发面经： https://www.nowcoder.com/discuss/113805 

 
 【测试开发】贝壳找房测开面筋： https://www.nowcoder.com/discuss/113364 

 
 【测试开发】去哪儿网测试开发一面面经： https://www.nowcoder.com/discuss/126848 

 
 【测试岗】恒生电子群面奇葩经历： https://www.nowcoder.com/discuss/122576 

 
 【测试工程师】创梦天地测试工程师一面面经： https://www.nowcoder.com/discuss/136917 

 
 【测开/测试】回馈牛友，发一波测开/测试面经啦： https://www.nowcoder.com/discuss/130841 

 
 【测开】测试/测开面经： https://www.nowcoder.com/discuss/124011 

 
 【测试开发】结束秋招，回馈牛客，测试开发岗面经： https://www.nowcoder.com/discuss/123153 

 
 【测试】真菜-不是假的菜-废话很多-测试-求职惨路（内附学习资料）： https://www.nowcoder.com/discuss/122667 

 
 【测开】腾讯阿里3+1面经，岗位测试开发： https://www.nowcoder.com/discuss/101602 

 
 【测试/测开】菜鸡的测试/测开秋招面经： https://www.nowcoder.com/discuss/138294 

 
 

 
 大数据 

 
 【大数据平台研发岗】深信服提前批面经（大数据平台研发岗） https://www.nowcoder.com/discuss/86060 

 
 【大数据】感谢牛客网！发一波面经！阿里、网易游戏、京东等offer。： https://www.nowcoder.com/discuss/101712 

 
 【算法】华为大数据面经： https://www.nowcoder.com/discuss/120732 

 
 【大数据研发】顺丰科技面经-大数据研发： https://www.nowcoder.com/discuss/120499 

 
 【大数据挖掘与分析】顺丰科技一面面经（内推--大数据挖掘与分析岗） https://www.nowcoder.com/discuss/88818 

 
 【信息科技岗(大数据创新岗)】 【浦发银行】信息科技岗(大数据创新岗)8.6日上海总行面经 https://www.nowcoder.com/discuss/91147 

 
 【大数据】上海浦发面经(秋招面经持续更新，攒人品) https://www.nowcoder.com/discuss/90871 

 
 【大数据创新岗】浦发银行大数据创新岗上海打卡 https://www.nowcoder.com/discuss/91675 

 
 【大数据】浦发银行总行（上海）大数据岗8月6号面经 https://www.nowcoder.com/discuss/91911 

 
 【大数据】菜鸟的面试：科大讯飞和作业帮 https://www.nowcoder.com/discuss/90245 

 
 【大数据】海康威视-大数据岗-一面面经总结18年8月8日 https://www.nowcoder.com/discuss/92149 

 
 【大数据】网易大数据面经--有点凉： https://www.nowcoder.com/discuss/118336 

 
 【大数据】网易大数据面经： https://www.nowcoder.com/discuss/103119 

 
 【Java】网易杭研所(大数据、云计算)Java研发面经 https://www.nowcoder.com/discuss/97078 

 
 【大数据】感谢牛客网！发一波面经！阿里、网易游戏、京东等offer。： https://www.nowcoder.com/discuss/101712 

 
 【数据开发】网易大数据面经： https://www.nowcoder.com/discuss/103119 

 
 【大数据】网易杭研大数据玄面分享： https://www.nowcoder.com/discuss/100227 

 
 【大数据】网易云音乐大数据：一点引导都没有的二面面试官： https://www.nowcoder.com/discuss/99553 

 
 【数据开发】网易（北京）-大数据开发工程师二面面经： https://www.nowcoder.com/discuss/99861 

 
 【大数据工程师】头条一面面经： https://www.nowcoder.com/discuss/127831 

 
 【大数据开发】360企业安全大数据开发面经： https://www.nowcoder.com/discuss/111970 

 
 【大数据开发】第四范式大数据开发： https://www.nowcoder.com/discuss/110224 

 
 【宜信大数据中心】

 
 【数据挖掘/大数据开发】说好的面经来啦！！ 数据挖掘/大数据开发： https://www.nowcoder.com/discuss/127104 

 
 【大数据开发】十余家公司大数据开发面经： https://www.nowcoder.com/discuss/109518 

 
 【大数据开发】美团、网易、贝壳、华为、小米、携程、快手大数据开发面经： https://www.nowcoder.com/discuss/106368 

 
 【大数据岗】新鲜出炉的浦发大数据岗面筋： https://www.nowcoder.com/discuss/140690 

 
 【大数据】分享一个大数据的面经： https://www.nowcoder.com/discuss/142963 

 
 【大数据开发】大数据开发（研发）面经： https://www.nowcoder.com/discuss/120918 

 
 【大数据】大数据面经好少啊，我来写点： https://www.nowcoder.com/discuss/119208 

 
 

 
 服务端 

 
 【服务端】百度服务端一面凉凉 https://www.nowcoder.com/discuss/92333 

 
 【服务端】小米服务端电话二面： https://www.nowcoder.com/discuss/109436 

 
 【未知】新鲜的猿辅导服务端研发视频面面经 https://www.nowcoder.com/discuss/93073 

 
 【C++】360面经 个人安全-服务端开发(C++)： https://www.nowcoder.com/discuss/111818 

 
 【服务端开发】奇虎360服务端开发岗面筋，自行了解一下： https://www.nowcoder.com/discuss/102556 

 
 【c++】【服务端开发c++】11家面经合集（内含知识点福利）： https://www.nowcoder.com/discuss/129739 

 
 

 
 后台开发 

 
 【云计算后台开发】深信服提前批电话二面，很迷。。。 https://www.nowcoder.com/discuss/91307 

 
 【后台】百度提前批后台开发123面面经 https://www.nowcoder.com/discuss/96749 

 
 【Java】春招实习时，百度凤巢Java后台开发岗面经（跪经）： https://www.nowcoder.com/discuss/99265 

 
 【后台开发】大疆后台开发（深圳）一面16分钟面经 https://www.nowcoder.com/discuss/87387 

 
 【Java后台开发】Java后台开发，小红书，现场： https://www.nowcoder.com/discuss/137360 

 
 【后台】58同城后台开发工程师三轮面试(2018年9月21)： https://www.nowcoder.com/discuss/115216 

 
 【后台】58转转后台开发工程师三轮面试(2018年9月20)： https://www.nowcoder.com/discuss/114529 

 
 【后台开发岗】CVTE广州站-Web后台开发岗面试： https://www.nowcoder.com/discuss/111448 

 
 【Web后台开发】CVTE Web后台开发一面 https://www.nowcoder.com/discuss/88642 

 
 【web后台开发】cvte一面+二面+终面 面经 https://www.nowcoder.com/discuss/90937 

 
 【后台开发】美团大零售事业群-闪购 一面（已通过）： https://www.nowcoder.com/discuss/103915 

 
 【后台】腾讯后台开发面筋： https://www.nowcoder.com/discuss/129660 

 
 【后台开发】腾讯后台开发面经： https://www.nowcoder.com/discuss/119693 

 
 【后台开发】腾讯后台开发面经： https://www.nowcoder.com/discuss/119355 

 
 【后台开发】热气腾腾的腾讯后台开发面经（总共五面）： https://www.nowcoder.com/discuss/100383 

 
 【后台开发】帮朋友发的热乎乎的腾讯SNG面筋： https://www.nowcoder.com/discuss/98473 

 
 【后台开发】腾讯QQ音乐一面和二面 https://www.nowcoder.com/discuss/90723 

 
 【后台开发】腾讯后台开发二面面经 https://www.nowcoder.com/discuss/91110 

 
 【后台】腾讯面试，后台开发 https://www.nowcoder.com/discuss/96774 

 
 【后台开发】滴滴后台开发面经： https://www.nowcoder.com/discuss/142526 

 
 【Java】根据牛客上网易面试贴整理的，Java后台开发面经： https://www.nowcoder.com/discuss/106018 

 
 【后台开发】头条面经后台开发： https://www.nowcoder.com/discuss/128011 

 
 【后台开发】头条后台开发面经： https://www.nowcoder.com/discuss/105917 

 
 【后台开发】去哪儿网西安后台开发9 .18： https://www.nowcoder.com/discuss/117390 

 
 【后台开发】去哪儿网西安后台开发9 .18： https://www.nowcoder.com/discuss/117390 

 
 【后台】迅雷后台开发面经： https://www.nowcoder.com/discuss/106779 

 
 【后台开发】BAT后台开发新鲜面经，回馈牛客网： https://www.nowcoder.com/discuss/108280 

 
 【后台开发】美团、腾讯秋招面试（一面）： https://www.nowcoder.com/discuss/100489 

 
 【后台研发】多益视频一面-后台研发 https://www.nowcoder.com/discuss/96327 

 
 【后台】头条后台研发面经（共三面） https://www.nowcoder.com/discuss/94233 

 
 【后台研发】搜狗后台研发一面二面面经： https://www.nowcoder.com/discuss/126149 

 
 【后台研发】旷视后台研发三面： https://www.nowcoder.com/discuss/101942 

 
 【后台研发】2018这一年 ： https://www.nowcoder.com/discuss/137593 

 
 【软件开发】腾讯软件开发-移动客户端方向电话面试 https://www.nowcoder.com/discuss/91773 

 
 【基础平台研发岗】百度3面面经，基础平台研发岗： https://www.nowcoder.com/discuss/110963 

 
 【基础平台研发】百度提前批面试一面，基础平台研发（感觉凉凉） https://www.nowcoder.com/discuss/85593 

 
 

 
 PHP 

 
 【PHP工程师】百度深圳一面凉经： https://www.nowcoder.com/discuss/113405 

 
 【PHP】美团PHP一面： https://www.nowcoder.com/discuss/101265 

 
 【php】贝壳面经（PHP及相关后端技术栈）： https://www.nowcoder.com/discuss/106653 

 
 【php】贝壳PHP三面挂经： https://www.nowcoder.com/discuss/114877 

 
 【PHP】10.26阅文（武汉场）PHP面试： https://www.nowcoder.com/discuss/136339 

 
 

 
 python 

 
 【python后端】字节跳动python后端一，二轮，三轮online： https://www.nowcoder.com/discuss/139734 

 
 【后端】360 python后端 内推面试 https://www.nowcoder.com/discuss/97250 

 
 

 
 安全 

 
 【c++】深信服一面，c++研发（网络安全方向） https://www.nowcoder.com/discuss/87521 

 
 【安全工程师】vivo武汉 安全工程师： https://www.nowcoder.com/discuss/113212 

 
 【内容安全中心-内容监控专员】【欢聚时代】内容安全中心-内容监控专员面试 https://www.nowcoder.com/discuss/95974 

 
 【安全岗】企业安全意向offer，安全岗终于开张了： https://www.nowcoder.com/discuss/118730 

 
 【Java】秋招季面试经验分享——360企业安全： https://www.nowcoder.com/discuss/121260 

 
 【算法】360企业安全一面二面凉面经： https://www.nowcoder.com/discuss/115414 

 
 【算法】360企业安全武汉现场一面凉经： https://www.nowcoder.com/discuss/115218 

 
 【后端】360企业安全后端开发二面： https://www.nowcoder.com/discuss/114717 

 
 【服务器端开发】360企业安全服务器端开发面经： https://www.nowcoder.com/discuss/113579 

 
 【安全岗】本渣来总结下安全岗的面试经历，等一个好运： https://www.nowcoder.com/discuss/111857 

 
 【安全岗】安全岗菜鸡的坎坷秋招路（面经+笔试题分享）： https://www.nowcoder.com/discuss/139226 

 
 【Android】网易、360企业安全、有赞和远景能源(Android)面经： https://www.nowcoder.com/discuss/136714 

 
 

 
 嵌入式 

 
 【嵌入式工程师】阿里-自动化嵌入式-一面已挂 https://www.nowcoder.com/discuss/92892 

 
 【嵌入式】CVTE嵌入式凉面经： https://www.nowcoder.com/discuss/109591 

 
 【嵌入式】CVTE嵌入式一面面经 https://www.nowcoder.com/discuss/90250 

 
 【嵌入式岗】回馈牛客网，CVTE秋招嵌入式面经： https://www.nowcoder.com/discuss/139261 

 
 

 
 游戏研发 

 
 【游戏研发】多益网络游戏研发面试 https://www.nowcoder.com/discuss/85208 

 
 【游戏研发】多益（视频面）-----游戏研发工程师 https://www.nowcoder.com/discuss/95262 

 
 【游戏研发】多益视频面游戏开发工程师 https://www.nowcoder.com/discuss/96382 

 
 【游戏研发】网易游戏研发offer已发： https://www.nowcoder.com/discuss/120371 

 
 【游戏研发工程师】感谢牛客网，收到了网易游戏的offer，回馈一波 ： https://www.nowcoder.com/discuss/121587 

 
 【游戏研发】8.15网易游戏互动娱乐提前批面试（初级游戏研发工程师） https://www.nowcoder.com/discuss/94350 

 
 【游戏研发】[面经]网易互娱游戏研发工程师 https://www.nowcoder.com/discuss/97703 

 
 【游戏研发】网易互娱初级游戏研发面经 https://www.nowcoder.com/discuss/97563 

 
 【游戏研发】网易游戏研发工程师一面（8.23） https://www.nowcoder.com/discuss/97866 

 
 【游戏研发】网易互娱(初级游戏研发) https://www.nowcoder.com/discuss/95256 

 
 【游戏研发】网易游戏研发一面（电话）凉凉面经 https://www.nowcoder.com/discuss/94681 

 
 【游戏研发】网易游戏研发1面 https://www.nowcoder.com/discuss/98181 

 
 【游戏研发】网易互娱初级游戏研发面筋 https://www.nowcoder.com/discuss/97989 

 
 【游戏研发】网易游戏互娱游戏研发一面挂经回忆版： https://www.nowcoder.com/discuss/101395 

 
 【游戏研发】2019网易互娱初级游戏研发工程师凉经： https://www.nowcoder.com/discuss/111003 

 
 【游戏研发】网易互娱初级游戏研发现场面凉经： https://www.nowcoder.com/discuss/110764 

 
 【游戏研发】网易初级游戏研发面经（已收offer）： https://www.nowcoder.com/discuss/110558 

 
 【游戏研发】网易互娱游戏研发，凉经，大家参考： https://www.nowcoder.com/discuss/110487 

 
 【游戏研发】南京站网易互娱初级游戏研发一面： https://www.nowcoder.com/discuss/109503 

 
 【研发工程师】网易雷火游戏研发工程师面经（已收到offer邮件）： https://www.nowcoder.com/discuss/109468 

 
 【游戏研发】网易游戏研发1面： https://www.nowcoder.com/discuss/98181 

 
 【游戏研发】网易游戏互娱游戏研发一面挂经回忆版： https://www.nowcoder.com/discuss/101395 

 
 【游戏研发】网易游戏（盘古）-游戏研发一面凉经： https://www.nowcoder.com/discuss/100344 

 
 【游戏研发】网易互娱初级游戏研发面筋： https://www.nowcoder.com/discuss/97989 

 
 【游戏研发】网易雷火凉面： https://www.nowcoder.com/discuss/97949 

 
 【游戏研发】网易游戏研发工程师一面（8.23）： https://www.nowcoder.com/discuss/97866 

 
 【游戏研发】[面经]网易互娱游戏研发工程师： https://www.nowcoder.com/discuss/97703 

 
 【游戏研发】广州网易互娱： https://www.nowcoder.com/discuss/106613 

 
 【游戏研发】网易互娱初级游戏研发一二面面经： https://www.nowcoder.com/discuss/107050 

 
 

 
 运维 

 
 【运维工程师】百度凉凉，但还是分享一波面经： https://www.nowcoder.com/discuss/119010 

 
 【运维】美团点评运维面试题： https://www.nowcoder.com/discuss/117425 

 
 【运维】美团点评运维面试题： https://www.nowcoder.com/discuss/117425 

 
 【运维】小米面试，感谢牛客网的大家分享，还在等结果： https://www.nowcoder.com/discuss/115683 

 
 【运维】断断续续的1小时小米一面： https://www.nowcoder.com/discuss/103057 

 
 【运维工程师】技术小白到vivo offer之路： https://www.nowcoder.com/discuss/97566 

 
 【运维】vivo运维一面+HR面 https://www.nowcoder.com/discuss/94264 

 
 【运维工程师】感谢网易捞我出来，太激动了： https://www.nowcoder.com/discuss/125186 

 
 【运维开发】喜提360企业安全offer一枚（附面经--运维开发）： https://www.nowcoder.com/discuss/115982 

 
 【ios】虎牙OS系统运维一面+二面+HR面： https://www.nowcoder.com/discuss/113967 

 
 【运维工程师】51信用卡面经，求好运： https://www.nowcoder.com/discuss/124783 

 
 【运维工程师】我的秋招面经——问题篇： https://www.nowcoder.com/discuss/125144 

 
 【运维工程师】攒波人品，希望国庆后能够开奖： https://www.nowcoder.com/discuss/123466 

 
 【运维工程师】今天有点邪乎，51加面，小米还加面： https://www.nowcoder.com/discuss/125903 

 
 【运维开发】两天五场面试。。发波面经攒人品（运维开发）： https://www.nowcoder.com/discuss/119106 

 
 【运维工程师】凉经反馈希望不再凉凉： https://www.nowcoder.com/discuss/112144 

 
 【运维】秋招总结（运维）： https://www.nowcoder.com/discuss/142474

---

## 美图C++研发工程师（算法落地）面经~

来源：牛客网 ｜ 类型：面经 ｜ 发布：2018-09-04 ｜ [原文链接](https://www.nowcoder.com/discuss/353154510568759296)

直接进入主题吧。

 
 1.自我介绍，自己觉得最好的项目

 
 2.说一下Tensorflow.

 
 3,Tensorflow中的池化层有哪些（除了最大和平均）

 
 4.Tensorflow数据流图的优点是什么？

 
 5.BN的过程

 
 然后就是c++的基础

 
 6.纯虚函数的定义

 
 7.c和c++的结构体有什么区别

 
 8. C++ vector 的resize和reverve的区别 

 
 9.c++函数的拷贝 

 
 10.你是哪里的？ 

 
 11.职业规划，具体技术方面的。 

 
 12.你有什么想问的。 

 
 15分钟。。。。就给挂了，回去补c++基础。

---

## 北京美图MTLab怎么样？

来源：牛客网 ｜ 类型：面经 ｜ 发布：2018-05-11 ｜ [原文链接](https://www.nowcoder.com/discuss/353154372727152640)

本人计算机视觉渣硕一枚，之前投递了大量简历，笔试被刷了一波，面试被刷了一波，深感cv界不好混
 

 
 美图的实习笔试做了，然后就没消息了；然后自己又在水木社区找了美图的招聘信息，又投了一遍；今天下午面试了，然后面试官说只有一面，聊的方向他们实验室也在做
 一面（27分钟）：自我介绍，质量评价怎么做的，高通和低通滤波，opencv&PIL，BN作用，1*1卷积作用，防止过拟合的方法，python：迭代器，通道转换；C++: 指针和引用区别，const作用 
 

 
 晚上直接hr就发offer了，聊了入职时间问题
 

 
 其实自己主要是以一种学习的心态，也没有当算转正在北京呆，毕竟以后秋招才重要
 

 
 自己在等的offer：百度cv的度秘，感觉这部门太玄学了，过程很复杂，自己都不知道招不招cv的人了，那干嘛把我简历捞到他们部门去；还有快手cv算法,说的这周给信息，也没消息
 

 
 有大佬了解MTLab的吗？我想先接了offer,毕竟美图里面做图像有很多应用场景，自己想先去学东西，好好准备秋招
 

 
 大家给给建议啊！！！！

---

## 求美图厦门算法实习岗的视频面面经

来源：牛客网 ｜ 类型：面经 ｜ 发布：2018-05-04 ｜ [原文链接](https://www.nowcoder.com/discuss/353154363860393984)

求问各位大佬，有人视频面面过美图厦门算法实习岗吗？求面经，手撕代码吗？

---

## 牛客网平均水平的算法工程师面经分享

来源：牛客网 ｜ 类型：面经 ｜ 发布：2017-09-30 ｜ [原文链接](https://www.nowcoder.com/discuss/353154188991471616)

记录下渣硕的秋招经历，粗略估算大约海投了59家，真正面了9家左右吧，笔试大概也做了几十家吧，目前的情况是拿到了苏宁(准备拒)、好未来(已拒)、百度、腾讯的offer，另外饿了么面了二面，美图面了一面，迅雷10月有面试(已拒)，以上

 滴滴

 二面挂 

 第一面

 开始求职的第一次面试，视频面试，原定的3点45到下午4点30多开始面，一面中规中矩，面试小哥没有为难我，主要是先自我介绍，然后问了一个Java语言的问题(抽象类与接口的区别、用过Map吗，说一下HashMap和TreeMap的底层实现的区别)，接着手写了道快排，讲解了一下就开始让我介绍参加过的京东的比赛(要求按照一定的框架讲，比如做了什么，觉得自己做的好的有说什么，有什么做的不够好的)，在介绍的过程中针对性的提了一些问题，可以说都是一些常考的问题，记录如下：

 解释下过拟合 数据类别不均衡的处理方法 XGBoost相对于GBDT有什么不同 数据记录有多少？特征有多少？训练时间多久？ 有什么想要问我的？ 第二面

 这一面倒是没有撕算法也没有问一些基础的问题，都是偏向实际应用的略开放的问题，记录如下：

 我看你两个项目使用的方法类似，你觉得哪个做得更好一点？然后接着问为什么你觉得另外一个做得差一些，问题出在哪里？ 我看你比赛里面用的都是树形模型，为什么不用其他的模型？ 人工处理特征与使用模型自动生成一些特征各有什么优劣？ 你提到你感觉一个比赛里比另一差的原因是特征这方面，但我看你写到构造了交叉特征，请问构造了哪些交叉特征？为什么还是差呢？(这里针对交叉特征的定义纠结了一段) 你实际运用XGBoost与LightGBM中感觉哪个更好一点，有什么在比赛中发现的区别？ 是否还了解其他的一些常用的方法（这里开始没明白，后来询问面试官，举的例子是LR+XGBoost或者FM+XGBoost，于是我提了一下了解的用来做ctr预估的应用，但是感觉面试官并不满意） 你两次项目用的处理方法差不多，那么你后面一次是否有什么新的收获呢，还是说你只是重复的使用一套方法？ 我的问题提的差不多了，请你讲一下我没有问到的你认为可以表现你自己亮点、优势的地方 总体来说虽然第二面挂了，不过受益颇多，确实只是懂得一些基础知识恐怕还是不足以胜任公司的要求吧，顶多撑过一面，一来简历存在问题，二来实际应用中模型的区别掌握的不够，这刺激了我后面阅读算法库的文档并分析了gbdt的不同实现的真实区别

 苏宁

 offered 

 现场面
自己介绍项目
是否了解决策树，讲一下你的理解
三种决策树是如何处理缺失值的

 决策树如何处理缺失值？(三个阶段：划分节点时--训练模型时--预测时)

 在选择分裂属性的时候，训练样本存在缺失值，如何处理？假如你使用ID3算法，那么选择分类属性时，就要计算所有属性的熵增(信息增益，Gain)。假设10个样本，属性是a,b,c。在计算a属性熵时发现，第10个样本的a属性缺失，那么就把第10个样本去掉，前9个样本组成新的样本集，在新样本集上按正常方法计算a属性的熵增。然后结果乘0.9（新样本占raw样本的比例），就是a属性最终的熵。 分类属性选择完成，对训练样本分类，发现属性缺失怎么办？比如该节点是根据a属性划分，但是待分类样本a属性缺失，怎么办呢？假设a属性离散，有1,2两种取值，那么就把该样本分配到两个子节点中去，但是权重由1变为相应离散值个数占样本的比例。然后计算错误率的时候，注意，不是每个样本都是权重为1，存在分数。 训练完成，给测试集样本分类，有缺失值怎么办？这时候，就不能按比例分配了，因为你必须给该样本一个确定的label，而不是薛定谔的label。这时候根据投票来确定，或者填充缺失值。 浣花紫溪 

 XGBoost里处理缺失值的方法

 在xgboost里，在每个结点上都会将对应变量是缺失值的数据往左右分支各导流一次，然后计算两种导流方案对Objective的影响，最后认为对Objective降低更明显的方向（左或者右）就是缺失数据应该流向的方向，在预测时在这个结点上将同样变量有缺失值的数据都导向训练出来的方向。
例如，某个结点上的判断条件是 A>0 ，有些数据是A0，有些数据的A是缺失值。那么算法首先忽略带缺失值的数据，像正常情况下一样：

 将前两种数据分别计算并导流到左子树与右子树， 然后将带缺失值的数据导向左子树，计算出这时候模型的Objective_L； 接着将带缺失值的数据导向右子树，计算出这时候模型的Objective_R； 最后比较Objective_L和Objective_R。
假设Objective_L更小，那么在预测时所有变量A是缺失值的数据在这个结点上都会被导向左边，当作A 类别不均的影响，欠采样前后auc得分的变化 说说构造了哪些特征？ 模型调参，调整了哪些参数？ 特征选择方面做了哪些措施？--feature importance,显示其中最重要的特征有哪些？ 算法

 寻找数组中出现次数超过一半的元素-->寻找数组中出现次数超过1/3的元素 股票的买入卖出时间，一次买入卖出-->k次买入卖出 笔试题，交叉改卷问题 寻找数组中的最长递增子序列，寻找最长长度-->输出最长递增子序列 介绍了自己部门的主营业务以及接下来可能的面试流程安排

 说实话美团挂的有点蹊跷，当然也可能是我想多了，因为面试官面完说感觉你答得不错，而且做的东西和部门研究也相符，后续可能会安排现场面，然后我就挂了(欢声笑语打GG?)，可能是投的广告部门hc满了或者有更适合的人了吧。

 远景

 一面挂 

 一面

 远景
大数据 分布式，工业界的做法，比较前沿的技术是怎么做的，知识比较欠缺，当前从书籍，论文了解的较为陈旧
两个100亿数据集进行join 操作 考察开放思维能力，学习能力
入职后有什么打算
技术栈不符

 Terosort

 为什么比赛中xgboost 表现比rf要好，从数据的角度分析
仅使用pandas库进行分析是否有什么性能上的问题
是否了解java 并发
是否了解Scala
数据库了解吗

 远景的话大概是需要能直接干活的人吧，上来我讲完项目就说感觉你比较熟悉，但和我们技术栈不太符合，然后就尬聊大数据

 饿了么

 二面等消息 

 一面

 两道算法题 矩阵乘法，转制&字符串中最长的数字字符串
自我介绍，说常用开发工具
讲算法
问hor项目
Rf vs gbdt vs xgboost
讲讲svm ，假设分离超平面系数非常大怎么办
L1正则和l2正则区别
随机森林的随机性
异常值处理
是否有实习经验
是否用过hive
说说hashmap 底层实现，为什么查询快？

 二面

 讲算法
讲hor 项目
为什么你这个得分还不错，使用了什么trick
特征选择的方法
京东赛官方评价标准的解析以及是否采取对应措施
空值处理
如何处理过拟合
有什么要问的

 面完二面说本来有3面boss面，然后boss出差了，后续可能给你安排电面，估计是被婉拒了吧

 百度

 offered 

 一面

 实验室的研究方向是什么
用Python 写一个对文本文件的词频统计
翻转链表
画建最小堆的过程
先序遍历二叉树，非递归
讲讲随机森林的原理
比赛中用了多少棵树
异常值处理
有什么想问的

 二面 约1小时
自我介绍
链表的第一个公共节点，优化
最大连续子数组和
选一个最熟悉的算法，模型讲一下
介绍一个项目

 三面 约30+min
讲一下项目--针对细节提问
基本情况了解，包括技术栈、意向城市
选择工作考虑的因素
面过哪些公司
对百度的部门是否了解--开始介绍部门--需要记录意向部门
有什么想问的

 百度的话应该是我运气好吧，问的不难，我也基本都答上来了，要说亮点的话可能是在二面让讲一个项目，吸取了滴滴的教训，我把gbdt从集成方法的区别到adaboost vs gbdt再到sk-learn的gbdt vs XGBoost vs. LightGBM都给他撸了一遍，从原始论文的区别到具体实现的区别，所以这里可能算是面试的一个关键点吧

 腾讯

 等最终结果 

 自我介绍
实验室做的是什么方向
主要问项目
项目目的
评价标准
自己负责那一块，讲一下
构建了什么特征
模型用了什么
模型实际应用中的比较，为什么一个比另一个好
讲下boosting 和bagging
类别不平衡怎么处理的
Rf 调参是怎么做的，这里指出树的棵树，层数可以通过样本数，特征数预估，而不是拍脑袋决定
京东表现不是很好，为什么，有没有想过原因
简历的缺陷：实验室的研究没有写出，面试官看重你研究生阶段独立完整地研究了什么东西
熟悉哪些算法，分类的和回归的
是否了解深度学习，是否了解卷积神经网络
推导lr
讲下l1,l2区别及原理细节
最近读过印象最深的书
来自哪里
意向城市
被批概率论基础不行，很多东西只记结论，过程有所跳跃，机器学习过分依赖工具，原理理解不透彻，比赛过于使用套路，缺乏自己的思考和创新

 二面
自我介绍
实验室项目介绍 具体怎么做的，节点多少，数据量多少，进度如何等
比赛介绍
官方评价指标有点问题
Gbdt vs rf
构造了哪些特征，不同阶段
信息增益是怎么计算的
比赛得分不是很高，是否尝试过其他方法
是否考虑过用深度学习来做
后缀子串问题
banana 找最长子串，要求非后缀子串，但是内容与后缀子串一样

 hr面
自我介绍
哪里人
对腾讯的了解
职业规划
最近看了什么书--计算广告--讲的是什么？--广告方面怎么做比较好
是否有其他同学来参加腾讯面试，或者说与你同样进了hr面试的同学(前提是他们本科好)比，你的优势在哪
参加比赛的收获
优点和缺点
参加的XX比赛是做什么的
研究生阶段成绩如何
薪资期望
选择工作时的考虑因素
目前有哪些offer，面过哪些公司
百度和腾讯都给你offer的话你选哪个，为什么
爱好是什么
喜欢看什么电影
喜欢听什么音乐
有没有谈过女朋友--为什么没有谈过？
有什么要问的
除了互联网公司还有其他公司比较有意愿

 腾讯应该也是比较好运气吧，一面被招聘人员指了个错方向迟到一二十分钟被面试官压着问，后面每一面都感觉自己应该是挂了，结果反而一直被吊打到完成面试，相比较同实验室的阿里大佬来说，他是一路开挂，我是一路被吊打。

 美图

 一面(电面约40min)
自我介绍
介绍项目
如何处理缺失值
类别不平衡会带来哪些影响
挑一个熟悉的算法讲解
平时用什么语言开发
有什么问题要问的

 美图8月内推的吧，过了一个月才面，而且是在被百度腾讯吊打一周后，已经快油尽灯枯了，感觉面的不好，估计是挂了吧

 好未来

 现场面

 offered 

 一面
自我介绍
用什么语言开发
说下Java的重写和重载的区别
是否了解Java虚拟机
StringBuffer与StringBuilder的区别
常见排序算法时间复杂度为O(nlogn)的有哪些，最佳、最差时间复杂度分别是多少？
写快排
智力题，8个球，一个比其他的轻，用天平称出该球最少用几次，怎么称
项目提问
rf vs gbdt
实验室做了什么项目
手写数组旋转，要求不使用额外空间
简单聊下个人意向，手头offer、面试情况
手写计算树的深度，要求不使用递归
有什么要问的

 二面
介绍比赛
类别不平衡有什么影响
欠采样会造成什么后果
写一下F值计算的公式
谈谈对auc的理解
手写算法，在旋转数组里寻找某个给定的元素，要求时间复杂度O(n)以下
有什么要问的

 说实话，好未来是我面试状态最差的一场，一个没睡午睡，另一个就是在美图面试下午，就是已经油尽灯枯了，一面快排一开始写错，旋转数组没反应过来，好在后面一道算法写对了，但是也让我过了，运气使然吧。

 小结一下我的一些个人的想法

 1、简历上写的东西一定要掌握透彻，另外时间充裕的下一届同学们最好尽量充实自己的简历，一般对研究生而言实习>项目>比赛/论文>基础，当然不同公司侧重可能有差别，比如腾讯的话给人感觉很注重你的实验室项目、研究做了什么 2、要建立自己的优势、亮点，比如算法而言，一般考察基础会让你挑一个常见算法来讲，或者他会选一个你熟悉的算法让你讲；那么同样一个算法怎么讲的和别人不一样呢或者说显得你比较熟悉呢，其实去年有个大佬已经总结过，最好横向对比、纵向深入，可以参照我上面面百度的例子，自己至少深入掌握一个实际用过的吧，然后的话常见的LR、SVM等肯定是需要掌握的，包括推导和原理、差别、应用场景等等 3、心态放平，这比较难，但是个人觉得面试还是很看缘分的，经常和实验室小伙伴一起去面某家公司、交流会发现很多时候得看你和面试官投不投缘，此外把自己能做好的做好就行，每次面试都是一个学习的机会，可以帮你迅速纠错，当然碰到莫名其妙的面试官提的一些明显跟你方向不相关的问题，也不用往心里去，运气不好罢了，换下家(而且一般越是大厂面试官一般都还是根据你的简历来考察的，面试体验相对好) 4、讲项目的话要注意条理和层次，先简要介绍背景就是你这个是干什么的，然后最好在纸上慢慢的画给面试官看，这样思路会清晰一些，也可以避免错漏，然后梳理你项目的亮点，针对项目里的知识点深挖一下，引导面试官去问，然后抛出来；我同寝室的一大佬这个是真厉害，据说他把自己的项目往pad里一放，面试时直接打开pad，对着面试官咔咔的讲，唬的人一愣一愣的，所以他基本面一家拿一家。 5、补充一点，关于面经的，个人觉得针对不同公司提前做好面经的一个准备是很有必要的，我一般在准备某各个公司的面试头几天会针对该公司收集面经，针对其中的问题进行分类和答案搜集，而且是分阶段的，比如明天是一面我就着重准备一、二面的面经，因为有些公司的考察点不同，而且不同极端也有区别，比如百度的话前面两面可能算法、基础、项目居多，终面的话可能是项目、场景题、hr问题居多，这个时候我一般是根据当前阶段最可能考察的点排个序，然后根据自己薄弱的环节进行一个优先级的排序，在有限的时间尽量争取把自己准备到最佳状态 以上大概是我秋招的一些记录了，最后运气很好拿到了比较满意的offer，开始也是看着实验室各种大佬早早结束秋招，一路走来，十分感谢实验室各位大佬还有师弟们的扶持，也感谢同寝室同班的小伙伴的相互鼓励，还有老爸、老姐的关怀，最后也感谢自己，在比较艰难的时候也没有放弃，希望每一个看到这里的小伙伴都能坚持到最后一刻，拿到心仪的offer~

---

## 面了四家公司的计算机视觉岗，发个面试官的评价

来源：牛客网 ｜ 类型：面经 ｜ 发布：2017-09-12 ｜ [原文链接](https://www.nowcoder.com/discuss/353154116358709248)

本人是做医学图像的，研究生期间数学建模、比赛都获得了TOP3的名次，医学图像顶一作会发了4篇，投了4家互联网公司，以下是面试官（技术面）对我个人的评价

 
 CVTE：嗯，项目经验比较多，也发了顶会挺好的，结果：技术面过了

 
 美图：不错，自然图像医学图像方向都是通的，结果：OFFER到手

 
 腾讯：项目经验挺多的，也刷了比赛，挺好，什么时候来实习 结果：OFFER差不多到手

 
 阿里：你为什么投我们方向？你知道我们是做自然图像的吗？ 结果：一面挂

---

## 美图内推面试过去一周了还没消息，是挂了吗？

来源：牛客网 ｜ 类型：面经 ｜ 发布：2017-09-11 ｜ [原文链接](https://www.nowcoder.com/discuss/353154113422696448)

上周三面了美图内推的机器学习计算机视觉岗，当时感觉还不错，说是顺利的话三天内给二面通知，可到现在快一周了还没消息，不知道是不是挂了，心塞。

---

## 有面美图计算机视觉的吗😊，求面经。

来源：牛客网 ｜ 类型：面经 ｜ 发布：2017-09-03 ｜ [原文链接](https://www.nowcoder.com/discuss/353154095747899392)

各位大佬有面美图的没？计算机视觉，求面经求交流呀。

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

## 美图一面、二面

来源：牛客网 ｜ 类型：面经 ｜ 发布：2016-09-23 ｜ [原文链接](https://www.nowcoder.com/discuss/353153928458084352)

之前在官网上投了简历，不知道算不算内推，16号面了一面： 

 
 
 1、 
 
 自我介绍 
 

 
 2、 
 
 学 
 Android 
 学了多久 
 

 
 3、 
 
 介绍一下项目 
 

 
 4、 
 
 在项目中有没有遇到什么比较难的问题，怎么解决的？ 
 

 
 5、 
 
 愿不愿意来厦门工作？ 
 

 
 6、 
 
 讲一个开源框架的底层原理（讲了 
 Volley 
 框架底层原理，顺便扯到了 
 OkHttp 
 ） 
 

 
 7、 
 
 可不可以来实习？（都来这套。。。。） 
 

 
 8、 
 
 图像处理方面了不了解？ 
 

 
 9、 
 
 有什么想问的？ 
 

 
 
 

 

 
 然后今天又面了一面： 

 
 
 1、 
 
 自我介绍 
 

 
 2、 
 
 讲一下在公司实习的项目 
 

 
 3、 
 
 用的哪些机器学习算法？ 
 

 
 4、 
 
 怎么把训练好的算法模型移植到终端上的？ 
 

 
 5、 
 
 讲一下项目中的难点，解决办法 
 

 
 6、 
 
 Android 
 多线程用过吗？ 
 

 
 7、 
 
 平时是怎么学习 
 Android 
 的？ 
 

 
 8、 
 
 什么时候开始学习 
 Android 
 的？ 
 

 
 9、 
 
 研究生学的一些课程？ 
 

 
 10、 
 
 假设有个师弟想做 
 Android 
 开发，你要给他一些什么建议？ 
 

 
 11、 
 
 假设你同时收到多个 
 offer 
 ，你考虑的主要因素有哪些？ 
 

 
 12、 
 
 愿意来厦门工作吗？对工作地点有啥要求？ 
 

 
 13、 
 
 可不可以来实习？ 
 

 
 14、 
 
 到时候可不可以来现场面试一下？ 
 

 
 15、 
 
 你对美图公司的了解？ 
 

 
 16、 
 
 对工作岗位有什么要求？ 
 

 
 17、 
 
 你主要倾向于做什么方面的工作？ 
 

 
 18、 
 
 你有什么想问的？ 
 

 
 

 

 整体没有太难的问题。。。。记住是：美图，不是美团。。。

---
