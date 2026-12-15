# PrivateTrace-Core

[English](README.md)

两条 GPS 轨迹中，哪些采样点可能在同一时段内彼此接近？这个 Java 原型通过时空索引减少代价较高的密文比较。立项书还提出了不规则区域查询，代码用多个圆近似区域边界。

## 一次查询怎样缩小搜索范围

```mermaid
flowchart TD
    A["GeoLife 采样点"] --> B["三维坐标与时间分桶"]
    B --> C["加密圆"]
    C --> D["CCircleTree"]
    Q["查询点"] --> D
    D --> E["选择同一时间桶"]
    E --> F["按到参考圆心的距离筛选"]
    F --> G["检查剩余圆对"]
    G -.-> H["标记相邻采样点以供裁剪"]
```

1. **编码。** [TrajectoryReader](src/main/java/Priloc/data/TrajectoryReader.java) 读取带时间戳的点。映射到三维直角坐标后，三角运算在预处理阶段完成，比较时使用弦长的平方，省去开方。
2. **建索引。** [ConcentricCircles](src/main/java/Priloc/protocol/ConcentricCircles.java) 选取参考圆，将加密的距离平方作为 `TreeMap` 的键，由 [EncSquareDistance](src/main/java/Priloc/protocol/EncSquareDistance.java) 实现比较。
3. **裁剪。** 若候选点和查询点到参考圆心分别为 900 米和 100 米，根据反三角不等式，两点至少相距 800 米。此时两个半径 200 米的圆不可能相交。实现还按距离阈值沿前后指针标记相邻采样点。

![Index structure · 同心圆与跨时间片链接](img/1.png)
![Candidate pruning · 时间片内和跨时间片裁剪](img/2.png)

## 如何解读原项目实验

![Time and communication by pruning strategy · 不同裁剪策略的耗时与通信量](img/clip_image020.png)

原项目 GeoLife 图表左轴表示耗时，右轴表示通信量。混合裁剪约为 100 秒、15 MB，无裁剪约为 210 秒、30 MB。单独使用第二种策略的结果已接近混合策略。以上为历史图表估读值，图中未列出硬件和重复次数，无法据此推导通用加速比或复杂度上界。[规模实验图](img/clip_image022.png)

## 复现实验

- **构建前提。** 使用 JDK 17 和 Maven。当前全新检出后，`mvn package` 会因缺少 `sg.smu.securecom.keys` 和 `sg.smu.securecom.protocol` 而失败。请先在 [pom.xml](pom.xml) 中补充兼容实现。[Web 后端](https://github.com/SCUT-CS/PrivateTrace-Backend)需要本地依赖时执行 `mvn install`。
- **输入。** [Main](src/main/java/Priloc/protocol/Main.java) 从 `./GeoLife Trajectories 1.3/Data/001/Trajectory/` 读取参考轨迹，从同一根目录的 `Data/002/Trajectory/` 读取查询轨迹。开头列出的按日期分组目录没有参与这两个数组的构造。以仓库根目录为工作目录，使用 Maven 类路径运行 `Priloc.protocol.Main`。[GeoLife 下载](https://www.microsoft.com/en-us/download/details.aspx?id=52367)
- **执行路径。** 当前循环使用明文 `Trajectory.isIntersect`。该入口的加密、建树和工作线程调度代码已被注释。[Main2](src/main/java/Priloc/protocol/Main2.java) 演示三角形和多边形拟合。[CCircleTree.compare](src/main/java/Priloc/protocol/CCircleTree.java) 在发现相交时返回 `false`。
- **实验参数。** [Constant](src/main/java/Priloc/utils/Constant.java) 设置 10 分钟时间桶、200 米半径和 12 个工作线程。`IGNORE_DATE=true` 会统一日期，跨天样本可能落入同一时间桶。对比实验时应记录此开关。

[Paillier, EUROCRYPT 1999](https://dblp.org/rec/conf/eurocrypt/Paillier99.html) · [GeoLife user guide](https://www.microsoft.com/en-us/research/publication/geolife-gps-trajectory-dataset-user-guide/) · [C++](https://github.com/liukanshan1/PrivateTrace-CoreCPP) · [License](LICENSE)
