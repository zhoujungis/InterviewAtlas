# 希音 · 算法/AI

> 共 **7** 条 ｜ [返回总目录](../../README.md)

---

## 2024前端高频面试题之-- 数据结构与算法篇

来源：掘金 ｜ 类型：面经 ｜ 发布：2024-04-10 ｜ [原文链接](https://juejin.cn/post/7356060104565997605)

【前端面试复习系列文章】

 2024前端高频面试题-- html篇 

 2024前端高频面试题-- CSS篇 

 2024前端高频面试题-- JS篇 

 2024前端高频面试题-- VUE篇 

 2024前端高频面试题-- React篇 

 2024前端高频面试题-- 前端工程化篇 

 2024前端高频面试题-- HTTP和浏览器篇 

 2024前端高频面试题-- 手写代码篇 

 【导读】本文总结了前端面试中经常遇到的数据结构与算法高频面试题，仅供参考。

 1.两数之和-给定一个数组 nums 和一个目标值 target，在该数组中找出和为目标值的两个数

 在JavaScript中，你可以通过遍历数组并使用一个对象（在JavaScript中通常使用对象作为哈希表）来存储已经遍历过的数字及其索引，以找出和为特定目标值的两个数。以下是一个可能的实现：

 function twoSum(nums, target) { 
 // 创建一个空对象来存储数组中的数字及其索引 
 const numMap = {} ; 
 
 // 遍历数组 
 for (let i = 0 ; i a - b) ; // 先对数组进行排序 
 const map = {} ; 
 
 for (let i = 0 ; i 0 && nums [i] === nums [i - 1] ) continue ; 
 
 let left = i + 1 ; 
 let right = nums.length - 1 ; 
 
 while (left { 
 console.log(permutation) ; 
}) ; 
 
 这个函数 permute 接受一个字符串 str 作为输入，并返回该字符串所有字符的排列组合。 memo 数组用于跟踪当前排列中已经包含的字符，而 result 数组则用于存储所有找到的排列。

 在函数内部，我们首先检查 memo 数组的长度是否等于输入字符串的长度。如果是，说明我们已经找到了一个完整的排列，可以将其添加到结果数组中。然后，我们遍历输入字符串中的每个字符，对于每个字符，如果它尚未在 memo 中出现，我们就将其添加到 memo 中，并递归调用 permute 函数处理剩余的字符。在递归调用返回后，我们通过将字符从 memo 中移除来执行回溯，以便尝试其他可能的排列。

 最后，我们调用 permute 函数并遍历返回的排列数组，打印出每个排列。

 请注意，对于较长的字符串，排列的数量会非常大（n的阶乘，其中n是字符串的长度），这可能会导致性能问题和内存问题。因此，对于较长的字符串，这种方法可能不是非常实用。在实际应用中，您可能需要考虑一些优化策略或者限制排列的数量。

 5.冒泡排序

 冒泡排序是一种简单的排序算法，它重复地遍历要排序的数列，一次比较两个元素，如果他们的顺序错误就把他们交换过来。遍历数列的工作是重复地进行直到没有再需要交换，也就是说该数列已经排序完成。

 以下是用 JavaScript 实现冒泡排序的代码：

 function bubbleSort(arr) { 
 var len = arr.length ; 
 for (var i = 0 ; i arr [j + 1] ) { // 相邻元素两两对比 
 var temp = arr[j + 1 ] ; // 元素交换 
 arr [j + 1] = arr [j] ; 
 arr [j] = temp ; 
 } 
 } 
 } 
 return arr ; 
} 
 
// 示例 
var arr = [ 34 , 8 , 64 , 51 , 32 , 21 ] ; 
console.log(bubbleSort(arr)) ; // 输出：[8, 21, 32, 34, 51, 64] 
 
 在这个代码中，外层循环控制所有需要遍历的次数，内层循环负责具体的比较和交换工作。当某一趟遍历过程中没有进行任何交换，说明序列已经有序，此时可以直接结束算法。但是在这个简单的示例中，我们并没有加入这个判断条件。如果需要优化性能，可以加入这个判断条件。

 6.选择排序

 选择排序是一种简单直观的排序算法。它的工作原理是首先在未排序序列中找到最小（或最大）元素，存放到排序序列的起始位置，然后，再从剩余未排序元素中继续寻找最小（或最大）元素，然后放到已排序序列的末尾。以此类推，直到所有元素均排序完毕。

 以下是使用 JavaScript 实现选择排序的代码：

 function selectionSort(arr) { 
 var len = arr.length ; 
 for (var i = 0 ; i = 0 && arr [preIndex] > current) { 
 arr [preIndex + 1] = arr [preIndex] ; 
 preIndex-- ; 
 } 
 arr [preIndex + 1] = current ; 
 } 
 return arr ; 
} 
 
// 示例 
var arr = [ 4 , 3 , 2 , 10 , 12 , 1 , 5 , 6 ] ; 
console.log(insertionSort(arr)) ; // 输出：[1, 2, 3, 4, 5, 6, 10, 12] 
 
 在这个代码中，我们遍历数组中的每个元素，从第二个元素开始（索引为1）。对于每个元素，我们将其保存到一个临时变量 current 中，然后向前扫描已排序的序列，找到当前元素应该插入的位置。在向前扫描的过程中，我们将比当前元素大的元素向后移动一位。最后，将当前元素插入到正确的位置。这个过程对数组中的每个元素重复，直到整个数组排序完成。

 9.列表转成树

 在JavaScript中，将列表（数组）转换为树形结构是一个常见的任务。通常，列表中的每个对象都有一个表示其父级对象的字段（例如， parentId ）。以下是一个简单的示例，展示如何实现这种转换：

 function listToTree(list, parentId = null) { 
 let map = {} ; 
 let node, roots = [] ; 
 let i ; 
 for ( i = 0 ; i { 
 console.log(`${'--'.repeat(level)} ${node.name}`) ; 
 if (node.children.length > 0) { 
 printTree(node.children, level + 1) ; 
 } 
 }) ; 
} 
 
printTree(tree) ; 
 
 在这个示例中， listToTree 函数接受一个列表（ list ）和一个可选的父级ID（ parentId ）。它首先创建一个映射（ map ），将每个列表项与其ID关联起来，并初始化一个空的 children 数组。然后，它遍历列表，将每个项添加到其父项的 children 数组中，或者如果它没有父项（即它是根节点），则将其添加到 roots 数组中。最后，它返回根节点的数组。

 printTree 函数是一个辅助函数，用于以易于阅读的格式打印树形结构。它递归地遍历树，并在每个级别前打印相应数量的破折号（ -- ），以表示节点的深度。

 10.深度优先遍历-对树进行遍历，从第一个节点开始，遍历其子节点，直到它的所有子节点都被遍历完毕，然后再遍历它的兄弟节点

 在JavaScript中，深度优先遍历（Depth-First Search, DFS）是一种用于遍历或搜索树或图的算法。这个算法会尽可能深地搜索树的分支。当节点v的所在边都已被探寻过，搜索将回溯到发现节点v的那条边的起始节点。这一过程一直进行到已发现从源节点可达的所有节点为止。如果还存在未被发现的节点，则选择其中一个作为源节点并重复以上过程，整个进程反复进行直到所有节点都被访问为止。

 以下是一个简单的JavaScript函数，它实现了对树的深度优先遍历。这个函数假设树是由节点对象组成的，每个节点对象都有一个 children 属性，该属性是一个包含该节点的所有子节点的数组。

 function depthFirstSearch (root) { 
 if (root === null) { 
 return; 
 } 
 
 console .log (root.value); // 访问当前节点 
 
 // 遍历当前节点的所有子节点 
 for (let i = 0 ; i 0 ) { 
 const currentNode = queue. shift (); // 取出队列中的第一个节点 
 console. log (currentNode.value); // 访问当前节点的值 
 
 // 将当前节点的所有子节点加入队列 
 for ( const child of currentNode.children) { 
 queue. push (child); 
 } 
 } 
} 
 
 // 示例树结构 
 const tree = { 
 value: 'root' , 
 children: [ 
 { 
 value: 'child1' , 
 children: [ 
 { value: 'grandchild1' , children: [] }, 
 { value: 'grandchild2' , children: [] } 
 ] 
 }, 
 { 
 value: 'child2' , 
 children: [ 
 { value: 'grandchild3' , children: [] }, 
 { value: 'grandchild4' , children: [] } 
 ] 
 } 
 ] 
}; 
 
 // 从根节点开始广度优先遍历 
 breadthFirstSearch (tree);
 
 在这个例子中， breadthFirstSearch 函数首先检查传入的根节点是否为 null 。如果不是，它将根节点放入队列中。然后，它进入一个循环，只要队列不为空，就持续执行以下操作：

 
 从队列中取出第一个节点（即最早入队的节点）。

 访问（在这里是打印）该节点的值。

 将该节点的所有子节点加入队列。

 
 这个过程将确保树的遍历按照广度优先的方式进行，即先遍历所有兄弟节点，再遍历子节点，一层层向下遍历。

 12. 查找树形结构中符合要求的节点

 在JavaScript中，查找树形结构中符合特定要求的节点通常涉及递归遍历树的所有节点，并检查每个节点的属性是否满足条件。以下是一个示例函数，它接受一个树形结构和一个回调函数作为参数，回调函数定义了节点必须满足的条件。函数会返回所有满足条件的节点数组。

 function findNodes (tree, predicate) { 
 const result = [] ; // 用于存储符合条件的节点 
 
 function traverse (node) { 
 if (predicate(node)) { 
 result .push (node); // 如果节点满足条件，将其添加到结果数组 
 } 
 for (const child of node.children) { 
 traverse (child); // 递归遍历子节点 
 } 
 } 
 
 traverse (tree); // 从根节点开始遍历 
 return result; 
} 
 
 // 示例树结构 
const tree = { 
 value: 'root' , 
 children: [ 
 { 
 value: 'child1' , 
 children: [ 
 { value: 'grandchild1' , children: [] }, 
 { value: 'grandchild2' , children: [] } 
 ] 
 }, 
 { 
 value: 'child2' , 
 children: [ 
 { value: 'grandchild3' , children: [] }, 
 { value: 'grandchild4' , children: [] } 
 ] 
 } 
 ] 
}; 
 
 // 示例：查找所有值为'grandchild'的节点 
const predicate = (node) => node .value .startsWith ('grandchild'); 
const matchingNodes = findNodes (tree, predicate); 
 
console .log (matchingNodes); // 输出所有符合条件的节点 
 
 在这个例子中， findNodes 函数接受一个树形结构 tree 和一个回调函数 predicate 。 predicate 函数应该接受一个节点作为参数，并返回一个布尔值，表示该节点是否满足搜索条件。 findNodes 函数通过递归调用 traverse 函数来遍历树的每个节点，并在遇到满足条件的节点时将其添加到结果数组中。最后，函数返回所有满足条件的节点数组。

 你可以根据需要调整 predicate 函数来定义不同的搜索条件。例如，你可以查找具有特定属性的节点，或者基于节点的值或其他属性进行更复杂的匹配。

 13. 二叉查找树-判断一个数组，是否为某二叉查找树的前序遍历结果，二叉查找树特点是所有的左节点比父节点的值小，所有的右节点比父节点的值大

 要判断一个数组是否为二叉查找树的前序遍历结果，我们可以利用二叉查找树的特性：所有左子节点的值都小于父节点，所有右子节点的值都大于父节点。在前序遍历中，遍历的顺序是根节点、左子树、右子树。

 下面是一个使用JavaScript实现的函数，该函数可以判断一个数组是否是某个二叉查找树的前序遍历结果：

 function verifyPreorder(preorder) { 
 if ( preorder.length === 0 ) { 
 return true ; // 空数组是有效的前序遍历结果 
 } 
 
 const rootVal = preorder[ 0 ] ; 
 const leftSubtree = [] ; 
 const rightSubtree = [] ; 
 
 // 分离左子树和右子树 
 for (let i = 1 ; i val > rootVal) 
 ) ; 
} 
 
// 示例 
const preorderTraversal = [ 8 , 5 , 1 , 7 , 10 , 12 ] ; 
const notPreorderTraversal = [ 8 , 5 , 10 , 1 , 7 , 12 ] ; 
 
console.log(verifyPreorder(preorderTraversal)) ; // 应该输出 true 
console.log(verifyPreorder(notPreorderTraversal)) ; // 应该输出 false 
 
 这个算法的思路是：

 
 如果数组为空，那么它肯定是一个有效的二叉查找树的前序遍历结果。

 否则，我们取数组的第一个元素作为根节点的值。

 遍历数组中剩余的元素，将它们分为左子树和右子树两部分。左子树中的元素值都小于根节点，右子树中的元素值都大于或等于根节点。

 递归地对左子树和右子树进行验证，确保它们也是有效的二叉查找树的前序遍历结果。

 同时，验证右子树中的所有元素是否都大于根节点的值。

 
 请注意，这个算法假设输入的数组不包含重复的元素。如果允许重复元素，那么前序遍历的结果可能无法唯一确定一棵二叉查找树，因此需要根据具体问题的需求进行相应调整。

 14.买卖股票问题-给定一个整数数组，其中第 i 个元素代表了第 i天的股票价格；

 非负整数 fee 代表了交易股票的手续费用，求返回获得利润的最大值

 这个问题可以使用动态规划（Dynamic Programming）来解决。我们可以定义两个变量，分别表示手上持有股票时的最大利润和不持有股票时的最大利润。对于每一天，我们都有两种选择：买入股票或者卖出股票。

 下面是使用JavaScript实现的代码：

 function maxProfit(prices, fee) { 
 if (prices.length 0 && deque[ 0 ] 1 && nums[deque[deque.length - 1 ]] = k-1），开始记录每个窗口的最大值 
 if (index >= k - 1 ) { 
 result .push (nums[deque[ 0 ]]); 
 } 
 } 
 
 return result; 
} 
 
 // 示例 
const nums = [1, 3, -1, -3, 5, 3, 6, 7] ; 
const k = 3 ; 
console .log (maxSlidingWindow(nums, k)); // 输出: [3, 3, 5, 5, 6, 7] 
 
 这段代码首先定义了一个双端队列 deque ，用于存储当前窗口内元素的索引，以保持队列的单调递减性。然后，我们遍历数组 nums ，对于每个元素执行以下操作：

 
 移除队列中超出窗口范围的元素（即索引小于 index - k 的元素）。

 保持队列的单调递减性，即如果队列末尾的元素小于当前元素，就将其从队列中移除，直到队列为空或者末尾元素不小于当前元素。

 将当前元素的索引添加到队列的末尾。

 如果窗口已经形成（即 index >= k - 1 ），则将队列头部的元素对应的值（即当前窗口的最大值）添加到结果数组 result 中。

 
 最后，返回结果数组 result ，其中包含了每个滑动窗口的最大值。

 17.最长递增子序列-一个整数数组 nums，找到其中一组最长递增子序列的值

 在JavaScript中，最长递增子序列（Longest Increasing Subsequence，简称LIS）问题可以使用动态规划（Dynamic Programming）来解决。下面是一个示例实现：

 function longestIncreasingSubsequence(nums) { 
 if ( nums.length === 0 ) return [] ; 
 
 // 初始化一个数组来存储每个位置的最长递增子序列的长度 
 let lengths = new Array(nums.length).fill( 1 ) ; 
 // 初始化一个数组来存储每个位置的最长递增子序列的前一个元素的索引 
 let prevIndices = new Array(nums.length).fill(- 1 ) ; 
 
 let maxLength = 1 ; // 最长递增子序列的初始长度 
 let endIndex = 0 ; // 最长递增子序列的最后一个元素的索引 
 
 // 遍历数组，计算每个位置的最长递增子序列长度和前一个元素的索引 
 for (let i = 1 ; i nums [j] && lengths [i] < lengths [j] + 1) { 
 lengths [i] = lengths [j] + 1 ; 
 prevIndices [i] = j ; 
 } 
 } 
 // 更新最长递增子序列的长度和最后一个元素的索引 
 if (maxLength < lengths [i] ) { 
 maxLength = lengths[i] ; 
 endIndex = i ; 
 } 
 } 
 
 // 根据最后一个元素的索引和前一个元素的索引数组，构建最长递增子序列 
 let lis = [] ; 
 while (endIndex !== -1) { 
 lis.unshift(nums [endIndex] ) ; 
 endIndex = prevIndices[endIndex] ; 
 } 
 
 return lis ; 
} 
 
// 示例 
const nums = [ 10 , 9 , 2 , 5 , 3 , 7 , 101 , 18 ] ; 
const lis = longestIncreasingSubsequence(nums) ; 
console.log(lis) ; // 输出: [2, 3, 7, 101] 或者其他可能的递增子序列，如 [2, 5, 7, 101] 等 
 
 在这个实现中， lengths 数组用于存储以每个位置为结尾的最长递增子序列的长度，而 prevIndices 数组则用于存储每个位置的最长递增子序列中前一个元素的索引。我们通过两次遍历来构建这两个数组，并在遍历过程中更新最长递增子序列的长度和最后一个元素的索引。

 最后，我们根据 endIndex 和 prevIndices 数组回溯构建出最长递增子序列，并返回结果。

 需要注意的是，最长递增子序列可能不唯一，因此上面的代码可能输出不同的递增子序列，但它们的长度都是相同的，即数组 nums 的最长递增子序列的长度。

 PS.未完待续，文中有错误的地方也欢迎评论指出或评论分享自己的面试题。

 另外作者也在找工作，欢迎公司有HC的同学内推，base地：深圳、广州或长沙。

---

## Shein希音算法

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-10-13 ｜ [原文链接](https://www.nowcoder.com/feed/main/detail/2fd3ca90c7a44547a39a6b323e2e3921)

有面Shein希音算法，供应链算法的吗，面经一个都没有找到[紧张]

---

## 算法秋招

来源：牛客网 ｜ 类型：面经 ｜ 发布：2023-09-07 ｜ [原文链接](https://www.nowcoder.com/discuss/529351075778887680)

简历挂 

 韶音科技

 shein

 蔚来

 米哈游

 九坤

 筛选中

 阿里云

 蚂蚁

 阿里控股

 高德

 笔试

 腾讯

 京东

 美团

 哔哩哔哩

 一面挂

 禾赛科技

 科大讯飞飞星计划

 二面挂

 芯动科技

 地平线

 淘天

 三面挂

 天王星量化

 二面ing

 商汤（已经拒绝面试）

 技术面（二面or三面）完排序 

 HR面完排序

 百度

 大疆

 拼多多

 字节data-aml

 影石insta360

 oppo提前批

 华子终端bg云服务-计算机视觉（已经开泡）

 排序挂：

 字节

 HR面ing 

 虹软科技提前批（智能驾驶感知算法）

 已oc

 饿了么 上海 机器学习

 科大讯飞oc base合肥

---

## shein希音数据挖掘面经（附内推码，春招已开始）

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-12-18 ｜ [原文链接](https://www.nowcoder.com/discuss/353159053696245760)

23届提前批投递6月27日正式开始啦！欢迎大家投递，私信查进度！ 

 
 

 内推码 NTAM454

 内推码 NTAM454 
 

 内推码 NTAM454 
 

 
 

 ---------分割线------ 

 
 

 首先放上我的内推码：DSWvGVqC 

 
 

 大家使用内推码投递后可以通过"SHEIN招聘"微信公众号下放的"校园招聘-应聘查询"通道通过手机号和姓名查看自己的进度，也可以私信楼主查进度获得更详细的信息哦，有其他问题可以在评论区回复或私信楼主，基本上每天都会回复消息，有问必回！ 😋、 

 
 

 
 

 下面是面经。

 shein 数据挖掘一共四轮面试，前两轮大概 是 同事面和交叉面，第三轮是主管面，第四轮是cto面。

 一面（主要针对实习经历和知识点进行提问，对其它项目进行了简单了解）：

 自我介绍；

 针对实习项目提问，询问实习项目中做过的各个项目，在项目中的思考和使用的技术；

 简单了解我的数据竞赛项目；

 随机森林、xgboost 等机器学习算法的介绍和使用注意事项；

 hive 数据倾斜原理和优化方法；

 个人感受：一面面试官重视知识面，重视基础，重视对知识的掌握程度。

 二面（有针对性的对项目深挖）：

 针对我做过的一个推荐算法数据竞赛项目进行了深挖，包括使用到的推荐算法、推荐系统的冷启动、特征设计方法、与推荐效果有关的指标等等，问的很细致，每个方面基本问到我不会为止；

 针对一些知识点进行提问，这里和一面有点重复，比方说 hive 数据倾斜、聚合算法等。

 个人感受：二面面试官主要考查实际动手能力和思考的深度。

 三面（一些总体性的问题）：

 实习中使用过哪些技术；

 实习中的技术怎么学的，有没有在实习后才接触到的技术（这里我说了hive和pyspark）；

 讲一下 hive 是怎么自学的；

 学习 hadoop 的时候有没有看过源代码（回答上一个问题的时候提到自己学了 hadoop）；

 暑期实习有没有转正，转正了为什么还想面 shein。

 个人感受：三面考查思维方式。

 四面：

 cto 让我先问他两个问题：技术岗应届毕业生刚步入职场应该怎么做；作为技术岗管理层认为员工哪方面能力更重要；

 cto 问我两个问题：让我快速介绍一本我说我看过的课外书；简单概括我大学四年分别做了什么。

 个人感受：cto 面虽然只有五分钟，但是很正式，面试前几个小时 hr 打电话问了很多问题做准备，包括高考和考研的数学成绩、看过的编程书籍、看过的课外书、兴趣爱好等。cto 很年轻很有亲和力，给人的印象非常好。

---

## CV实习面经：双非硕士成功上岸算法实习岗--附面试题

来源：掘金 ｜ 类型：面经 ｜ 发布：2021-11-22 ｜ [原文链接](https://juejin.cn/post/7033340903339065357)

这是我参与11月更文挑战的第21天，活动详情查看： 2021最后一次更文挑战 

 自己的个人情况：双非硕士、计算机视觉方向。参与过一些校企合作的关于计算机视觉方向的项目，研究方向是行人重识别。

 在研究生期间主要学习了七月在线的***[CV高级小班]、C++语言以及一些机器学习和深度学习的算法理论。对于计算机视觉方向的话，本人比较推荐一些经典的书籍，比如黑皮书（深度学习框架pytorch入门与实践）和白皮书（实战深度学习算法），学完两本书过后，如果还需要继续巩固基础的朋友可以报名七月在线的[机器学习集训营]加深对理论的理解，老师们也会对相关前沿技术进行深入地讲解，接下来就可以选择计算机视觉的就业班了，我个人比较喜欢Seven老师的授课风格，每一行代码都会带着大家敲，也会提出一些很有建设性的问题来供大家参考。

 关于找实习，由于时间比较紧迫，我就一口气把剑指offer刷了前面五十多道题，每刷完一道题，我都会在脑海里构建一个编程步骤，然后再靠自己把代码写出来。我会参考CSDN上面的一些相关的面经，和七月在线的面经。对于实习生面试而言，最重要的是项目经验，所以简历里的项目所涉及到的相关原理一定要烂熟于心。

 以下是我在面试中遇到的一些问题，供大家参考：

 1.数字图像处理的轮廓提取操作

 2.L1和L2正则化的区别

 3.BN在训练集和测试集的区别

 4.能介绍一些轻量化的神经算子吗？

 5.谈谈LSTM和transformer的区别，采用多头机制的好处

 6.能谈谈Faster rcnn、yolo、ssd三者的区别吗？

 7.看你项目里面用到了warm up,请你谈谈warm up的好处与原理吧，它跟一般采用的学习率衰减有什么区别呢？

 8.谈谈标签平滑吧，它为什么也是一种正则化方式，它遵循的是统计学中的什么假设呢？

 我目前大致只记得到这么多了，希望朋友们能够多多补充一些你们在面试过程中的问题，祝大家都能斩获到自己满意的offer，最后再次感谢七月在线为我们提供了这样的一个学习与讨论的平台！

---

## 校招速报8.20|近期272家提前批/正式批网申企业名单汇总

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-08-20 ｜ [原文链接](https://www.nowcoder.com/discuss/353158301791756288)

前方预警：
 

 
 21届 春招 补招，22届秋招、暑期实习的小伙伴们请注意，2021年 秋招及提前批战鼓已经正式敲响了
 

 
 所以各位需要参加笔试的朋友们一定一定注意：看好自己投递公司的笔试时间！
 

 
 另外也要注意多 刷题 库，多看 面经 哟~
 

 
 
 

 

 
 听说，看 校招速报 又 回帖 的朋友们

 
 面试都会 过过过！offer多多哟 ~[告辞] 

 
 网申提醒：

 
 近期已开始网申的企业： 

 
 
 
 哲库科技(即日起- 新 )： https://www.nowcoder.com/school/schedule/12794 
 

 
 爱旭股份(即日起- 新 )： https://www.nowcoder.com/school/schedule/12996 
 

 
 沃瑞电力(即日起- 新 )： https://www.nowcoder.com/school/schedule/12995 
 

 
 天朗防务(即日起- 新 )： https://www.nowcoder.com/school/schedule/12994 
 

 
 雅迪科技(即日起- 新 )： https://www.nowcoder.com/school/schedule/5320 
 

 
 江铃汽车(即日起- 新 )： https://www.nowcoder.com/school/schedule/5162 
 

 
 科达(即日起- 新 )： https://www.nowcoder.com/school/schedule/1889 
 

 
 奥克斯(即日起- 新 )： https://www.nowcoder.com/school/schedule/2437 
 

 
 鱼跃医疗(即日起- 新 )： https://www.nowcoder.com/school/schedule/9581 
 

 
 招商银行上海分行(即日起- 新 )： https://www.nowcoder.com/school/schedule/12988 
 

 
 宇信科技(即日起- 新 )： https://www.nowcoder.com/school/schedule/3505 
 

 
 荔枝APP(即日起- 新 )： https://www.nowcoder.com/school/schedule/2226 
 

 
 奕斯伟(即日起- 新 )： https://www.nowcoder.com/school/schedule/2732 
 

 
 艾为电子(即日起- 新 )： https://www.nowcoder.com/school/schedule/3073 
 

 
 长城汽车(即日起- 新 )： https://www.nowcoder.com/school/schedule/3264 
 

 
 paypal(即日起- 新 )： https://www.nowcoder.com/school/schedule/671 
 

 
 英可瑞(即日起- 新 )： https://www.nowcoder.com/school/schedule/12983 
 

 
 火炬电子(即日起- 新 )： https://www.nowcoder.com/school/schedule/12981 
 

 
 海星股份(即日起- 新 )： https://www.nowcoder.com/school/schedule/12982 
 

 
 容知日新(即日起- 新 )： https://www.nowcoder.com/school/schedule/8680 
 

 
 晶晨半导体(即日起- 新 )： https://www.nowcoder.com/school/schedule/1223 
 

 
 埃克斯工业(即日起- 新 )： https://www.nowcoder.com/school/schedule/12980 
 

 
 赛意信息(即日起- 新 )： https://www.nowcoder.com/school/schedule/3251 
 

 
 德州仪器(即日起- 新 )： https://www.nowcoder.com/school/schedule/920 
 

 
 极米(即日起- 新 )： https://www.nowcoder.com/school/schedule/2530 
 

 
 经纬恒润(即日起- 新 )： https://www.nowcoder.com/school/schedule/1716 
 

 
 中国一汽(即日起- 新 )： https://www.nowcoder.com/school/schedule/2698 
 

 
 蓝湖(即日起- 新 )： https://www.nowcoder.com/school/schedule/10121 
 

 
 飞鱼科技(即日起- 新 )： https://www.nowcoder.com/school/schedule/1864 
 

 
 思科(即日起- 新 )： https://www.nowcoder.com/school/schedule/902 

 

 
 梦加网络(即日起)： https://www.nowcoder.com/school/schedule/2724 
 

 
 冠宇电池(即日起-)： https://www.nowcoder.com/school/schedule/10562 
 

 
 思远半导体(即日起)： https://www.nowcoder.com/school/schedule/12842 
 

 
 中科微精(即日起)： https://www.nowcoder.com/school/schedule/12984 
 

 
 中国系统(即日起)： https://www.nowcoder.com/school/schedule/7475 
 

 
 普门科技(即日起)： https://www.nowcoder.com/school/schedule/3210 
 

 
 tap4fun(即日起)： https://www.nowcoder.com/school/schedule/1133 
 

 
 ABB中国(即日起)： https://www.nowcoder.com/school/schedule/7398 
 

 
 华润三九(即日起)： https://www.nowcoder.com/school/schedule/8286 
 

 
 英雄互娱(即日起)： https://www.nowcoder.com/school/schedule/2811 
 

 
 联合利华(即日起)： https://www.nowcoder.com/school/schedule/2755 
 

 
 MPS芯源(即日起)： https://www.nowcoder.com/school/schedule/10774 
 

 
 宏泰科技(即日起)： https://www.nowcoder.com/school/schedule/7020 
 

 
 皖仪科技(即日起)： https://www.nowcoder.com/school/schedule/2313 
 

 
 福瑞泰克(即日起)： https://www.nowcoder.com/school/schedule/2645 

 

 
 得物(即日起)： https://www.nowcoder.com/school/schedule/4757 
 

 
 酷家乐(即日起)： https://www.nowcoder.com/school/schedule/705 
 

 
 埃森哲(即日起)： https://www.nowcoder.com/school/schedule/1910 
 

 
 中电十所(即日起)： https://www.nowcoder.com/school/schedule/6870 
 

 
 同程艺龙(即日起)： https://www.nowcoder.com/school/schedule/170 
 

 
 CVTE(即日起)： https://www.nowcoder.com/school/schedule/666 
 

 
 富途(即日起)： https://www.nowcoder.com/school/schedule/919 
 

 
 映客(即日起)： https://www.nowcoder.com/school/schedule/1228 

 

 
 中国电信(即日起)： https://www.nowcoder.com/school/schedule/811 
 

 
 便利蜂(即日起)： https://www.nowcoder.com/school/schedule/799 
 

 
 民生科技(即日起)： https://www.nowcoder.com/school/schedule/1641 
 

 
 蔚来汽车(即日起)： https://www.nowcoder.com/school/schedule/961 
 

 
 心动网络(即日起)： https://www.nowcoder.com/school/schedule/2653 
 

 
 茄子快传(即日起)： https://www.nowcoder.com/school/schedule/1115 
 

 
 字节跳动(即日起)： https://www.nowcoder.com/school/schedule/665 

 

 
 中交一航局(即日起)： https://www.nowcoder.com/school/schedule/12933 
 

 
 智己汽车(即日起)： https://www.nowcoder.com/school/schedule/12191 
 

 
 快手(即日起)： https://www.nowcoder.com/school/schedule/898 
 

 
 利欧水泵(即日起)： https://www.nowcoder.com/school/schedule/12913 
 

 
 冰川网络(即日起)： https://www.nowcoder.com/school/schedule/7320 
 

 
 旭辉集团(即日起)： https://www.nowcoder.com/school/schedule/3042 

 

 
 新奥集团(即日起)： https://www.nowcoder.com/school/schedule/2977 
 

 
 亚马逊(即日起)： https://www.nowcoder.com/school/schedule/145 
 

 
 招联金融(即日起)： https://www.nowcoder.com/school/schedule/1233 
 

 
 巨人网络(即日起)： https://www.nowcoder.com/school/schedule/164 
 

 
 Vmware(即日起)： https://www.nowcoder.com/school/schedule/1057 
 

 
 金山西山居(即日起)： https://www.nowcoder.com/school/schedule/2417 

 

 
 微众银行(即日起)： https://www.nowcoder.com/school/schedule/929 

 

 
 驭势科技(即日起)： https://www.nowcoder.com/school/schedule/1187 
 

 
 天眼查(即日起)： https://www.nowcoder.com/school/schedule/1236 
 

 
 新康众(即日起)： https://www.nowcoder.com/school/schedule/3056 
 

 
 福田汽车(即日起)： https://www.nowcoder.com/school/schedule/3207 
 

 
 工商银行(即日起)： https://www.nowcoder.com/school/schedule/1010 
 

 
 电信云(即日起)： https://www.nowcoder.com/school/schedule/2647 
 

 
 SKG(即日起)： https://www.nowcoder.com/school/schedule/12807 
 

 
 波克城市(即日起)： https://www.nowcoder.com/school/schedule/4667 
 

 
 国微电子(即日起)： https://www.nowcoder.com/school/schedule/3066 
 

 
 法雷奥(即日起)： https://www.nowcoder.com/school/schedule/2251 

 

 
 小鹅通(即日起)： https://www.nowcoder.com/school/schedule/10570 
 

 
 博思软件(即日起)： https://www.nowcoder.com/school/schedule/3098 
 

 
 小马智行(即日起)： https://www.nowcoder.com/school/schedule/957 
 

 
 小鹏汽车(即日起)： https://www.nowcoder.com/school/schedule/1645 
 

 
 中金所技术(即日起)： https://www.nowcoder.com/school/schedule/2746 
 

 
 西云数据(即日起)： https://www.nowcoder.com/school/schedule/7821 
 

 
 中国科学院微小卫星创新研究院(即日起)： https://www.nowcoder.com/school/schedule/9999 
 

 
 达达集团(即日起)： https://www.nowcoder.com/school/schedule/7518 

 

 
 瑛太莱(即日起)： https://www.nowcoder.com/school/schedule/6622 
 

 
 YY直播(即日起)： https://www.nowcoder.com/school/schedule/12603 
 

 
 游卡(即日起)： https://www.nowcoder.com/school/schedule/3127 
 

 
 腾讯音乐(即日起)： https://www.nowcoder.com/school/schedule/9079 
 

 
 复旦微电子(即日起)： https://www.nowcoder.com/school/schedule/3106 
 

 
 迈瑞医疗(即日起)： https://www.nowcoder.com/school/schedule/1028 
 

 
 智加科技(即日起)： https://www.nowcoder.com/school/schedule/2367 
 

 
 龙湖集团(即日起)： https://www.nowcoder.com/school/schedule/1087 
 

 
 ThoughtWorks(即日起)： https://www.nowcoder.com/school/schedule/734 
 

 
 唯品会(即日起)： https://www.nowcoder.com/school/schedule/150 

 

 
 翼方健数(即日起)： https://www.nowcoder.com/school/schedule/12899 

 

 
 当当(即日起)： https://www.nowcoder.com/school/schedule/152 
 

 
 途虎养车(即日起)： https://www.nowcoder.com/school/schedule/1513 
 

 
 AutoX(即日起)： https://www.nowcoder.com/school/schedule/2782 
 

 
 乐狗科技(即日起)： https://www.nowcoder.com/school/schedule/10538 
 

 
 新网银行(即日起)： https://www.nowcoder.com/school/schedule/1173 
 

 
 TT语音(即日起)： https://www.nowcoder.com/school/schedule/9082 
 

 
 华顺信安(即日起)： https://www.nowcoder.com/school/schedule/12019 
 

 
 戴尔(即日起)： https://www.nowcoder.com/school/schedule/1137 
 

 
 中通快递(即日起)： https://www.nowcoder.com/school/schedule/695 

 

 
 虎牙直播(即日起)： https://www.nowcoder.com/school/schedule/890 

 

 
 招银网络科技(即日起)： https://www.nowcoder.com/school/schedule/914 
 

 
 镭目科技(即日起)： https://www.nowcoder.com/school/schedule/12874 
 

 
 锐石创芯(即日起)： https://www.nowcoder.com/school/schedule/12885 
 

 
 壁仞科技(即日起)： https://www.nowcoder.com/school/schedule/9100 
 

 
 柏楚电子(即日起)： https://www.nowcoder.com/school/schedule/12873 
 

 
 海浦蒙特(即日起)： https://www.nowcoder.com/school/schedule/12872 
 

 
 阳光电源(即日起)： https://www.nowcoder.com/school/schedule/9738 
 

 
 华勤技术(即日起)： https://www.nowcoder.com/school/schedule/1102 
 

 
 安谋科技(即日起)： https://www.nowcoder.com/school/schedule/1234 
 

 
 百奥(即日起)： https://www.nowcoder.com/school/schedule/2493 
 

 
 博世(即日起)： https://www.nowcoder.com/school/schedule/1751 
 

 
 去哪儿(即日起)： https://www.nowcoder.com/school/schedule/141 

 

 
 依图(即日起)： https://www.nowcoder.com/school/schedule/926 

 

 
 神州信息(即日起)： https://www.nowcoder.com/school/schedule/993 

 

 
 中信证券(即日起)： https://www.nowcoder.com/school/schedule/2623 

 

 
 浩鲸科技(即日起)： https://www.nowcoder.com/school/schedule/2139 

 

 
 三七互娱(即日起)： https://www.nowcoder.com/school/schedule/803 

 

 
 安永(即日起)： https://www.nowcoder.com/school/schedule/3337 

 

 
 梅特勒-托利多(即日起)： https://www.nowcoder.com/school/schedule/9786 

 

 
 瑞芯微电子(即日起)： https://www.nowcoder.com/school/schedule/5236 

 

 
 速腾聚创(即日起)： https://www.nowcoder.com/school/schedule/12851 

 

 
 通达电气(即日起)： https://www.nowcoder.com/school/schedule/12858 
 

 
 克莱门特(即日起)： https://www.nowcoder.com/school/schedule/12853 
 

 
 重庆航空(即日起)： https://www.nowcoder.com/school/schedule/12852 
 

 
 施耐德电气(即日起)： https://www.nowcoder.com/school/schedule/2415 
 

 
 叠纸游戏(即日起)： https://www.nowcoder.com/school/schedule/1221 
 

 
 万物心选(即日起)： https://www.nowcoder.com/school/schedule/8532 
 

 
 德勤(即日起)： https://www.nowcoder.com/school/schedule/1094 
 

 
 哔哩哔哩(即日起)： https://www.nowcoder.com/school/schedule/935 
 

 
 4399(即日起)： https://www.nowcoder.com/school/schedule/768 
 

 
 携程(即日起)： https://www.nowcoder.com/school/schedule/153 
 

 
 度小满金融(即日起)： https://www.nowcoder.com/school/schedule/1059 
 

 
 竞技世界(即日起)： https://www.nowcoder.com/school/schedule/1179 
 

 
 阿里巴巴灵犀互娱(即日起)： https://www.nowcoder.com/school/schedule/12502 
 

 
 顺丰科技(即日起)： https://www.nowcoder.com/school/schedule/778 
 

 
 元戎启行(即日起)： https://www.nowcoder.com/school/schedule/2350 
 

 
 荣耀手机(即日起)： https://www.nowcoder.com/school/schedule/10394 
 

 
 佰维科技(即日起)： https://www.nowcoder.com/school/schedule/12839 
 

 
 埃科光电(即日起)： https://www.nowcoder.com/school/schedule/3037 
 

 
 豪威集团(即日起)： https://www.nowcoder.com/school/schedule/12837 
 

 
 万孚生物(即日起)： https://www.nowcoder.com/school/schedule/10175 
 

 
 中科院空天信息研究院(即日起)： https://www.nowcoder.com/school/schedule/12838 
 

 
 永航科技(即日起)： https://www.nowcoder.com/school/schedule/1058 
 

 
 昆仑万维(即日起)： https://www.nowcoder.com/school/schedule/183 
 

 
 震坤行(即日起)： https://www.nowcoder.com/school/schedule/2723 
 

 
 广联达(即日起)： https://www.nowcoder.com/school/schedule/981 
 

 
 远景智能(即日起)： https://www.nowcoder.com/school/schedule/783 
 

 
 安鼎睿(即日起)： https://www.nowcoder.com/school/schedule/8532 
 

 
 鹰角网络(即日起)： https://www.nowcoder.com/school/schedule/8679 
 

 
 闻泰科技(即日起)： https://www.nowcoder.com/school/schedule/2821 
 

 
 常发集团(即日起)： https://www.nowcoder.com/school/schedule/12824 
 

 
 满帮(即日起)： https://www.nowcoder.com/school/schedule/9140 
 

 
 基蛋生物(即日起- )： https://www.nowcoder.com/school/schedule/12816 
 

 
 素士科技(即日)： https://www.nowcoder.com/school/schedule/12817 
 

 
 禾赛科技(即日起)： https://www.nowcoder.com/school/schedule/2743 
 

 
 蒙牛(即日起)： https://www.nowcoder.com/school/schedule/2585 
 

 
 欧科云链(即日起)： https://www.nowcoder.com/school/schedule/7424 
 

 
 思瑞浦(即日起)： https://www.nowcoder.com/school/schedule/6938 
 

 
 声网(即日起)： https://www.nowcoder.com/school/schedule/2562 
 

 
 老虎集团(即日起)： https://www.nowcoder.com/school/schedule/987 
 

 
 小红书(即日起)： https://www.nowcoder.com/school/schedule/715 
 

 
 Garena(即日起)： https://www.nowcoder.com/school/schedule/1870 
 

 
 东方财富(即日起)： https://www.nowcoder.com/school/schedule/1056 
 

 
 GrowingIO(即日起)： https://www.nowcoder.com/school/schedule/662 
 

 
 帆软(即日起)： https://www.nowcoder.com/school/schedule/1857 
 

 
 恒生(即日起)： https://www.nowcoder.com/school/schedule/810 
 

 
 斗鱼(即日起)： https://www.nowcoder.com/school/schedule/701 
 

 
 吉比特(即日起)： https://www.nowcoder.com/school/schedule/760 
 

 
 货拉拉(即日起)： https://www.nowcoder.com/school/schedule/1119 
 

 
 tcl华星光电(即日起)： https://www.nowcoder.com/school/schedule/3050 
 

 
 中原银行(即日起)： https://www.nowcoder.com/school/schedule/2401 
 

 
 神策数据(即日起)： https://www.nowcoder.com/school/schedule/1084 
 

 
 好未来(即日起)： https://www.nowcoder.com/school/schedule/710 
 

 
 兴业数金(即日起)： https://www.nowcoder.com/school/schedule/8854 
 

 
 维信诺(即日起)： https://www.nowcoder.com/school/schedule/8130 
 

 
 泰隆银行(即日起)： https://www.nowcoder.com/school/schedule/2421 
 

 
 有赞(即日起)： https://www.nowcoder.com/school/schedule/764 
 

 
 搜狐(即日起)： https://www.nowcoder.com/school/schedule/148 
 

 
 锐明技术(即日起)： https://www.nowcoder.com/school/schedule/2124 
 

 
 理想汽车(即日起)： https://www.nowcoder.com/school/schedule/12240 
 

 
 多抓鱼(即日起)： https://www.nowcoder.com/school/schedule/3093 
 

 
 长江存储(即日起)： https://www.nowcoder.com/school/schedule/3117 
 

 
 完美世界(即日起)： https://www.nowcoder.com/school/schedule/160 
 

 
 莉莉丝游戏(即日起)： https://www.nowcoder.com/school/schedule/1648 
 

 
 图森未来(即日起)： https://www.nowcoder.com/school/schedule/801 
 

 
 搜狐畅游(即日起)： https://www.nowcoder.com/school/schedule/814 
 

 
 药明康德(即日起)： https://www.nowcoder.com/school/schedule/6675 
 

 
 虹软(即日起)： https://www.nowcoder.com/school/schedule/949 
 

 
 新浪微博(即日起)： https://www.nowcoder.com/school/schedule/812 
 

 
 海信集团(即日起)： https://www.nowcoder.com/school/schedule/1129 
 

 
 虹软(即日起)： https://www.nowcoder.com/school/schedule/949 
 

 
 奇安信(即日起)： https://www.nowcoder.com/school/schedule/2227 
 

 
 高途(即日起)： https://www.nowcoder.com/school/schedule/1065 
 

 
 达实智能(即日起)： https://www.nowcoder.com/school/schedule/3047 
 

 
 新和成(即日起)： https://www.nowcoder.com/school/schedule/12758 
 

 
 星宸科技(即日起)： https://www.nowcoder.com/school/schedule/3157 
 

 
 联想(即日起)： https://www.nowcoder.com/school/schedule/958 
 

 
 寒武纪(即日起)： https://www.nowcoder.com/school/schedule/1082 
 

 
 阿里巴巴(即日起)： https://www.nowcoder.com/school/schedule/134 
 

 
 平安产险科技中心(即日起)： https://www.nowcoder.com/school/schedule/2197 
 

 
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
 

 
 BIGO(即日起)： https://www.nowcoder.com/school/schedule/1019 
 

 
 百度(即日起)： https://www.nowcoder.com/school/schedule/139 
 

 
 全志科技(即日起)： https://www.nowcoder.com/school/schedule/5744 
 

 
 OPPO(即日起)： https://www.nowcoder.com/school/schedule/676 
 

 
 中科创达(即日起)： https://www.nowcoder.com/school/schedule/1156 
 

 
 SmartX(即日起)： https://www.nowcoder.com/school/schedule/2815 
 

 
 中望软件(即日起)： https://www.nowcoder.com/school/schedule/3186 
 

 
 传音控股(即日起)： https://www.nowcoder.com/school/schedule/2494 
 

 
 美团(即日起)： https://www.nowcoder.com/school/schedule/179 
 

 
 多益网络(即日起)： https://www.nowcoder.com/school/schedule/800 
 

 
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
 

 
 上汽大众(即日起)： https://www.nowcoder.com/school/schedule/1064 
 

 
 麒麟软件(即日起)： https://www.nowcoder.com/school/schedule/5572 
 

 
 TCL(即日起)： https://www.nowcoder.com/school/schedule/785 
 

 
 浙江大华(即日起)： https://www.nowcoder.com/school/schedule/948 
 

 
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
 

 
 
 
 
 知乎(8月22日网申截止)： https://www.nowcoder.com/school/schedule/963 

 

 
 乐狗科技(8月23日网申截止)： https://www.nowcoder.com/school/schedule/10538 
 

 
 百度(8月27日网申截止)： https://www.nowcoder.com/school/schedule/139 

 

 
 星环科技(8月30日网申截止)： https://www.nowcoder.com/school/schedule/1053 

 

 
 欢聚集团(8月31日网申截止)： https://www.nowcoder.com/school/schedule/167 

 

 
 铂力特(8月31日网申截止)： https://www.nowcoder.com/school/schedule/12886 
 

 
 地平线机器人(8月31日网申截止)： https://www.nowcoder.com/school/schedule/700 
 

 
 陌陌(8月31日网申截止)： https://www.nowcoder.com/school/schedule/180 

 

 
 海康威视(8月31日网申截止)： https://www.nowcoder.com/school/schedule/795 

 

 
 苏宁(8月31日网申截止)： https://www.nowcoder.com/school/schedule/796 
 

 
 

 
 

 
 

 
 

 
 

 
 

 

 
 笔试提醒：8月20日（今日）
 

 
 
 
 阿里巴巴 08月20日19:00 - 20:00
 

 
 芯耀辉 08月20日19:00 - 21:00
 

 
 腾讯 08月20日20:00 - 22:00
 

 
 

 
 笔试提醒：8月21日（明日）
 

 
 
 
 有赞 08月21日10:00 - 12:00
 

 
 网易 08月21日15:00 - 17:00
 

 
 趋势科技 08月21日19:00 - 20:30
 

 
 腾讯 08月21日20:00 - 22:00

 

 
 

 
 
 
 

 
 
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
 
 
 
 

 
 
 
 牛客 校招速报 | 及时 了解校招资讯 
 

 
 求职信息早知道，offer快人一步！

---

## 校招速报6.25|近期30家企业提前批网申汇总

来源：牛客网 ｜ 类型：面经 ｜ 发布：2021-06-25 ｜ [原文链接](https://www.nowcoder.com/discuss/353158038804701184)

前方预警： 

 21届 春招 补招，22届秋招、暑期实习的小伙伴们请注意，2021年 秋招及提前批战鼓已经正式敲响了 

 所以各位需要参加笔试的朋友们一定一定注意：看好自己投递公司的笔试时间！ 

 另外也要注意多 刷题 库，多看 面经 哟~ 

 
 

 听说，看 校招速报 又 回帖 的朋友们 

 面试都会 过过过！offer多多哟 ~[告辞] 

 网申提醒： 

 近期已开始网申的企业： 

 360(即日起)： https://www.nowcoder.com/school/schedule/157 博世(即日起)： https://www.nowcoder.com/school/schedule/1751 众安保险(即日起)： https://www.nowcoder.com/school/schedule/2101 三一重工(即日起)： https://www.nowcoder.com/school/schedule/3023 商汤科技(即日起)： https://www.nowcoder.com/school/schedule/802 诺瓦科技(即日起)： https://www.nowcoder.com/school/schedule/1100 联发科技(即日起)： https://www.nowcoder.com/school/schedule/1741 汇顶科技(即日起)： https://www.nowcoder.com/school/schedule/1001 SHEIN希音(即日起)： https://www.nowcoder.com/school/schedule/2639 美的(即日起)： https://www.nowcoder.com/school/schedule/913 Shopee(即日起)： https://www.nowcoder.com/school/schedule/1049 上汽大众(即日起)： https://www.nowcoder.com/school/schedule/1064 麒麟软件(即日起)： https://www.nowcoder.com/school/schedule/5572 TCL(即日起)： https://www.nowcoder.com/school/schedule/785 触宝(即日起)： https://www.nowcoder.com/school/schedule/1005 浙江大华(即日起)： https://www.nowcoder.com/school/schedule/948 旷视(即日起)： https://www.nowcoder.com/school/schedule/936 达能(即日起)： https://www.nowcoder.com/school/schedule/2963 一点资讯(即日起)： https://www.nowcoder.com/school/schedule/982 小米(即日起)： https://www.nowcoder.com/school/schedule/147 蔚来汽车(即日起)： https://www.nowcoder.com/school/schedule/961 英特尔(即日起)： https://www.nowcoder.com/school/schedule/650 拼多多(即日起)： https://www.nowcoder.com/school/schedule/732 华为(即日起)： https://www.nowcoder.com/school/schedule/239 乐鑫科技(即日起)： https://www.nowcoder.com/school/schedule/1986 先声药业(即日起)： https://www.nowcoder.com/school/schedule/6877 韶音科技(即日起)： https://www.nowcoder.com/school/schedule/4961 歌尔声学(即日起)： https://www.nowcoder.com/school/schedule/1067 京东方(即日起)： https://www.nowcoder.com/school/schedule/1244 京东(即日起)： https://www.nowcoder.com/school/schedule/151 

 

 

 近期即将截止网申的企业： 

 绿盟科技(6月26日网申截止 1 天后 )： https://www.nowcoder.com/school/schedule/956 普华永道(6月30日网申截止)： https://www.nowcoder.com/school/schedule/1786 

 

 

 笔试提醒：6月25日（今日） 

 无 

 笔试提醒：6月26日（明日） 

 无 

 

 笔试准备：历年校招真题练习 

 

 360(服务端开发)： https://www.nowcoder.com/test/30558139/summary 360(测试开发)： https://www.nowcoder.com/test/30558102/summary 商汤科技(Android开发)： https://www.nowcoder.com/test/11962573/summary 一汽大众(制动系设计)： https://www.nowcoder.com/test/22082999/summary Shopee(编程)： https://www.nowcoder.com/test/28761331/summary 浙江大华： https://www.nowcoder.com/test/42874/summary 旷视(算法研究员)： https://www.nowcoder.com/test/17764811/summary 触宝科技(客户端前端)： https://www.nowcoder.com/test/11330758/summary 小米(开发方向)： https://www.nowcoder.com/test/31126126/summary 英特尔(软件类研发)： https://www.nowcoder.com/test/283383/summary 拼多多(笔试编程)： https://www.nowcoder.com/test/30579184/summary 华为(研发编程)： https://www.nowcoder.com/test/1088888/summary 京东(算法)： https://www.nowcoder.com/test/16778566/summary 

 

 

 更多企业历年校招真题： https://www.nowcoder.com/contestRoom 面经 推荐：每日优质 面经 推荐 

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
 拼多多一二三面（Java暑期实习 已offer）： https://www.nowcoder.com/discuss/662330 京东数据分析工程师暑期实习面经： https://www.nowcoder.com/discuss/641139 京东方BOE 计算机视觉算法面经： https://www.nowcoder.com/discuss/591288 

 

 更多优质 面经 ： https://www.nowcoder.com/discuss?type=2&order=0 

 牛客 校招速报 ｜第一时间了解最新校招资讯 

 求职信息早知道，offer快人一步！

---
