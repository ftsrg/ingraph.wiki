Some use cases for incremental graph queries.

* large graph: has a large data model with 10M+ vertices/edges
* quick response time: the query evaluation is required to be fast, e.g. less than a second.
* static graphs: the queries are formulated on the current "version" of the graph, i.e. time information (timestamps, time windows) are not required
* FOL (first-order logic): the queries do not require construct outside first order logic (e.g. Dijkstra's algorithm cannot be expressed in FOL).

| use case                           | large graph | quick response time | static graphs | first-order logic |
| ---------------------------------- | :---------: | :-----------------: | :-----------: | :---------------: |
| fraud detection                    | ✓ | ✓ | ✓ | ✓ |
| static analysis                    | ✓ | ✓ | ✓ | ✓ |
| infrastructure / anomaly detection | ✗ | ✓ | ✗ | ✓ |
| static analysis                    | ✓ | ✓ | ✓ | ✓ |
| model validation                   | ✓ | ✓ | ✓ | ✓ |
| model simulation                   | ✓ | ✓ | ✓ | ✓ |
| runtime verification               | ✓ | ✓ | ? | ✓ |
| recommendation                     | ✓ | ✗ | ✓ | ✓ |
| logistics                          | ✓ | ✓ | ✓ | ✗ |

Sources:
* [Neo4j Use Cases](https://neo4j.com/use-cases/)
* [Graph Databases](https://neo4j.com/book-graph-databases/) book
* [Train Benchmark paper](https://inf.mit.bme.hu/en/research/publications/train-benchmark-cross-technology-performance-evaluation-continuous-model-valid)
