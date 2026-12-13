# PrivateTrace-Core

[English](README.md)

用于带时间戳 GPS 轨迹的隐私保护接触追溯 Java 科研原型。程序将地理坐标映射到三维直角坐标系，使用基于 Paillier 的密文距离比较识别潜在的时空接近事件。

## 算法设计

同心圆索引按时间与到参考圆心的距离组织候选数据，利用径向界限裁剪同一时间片内的候选点。轨迹相邻采样点之间的链接支持跨时间片裁剪。实现可参照 [ConcentricCircles.java](src/main/java/Priloc/protocol/ConcentricCircles.java)、[CCircleTree.java](src/main/java/Priloc/protocol/CCircleTree.java) 和 [EncSquareDistance.java](src/main/java/Priloc/protocol/EncSquareDistance.java)。

![同心圆与同心圆树](img/1.png)

## 构建与复现

使用 JDK 17 和 Maven。源码引用了 `sg.smu.securecom`，当前仓库未包含该库，`pom.xml` 也未声明对应依赖，因此直接构建会失败。先将兼容库加入 Maven 构建，再在仓库根目录运行：

```sh
mvn package
```

从[微软官方下载页](https://www.microsoft.com/en-us/download/details.aspx?id=52367)获取 GeoLife GPS 轨迹。实验入口包括 [Main.java](src/main/java/Priloc/protocol/Main.java)、[Main2.java](src/main/java/Priloc/protocol/Main2.java) 和 [Main3.java](src/main/java/Priloc/protocol/Main3.java)。数据路径写在源码中，例如 `Main` 读取 `./GeoLife Trajectories 1.3/data by date/` 下按日期分组的数据。请先把选定入口的路径与本地预处理后的数据对齐，再将 Maven 依赖加入类路径并运行对应的主类。

实验比较了所选轨迹样本上的索引查询与基线查询。耗时取决于数据选择、预处理方式与运行环境，代码适用于本地科研实验。

[许可证](LICENSE) · [C++ 实现](https://github.com/liukanshan1/PrivateTrace-CoreCPP) · [网页演示](https://github.com/SCUT-CS/PrivateTrace-Backend)
