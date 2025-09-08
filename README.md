# Awesome-Top10-RecSys-Papers


## 总结
要将不同模型推荐的论文按推荐次数排序，我们需要统计每个模型列表中出现的论文，并对它们进行计数。

以下是统计结果，其中，**“Gemini”**、**“Deepseek”**和**“Deepseek-1”**分别代表了三个不同的推荐模型。

### 推荐论文排序 (按推荐次数)

| 推荐次数  | 论文（模型）                                                                          | 推荐模型                         |
| ----- | ------------------------------------------------------------------------------- | ---------------------------- |
| **3** | **Matrix Factorization**                                                        | Gemini, Deepseek, Deepseek-1 |
| **3** | **BERT4Rec**                                                                    | Gemini, Deepseek, Deepseek-1 |
| **3** | **Wide & Deep**                                                                 | Gemini, Deepseek, Deepseek-1 |
| **2** | BPR                                                                             | Gemini, Deepseek-1           |
| **2** | Deep Neural Networks for YouTube Recommendations                                | Gemini, Deepseek-1           |
| **2** | MMoE                                                                            | Gemini, Deepseek-1           |
| **1** | FFM                                                                             | Gemini                       |
| **1** | DIN                                                                             | Gemini                       |
| **1** | LightGCN                                                                        | Gemini                       |
| **1** | Item-based Collaborative Filtering                                              | Deepseek, Deepseek-1         |
| **1** | Collaborative Filtering for Implicit Feedback Datasets                          | Deepseek                     |
| **1** | Neural Graph Collaborative Filtering                                            | Deepseek                     |
| **1** | Self-attentive Sequential Recommendation (SASRec)                               | Deepseek                     |
| **1** | Unbiased Offline Evaluation                                                     | Deepseek                     |
| **1** | A Contextual-Bandit Approach                                                    | Deepseek                     |
| **1** | Fairness in Recommendation Ranking                                              | Deepseek                     |
| **1** | Session-based Recommendations with RNN                                          | Deepseek-1                   |
| **1** | Deep Reinforcement Learning for List-wise Recommendations                       | Deepseek-1                   |
| **1** | Graph Convolutional Neural Networks for Web-Scale Recommender Systems (PinSage) | Deepseek-1                   |
| **1** | Causal Inference for Recommender Systems                                        | Deepseek-1                   |
| **1** | Recommendation as Language Processing                                           | Deepseek-1                   |

---

### 分析与总结

从推荐结果可以看出，以下三篇论文获得了所有模型的推荐，可以说是推荐系统领域的**核心必读**经典：

1. **Matrix Factorization**：奠定了现代推荐系统的基础，是协同过滤领域最重要的算法之一。
    
2. **Wide & Deep**：开创了浅层和深层模型结合的工业范式，影响了后续大量深度学习推荐模型的架构设计。
    
3. **BERT4Rec**：代表了将Transformer等NLP先进技术引入序列推荐领域的里程碑，是前沿研究的重要方向。
    

此外，**BPR**、**YouTubeDNN**和**MMoE**也得到了两个模型的推荐，它们分别在隐式反馈排序、工业界实践和多任务学习方面具有极高的代表性。这再次印证了这些论文在推荐系统领域的重要性和影响力。
## gemini
这是一个很有挑战性的问题，因为“最好”的标准很难定义。我们可以从几个维度来评估：开创性、影响力、在工业界的普及度，以及是否代表了某个重要技术方向的里程碑。

下面我为你列出了十篇在推荐系统领域具有里程碑意义的论文，它们涵盖了从经典到深度学习的多个重要阶段。

-----

### 1\. Matrix Factorization (2006)

  * **论文**：["Matrix factorization techniques for recommender systems"](https://www.google.com/search?q=https://dl.acm.org/doi/10.1109/ICDM.2006.126)
  * **作者**：Simon Funk (Netflix Prize)
  * **为什么重要**：在 Netflix Prize 大赛中大放异彩，使矩阵分解成为协同过滤的主流方法。它简洁高效，奠定了现代推荐系统算法的基石。

### 2\. BPR (2009)

  * **论文**：["BPR: Bayesian personalized ranking from implicit feedback"](https://arxiv.org/abs/1205.2618)
  * **作者**：Steffen Rendle 等
  * **为什么重要**：首次将**隐式反馈**（如点击、浏览）的推荐问题转化为**排序问题**，提出了基于成对比较的贝叶斯个性化排序（BPR）优化目标。这解决了当时隐式反馈数据难以处理的痛点。

### 3\. FFM (2015)

  * **论文**：["Field-aware factorization machines for CTR prediction"](https://www.google.com/search?q=https://dl.acm.org/doi/10.1145/2840794.2835261)
  * **作者**：Yuchin Juan 等
  * **为什么重要**：在 CTR 预估领域，FFM 考虑了\*\*特征域（field）\*\*的概念，为不同域的特征交互学习不同的权重，显著提升了模型的表达能力。是特征工程和交叉特征建模的经典之作。

### 4\. Wide & Deep (2016)

  * **论文**：["Wide & deep learning for recommender systems"](https://arxiv.org/abs/1606.07792)
  * **作者**：Heng-Tze Cheng 等 (Google)
  * **为什么重要**：**开创性地将浅层模型（Wide）和深度模型（Deep）结合**。Wide 部分负责记忆**共现特征**，而 Deep 部分负责**泛化**到新组合。这个框架成为工业界推荐系统的标准范式。

### 5\. DeepFM (2017)

  * **论文**：["DeepFM: A factorization-supported neural network for CTR prediction"](https://arxiv.org/abs/1703.04247)
  * **作者**：Huifeng Guo 等
  * **为什么重要**：将 FM 模型的**二阶特征交叉**与 DNN 模型的**高阶特征交叉**结合在一个端到端的网络中，实现了 Wide & Deep 同样的效果，但结构更简洁、训练更方便。是当时主流的 CTR 预估模型。

-----

### 6\. DIN (2018)

  * **论文**：["Deep interest network for click-through rate prediction"](https://arxiv.org/abs/1706.06978)
  * **作者**：Guorui Zhou 等 (阿里巴巴)
  * **为什么重要**：针对电子商务场景，提出了一种**注意力机制**。它不再对用户历史行为进行简单的平均，而是根据**当前目标商品**来动态加权用户历史行为，解决了兴趣多样性的问题。

### 7\. YouTubeDNN (2016)

  * **论文**：["Deep neural networks for youtube recommendations"](https://dl.acm.org/doi/10.1145/2959100.2959190)
  * **作者**：Paul Covington 等 (Google)
  * **为什么重要**：开创了**两阶段推荐系统**的工业范式：**召回**（Candidate Generation）和**排序**（Ranking）。这篇论文详细介绍了 YouTube 如何使用深度学习来构建一个大规模的视频推荐系统。

### 8\. LightGCN (2020)

  * **论文**：["LightGCN: Simplifying and powering graph convolution network for recommendation"](https://www.google.com/search?q=https://dl.acm.org/doi/10.1145/3397269.3398555)
  * **作者**：Xiangnan He 等
  * **为什么重要**：简化了图神经网络（GNN）在推荐系统中的应用。它去除了复杂的非线性变换，只保留了最核心的**邻居聚合**，在保证效果的同时大大提升了训练速度，使 GNN 在推荐领域更容易落地。

### 9\. BERT4Rec (2019)

  * **论文**：["BERT4Rec: Sequential recommendation with bidirectional encoder representations from transformer"](https://www.google.com/search?q=https://dl.acm.org/doi/10.1145/3292500.3392634)
  * **作者**：Fei Sun 等
  * **为什么重要**：将 **Transformer** 模型引入到**序列推荐**领域。它使用双向自注意力机制，能够同时考虑一个商品的前后文信息，从而更精准地预测用户行为，开启了序列推荐的新时代。

### 10\. MMoE (2018)

  * **论文**：["Modeling task relationships in multi-task learning with mixture-of-experts"](https://arxiv.org/abs/1804.07693)
  * **作者**：Jiaqi Ma 等 (Google)
  * **为什么重要**：提出了**多任务学习**的经典框架。它通过\*\*专家网络（Expert Networks）**和**门控网络（Gating Network）\*\*的组合，解决了多任务学习中任务之间冲突和负迁移的问题，被广泛应用于工业界同时优化多个目标（如 CTR 和 GMV）的场景。

## deepseek
当然！推荐系统领域有许多奠基性和开创性的论文。要选出“最好”的十篇是非常主观的，因为这取决于你关注的是**协同过滤的起源**、**深度学习的应用**、**序列推荐**还是**偏差与公平性**等方向。

因此，我将为你挑选出 10 篇在**影响力、开创性和代表性**上都无可争议的论文，并按照类别进行梳理，同时提供一些额外的“荣誉提名”。这份列表是任何推荐系统从业者和研究者都必须了解的“必读清单”。

---

### 一、基石与经典（奠定领域基础）

#### 1. 协同过滤的诞生：*Item-based Collaborative Filtering Recommendation Algorithms*
-   **作者**: Badrul Sarwar, George Karypis, Joseph Konstan, John Riedl
-   **会议**: WWW 2001
-   **为什么重要**： 这是**基于物品的协同过滤（Item-CF）** 的奠基之作。虽然 User-CF 更早被提出，但这篇论文系统地阐述了 Item-CF 的原理、优势（适用于用户数远大于物品数的场景）和详细的实现方案（相似度计算、加权汇总等）。直到今天，Item-CF 及其变种仍然是工业界最常用、最稳定可靠的算法之一。

#### 2. 矩阵分解的经典之作：*Matrix Factorization Techniques for Recommender Systems*
-   **作者**: Yehuda Koren, Robert Bell, Chris Volinsky
-   **期刊**: IEEE Computer 2009
-   **为什么重要**： 这是一篇**综述性教程**，但对推荐系统的影响巨大。它清晰地解释了如何将**矩阵分解（MF）** 技术应用于推荐系统，并介绍了包括偏置项（Bias）、SVD++在内的核心改进。它是理解现代推荐模型基础的最佳入门材料，几乎所有推荐系统课程都会引用这篇论文。

#### 3. 隐式反馈的里程碑：*Collaborative Filtering for Implicit Feedback Datasets*
-   **作者**: Yifan Hu, Yehuda Koren, Chris Volinsky
-   **会议**: ICDM 2008
-   **为什么重要**： 现实中的用户行为（点击、浏览、购买）大多是**隐式反馈**（Implicit Feedback），它与显式评分（Explicit Rating）有很大不同。这篇论文提出了一个优雅的加权矩阵分解模型来处理隐式反馈数据，其核心思想（对未观察到的交互进行负采样并赋予较低置信度）影响了后续无数模型。

---

### 二、深度学习时代（推动领域变革）

#### 4. 深度推荐模型的雏形：*Wide & Deep Learning for Recommender Systems*
-   **作者**: Heng-Tze Cheng, Levent Koc, et al. (Google)
-   **会议**: DLRS 2016
-   **为什么重要**： 这篇论文提出了著名的 **Wide & Deep 模型**，其“记忆（Memorization）”与“泛化（Generalization）”相结合的设计思想极为深刻。Wide 部分（线性模型）负责记忆历史行为的特征组合，Deep 部分（神经网络）负责泛化未出现过的特征组合。这个框架被工业界广泛采用，成为了构建排序模型的标准范式。

#### 5. 图神经网络与推荐的结合：*Neural Graph Collaborative Filtering*
-   **作者**: Xiang Wang, Xiangnan He, et al.
-   **会议**: SIGIR 2019
-   **为什么重要**： 这篇论文将**图神经网络（GNN）** 的思想引入推荐系统，提出了**NGCF**模型。它不再将协同信号（用户-物品交互）仅仅视为静态的矩阵，而是将其构建成图结构，通过消息传递机制显式地编码高阶连通性，极大地提升了表征学习的能力。它开启了 GNN 用于推荐的研究热潮。

#### 6. 自注意力序列推荐：*Self-attentive Sequential Recommendation*
-   **作者**: Wang-Cheng Kang, Julian McAuley
-   **会议**: ICDM 2018
-   **为什么重要**： Transformer 架构在 NLP 领域取得巨大成功后，这篇论文将其巧妙地应用于**序列推荐**任务。提出的**SASRec**模型使用自注意力机制（Self-Attention）来捕捉用户行为序列中的长期依赖和动态兴趣，结构简单却非常有效，成为了序列推荐的标杆模型。

---

### 三、前沿与思考（解决核心问题）

#### 7. 纠偏与因果：*Unbiased Offline Evaluation of Recommender Systems*
-   **作者**: Olivier Chapelle, Thorsten Joachims, et al.
-   **会议**: WSDM 2012 (and subsequent work on Inverse Propensity Scoring)
-   **为什么重要**： 推荐系统的离线评估充满**偏差**（Position Bias, Selection Bias 等），评估结果往往与线上效果不符。这篇论文系统性地介绍了如何使用**逆倾向分数（IPS）** 来纠正在评估中的点击位置偏差，为如何更科学地评估模型奠定了基础，也引出了因果推断在推荐中的应用。

#### 8. 探索与利用（EE）的经典：*A Contextual-Bandit Approach to Personalized News Article Recommendation*
-   **作者**: Lihong Li, Wei Chu, John Langford, Robert Schapire
-   **会议**: WWW 2010
-   **为什么重要**： 这篇论文将**上下文多臂老虎机（Contextual Bandit）** 框架应用于新闻推荐，完美地解决了推荐系统中的**探索与利用（Exploration & Exploitation）** 困境。LinUCB 算法及其思想是构建在线学习推荐系统的核心，直接影响了很多公司的决策系统设计。

#### 9. 推荐系统中的公平性：*Bias and Debias in Recommender System: A Survey and Future Directions*
-   **作者**: Jiawei Chen, Xiang Wang, et al.
-   **会议**: TKDE 2023 (Survey)
-   **为什么重要**： 虽然这是一篇较新的综述，但它全面地总结了推荐系统中存在的各种**偏差**（曝光、性别、流行度等）以及**去偏（Debias）** 方法。选择这篇综述而非单篇论文，是因为它为你提供了一个完整的路线图，帮助你理解这个至关重要且热门的研究方向。

#### 10. 下一代序列推荐：*BERT4Rec: Sequential Recommendation with Bidirectional Encoder Representations from Transformer*
-   **作者**: Fei Sun, Jun Liu, et al.
-   **会议**: CIKM 2019
-   **为什么重要**： 将 BERT 的“双向编码”和“掩码语言模型（MLM）”训练方式引入序列推荐。BERT4Rec 通过预测序列中被掩码的物品来进行训练，能更好地捕捉用户行为序列中的上下文信息，性能显著超越了之前的单向模型（如 SASRec），代表了预训练思想在推荐中的应用。

---

### 荣誉提名（同样极其重要）

-   **协同过滤概念提出**: *GroupLens: An Open Architecture for Collaborative Filtering of Netnews* (Resnick et al., CSCW 1994) - 最早的 CF 系统之一。
-   **FM 模型**: *Factorization Machines* (Steffen Rendle, ICDM 2010) - 融合了 MF 和 SVM 的优势，能高效处理高维稀疏特征，是 CTR 预测的经典模型。
-   **NCF 框架**: *Neural Collaborative Filtering* (Xiangnan He et al., WWW 2017) - 用神经网络代替内积来模拟用户-物品交互，证明了神经网络在 CF 任务上的优势。
-   **YouTube 推荐**: *Deep Neural Networks for YouTube Recommendations* (Covington et al., RecSys 2016) - 工业界推荐系统的典范论文，详细介绍了 YouTube 的两阶段（召回+排序）深度推荐系统架构。
-   **强化学习推荐**: *Top-K Off-Policy Correction for a REINFORCE Recommender System* (Minmin Chen et al., RecSys 2019) - 谷歌将强化学习成功应用于大规模推荐系统的实践。

### 如何阅读建议

1.  **初学者**：从 **2 (MF 教程) -> 1 (Item-CF) -> 3 (隐式反馈)** 开始，建立基础认知。
2.  **从业者**：必读 **4 (Wide&Deep) -> 6 (SASRec) -> 8 (Bandit)**，这些对工业界实践有直接指导意义。
3.  **研究者**：需要通读全部，并重点关注 **5 (NGCF) -> 10 (BERT4Rec) -> 7 (纠偏) -> 9 (公平性)**，这些是当前的研究热点。

希望这份列表能为你提供一份优质的阅读指南！


## deepseek-1
以下是推荐系统领域最具影响力的10篇经典论文，涵盖基础算法、深度学习和前沿方向，按发表时间排序：

---

### **1. 协同过滤奠基之作**
- **论文**: *Item-based Collaborative Filtering Recommendation Algorithms* (2001)  
  **作者**: Badrul Sarwar 等  
  **贡献**: 提出基于物品的协同过滤（ItemCF），解决用户CF的数据稀疏性问题  
  **公式**: $$ sim(i,j) = \frac{\sum_{u \in U}(r_{u,i} - \bar{r}_i)(r_{u,j} - \bar{r}_j)}{\sqrt{\sum_{u \in U}(r_{u,i} - \bar{r}_i)^2} \sqrt{\sum_{u \in U}(r_{u,j} - \bar{r}_j)^2}} $$

---

### **2. 矩阵分解经典**
- **论文**: *Matrix Factorization Techniques for Recommender Systems* (2009)  
  **作者**: Yehuda Koren  
  **贡献**: 系统阐述SVD、SVD++等矩阵分解方法在推荐中的应用  
  **公式**: $$ \min_{p,q} \sum_{(u,i) \in K} (r_{ui} - p_u^T q_i)^2 + \lambda(\|p_u\|^2 + \|q_i\|^2) $$

---

### **3. 隐式反馈建模**
- **论文**: *BPR: Bayesian Personalized Ranking from Implicit Feedback* (2009)  
  **作者**: Steffen Rendle 等  
  **贡献**: 提出基于贝叶斯的成对排序损失函数  
  **公式**: $$ \ln p(\Theta | >_u) \propto \ln p(>_u | \Theta) p(\Theta) $$

---

### **4. 深度学习开端**
- **论文**: *Deep Neural Networks for YouTube Recommendations* (2016)  
  **作者**: Covington 等 (Google)  
  **贡献**: 首次将深度神经网络应用于工业级推荐系统（YouTube）  
  **架构**: 两塔模型（召回+排序） + 负采样策略

---

### **5. 序列建模突破**
- **论文**: *Session-based Recommendations with Recurrent Neural Networks* (2016)  
  **作者**: Hidasi 等  
  **贡献**: 使用GRU建模用户会话序列，解决冷启动问题  
  **公式**: $$ h_t = \text{GRU}(v_t, h_{t-1}) $$

---

### **6. 强化学习应用**
- **论文**: *Deep Reinforcement Learning for List-wise Recommendations* (2018)  
  **作者**: Zheng 等  
  **贡献**: 将推荐建模为马尔可夫决策过程（MDP）  
  **框架**: $$ Q(s,a) = \mathbb{E}[r + \gamma \max_{a'} Q(s',a')] $$

---

### **7. 图神经网络**
- **论文**: *Graph Convolutional Neural Networks for Web-Scale Recommender Systems* (2018)  
  **作者**: Ying 等 (Pinterest)  
  **贡献**: 提出PinSage，首次将GCN应用于超大规模推荐  
  **公式**: $$ h_v^{(l)} = \sigma(W \cdot \text{AGGREGATE}(h_u^{(l-1)}, \forall u \in N(v))) $$

---

### **8. 多任务学习**
- **论文**: *MMoE: Modeling Task Relationships in Multi-task Learning* (2018)  
  **作者**: Ma 等 (Google)  
  **贡献**: 提出多门控混合专家网络，优化多目标推荐  
  **结构**: $$ y^k = \sum_{i=1}^n g^k_i(x) f_i(x) $$

---

### **9. 因果推理推荐**
- **论文**: *Causal Inference for Recommender Systems* (2020)  
  **作者**: Saito 等  
  **贡献**: 提出反事实推理框架解决曝光偏差问题  
  **公式**: $$ \tau = \mathbb{E}[Y(1) - Y(0)] $$

---

### **10. 大语言模型推荐**
- **论文**: *Recommendation as Language Processing* (2022)  
  **作者**: Geng 等 (Microsoft)  
  **贡献**: 将推荐任务重构为自然语言生成问题  
  **方法**: $$ p(R|U,I) = \prod_{t=1}^T p(w_t|w_{<t},U,I) $$

---

### 其他重要方向（Honorable Mentions）
- **冷启动**: *DropoutNet: Addressing Cold Start in Recommender Systems* (2017)  
- **公平性**: *Fairness in Recommendation Ranking* (2019)  
- **跨域推荐**: *Cross-domain Recommendation via Deep Domain Adaptation* (2020)

建议通过 [arXiv](https://arxiv.org/) 或 [ACM Digital Library](https://dl.acm.org/) 获取完整论文。需要具体某篇的详解可告知我~
