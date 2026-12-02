# 你好，我是 hedaol223 👋

量子计算 × 机器学习方向研究者。

## 🔬 当前方向

- **SPQC混合采样框架**：SPQC快速全局采样 + coupled MCMC精确去偏，
  面向大规模 Boltzmann 机 / Ising 模型平衡采样
  （开物量子开发者社区"揭榜挂帅"课题承接中）
- 正在精读课题指定文献：UCD (ICLR 2020)、Local Mode Init (ICML 2023)、
  PTT (ICLR 2025)、CIM采样 (PRR 2022) 等

## ✅ 量子开发者资质

- 玻色量子 · 量子算法开发者考核 ✔
- 玻色量子 · 量子AI开发者认证 ✔
- 持有 SPQC-550 / SPQC-1000 真机算力配额

## 💼 行业背景

- 曾就职于 Web3 数字金融基础设施公司（RWA 方向）
- 酒店创业者，自筹资源支撑长期研究投入
- 基于 Kaiwu-PyTorch-Plugin 的 SPQC + 耦合 MCMC 混合采样模块开发｜算法工程 / PyTorch 插件开发｜Python 3.10 · PyTorch · Kaiwu SDK · UCD · RBM/BM
面向大规模 Ising/玻尔兹曼机平衡采样瓶颈，在 KPP 框架内开发"SPQC 快速全局探索 + UCD 耦合链精确去偏"混合采样模块：
无偏校正层：实现共随机数耦合核与逐坐标相遇检测，按 UCD（ICLR 2020）构造 telescoping 无偏梯度估计器；≤16 自旋系统上与全枚举精确解交叉验证，多 seed 偏差落入 ±2 标准误，同预算截断 Gibbs 则呈系统性偏差；引入局部模初始化缓解高维耦合相遇困难（LMI-UCD, ICML 2023）。
Proposal 生成器：封装 AbstractBoltzmannMachine.sample() 采样接口，支持本地 SimulatedAnnealingOptimizer 与云端 CIMOptimizer + PrecisionReducer 双后端热切换；以求解器低能候选态作为耦合链初始态，千自旋级多模态 Ising 实验中耦合相遇时间较冷启动降低约 XX%（占位）。
评测流水线：实现 Gibbs / PTT / LSB / CIM-only 基线，统一输出采样质量（TV 距离 / ESS）、有效温度（能谱拟合）、相遇时间、校正成本四项指标；配置即代码 + 固定种子一键复现，结果自动落盘生成对比表与曲线。
工程交付：云端调用异步批量提交与超时重试幂等，GPU 向量化批量耦合链；按仓库规范组织代码、单元测试与文档示例，以 PR 形式提交 Kaiwu-PyTorch-Plugin。


## 📫 联系方式

- 邮箱：3917091728@qq.com
# hedaol223
个人主页
