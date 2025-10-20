![image-20251019153635747](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019153635747.png)

## 研究背景:

### 1:

​	首先，IPM元素的修改在帧内预测过程中会迅速累积，导致失真累积效应。这种现象导致隐写术中的实际成本与设计成本之间存在偏差，无法准确描述封面的最优修改概率。

### 2:

​	研究人员尚未分析基于再压缩校准的ipm域隐写分析特征有效工作的根本原因。

## 解决方案：

### 	针对问题1：

​	通过分析相邻视频块的IPM预测方向，将水平耦合和垂直耦合的IPM分组为联合覆盖组，将剩余的IPM分组为独立覆盖组。该方法减轻了IPM修正引起的畸变累积效应。

### 	针对问题2：

​	从多个角度对视频再压缩过程中的信号恢复现象进行了建模。通过对这一现象进行建模，阐明了基于再压缩校准的隐写分析检测特征的底层机制。最后，提出了一种再压缩空间中的IPM优先级保持策略(IPM-PP)，该策略将三元隐写状态与再压缩空间中的IPM选择优先级相结合。通过动态更新代价，使隐写过程更贴近最优选择性，从而减轻了隐写视频的信号恢复特征，提高了算法的整体安全性。

## 主要贡献总结如下:

\1. 视频信号恢复现象分析:通过对视频信号失真的分析和残差的预测，探讨视频信号恢复的根本原因。这为所提出方案的设计提供了坚实的理论基础。 

\2. IPM保持优先级策略:引入IPM-PP策略指导成本修正和分解隐写画面。该策略确保了隐写状态变化与再压缩空间中的最优选择性一致，有效地减少了视频信号的恢复，并最大限度地减少了隐写过程中的分布差异。

## 信号恢复问题

信号失真∆S可以表示为

![image-20251019155306484](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019155306484.png)

![image-20251019154950968](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019154950968.png)



​	由于原始视频信号So与重构信号Sorec之间的信号失真最小，即So≈Sorec，因此再压缩前后的参考信号也几乎相同。因此，在再压缩编码过程中，第二次编码的最优IPM倾向于选择与第一次编码的最优IPM相同或相似的IPM。在本文中，这种现象被称为视频信号恢复。

​	由于视频信号的恢复，在重压缩过程中，原始视频和隐去视频的IPM值都倾向于恢复到原始IPM值。可以将其用于隐写分析检测。

​	再编码过程中，第二次再编码产生的预测误差e可以表示为输入视频信号Sorec与预测视频信号Spre(x)2之间的L1误差，定义为

![image-20251019155546207](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019155546207.png)

​	再压缩编码过程中，当第二个预测像素值s(x)pre2 (i)，J)更接近原始信号so(i, J)时，预测误差e趋近于零。由于编码器在第一次编码过程中已经确定IPMbest1为相对最优的预测模式，预测误差e最小，因此在第二次预测过程中选择IPMbest1进行帧内预测，预测误差e也相对最小。因此，在再压缩编码过程中，第二编码的最优IPM倾向于选择与第一编码的最优IPM相同的IPM。

### 文章中要做的就是：

​	减轻视频信号在再压缩过程中的恢复趋势，以保持这些特征分布变化，从而增强对基于再压缩的检测特征的抵抗力。

​	隐写修改方向应与再压缩空间中RD值相对较小的IPM方向对齐。这种方法通过引导修改更有利于再压缩过程的IPM来增强隐写的不可检测性，这被称为IPM优先级保持策略。

#### 仿真实验测试猜想

- **视频序列**：使用论文 Table III 列出的 HEVC 标准测试序列（包含多种分辨率与场景）。
- **编码器**：x265（paper 明确使用开源 x265）。
- **编码参数（本实验）**：QP = 20，GOP = 10（结构 IPP...P），仅在 **I-frames** 上做 IPM 修改。嵌入率 payload = **0.1**（bit per cover IPM）。修改幅度受限为 ±1（ternary，±1 LSB）。fileciteturn4file0

------

#### 三种 ±1 LSB 模式的精确定义（如何选择 +1 / −1）

论文把“±1 LSB”作为在 IPM 域里只允许把当前 IPM 改成相邻候选（+1 或 −1）的一种受限嵌入策略。三种模式如下（图 1 与正文描述）：

1. **random mode（随机）**：当某个位置需要翻位（embed bit），在 +1 与 −1 两个可能方向中以 50%:50% 随机选择其中一个进行修改。
2. **positive mode（顺向/优先方向）**：在“重压缩空间”里先对候选方向进行评估；如果某一侧（例如 +1 对应的 IPM）在重压缩空间中的 RD 更小（即编码器重压缩时更偏好它），那么 **始终选择该偏好的方向**（100% 选择 RD 更小的一侧）。这是 IPM-PP 的关键思想在实验中的直接体现。
3. **negative mode（反向）**：与 positive 相反，**始终选择重压缩空间里 RD 更大的那一侧**（即刻意反着编码器的偏好去改）。用于对照。

**注意：**举例说明（若当前 cover IPM 为 15，重压缩后候选 IPM 排序为 {16,...,14,...,15}），positive 会选 16（优先方向），negative 会选 14，random 随机在 14/15 选一个。

------

#### 衡量差异与检测：KL divergence、libSVM、t-SNE

- **KL divergence（Kullback–Leibler）**：论文计算 **原始（cover）特征分布与 stego 特征分布之间的 KL 散度**，用于量化两者统计差异（KL 越小表示分布越接近）。他们报告了三种模式对应的 KL：**random = 0.0087**, **positive = 0.0071**, **negative = 0.0106**。
- **分类实验（libSVM）**：用 libSVM（RBF kernel）把 IPMC 特征分为 cover / stego，训练/测试划分为 **3:1**（论文在这个验证里用了该划分），检测准确率 ACC 作为衡量指标（越低越好）。三模式下的 ACC 分别为：**random = 81.30%**, **positive = 76.97%**, **negative = 87.47%**。论文还用 t-SNE 可视化低维嵌入图，展示 positive 的 stego 特征分布更靠近 cover。

### 测试结果符合猜想预期，建立整体框架：

![image-20251019161023676](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019161023676.png)

#### 流程上是：

输入视频 → 预测模式提取（IPM map） → 区分独立通道/联合通道 → 修正代价（考虑重压缩空间） → 建立联合代价矩阵 → STC 嵌入 → 得到隐写视频 → 提取恢复消息。

#### 详细解释：

##### 	通道划分过程：

##### (A) 预测方向基础的 Cover Channel Partition（Algorithm 1）

![image-20251019163429629](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019163429629.png)

**目的**：IPM 的修改会在预测链条上传播（即修改某个块的 IPM 会影响被其预测的相邻块）。为了避免“失真累积”并对这种传播建模，作者根据 IPM 的预测方向把强相关的相邻块配对为 joint groups，其余为 separated。这样就可以针对“对单元修改”和“成对修改”分别设计更合适的成本策略（分开处理降低累积误差、提高成本建模准确性）。

**主要规则（直观）**：

- 读取 I-frame 所有 IPM（集合 U），每个 IPMi 有对应的 CU 类型 ti（包括 partition & size）。
- 观察 IPM→i（右侧块的 IPM）与 IPM↓i（下方块的 IPM）的预测方向索引（图 4 给出 35 个 IPM 的方向映射）。
  - 若右侧块的预测模式属于“从左预测”集合（索引 0–17），说明右块以左块为参考 → 将 (IPMi, IPM→i) 归为联合组 J。
  - 若下方块的预测模式属于“从上预测”集合（索引 18–34），则 (IPMi, IPM↓i) 归为联合组。
  - 其余则为单独的 separated S。详见 Algorithm 1 与 Fig.5 的示意。

------

##### (B) Cost Revision（分离组 S）——式(8),(9),(10)

##### 1. 初始 steganographic cost（式 8）

定义每个单元（cover element）在两种修改方向下的**相对 RD 变化**：
$$
[
 \rho^{\pm}_i = \frac{|RD^{s}_i - RD^{o}_i|}{RD^{o}_i}
 ]
$$
 其中 (RD^{o}_i) 是原始 IPM 在给定（重编码）条件下的 RD，(RD^{s}_i) 是将 IPM 改为 +1 或 −1 后对应的 RD。这是一个**相对变化比**：把该 IPM 改动后 RD 的绝对变化除以原来的 RD，衡量改动对 RD 的影响强弱。值越大表示该改动在编码/画质/码率上代价越高。

##### 2. 用 recompression 优先级修正成本（式 9、10）

作者引入 θi（优先级差）：
$$
[
 \theta_i = \operatorname{idx}(IPM^{-}_i) - \operatorname{idx}(IPM^{+}_i)
 ]
$$
 即在重压缩空间里，-1 方向对应 IPM 的排序索引减去 +1 方向对应 IPM 的索引差；索引代表“优先级/排序”（越小或越特定方式代表越偏好，论文用 idx 表示在 recompression 排序的位置）。
$$
基于 θi，用指数修正：
 [
 \rho'^{-}_i = \rho^{-}_i \cdot e^{,|\theta_i|\cdot \operatorname{sgn}(\theta_i)},\qquad
 \rho'^{+}_i = \rho^{+}_i \cdot e^{,|\theta_i|\cdot \operatorname{sgn}(-\theta_i)}.
 ]
$$
 **解释**：

- 若 θi < 0（重压缩更偏好 −1 方向）→ sgn(θi) = −1，因而 (e^{|\theta_i|\cdot(-1)} < 1)，使得 ρ'^{-}_i 降低（更“便宜”），同时 ρ'^{+}_i 被放大；这会在后续的概率化嵌入中优先选择 −1，顺应重压缩偏好，从而减少重压缩时被纠正的概率。反之亦然。fileciteturn5file8



------

##### (C) Cost Decomposition（联合组 J）与 DMF（式 11–14，表 I/II）

令每个二元 joint group 
$$
(C_i = (IPM_{i,1}, IPM_{i,2}))
$$
每个元素有三态 ({-1,0,+1})，因此每对共有 (3\times3 = 9) 联合状态，联合失真表示为 
$$
(\rho^*_i(l,r))
$$
其中 
$$
(l,r \in {-1,0,+1})
$$

#####  联合失真建模（式 12）

论文给出：
$$
[
 \rho^**i(l,r) = \tau\big(IPM*{i,1}+l,; IPM_{i,2}+r\big);\cdot;(\rho_{l,i,1} + \rho_{r,i,2})
 ]
$$
 即先把两元素各自的单元成本相加（ρli,1 + ρri,2），再乘以一个调制因子 τ，对某些组合做放大或缩小（非加性行为）。

![image-20251019163608277](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019163608277.png)

提出了一种基于IPM-PP准则的动态调制因子。该因子可适应跨关节覆盖组的不同再压缩空间。它根据速率失真特性实现了不同的三元隐写修改方向效果。最终在隐写结果中促进了更多正向的修改模式。	

由于IPM-PP与IPM的RD值密切相关，其RD值直接反映了IPM的再压缩稳定性。因此，我们将隐码IPM IPMi,js在再压缩空间中的方向聚合定义为

![img](file:///C:\Users\86151\AppData\Local\Temp\ksohtml6264\wps1.png)

DARS：directional aggregation in recompression space 的缩写（论文用该量衡量某个候选状态在 recompression 空间的“稳定性/优先级”）。

![image-20251019164031391](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019164031391.png)

τ 被选为两个对应 RD 对数的乘积：这样可以把两边在 recompression 下的稳定性（RD 的大小）耦合起来。

##### 可以得到最优联合修改概率：

![image-20251019164134535](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019164134535.png)

![image-20251019164210183](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019164210183.png)

代价越低的状态被赋予越高的概率。分母是归一化（所有 9 个状态）。该概率分配是后续用 STC 等编码方法分配修改的目标分布



##### 接下来，将最优联合修改概率分解为边际概率和条件概率。推导出IPMi,1和IPMi,2的嵌入失真值。过程如下：

##### 由于在双层 STC 的实现里，可以先按照边缘分布对第一个元素进行编码嵌入（第一层），然后基于第一层的实际嵌入结果对第二元素按条件概率继续编码（第二层）。

![image-20251019164348173](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019164348173.png)

##### 把概率换回“等效代价”：

![image-20251019164506276](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019164506276.png)

若 π1(i)(l)\pi_1^{(i)}(l)π1(i)(l) 很小（不希望修改为 l），那么 ln⁡(π1(0)/π1(l))\ln(\pi_1(0)/\pi_1(l))ln(π1(0)/π1(l)) 会很大，表示高代价；反之若概率接近 0 状态，则代价小。通过这种对数映射可以把概率目标转换成 STC 所需的代价输入。

##### STC第一层处理完，得到第二层的条件概率：

![image-20251019165227916](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019165227916.png)

依旧转化为代价：

![image-20251019165250585](C:\Users\86151\AppData\Roaming\Typora\typora-user-images\image-20251019165250585.png)

最后，得到了第二覆盖组的联合分解代价，并通过双层STCs嵌入秘密信息。