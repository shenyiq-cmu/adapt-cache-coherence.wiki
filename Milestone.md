# Project Milestone Report - Adaptive Cache Coherence Protocols Implementation
Shenyi Qiao, Ziyue Li

**Web link:** https://github.com/shenyiq-cmu/adapt-cache-coherence/wiki/Milestone
## Work Completed
### MESI:

We’ve completed the implementation of MESI cache in gem5. We designed a flexible set-associative cache data structure so that we can change the cache parameter like cache capacity, # ways, block size, etc. in each run. The clock replacement algorithm is implemented. We also constructed a serial bus that connects CPU, cache and memory ports and serializes bus communications, which is important to snoop-based cache coherence protocol. The implementation of MESI protocol is available in the main branch. A few printouts are included to record state transitions and bus transactions. In the configuration file, we can set the number of cores, the shared memory space and the programs each core runs.

### Dragon:

The Dragon write-back update protocol is 80% complete, with a recently fixed critical bug in BusUpd operations. We've created test programs to validate both protocols and begun designing the SR (Snooping with Random Walk) hybrid protocol.
The core Dragon state transitions (E, M, Sc, Sm) are well-handled, with correct read/write processing and BusUpd mechanisms for shared line updates. Memory flushes from modified states are correctly implemented, and state changes on snooped requests are handled appropriately. However, there are some inconsistencies with the Dragon protocol. In particular, data size handling is mixed—fixed-size blocks are used in some parts while variable sizes are assumed elsewhere. The state transition logic for BUS_UPDATE responses required a critical fix to avoid incorrect overwrites.

## Preliminary Results
### MESI Test:

We’ve written a few correctness tests for the MESI cache that involves multiple core conducting concurrent reads & writes on different & same cache lines. From the current data outputs and log files we collected, the MESI cache is working correctly.

When running a scan-sum-like benchmark on MI, MSI, MESI caches with 2 parallel cores, the MESI cache shows 47% reduction of bus transactions over MSI and 20% reduction over MI.

### Dragon Test:
For Dragon protocol, our two-core data sharing test demonstrates:

> Core 0 initial read: 32

> Core 1 initial read: 32

> MESI[0] Sc→Sm transition with PrWr(S')

> MESI[1] BusUpd snoop in state SHARED_CLEAN

> Core 0 wrote 55 (Sc→Sm transition with BusUpd)

> Core 1 read 55 after Core 0's BusUpd

After fixing the BusUpd bug, we now see correct transitions and update propagation without invalidations.

## Progress on Goals and Deliverables

| **Original Schedule**                    | **Status**             |
|--------------------------------------|--------------------|
| MESI implementation and verification | Completed          |
| Start Dragon implementation          | Completed          |
| Complete Dragon implementation       | 80% Complete       |
| Begin SR hybrid protocol             | Started design     |
| Run preliminary benchmarks           | Initial tests done |

## Poster Session Plans

We'll present:
* Performance comparison (e.g. # bus transactions, # memory accesses) graphs of all protocols for different types of benchmark
* Analysis of why invalidate-based and update-based protocols perform well or poorly in different programs
* Concept explanation and visualization of write run and adaptive hybrid coherence protocol
* Performance change brought by write-run-based adaptive hybrid protocol for more comprehensive benchmarks 

## Issues and Concerns

1. Given the limitations of our simplified implementation (simplified serial bus, simplified memory layer structure, simplified gem5 setup), we are unsure whether it’s possible to run existing comprehensive benchmarks like SPLASH benchmark suite on top of our cache implementation. We’ve now only designed some easy tests like mapping a small array to the shared memory spaces for all cores and doing concurrent reads & writes. Those tests work, but we don’t know if more complex tests involving synchronizations will work.

2. During implementation of cache coherence protocols, we found that although the replacement policy and coherence strategies are orthogonal, they can affect each other’s decisions, e.g. which to evict when there are cache lines in different states and whether an eviction can make a shared cache line exclusive. These decisions don’t seem to affect the correctness of the program but can be optimizations. 

## Revised Project Schedule

| **Dates **      | **Tasks **                                                                                                   | **Assignee**       |
|-------------|----------------------------------------------------------------------------------------------------------|----------------|
| **April 16-20** | Fix Dragon bugs and complete update-based protocol correctness tests                                     | Ziyue          |
|             | Design benchmark tests for comparing pure invalidate-based vs update-based protocols                     | Ziyue          |
|             | Begin the simple hybrid cache coherence protocol (Competitive Protocol) implementation                   | Shenyi         |
|             | Develop metrics collection framework                                                                     | Shenyi         |
| **April 21-23** | Complete Competitive Protocol and begin Random Walk implementation                                       | Shenyi         |
|             | Design benchmark test for comparing hybrid protocols vs pure invalidated-based or update-based protocols | Ziyue          |
|             | Prepare data visualizations                                                                              | Ziyue & Shenyi |
| **April 24-26** | Fix remaining issues of Random Walk Protocol implementation                                              | Shenyi         |
|             | Conduct final protocol evaluation and benchmarking                                                       | Ziyue          |
|             | Start analysis of collected data                                                                         | Ziyue & Shenyi |
| **April 27-28** | Complete final report and poster materials                                                               | Ziyue & Shenyi |
