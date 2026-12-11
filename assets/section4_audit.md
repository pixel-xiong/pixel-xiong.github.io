# 第 4 节正文审计意见

依据：第三部分的数字出处表，第四、五部分，第 3.3 小节的编码依据，以及之前读书笔记里记过的几篇（Hybrid LLM，Minions，HybridFlow，EcoAgent，PAPILLON，Rescriber，CE-CoLLM，PrivacyRestore）。其余论文没有读原文。

## 一、总体评价

结构和框架第三版一致：按方法家族分段，每段写明决策机制，结论有例外，证据现状不超过三个数字。正文里的数字和第三部分的出处表逐条对得上；我笔记里记过的几篇（Minions，HybridFlow，EcoAgent，CE-CoLLM，Rescriber，Hybrid LLM）也都一致。几处"约三分之一""约三分之二"的换算我验过（0.65，0.33，0.34，0.33），都没有问题。证据现状里的数字和框架阶段的统计一致，ProSan 合并后的 50，44，16 也对得上。

需要改的主要有四类：4.4 开头一句和统计不符；有几个数字不是取自论文的表格；有几处没有出处的量词；PrivacyRestore 被放在了一个和它的做法不符的描述下。

## 二、和出处或统计不一致的地方（问题 1）

1. **4.4 开头 "Most process every request locally and then send it, so that ... a cloud model receives every request"。** 第四部分的家族表里，这一组 71 篇，带 ‡ 的只有 35 篇，不到一半；静态分配倒是 54 篇，是多数。建议改为：*Most use static assignment, and in about half of them a cloud model receives every request.* 同一段的 *Works in this group protect content on the local side before anything is sent* 也太绝对了：这一组里有 3 篇攻击或测量研究和 8 篇"其他"（没有保护机制），PrivacyRestore 的恢复也是在服务端做的。建议改成 *Most works in this group protect content before it is sent*。
2. **协同保护一段的首句不适合 PrivacyRestore。** 首句是 *A model is split so that the client runs the embedding and a few layers*，但按我的笔记，PrivacyRestore 是客户端删掉隐私片段，服务端推理时用向量把信息补回来，并没有按层切分模型。建议把它从这句的列举里拿出来，单独用半句写：*PrivacyRestore removes private spans on the client and has the server restore their information during inference*。
3. **3.3 节和 4.1 对 Jang and Morabito 的说法有冲突。** 3.3 节把它当作"规则或优化"的代表例子（超出边缘容量就转云端）；4.1 却说它 "does not design the assignment"，只是模拟了一个策略。读者先在 3.3 节看到它被当作典型，到 4.1 又读到它其实没设计分配，会觉得矛盾。建议 3.3 节换一个真正设计了规则的例子（比如 LL-CEIoT 的贪心调度，或 SplitLLM 已经在用），或者把 3.3 节那句改成 *a simulated policy that redirects ...*。
4. **"HybridFlow is the main exception to static assignment"。** 按家族表，任务分解这一族 11 篇里，静态 8 篇，规则 3 篇，学习 1 篇，云端 1 篇；PICE 就在同一段里，记的是云端决定。建议改成 *Exceptions include PICE, where the cloud model decides, and HybridFlow, where ...*。另外，"a locally planned graph" 里的"本地规划"，我的笔记里没有记录，要确认出处。
5. **"Delegation and supervision by a cloud agent" 写的是 "the mechanism is planning or verification by the cloud model"。** 家族表里这一族 5 篇，有 2 篇是静态分配。建议加上 *in most works of the family*。

## 三、数字不是取自表格（违反作者要求"数字取自论文的表格"）

1. **Zhu et al.：** 83% 到 95%，约四分之一，出处是 Figure 3(b)，是从图上读出来的。要么改用论文表格里的数，要么在正文写成 *about*，并在审计材料里注明是从图上读的。
2. **ProSan：** 96% 和 0.4% 到 2.3%，出处写的是"表格正文没有在提取文本里，数字取自描述表格的正文"。现在引用的是 TIFS 正式版，要对照正式版的表格确认一次。
3. **Delegent：** 出处写的是"编码结果表"，不清楚是论文里的表还是我们自己的表。如果是我们自己整理的，要换成论文里的表格位置。

## 四、没有出处的量词和说法

1. **4.2 的 "no work of the family evaluates what an observer of them can learn"。** 这是一个全称判断，要用统计确认：按层切分这一族 12 篇里，测了隐私的是不是 0 篇。如果不是 0，就改成 k of N。
2. **4.2 的 "attacks on such representations reconstruct most of the input"** 和 **4.4 的 "reconstruction of the prompt from activations is nearly exact"。** 这两处量词都不在第三部分的出处表里。建议给出论文表格里的数字（比如重建的 token 准确率），或者把量词去掉，只说"能重建出输入"。
3. **4.1 的 "13 report cost in monetary terms, most often counting cloud charges only"。** 后半句的 "most often" 要有统计支持（比如这 13 篇里有多少篇没算本地成本），否则删掉。
4. **4.2 的 "although the links are in most cases emulated or simulated"。** 同样要有统计支持。提取表里如果没有"网络是真实的还是模拟的"这一项，这半句就删掉。

## 五、四条定性结论（问题 2）

1. **4.1 的 "keep task quality close to, and in most cases slightly below, that of the cloud-only configuration"。** 和同一段里 Hybrid LLM 质量最多下降 13.8% 的说法有冲突，13.8% 不算 "close to"。建议改成 *within a few points of the cloud-only configuration in most reported settings, with larger losses when the local model is much weaker (up to 13.8% for one model pair)*。
2. **4.4 本地保留那半句没有交代例外。** 第五部分写了例外（一篇低于纯本地，两篇高于纯云端基线），正文却写成 "score above the local model alone and below a cloud model"，没有限定。建议加上 *in most reported settings*。
3. **4.4 的 "the settings with the lowest exposure are those with the largest loss in quality"。** 这应该是指每篇论文内部的权衡曲线，不是跨论文的比较。建议写成 *within each work, the settings with the lowest exposure ...*，和第 4 节开头"不能跨论文比较"的说法保持一致。
4. 4.2 和 4.3 的结论都有例子支撑，例外也交代了，强度合适。

## 六、篇幅和写法（问题 3，4，5）

1. **篇幅：** 4.1 约 650 词，4.2 约 600 词，4.3 约 800 词，4.4 约 750 词，大致均衡。4.3 最长，因为多了委派和对比研究两段，可以接受。
2. **只罗列、没有比较的地方：** 4.1 的可借鉴一段是七篇工作一句一个排下来的。建议按信号来源归一下类：打分器或路由器是另外训练的（FrugalGPT，RouteLLM），还是用回答模型自己的信号（AutoMix，一致性，置信度 token），这样就有比较了，也和 3.3 节的"学习"和"本地评估"对应上。
3. **Ask Without Telling 只写了 "a related design is"。** 它的做法很有特点（把任务改写成另一个领域的等价问题，让云端猜不出意图），用半句话说明，比只写"相关"更有信息量。
4. **四个小节都用 "As to evidence," 开头。** 建议改成 *Of the 53 works in this group, ...* 这样的写法，直接用数字开头。
5. **证据现状选的数字合适**：每小节两到三个，而且都是这一组最有区别性的指标（硬件，网络，隐私测量）。

## 七、参考文献

1. **zhang2026auditing 的 DOI 格式错了。** 现在写的是 `10.18653/2026.findings-emnlp.783`，ACL Anthology 的 DOI 格式是 `10.18653/v1/2026.findings-emnlp.783`。
2. 没有 Crossref 记录的 8 篇会议论文，你已经列了要核对，处理是对的。
3. 正文新引用了 29 篇，按作者要求都要本人读过。第七部分已经列了这一项。

## 八、改动清单

1. 4.4 开头两句按统计改（第二节第 1 条）。
2. PrivacyRestore 从按层切分那句里拿出来（第二节第 2 条）。
3. Jang and Morabito 在 3.3 节和 4.1 的说法统一（第二节第 3 条）。
4. HybridFlow 那句改成列出几个例外；委派一族加 "in most works"（第二节第 4，5 条）。
5. Zhu，ProSan，Delegent 的数字要回到论文的表格核对（第三节）。
6. 四处量词要有出处，没有就删（第四节）。
7. 4.1 和 4.4 的结论按第五节改。
8. 4.1 的可借鉴一段按信号来源归类；Ask Without Telling 补半句（第六节第 2，3 条）。
9. 改 zhang2026auditing 的 DOI（第七节第 1 条）。
