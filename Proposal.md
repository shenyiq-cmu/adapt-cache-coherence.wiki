# Cache Coherence Protocol Optimization: Adaptive Hybrid Approaches
**Team:** Shenyi Qiao (shenyiq), Ziyue Li (ziyueli)

**URL:** https://github.com/shenyiq-cmu/adapt-cache-coherence
## SUMMARY
We propose to implement and evaluate adaptive hybrid cache coherence protocols for shared-memory multiprocessors. Our work is motivated by the observation that sharing patterns vary substantially between different programs and even between cache blocks within the same program. We will extend the ECE 18-740 cache coherence framework in gem5 to implement both write-invalidate (MESI) and write-update (Dragon) protocols, as well as two adaptive hybrid protocols: Static Threshold (SR) and Random Walk (RW). Through comprehensive evaluation, we aim to demonstrate how adaptive protocols can dynamically adjust to application behavior on a per-block basis, providing better performance than either pure protocol alone.
## BACKGROUND
In bus-based multiprocessors, bus contention significantly affects program execution time as processors stall while waiting for bus access. For many applications, cache coherence transactions are the main source of this contention. As Anderson and Karlin demonstrated in the paper, no single non-adaptive coherence protocol minimizes bus contention across all applications or even across all cache blocks within the same application. To understand this problem more thoroughly, we must first examine the two primary approaches to cache coherence and their inherent trade-offs:
### Write-Invalidate Protocols (MESI)
Write-invalidate protocols like MESI operate by invalidating all other cached copies when a processor writes to shared data. The protocol maintains four states:
* **Modified (M):** The block is present only in the current cache and has been modified
* **Exclusive (E):** The block is present only in the current cache and matches main memory
* **Shared (S):** The block may be present in other caches and matches main memory
* **Invalid (I):** The block is invalid

**Advantages:** Efficient for write-heavy workloads since only the first write triggers bus traffic and reduced bus traffic for long write sequences

**Disadvantages:** High read miss rates when other processors access recently invalidated data and poor performance with producer-consumer patterns

### Write-Update Protocols (Dragon)
Write-update protocols like Dragon broadcast updates to all caches containing copies of shared data, eliminating the need for re-reads. Dragon maintains states:
* **Modified-Exclusive (M):** Block is modified, exclusive to this cache
* **Shared-Modified (Sm):** Block is modified, copies exist in other caches
* **Shared-Clean (Sc):** Block is unmodified, copies may exist in other caches
* **Invalid (I):** Block is invalid

**Advantages:** Lower read miss rates as other processors maintain valid copies and efficient for producer-consumer patterns

**Disadvantages:** High bus bandwidth consumption with frequent updates and inefficient for long write sequences

### Block Write Runs and Protocol Performance
A key characteristic affecting protocol performance is the "block write run" - a sequence of write references to a shared cache block uninterrupted by either an access from another processor or block replacement. The distribution of these write runs varies dramatically: Short write runs favor write-update protocols while long write runs favor write-invalidate protocols

Anderson and Karlin showed substantial variations in write-run distributions not only between applications but even between different cache blocks within the same application. Many applications exhibit bimodal distributions with both very short and very long write runs, making neither pure protocol optimal.

### Hybrid and Adaptive Protocols
Hybrid protocols attempt to combine advantages of both approaches. The "Competitive Protocol" (SR) uses a fixed invalidation threshold counter with each cache block. On an update, the counter decrements, and when it reaches zero, the block is invalidated in all other caches. The limitation of SR is using a single fixed threshold value for all blocks and applications. Two adaptive protocols address this:
Random Walk (RW): Adjusts the invalidation threshold up or down based on observed write-run lengths
Last-Three-Samples (LTS): Uses the history of the last three write runs to predict optimal threshold


## THE CHALLENGE
1. **Protocol Implementation:** We must extend the existing gem5 framework to support both base protocols (MESI and Dragon) and hybrid protocols.


2. **Adaptive Mechanism Design:** Designing mechanisms that dynamically adjust between update and invalidate strategies based on runtime behavior requires capturing and analyzing access patterns for per-block decisions.


3. **Workload Characterization:** Understanding sharing patterns and write run distributions across different workloads is essential for demonstrating protocol effectiveness.


4. **Performance Metrics:** We'll track cache miss rates, bus transactions, bytes transferred, execution time, and write run distributions to comprehensively evaluate protocol performance.


5. **Threshold Calibration:** For hybrid protocols, determining appropriate thresholds for switching between strategies is crucial and workload-dependent.

## RESOURCES
Existing Code Base:
ECE 18-740 cache coherence framework in gem5

Reference Materials:
"Two Adaptive Hybrid Cache Coherency Protocols" by Anderson and Karlin(https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=a7724974e2c9da30a637cf0ffc89c348d5e7f22a)

Computational Resources:
ECE department computing clusters
Personal development machines

Benchmarks:
SPLASH-2 benchmark suite
PARSEC benchmark suite
Synthetic benchmarks for specific sharing patterns

## GOALS AND DELIVERABLES
### PLAN TO ACHIEVE

1. Protocol Implementation:
* MESI write-invalidate protocol
* Dragon write-update protocol
* Static threshold hybrid protocol (SR)
* Adaptive Random Walk (RW) protocol

2. Evaluation Framework:
* Benchmark suite setup
* Instrumentation for key metrics collection

3. Performance Analysis:
* Protocol comparison across benchmarks
* Identification of workloads benefiting from adaptive approaches

### HOPE TO ACHIEVE
Advanced Adaptive Protocol: Last-Three-Samples (LTS) protocol implementation

## PLATFORM CHOICE
We selected the gem5 simulator for its flexibility in modifying cache coherence protocols, cycle-accurate simulation capabilities, extensive instrumentation, compatibility with our existing framework, and our familiarity with it from previous coursework. Simulations will run on ECE department machines, which provide sufficient computational resources.


