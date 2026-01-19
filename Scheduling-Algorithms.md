## Background

OneStopParallel offers a wide range of scheduling algorithms, tailored towards a variety of problem variants and use cases. Underneath, the algorithms assume a Bulk Synchronous Parallel (BSP) model, aiming to minimize the total execution time according to this model. In BSP, a schedule consists of so-called supersteps, where each processor first independently executes a batch of computations, and then exchange values with each other in a communication phase. BSP is a prominent model to capture the cost of parallel execution on realistic architectures [1,2].

OSP assumes that the input computation is represented as a directed acyclic graph (DAG), where the vertices represent operations, and the directed edges represent data dependencies between the operations. The DAG is assumed to be static, but may be complemented by further labels on the vertices, e.g., computational cost or size of output data. Besides the DAG, the other main problem input is the representation of the architecture to execute the computation; this can specify, e.g., the number of available cores, the latency imposed by communication, or the pairwise communication cost between the cores. We refer to the file formats page for more details. Using these two files as inputs, OSP is able to compute optimized schedules for any computation whilst accounting for realistic data movement costs across potentially complex hierarchical system architectures.

## Scheduling algorithms

We summarize the most relevant algorithms in OSP below.

### Large-scale heuristics

OSP implements a variety of large-scale heuristics. These are often able to find high-quality parallel schedules in large instances (up to millions of vertices) in a fraction of a second. The different large-scale heuristics often share several design principles, but they are tailored towards different applications or towards optimizing different aspects of the scheduling problem.

- The GreedyBsp scheduler [3] is our first algorithm for adapting the concept of list schedulers to the BSP model. It is a well-rounded scheduler for the BSP model which focuses both on workload balancing and on minimizing the total volume of communicated data. 
- The Variance scheduler [4] is another a barrier list scheduler that focuses on efficient workload balancing and parallelization. It analyzes the DAG in a pre-processing phase to compute static priority values for each vertex.
- The BspLocking scheduler [4] focuses on workload balance and minimizing the number of supersteps (i.e., synchronization barriers required) in the schedule. As such, it is a particularly good fit for applications with high synchronization costs.
- The BspChildren scheduler is a simpler version of the list scheduling idea which prioritizes ready vertices based on the number of their children.
- The GrowLocal scheduler [4] is somewhat different from the barrier list schedulers above. Besides work balance, it focuses on preserving the locality inherent to the input computational DAG, and it is specifically well-suited for the SpTRSV application [4].

### Local search

There are also two local search algorithms in OSP which take an already existing BSP schedule, and try to further improve this schedule by executing small modifications on it, e.g., assigning one of the vertices to a different processor and/or superstep. Local search algorithms iteratively improve the schedule by executing these small modification steps until they find no more improvement opportunities, ending up in a local minimum. On the one hand, OSP contains a hill climbing algorithm which is a simple but efficient implementation of this idea [3]. On the other hand, OSP also implements a more complex Kernighan-Lin type local search, tailored towards the BSP scheduling problem; this algorithm is even able to escape local minima in some cases, hence further improving the solution.

### ILP-based methods

The most advanced scheduling approach in OSP is to formulate the BSP scheduling problem as an Integer Linear Programming (ILP) problem instance [2]. The resulting ILPs are solved using COPT [5], a state-of-the-art commercial ILP solver (license required). If run for long enough, these ILP-based methods are guaranteed to find the optimal solution, along with a proof of optimality.

Due to the complexity of the problem, this approach is only viable for rather small instances. However, even for somewhat larger graphs, the ILP approach is still often able to find rather good solutions, even when not reaching the optimum (or not being able to prove its optimality). Furthermore, OSP also offers alternative ILP methods that only consider a part of the whole scheduling problem, thus sacrificing optimality for practical viability. In particular, OSP implements a 'partial' scheduler which focuses on re-optimizing only a specific segment of a schedule, and also a 'communication scheduling' ILP that only focuses on re-optimizing the communication steps while the assignments are left unchanged.

### Acyclic coarseners

Besides the scheduling algorithms above, there are also several acyclic coarsening tools in OSP. These algorithms aim to coarsen the input computational DAG into a smaller one, while ensuring that the DAG remains acyclic and trying to retain most of the original structure. Acyclic coarsening has a range of advantages: it allows the succeeding algorithms to work on a significantly smaller DAG, and it is also often a natural way to reduce communication costs and improve locality.

OSP implements several acyclic coarsening methods. The Funnel coarsener, for instance, is a large-scale coarsening heuristic that is also viable in practice on larger DAGs [4]. There are also more complex methods such as the step-by-step coarsener, which is combined with the hill climbing local search to form a multilevel scheduling algorithm [3].

### Asynchronous baselines

For the experimental evaluation of the algorithms above, OSP also implements several prominent schedulers from the literature as baselines, such as the Cilk work-stealing scheduler [6] or the Earliest Time First (ETF) list scheduler [7]. The schedules returned by these algorithms are also converted into a BSP schedule.

## Model extensions

The BSP model already incorporates some of the most important aspects of parallelization, such as workload balancing and communication/synchronization costs between the processors. However, there are also several extensions of the model that capture some crucial aspects from modern applications or architectures.

### Heterogeneity

One model extension is heterogeneous architectures. In this case, both the vertices in the computational DAG and the processors in the machine have an extra parameter called *type* (an unsigned int), and in the BSP scheduling problem, we have restrictions that specific types of operations can only be executed on specific types of cores. For instance, an application might have vector and tensor operations that need to be executed on vector and tensor cores, respectively, for efficiency. These vertex and processor types can be read from the DAG/architecture files as part of the problem instance. Most of the major schedulers in OSP, with the exception of GrowLocal, are also able to solve scheduling problems with these type constraints.

### NUMA effects

Another important property of modern computing architectures is that they often have highly non-uniform communication costs between the different pairs of cores (also known as Non-Uniform Memory Access, NUMA), stemming from a hierarchical underlying architecture. These pairwise communication costs can also be specified in the architecture file. Our schedulers that directly minimize the cost functions, such as the local search algorithms or the ILP-based methods, do account for such NUMA costs explicitly. However, note that these NUMA costs are not considered in the large-scale heuristics, which do not explicitly optimize the cost.

### Memory constraints

OSP also considers several different ways of introducing memory constraints into the scheduling problem. In contrast to pebbling (where we form an entirely different problem by precisely capturing I/O costs), the extensions discussed here are simpler restrictions on the BPS schedule, motivated by concrete use cases. For instance, the 'local' memory constraint bounds the sum of vertex memory weight allowed on any given processor in a given superstep, whereas the 'global' memory constraint bounds the sum of vertex memory weight allowed on a processor over all the supersteps.

### Computation-communication overlap

The base BSP model in OSP assumes that computation and communication happen in separate phases. However, allowing to overlap independent computation and communication steps, as in a maxBSP model [3], can result in a significant increase in efficiency for various applications. OSP has a dedicated MaxBspSchedule class to capture maxBSP schedules where computation and communication can be overlapped. There is also a heuristic algorithm to convert an already existing BSP schedule into a maxBSP schedule, aiming to find as much opportunities for overlap as possible in the given schedule. Some of the algorithms in OSP, including the local search algorithms and the FullILP, can also directly work with optimizing maxBSP schedules.

### Replication/Re-computation

The base BSP model in OSP assumes for simplicity that every vertex is computed on one processor only. However, the replication (also called re-computation) of an operation on multiple processors can often result in more efficient schedules: it may allow for a significant reduction in communication requirements, at the cost of little or no increase in computation cost. OSP has a dedicated BspScheduleRecomp class to capture BSP schedules that allow replication. There is also a sophisticated heuristic algorithm to convert an already existing BSP schedule into a schedule with recomputation, which uses several techniques to identify replication opportunities that allow to save cost. The FullILP method can also directly work on schedules with replication.

## References

- [[1]](https://dl.acm.org/doi/abs/10.1145/79173.79181) Leslie G. Valiant. A bridging model for parallel computation. In Communications of the ACM, 33.8, pages 103-111, 1990.
- [[2]](https://doi.org/10.1007/978-3-031-82697-9_18) Pal Andras Papp, Georg Anegg, and Albert-Jan N. Yzelman. DAG scheduling in the BSP model. In Proceedings of the 50th International Conference on Current Trends in Theory and Practice of Computer Science (SOFSEM), pages 238–253, 2025. ([full preprint](https://arxiv.org/abs/2303.05989))
- [[3]](https://doi.org/10.1145/3626183.3659972) Pal Andras Papp, Georg Anegg, Aikaterini Karanasiou, and Albert-Jan N. Yzelman. Efficient multiprocessor scheduling in increasingly realistic models. In Proceedings of the 36th ACM Symposium on Parallelism in Algorithms and Architectures (SPAA), pages 463–474, 2024. ([full preprint](https://arxiv.org/abs/2404.15246))
- [[4]](https://ieeexplore.ieee.org/abstract/document/11105928/) Toni Boehnlein, Pal Andras Papp, Raphael S. Steiner, Christos K. Matzoros, and Albert-Jan N. Yzelman. Efficient parallel scheduling for sparse triangular solvers. In 2025 IEEE International Parallel and Distributed Processing Symposium Workshops (IPDPSW), 2025. ([full preprint](https://arxiv.org/abs/2503.05408))
- [[5]](https://guide.coap.online/copt/en-doc) Dongdong Ge, Qi Huangfu, Zizhuo Wang, Jian Wu and Yinyu Ye. Cardinal Optimizer COPT user guide. 2023.
- [[6]](https://dl.acm.org/doi/abs/10.1145/324133.324234) Robert D. Blumofe, and Charles E. Leiserson. Scheduling multithreaded computations by work stealing. In Journal of the ACM (JACM), 46.5, pages 720-748, 1999.
- [[7]](https://ieeexplore.ieee.org/abstract/document/8820781) M. Yusuf Özkaya, Anne Benoit, Bora Uçar, Julien Herrmann, and Ümit V. Catalyürek. A scalable clustering-based task scheduler for homogeneous processors using DAG partitioning. In IEEE International Parallel and Distributed Processing Symposium (IPDPS), pages 155-165. 2019.

