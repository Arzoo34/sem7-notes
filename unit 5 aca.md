### PARALLEL ARCHITECTURE
Parallel architecture is a computer system design in which multiple processing units work together to execute different parts of a program simultaneously.
The main objective is to:

- Increase computational speed.
- Improve system performance.
- Handle large and complex problems.
- Increase throughput.
- Support large-scale scientific and engineering applications.

### FLYNN's Taxonomy
Flynn's taxonomy is a classification of computer architectures based on the number of concurrent instruction streams and data streams.
It was proposed by Michael J. Flynn in 1966.
4 types:
### **A. SISD – Single Instruction, Single Data**

- One processor executes one instruction stream.
- It operates on one data stream at a time.
- Instructions are generally executed sequentially.

**Example:** Traditional single-core processor executing a sequential program.

Diagram:

```
Instruction Stream
        |
        v
    Processor
        |
        v
     Memory
        |
        v
     Data
```
Applications:

- Basic desktop computing.
- Simple sequential programs.
### **B. SIMD – Single Instruction, Multiple Data**

- A single instruction is applied to multiple data elements simultaneously.
- Multiple processing elements perform the same operation on different data.
**Example:**

Suppose we want to add two arrays:

```
A = [1, 2, 3, 4]
B = [5, 6, 7, 8]
```

A SIMD processor can perform four additions in parallel:

```
1 + 5
2 + 6
3 + 7
4 + 8
```

Result:

```
[6, 8, 10, 12]
```

Applications:

- Image processing.
- Video processing.
- Scientific computing.
- Vector operations.
- GPU computations.
### **C. MISD – Multiple Instruction, Single Data**

- Multiple processing units execute different instructions on the same data stream.
- Each processing unit performs a different operation.

Example: Certain fault-tolerant systems that process the same input through different computational stages or algorithms.

Applications:
- Specialized fault-tolerant systems.
- Some signal-processing pipelines.

MISD is rare in practical general-purpose computing.

### **D. MIMD – Multiple Instruction, Multiple Data**

- Multiple processors execute different instruction streams.
- Each processor works on different data.
- Processors can execute independently.
Example:

A multicore computer:

```
CPU 1 → Task A → Data A
CPU 2 → Task B → Data B
CPU 3 → Task C → Data C
CPU 4 → Task D → Data D
```

Applications:

- Multicore processors.
- Servers.
- Distributed computing.
- Supercomputers.

### MULTIPROCESSOR SYSTEM
A multiprocessor system contains two or more processors that work together and share system resources.
These processors may execute different tasks simultaneously.
### **What is centralized shared memory?**

In a centralized shared memory architecture, multiple processors access a common main memory through a shared interconnection system.
Each processor can access the same shared address space.
This means that a processor can read or write data stored in the common memory.
```
+----------+   +----------+   +----------+
|   CPU 1  |   |   CPU 2  |   |   CPU 3  |
+----+-----+   +----+-----+   +----+-----+
     |              |              |
     +--------------+--------------+
                    |
              Shared Bus
                    |
             +------+------+
             | Main Memory|
             +-------------+
```
### **Working**

1. Multiple processors are connected to a shared interconnection system.
2. All processors access the common main memory.
3. Each processor executes its assigned instructions.
4. Processors can communicate by reading and writing shared variables.
5. A memory consistency and cache-coherence mechanism ensures that processors see appropriate values.
**Example:**

Suppose three processors are working on a large mathematical problem.
- CPU 1 calculates the first portion.
- CPU 2 calculates the second portion.
- CPU 3 calculates the third portion.

All processors store their intermediate results in shared memory.
A final processor or program combines these results.
### **Cache coherence problem**

In multiprocessor systems, each processor may have its own private cache.

Suppose:

- CPU 1 has variable X = 10 in its cache.
- CPU 2 also has variable X = 10 in its cache.
- CPU 1 updates X to 20.
Now CPU 2 might still have the old value 10.
This is called a **cache coherence problem**.
Cache coherence protocols such as MESI help maintain consistency between cached copies of shared data.
### **Advantages**

1. Easy communication between processors.
2. Simple programming model using shared variables.
3. Common address space simplifies data sharing.
4. Efficient for small and medium multiprocessor systems.
5. Low communication overhead when data is already in shared memory.
### **Disadvantages**

1. Shared memory can become a bottleneck.
2. Bus contention occurs when multiple processors request memory simultaneously.
3. Cache coherence becomes complicated.
4. Scalability is limited by shared interconnection and memory bandwidth.
5. Memory access latency can increase with more processors.
### **Applications**

- Multicore desktop computers.
- Shared-memory servers.
- Scientific computing systems.
- Database servers.

### Distributed Shared Memory (DSM)
Distributed Shared Memory is a memory architecture in which physical memory is distributed across multiple computers or processing nodes, but the system provides a shared-memory abstraction to programmers.
Each node has its own processor and local memory. The system provides mechanisms to access data stored in the memory of other nodes.
```
+------------------+       +------------------+
|      Node 1      |       |      Node 2      |
|                  |       |                  |
|   +----------+   |       |   +----------+   |
|   |   CPU 1  |   |       |   |   CPU 2  |   |
|   +----------+   |       |   +----------+   |
|        |         |       |        |         |
|   +----------+   |       |   +----------+   |
|   | Memory 1 |   |       |   | Memory 2 |   |
|   +----------+   |       |   +----------+   |
+--------+---------+       +--------+---------+
         |                          |
         +------------+-------------+
                      |
              Network Connection
                      |
              Shared Memory View
```
### **Working of DSM**

1. The system contains multiple independent nodes.
2. Each node has its own processor and local physical memory.
3. The memory of all nodes collectively forms a logically shared address space.
4. When a processor accesses local data, it gets the data from its own memory.
5. When it accesses remote data, the DSM mechanism retrieves the data from another node.
6. The system manages data movement and consistency
**Example:**

Suppose Node 1 and Node 2 are processing a large dataset.

- Node 1 stores data A in its local memory.
- Node 2 stores data B in its local memory.
- Node 1 may access data B through the shared-memory abstraction.
- Node 2 may similarly access data A.

Programmers can work with a shared address space without manually managing every message exchange.
### **Types of Distributed Shared Memory**

**A. Hardware-based DSM**

- Supported through hardware mechanisms.
- Often found in specialized multiprocessor systems.
- Hardware manages remote memory access and coherence.

**B. Software-based DSM**

- Implemented using operating system or software mechanisms.
- Software manages data sharing and communication between nodes.
- Can use page-based or object-based approaches.

### **5. Advantages**

1. Provides a shared-memory programming model.
2. Can scale across multiple nodes.
3. Uses the combined memory capacity of different nodes.
4. Hides some communication details from programmers.
5. Useful for large distributed applications.

### **6. Disadvantages**

1. Remote memory access is slower than local memory access.
2. Maintaining consistency is difficult.
3. Network communication introduces delays.
4. Synchronization between nodes is complex.
5. Performance depends heavily on data placement and access patterns.

### **7. Applications**

- Distributed scientific computing.
- Large-scale simulations.
- Cluster computing.
- Distributed databases.
- Parallel applications requiring a shared address-space abstraction

### Message Passing
Message passing is a communication model in which independent processors or computers communicate by explicitly sending and receiving messages.
Unlike shared memory, processors do not directly access one common memory space.

Each processor has its own private memory.
```
+----------------+       +----------------+
|   Processor 1  |       |   Processor 2  |
|                |       |                |
|  Private       |       |  Private       |
|  Memory 1      |       |  Memory 2      |
+-------+--------+       +-------+--------+
        |                        |
        +----------+-------------+
                   |
             Network
                   |
             Messages
```

### **Working of Message Passing**

Message passing commonly uses two basic operations:

- **Send:** Sends data from one processor to another.
- **Receive:** Receives data from another processor.
Working steps:

1. Each processor executes its own program.
2. Each processor accesses its private memory.
3. When data is needed by another processor, the first processor sends a message.
4. The receiving processor receives and processes the message.
5. The processors continue their tasks using the exchanged information.

### **4. Example**

Suppose two processors are adding two arrays.

Processor 1 calculates:

```
A1 + B1 = C1
```

Processor 2 calculates:

```
A2 + B2 = C2
```

Processor 1 sends its result to another processor if required.

Conceptual message-passing operations:

```
Processor 1:
SEND(C1, Processor 2)

Processor 2:
RECEIVE(C1, Processor 1)
```

The receiving processor can combine the results.

### **5. Message Passing Interface (MPI)**

MPI stands for Message Passing Interface.

It is a standard used to develop parallel applications that communicate through message passing.

Common MPI functions include:

|Function|Purpose|
|---|---|
|`MPI_Init()`|Initializes the MPI environment|
|`MPI_Send()`|Sends a message|
|`MPI_Recv()`|Receives a message|
|`MPI_Bcast()`|Broadcasts data to processes|
|`MPI_Reduce()`|Combines values from processes|
|`MPI_Finalize()`|Terminates the MPI environment|

### **6. Shared Memory vs Message Passing**

This is a very important comparison for exams.

|Basis|Shared Memory|Message Passing|
|---|---|---|
|Memory|Common address space|Private memory per processor|
|Communication|Reading and writing shared variables|Sending and receiving messages|
|Data sharing|Direct access to shared data|Explicit data transfer|
|Programming|Generally easier to start with|Requires explicit communication|
|Synchronization|Locks, semaphores, barriers|Message coordination and synchronization|
|Scalability|Can face shared-memory bottlenecks|Can scale across many nodes|
|Communication overhead|Often low for local shared-memory access|Network communication can add overhead|
|Examples|Multicore shared-memory systems|MPI-based clusters|

### **7. Advantages of Message Passing**

1. Suitable for distributed systems.
2. Supports scalability across multiple computers.
3. Each processor has independent memory.
4. No need for hardware cache coherence across private memories.
5. Communication is explicit and controlled by the programmer.

### **8. Disadvantages**

1. Communication requires explicit programming.
2. Message transfer introduces latency.
3. Data must be transferred between processors.
4. Synchronization can be complicated.
5. Programming and debugging can be challenging.

### **9. Applications**

- Supercomputers.
- Distributed computing.
- Scientific simulations.
- Weather forecasting.
- Large-scale data processing.