## （一）任务目的与要求

本课题面向事务隔离保证的黑盒验证，依托 IsoVista 开展科研原型设计与实验研究。针对不同检查方法在适用语义、检查开销及反例解释方面的差异，研究如何以统一的历史表示和实验协议支持方法比较与改进。通过形式化建模、算法分析、原型实现和对照实验，形成有据可查的结论，培养文献研读、问题抽象、方法设计与实验分析能力。成果应体现问题、方法和验证过程，明确相对于现有工作的增量。

要求梳理事务隔离级别、依赖关系和异常模式，区分数据库产品中的级别名称与论文中的形式化定义。选择快照隔离或可串行化作为重点，明确数据模型、会话顺序、读写关系、事务状态及观测信息等前提，分析判定可靠性与完备性的适用范围。围绕历史语义对齐与约束剪枝提出可检验假设，说明预期收益、潜在代价和验证标准，选取语义前提一致的现有方法作为基线。

基于现有系统，设计贯通负载生成、数据库执行、历史记录、检查与分析的原型流程。研究统一历史中间表示与检查器适配机制，保留事务内顺序、版本及初始状态等必要信息，检验格式转换是否改变待验证性质。实现核心改进方法及对照版本，给出数据结构、算法步骤与复杂度分析；涉及剪枝时，说明其保持判定结果的条件，以小规模穷举或参考实现核查。

构建涵盖合法历史、典型异常与边界情形的样例，结合可控合成历史、公开测试集及真实数据库采集数据，研究并发度、历史长度、读写比例和冲突密度的影响。记录提交、回滚、失败与不确定执行结果，分析采集缺失和重试行为对推理的影响。支持对判定分歧进行追踪，将关键事务、依赖边及其推导依据关联展示；对反例尝试依赖感知归约，并复核归约后仍保留目标异常。

设计公平且可复现的实验协议，在相同历史、运行环境和资源预算下比较基线与改进方法。通过消融实验区分历史表示、约束编码和剪枝策略的贡献，分别报告构图、编码、求解等阶段耗时及峰值内存，分析规模变化下的瓶颈。独立统计超时、资源耗尽和语义不适用的情况；对结果不一致的样例核查假设与证据，不能以多数检查器的结论替代正确性依据。重复运行并报告统计分布，讨论采集开销与实验噪声。

最终提交科研原型、核心算法说明、实验配置、样例历史、原始数据、分析脚本与毕业设计论文，保证主要图表和结论可复核。论文应说明研究假设、方法依据、实验结果、失败案例及有效性威胁，区分已证性质与经验观察，并讨论结论向其他数据模型和隔离级别推广的条件。原型提供实验编排与可视化功能，支持复现及方法扩展。

## （二）主要参考资料

[1] BERENSON H, BERNSTEIN P, GRAY J, et al. [A Critique of ANSI SQL Isolation Levels](https://www.microsoft.com/en-us/research/publication/a-critique-of-ansi-sql-isolation-levels/)[R]. Microsoft Research, 1995. MSR-TR-95-51.（隔离级别、异常现象与快照隔离的基础参考。）

[2] ADYA A. [Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions](https://dspace.mit.edu/entities/publication/aff3d91b-ec87-4861-9725-b2501f242771)[R]. Massachusetts Institute of Technology, 1999. MIT-LCS-TR-786.（事务依赖图与隔离语义的理论依据。）

[3] BISWAS R, ENEA C. [On the Complexity of Checking Transactional Consistency](https://arxiv.org/abs/1908.04509)[J]. Proceedings of the ACM on Programming Languages, 2019, 3(OOPSLA): 165:1–165:28.（检查复杂度、形式化规格及参数化算法的研究参考。）

[4] GU L, LIU S, XING T, et al. [IsoVista: Black-box Checking Database Isolation Guarantees](https://www.vldb.org/pvldb/vol17/p4325-liu.pdf)[J]. Proceedings of the VLDB Endowment, 2024, 17(12): 4325–4328.（本课题的系统与实验基线，参考隔离检查、反例可视化及性能分析设计。）

[5] HUANG K, LIU S, CHEN Z, et al. [Efficient Black-box Checking of Snapshot Isolation in Databases](https://www.vldb.org/pvldb/vol16/p1264-wei.pdf)[J]. Proceedings of the VLDB Endowment, 2023, 16(6): 1264–1276.（PolySI 的形式化刻画、约束编码与剪枝方法；配套[研究制品](https://github.com/hengxin/PolySI-PVLDB2023-Artifacts)可用于复现与比较。）

[6] ZHANG J, JI Y, MU S, et al. [Viper: A Fast Snapshot Isolation Checker](https://mpaxos.com/pub/viper-eurosys23.pdf)[C]//Proceedings of the 18th European Conference on Computer Systems. ACM, 2023: 654–671.（快照隔离检查的研究基线，配套[实现](https://github.com/Khoury-srg/Viper)已被现有项目参考集成。）

[7] KINGSBURY K, ALVARO P. [Elle: Inferring Isolation Anomalies from Experimental Observations](https://www.vldb.org/pvldb/vol14/p268-alvaro.pdf)[J]. Proceedings of the VLDB Endowment, 2021, 14(3): 268–280.（基于观测推断依赖与异常的研究参考，配套[开源检查器](https://github.com/jepsen-io/elle)可用于比较。）

[8] TAN C, ZHAO C, MU S, et al. [Cobra: Making Transactional Key-Value Stores Verifiably Serializable](https://www.usenix.org/conference/osdi20/presentation/tan)[C]//14th USENIX Symposium on Operating Systems Design and Implementation. USENIX Association, 2020: 63–80.（可串行化黑盒检查、约束求解及事务分段的研究参考。）

[9] BISWAS R, KAKWANI D, VEDURADA J, et al. [MonkeyDB: Effectively Testing Correctness against Weak Isolation Levels](https://arxiv.org/abs/2103.02830)[R/OL]. arXiv:2103.02830, 2021[2026-12-11].（模拟存储与允许读值生成的研究原型，为可控历史合成提供方法参考。）

[10] LI K, WENG S, NI L, et al. [DBStorm: Generating Various Effective Workloads for Testing Isolation Levels](https://2024.issta.org/details/issta-2024-papers/61/DBStorm-Generating-Various-Effective-Workloads-for-Testing-Isolation-Levels)[C]//Proceedings of ISSTA 2024. ACM, 2024. DOI: 10.1145/3650212.3680318.（冲突结构、有效负载与异常敏感测试的研究参考。）

[11] ZELLER A, HILDEBRANDT R. [Simplifying and Isolating Failure-Inducing Input](https://www.st.cs.uni-saarland.de/publications/files/zeller-tse-2002.pdf)[J]. IEEE Transactions on Software Engineering, 2002, 28(2): 183–200.（失败用例归约与最小化的基础方法参考。）

[12] Jepsen. [Jepsen: A Framework for Distributed Systems Verification, with Fault Injection](https://github.com/jepsen-io/jepsen)[EB/OL]. [2026-12-11].（成熟开源测试框架，参考执行历史、故障注入与安全性验证流程；其[官方服务](https://jepsen.io/)另提供商业评估与咨询。）

[13] CMU Database Group. [BenchBase: Multi-DBMS SQL Benchmarking Framework via JDBC](https://github.com/cmu-db/benchbase)[EB/OL]. [2026-12-11].（现有开源多数据库基准框架，提供多种标准负载，用作负载接入与实验组织参考。）

[14] PostgreSQL Global Development Group. [PostgreSQL Documentation: Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)[EB/OL]. [2026-12-11].（成熟开源数据库的官方隔离语义说明，用作被测系统的配置与行为依据。）

[15] Oracle. [MySQL 8.4 Reference Manual: Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)[EB/OL]. [2026-12-11].（成熟数据库产品的官方隔离级别说明，用于核对被测配置、读操作类型及行为边界。）
