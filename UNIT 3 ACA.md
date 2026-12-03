## INSTRUCTION PIPELINING
Instruction pipelining is the technique used in computer architecture in which multiple instructions are executed simultaneously by dividing instruction execution into several stages.
Each stage performs a specific operation, and different instructions occupy different stages at the same time.
The main objective of pipelining is to increase the instruction throughput, meaning the number of instructions completed per unit of time.
### 2. Working of Instruction Pipelining
The processor generally divides instruction execution into 5 stages:
1. **IF - Instruction fetch**
- The processor fetches the instruction from the main memory or instruction cache.
- The program counter stores the address of the next instruction.
- The fetched instruction is stored in the instruction register or pipeline register.
2. **ID - Instruction Decoder**
- The processor decodes the fetched instruction.
- It identifies the operation to be performed.
- Required source register are read and control signals are generated.
3. **EX - Execute**
- The ALU performs arithmetic or logical operations.
- Branch conditions are evaluated.
4. **MEM - Memory Access (MEM)**
- The processor access data memory.
- Load instructions read data from memory.
- Store instructions write data into memory.
5. **Write Back (WB)**
- The final result is written into the destination.
- The instruction completes its execution.
### 3. Characteristics of Pipelining
1. Instruction execution is divided into multiple stages.
2. Each stage performs specific task.
3. Different instruction execute in different stages.
4. Pipeline registers store intermediate results.
5. The clock period is determined by the slowest pipeline stage, plus register overhead.
6. Pipeline execution may be interrupted by hazards.
### 4. Limitations of Pipelining
1. Pipelining hazards can delay execution
2. Additional hardware is required.
3. Pipeline control becomes complex.
4. Branch instructions can cause pipeline flushing
5. Unequal stage delays reduce efficiency
6. Deeper pipelines can increase branch misprediction penalties.
### RISC ARCHITECTURE
RISC - Reduced Instruction Set Computer
- It is a processor design approach that uses a relatively simple and efficient set of instructions to improve execution performance.
- RISC processors are designed to execute simple instructions efficiently, making them suitable for pipelined execution.
- example - ARM, RISC-V, MIPS
### Characteristics of RISC Architecture
1. Simple instructions - RISC processors use simple instructions that performs specific operations. ex ADD R1, R2, R3 --> adds the content of R2 and R3 and store in R1.
2. Load-Store Architecture - Only load and store instructions access main memory. Arithmetic instructions operate on registers.
```
LOAD R1, 100
ADD R2, R1, R3
STORE R2, 200
```
3. Large number of registers - generally provide many general-purpose registers to reduce memory access.
4. Fixed length instructions - simplifies instruction decoding
5. Simple addressing modes - supports fewer and simpler addressing modes.
6. Efficient pipelining - simple instructions and predictable execution makes pipelining easier.
##### The classic RISC Pipeline consists of five stages
**Stage 1 : Instruction Fetch (IF):**
- The processor fetches the instruction from the instruction memory.
- OPERATIONS:
- PC provides the instruction address.
- Instruction memory returns the instruction.
- PC is normally updated to the next sequential instruction.
``` 
PC <-- PC + 4
```
**Stage 2 : Instruction Decode (ID):**
The processor decodes the instruction and reads the required registers.
OPERATIONS:
- Identifies the opcode.
- Reads source register.
- Generate control signals.
- May calculate branch- related information.
**Stage 3: Execute (EX):**
The ALU performs the required operation
ex - addition, subtraction, comparison and address calculation.
For a load instruction:
``` 
Effective address = base address + offset address
```

**Stage 4 : Memory Access (MEM):**
The processor accesses data memory.
- LOAD : Reads data from memory.
- STORE : Writes data to memory.
- Arithmetic instructions do not require actual data-memory access.

**Stage 5 : Write Back (WB):**
The processor writes the result into the destination register.
```
ADD R1, R2, R3
```
The result is stored in R1.

## **Pipeline Registers**

Pipeline registers are used to store intermediate information between consecutive pipeline stages.

The four main pipeline registers are:

|Register|Stores information|
|---|---|
|IF/ID|Fetched instruction and PC information|
|ID/EX|Decoded instruction, register operands and control signals|
|EX/MEM|ALU result, store data and control signals|
|MEM/WB|Memory output or ALU result and destination information|

These registers ensure that every instruction carries its required information to the next stage.

## **Example of RISC Pipeline Execution**

Consider:

```
I1: ADD R1, R2, R3
I2: SUB R4, R5, R6
I3: AND R7, R8, R9
```

These are independent instructions.

| Cycle | I1  | I2  | I3  |
| ----- | --- | --- | --- |
| 1     | IF  |     |     |
| 2     | ID  | IF  |     |
| 3     | EX  | ID  | IF  |
| 4     | MEM | EX  | ID  |
| 5     | WB  | MEM | EX  |
| 6     |     | WB  | MEM |
| 7     |     |     | WB  |
All three instructions overlap during execution.
## **Advantages of RISC Pipeline Architecture**

1. Simple instruction decoding.
2. Efficient pipeline execution.
3. Reduced control complexity.
4. Improved instruction throughput.
5. Better register utilization.
6. Easier implementation of forwarding and hazard detection in many designs.
## **Limitations**

1. Complex operations may require multiple simple instructions.
2. Performance depends on compiler optimization.
3. Pipeline hazards can reduce efficiency.
4. Memory access delays can affect execution.
5. Deeper pipelines require more complex control mechanisms

### PIPELINE PERFORMANCE
Pipeline performance measures how efficiently a processor executes instructions using overlapping stages.
The main performance parameters are:
1. Execution time
2. Speedup
3. Throughput
4. Efficiency
#### Execution time without pipelining
Suppose:

- Number of instructions = n
- Number of stages = k
- Time required by each stage = t

In a non-pipelined processor, one instruction must complete all k stages before the next instruction starts.

Therefore:

$$T_{non-pipeline}=n\times k\times t $$
## **Execution Time With Pipelining**

In a pipelined processor:

- The first instruction takes k clock cycles to complete.
- After the pipeline is filled, one instruction completes every clock cycle, assuming ideal conditions.

Therefore, for n instructions:

$$ \boxed{T_{pipeline}=(k+n-1)t} $$

Here, t is the common pipeline clock period, assuming equal stage delays and no hazards.

## **Speedup**

Speedup measures how much faster a pipelined processor is compared to a non-pipelined processor.

$$Speedup=\frac{T_{non-pipeline}}{T_{pipeline}} $$

Substituting:

$$ \boxed{Speedup=\frac{nk}{k+n-1}} $$

For a large number of instructions:

$$ \lim_{n\to\infty}Speedup=k $$

This means that the ideal maximum speedup approaches the number of pipeline stages.
## **Throughput**

Throughput refers to the number of instructions completed per unit time.

$$ \boxed{Throughput=\frac{Number\ of\ Instructions}{Total\ Execution\ Time}} $$

For an ideal pipeline:

$$ Throughput=\frac{n}{(k+n-1)t} $$

For a large number of instructions:

$$ Throughput\approx\frac{1}{t} $$

## **6. Pipeline Efficiency**

Efficiency measures how effectively the pipeline stages are utilized.

$$ \boxed{Efficiency=\frac{Speedup}{Number\ of\ Stages}} $$

Alternatively:

$$ Efficiency=\frac{n}{k+n-1} $$

To express it as a percentage:

$$ Efficiency\%=\frac{n}{k+n-1}\times100 $$EXAMPLE : A processor has a 5-stage pipeline. Each stage requires 2 ns. Calculate the execution time of 10 instructions in pipelined and non-pipelined processors. Also calculate speedup and efficiency.

**Given:**

$$ k=5,\quad n=10,\quad t=2ns $$

**Step 1: Non-pipelined execution time**

$$ T_{non}=n\times k\times t $$

$$ =10\times5\times2 $$

$$\boxed{T_{non}=100ns} $$

**Step 2: Pipelined execution time**

$$ T_{pipe}=(k+n-1)t $$

$$=(5+10-1)\times2 $$

$$ \boxed{T_{pipe}=28ns} $$

**Step 3: Speedup**

$$ Speedup=\frac{100}{28} $$

$$ \boxed{Speedup=3.57} $$

**Step 4: Efficiency**

$$Efficiency=\frac{Speedup}{k} $$

$$ =\frac{3.57}{5} $$

$$ \boxed{Efficiency=71.43\%} $$
#### **Factors Affecting Pipeline Performance**

1. Unequal stage delays.
2. Pipeline hazards.
3. Branch misprediction.
4. Memory access delays.
5. Pipeline register overhead.
6. Stalls and bubbles.
### PIPELINE HAZARDS
A pipeline hazard is a condition that prevents an instruction from executing in its expected clock cycle.
Hazards can cause:
- Pipeline stalls.
- Delayed instruction execution.
- Pipeline flushing.
- Reduced processor throughput.

There are three major types of pipeline hazards:
1. Structural Hazards
2. Data Hazards
3. Control Hazards
## **Structural Hazards**

A structural hazard occurs when two or more instructions require the same hardware resource simultaneously, but the resource cannot serve all of them.
**Example:**
Suppose a processor has a single memory unit used for both instruction fetching and data access.

Consider:
- Instruction I1 is performing a memory read during MEM.
- Instruction I2 needs to fetch its instruction during IF.

Both instructions require the same memory resource at the same time.
This creates a structural hazard.

**Solutions:**
1. Separate instruction and data memories or caches.
2. Use multi-ported memory.
3. Duplicate hardware resources.
4. Introduce pipeline stalls when necessary.
## **Data Hazards**

A data hazard occurs when an instruction depends on the result of a previous instruction that has not yet completed.

Consider:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

Here:

- I1 calculates the value of R1.
- I2 needs R1 as an input.
- I2 may try to read R1 before I1 writes the updated value.
This creates a data dependency.

### **Types of Data Hazards**

**A. RAW – Read After Write**

Also called a true dependency.
Occurs when an instruction reads a register before an earlier instruction writes its new value.

Example:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

I2 needs the value generated by I1.

**B. WAR – Write After Read**

Also called an anti-dependency.
Occurs when a later instruction writes to a register before an earlier instruction has read its original value.

Example:

```
I1: SUB R4, R1, R5
I2: ADD R1, R2, R3
```

I1 must read the original R1 before I2 overwrites it.

**C. WAW – Write After Write**

Also called an output dependency.
Occurs when two instructions write to the same destination, and the writes happen in the wrong order.
Example:

```
I1: MUL R1, R2, R3
I2: ADD R1, R4, R5
```

The final value of R1 must correspond to I2, because I2 comes later in program order.

### **Comparison of Data Hazards**

|Hazard|Full form|Dependency|
|---|---|---|
|RAW|Read After Write|True dependency|
|WAR|Write After Read|Anti-dependency|
|WAW|Write After Write|Output dependency|
### **Methods to Resolve Data Hazards**

**1. Operand Forwarding (Bypassing)**

Forwarding sends the result directly from a later pipeline stage to an earlier stage that needs it, without waiting for register write-back.
For example:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

Instead of waiting for I1 to write R1 into the register file, its result is forwarded directly to the ALU input of I2.

**2. Pipeline Stalling**
A stall temporarily stops instruction progression until the required data becomes available.
A bubble (NOP) is inserted into the pipeline.

**3. Register Renaming**
Register renaming assigns different physical registers to instructions to eliminate false dependencies such as WAR and WAW.
## **Control Hazards**

A control hazard occurs when the processor encounters a branch or jump instruction and does not immediately know which instruction should execute next.
Example:

```
I1: BEQ R1, R2, LABEL
I2: ADD R3, R4, R5
I3: SUB R6, R7, R8
```

If the branch is taken, I2 and I3 may not be the correct instructions to execute.

The processor must determine the branch outcome and the correct next instruction address.

### **Methods to Resolve Control Hazards**

**1. Pipeline Stalling**

The processor waits until the branch decision is known.

**2. Branch Prediction**

The processor predicts whether the branch will be taken or not taken and fetches instructions accordingly.

**3. Delayed Branching**

The instruction immediately following the branch is executed before the branch takes effect, where supported by the ISA.

**4. Pipeline Flushing**

If the processor predicts the wrong branch direction, incorrectly fetched instructions are removed from the pipeline.
## **Importance of Hazard Detection**

- Prevents incorrect execution.
- Maintains data correctness.
- Improves pipeline efficiency.
- Reduces unnecessary stalls.
- Supports efficient instruction scheduling.