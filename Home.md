# Welcome to the OneStopParallel wiki!

**OneStopParallel (OSP)** is a high-performance, header-only C++ toolbox for **DAG-based parallel scheduling, partitioning, and performance modeling** on realistic architectures.

It provides a unified framework for:

- Scheduling under the **Bulk Synchronous Parallel (BSP)** and extended models
- Architecture-aware optimization (communication, NUMA, memory constraints, heterogeneity)
- Exact (ILP-based) and heuristic algorithms scalable from small to **million-vertex DAGs**
- Related problems such as **hypergraph partitioning**, **pebbling / memory-aware scheduling**, and **sparse triangular solvers (SpTRSV)**

OSP is designed for both **research and production use**, with a strong focus on:

- Algorithmic rigor
- Realistic performance models
- Zero-overhead abstractions
- Seamless integration with existing graph and matrix data structures

---

## Key Features

- **BSP scheduling toolbox**
  - Large-scale heuristics, local search, and optimal ILP solvers
  - Support for maxBSP (computation–communication overlap) and replication/recomputation
  - NUMA-aware cost models and heterogeneous processors

- **Advanced model extensions**
  - Local and global memory constraints
  - Processor and task types (heterogeneous systems)
  - Communication scheduling and recomputation

- **Related problem domains**
  - Hypergraph partitioning (with and without replication)
  - Memory-aware scheduling via pebbling models
  - Specialized tooling for sparse triangular solve (SpTRSV)

- **High-performance design**
  - Header-only, template-based architecture using C++ concepts
  - Fully devirtualized graph traversal for maximum efficiency
  - “Wrap, don’t copy” integration philosophy

- **Rich ecosystem**
  - Multiple graph input formats (`.hdag`, `.dot`, `.mtx`)
  - Architecture modeling via `.arch` files
  - Schedule visualization (Sankey & Graphviz tools)

---

## Typical Use Cases

- Scheduling DAG workloads on multi-core or many-core systems
- Modeling communication-heavy parallel applications
- Optimizing sparse linear algebra pipelines
- Research on scheduling algorithms and performance models
- Architecture-aware workload partitioning

---

## Project Scope

OSP aims to be a platform for experimenting with, evaluating, and deploying scheduling and partitioning algorithms under realistic assumptions about:

- Computation cost
- Communication latency and bandwidth
- Synchronization overhead
- Memory capacity
- System topology

It is actively developed and validated through peer-reviewed research in parallel computing and high-performance computing.
