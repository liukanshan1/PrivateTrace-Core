# PrivateTrace-Core

[简体中文](README.zh-CN.md)

Which GPS samples could place two people close together at the same time? This Java prototype studies how to reduce expensive encrypted comparisons by indexing samples in time and space. The project proposal also explores irregular regions, which the code approximates with circles.

## How a query narrows the search

```mermaid
flowchart TD
    A["GeoLife samples"] --> B["XYZ coordinates and time buckets"]
    B --> C["Encrypted circles"]
    C --> D["CCircleTree"]
    Q["Query sample"] --> D
    D --> E["Select matching time bucket"]
    E --> F["Filter by distance to a reference center"]
    F --> G["Test remaining circle pairs"]
    G -.-> H["Mark adjacent samples for pruning"]
```

1. **Encode.** [TrajectoryReader](src/main/java/Priloc/data/TrajectoryReader.java) reads timestamped points. Three-dimensional Cartesian coordinates move trigonometry to preprocessing. The comparison uses squared chord distance, avoiding a square root.
2. **Index.** [ConcentricCircles](src/main/java/Priloc/protocol/ConcentricCircles.java) selects a reference circle and stores encrypted squared distances in a `TreeMap`. [EncSquareDistance](src/main/java/Priloc/protocol/EncSquareDistance.java) provides the comparison operation.
3. **Prune.** A candidate 900 m from the reference and a query 100 m from it must be at least 800 m apart by the reverse triangle inequality. Two 200 m circles cannot intersect in that example. The implementation also follows previous and next links to mark neighboring samples using configured distance thresholds.

![Index structure · 同心圆与跨时间片链接](img/1.png)
![Candidate pruning · 时间片内和跨时间片裁剪](img/2.png)

## Reading the historical benchmark

![Time and communication by pruning strategy · 不同裁剪策略的耗时与通信量](img/clip_image020.png)

The original GeoLife chart uses the left axis for time and the right axis for communication. Hybrid pruning took roughly 100 s and 15 MB, versus 210 s and 30 MB without pruning. The second strategy alone came close to the hybrid result. These are approximate readings from a historical run. The chart omits hardware and repeat counts, so it cannot establish a general speedup or complexity bound. [Scaling plot](img/clip_image022.png)

## Reproduction notes

- **Build prerequisite.** JDK 17 and Maven. A clean `mvn package` currently stops at missing `sg.smu.securecom.keys` and `sg.smu.securecom.protocol` imports. Supply a compatible implementation in [pom.xml](pom.xml) before building. Use `mvn install` if the [web backend](https://github.com/SCUT-CS/PrivateTrace-Backend) needs the local artifact.
- **Inputs.** [Main](src/main/java/Priloc/protocol/Main.java) loads reference files from `./GeoLife Trajectories 1.3/Data/001/Trajectory/` and queries from `Data/002/Trajectory/` under the same root. The date-grouped directory listed at the top does not supply the two arrays. Run `Priloc.protocol.Main` from the repository root with the Maven classpath. [GeoLife download](https://www.microsoft.com/en-us/download/details.aspx?id=52367)
- **Execution.** The active loop runs `Trajectory.isIntersect` in plaintext. Encryption, tree initialization and worker dispatch are commented out in this driver. [Main2](src/main/java/Priloc/protocol/Main2.java) demonstrates triangle and polygon fitting. [CCircleTree.compare](src/main/java/Priloc/protocol/CCircleTree.java) returns `false` on an intersection.
- **Controls.** [Constant](src/main/java/Priloc/utils/Constant.java) sets 10-minute buckets, a 200 m radius and 12 workers. `IGNORE_DATE=true` normalizes calendar dates, so samples from different days may share a bucket. Record this flag when comparing runs.

[Paillier, EUROCRYPT 1999](https://dblp.org/rec/conf/eurocrypt/Paillier99.html) · [GeoLife user guide](https://www.microsoft.com/en-us/research/publication/geolife-gps-trajectory-dataset-user-guide/) · [C++](https://github.com/liukanshan1/PrivateTrace-CoreCPP) · [License](LICENSE)
