# PrivateTrace-Core

[简体中文](README.zh-CN.md)

Java research prototype for privacy-preserving contact tracing over timestamped GPS trajectories. It maps geographic coordinates to three-dimensional Cartesian coordinates and uses Paillier-based encrypted distance comparisons to identify potential proximity events.

## Algorithm

The concentric-circle index groups candidates by time and distance from reference centers. Radial bounds prune candidates within a time slice. Links between adjacent samples on a trajectory let the tree prune across time slices as well. See [ConcentricCircles.java](src/main/java/Priloc/protocol/ConcentricCircles.java), [CCircleTree.java](src/main/java/Priloc/protocol/CCircleTree.java), and [EncSquareDistance.java](src/main/java/Priloc/protocol/EncSquareDistance.java).

![Concentric circles and the concentric-circle tree](img/1.png)

## Build and reproduce

Use JDK 17 and Maven. A fresh checkout fails to compile because the source imports `sg.smu.securecom`, which is neither bundled nor declared in `pom.xml`. Add a compatible library to the Maven build before running this command from the repository root:

```sh
mvn package
```

Download [Microsoft Research's GeoLife GPS Trajectories](https://www.microsoft.com/en-us/download/details.aspx?id=52367). The experiment entry points are [Main.java](src/main/java/Priloc/protocol/Main.java), [Main2.java](src/main/java/Priloc/protocol/Main2.java), and [Main3.java](src/main/java/Priloc/protocol/Main3.java). Their paths are set in the source. For example, `Main` expects a date-grouped directory under `./GeoLife Trajectories 1.3/data by date/`. Match the chosen entry point's paths to your prepared dataset before running its main class with Maven's dependencies on the classpath.

The experiments compare indexed and baseline search on selected trajectory inputs. Runtime depends on the dataset selection, preprocessing, and machine. The code is a research prototype for local experiments.

[License](LICENSE) · [C++ implementation](https://github.com/liukanshan1/PrivateTrace-CoreCPP) · [Web demo](https://github.com/SCUT-CS/PrivateTrace-Backend)
