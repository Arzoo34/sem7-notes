### Branch Instruction
A branch instruction changes the normal sequence of program execution. Normally, the processor executes instructions sequentially but a branch instruction may change the next instruction based on a condition.
```
if (x > 10)
    y = 20;
else
    y = 30;
```
The processor must decide which instruction to fetch next.
This creates a problem in pipelining because the processor may not immediately know whether the branch condition is true or false.
### Branch Prediction
Branch prediction is a technique used by modern processors to predict the outcome of a branch instruction before its actual result is known.
It helps the processor continue fetching and executing instructions without waiting for the branch condition to be evaluated.
### **Why is branch prediction needed?**

Consider a five-stage pipeline:

- IF – Instruction Fetch
- ID – Instruction Decode
- EX – Execute
- MEM – Memory Access
- WB – Write Back

Suppose a branch instruction is encountered.
The processor may not know the correct next instruction until the branch condition is evaluated.

Without branch prediction:
- The processor may have to stall.
- Pipeline stages remain idle.
- Pipeline performance decreases.
With branch prediction:
- The processor predicts the branch outcome.
- It fetches the predicted next instructions.
- If the prediction is correct, execution continues normally.
- If incorrect, wrongly fetched instructions are flushed and the correct instructions are fetched.

### **4. Types of branch prediction**

**A. Static branch prediction**
Static prediction does not use the previous runtime behavior of a branch. It follows a fixed rule.
Common techniques:
1. **Always Taken:** Assume every branch will be taken.
2. **Always Not Taken:** Assume every branch will not be taken.
3. **Backward Taken, Forward Not Taken (BTFNT):** Predict backward branches as taken and forward branches as not taken.
```
for (int i = 0; i < 10; i++) {
    cout << i;
}
```
The loop contains a backward branch. BTFNT predicts that the branch will be taken because loops usually repeat.

**B. Dynamic branch prediction**
Dynamic prediction uses the actual past behavior of a branch to predict its future behavior.
Common techniques:
**1-bit predictor**
- Stores the previous outcome of a branch.
- If the branch was taken previously, predicts taken.
- If it was not taken previously, predicts not taken.

Example:

|Previous outcome|Prediction|
|---|---|
|Taken|Taken|
|Not Taken|Not Taken|

Limitation: A single unusual outcome can change the prediction immediately.
**2-bit saturating counter predictor**
It uses four states:
## **2-bit branch predictor**

**Strongly Taken (ST)**

**Weakly Taken (WT)**

**Weakly Not Taken (WNT)**

**Strongly Not Taken (SNT)**

Conceptual state sequence. Actual transitions move one state toward Taken or Not Taken after each outcome.

The prediction is:

- ST and WT → Predict Taken.
- WNT and SNT → Predict Not Taken.

A single incorrect outcome changes the state by only one step. Therefore, it is more reliable than a 1-bit predictor for repetitive patterns such as loops.
### **Advantages of branch prediction**

1. Reduces pipeline stalls.
2. Improves instruction throughput.
3. Increases processor performance.
4. Keeps pipeline stages busy.
5. Supports efficient execution of loops and conditional statements.
### **Disadvantages**

1. Incorrect prediction causes pipeline flushing.
2. Branch prediction hardware increases processor complexity.
3. Prediction tables require additional storage.
4. Wrong predictions waste processor cycles and energy.

### Branch Direction Prediction
Branch direction prediction determines whether a conditional branch will be:
1. Taken : The processor jumps to the branch target address.
2. Not Taken : The processor continues with the next sequential instruction.
```
if (x > 5)
    y = 10;
else
    y = 20;
```
if x = 8, the branch to the if block is taken. Otherwise, the processor follows the not taken path.
### Techniques used for branch direction prediction

**A. Static Prediction**
Uses fixed rules without learning the past execution.
ex :
1. Always taken.
2. Always not taken.
3. Backward taken, forward not taken.

**B. Dynamic Prediction**
Uses previous branch outcomes.
ex:
1. 1 bit predictor
2. 2 bit predictor
3. correlating or two level predictors.

### HIERACHICAL PREDICTION
Hierarchical branch prediction uses multiple levels of prediction mechanisms to improve prediction accuracy.
Instead of depending on a single predictor, the processor can use simpler prediction structures first and more sophisticated structures when needed.
A typical conceptual arrangement:
1. **First-level predictor:** A fast, relatively simple predictor provides an initial prediction.
2. **Second-level predictor:** A more advanced predictor uses additional branch history or patterns.
3. **Selection mechanism:** A selector may choose which predictor's result to trust.
### **Advantages**

- Better prediction accuracy.
- Reduces the number of incorrect predictions.
- Improves pipeline performance.
- Can identify repeated branch patterns.

### **Limitations**

- More hardware complexity.
- Greater storage requirements.
- More power consumption.
- Advanced prediction structures can take additional time to access.

### If-Conversion
If-conversion is a compiler optimization technique that replaces control-flow branches with conditional instructions.
Its main purpose is to reduce branch instructions and avoid branch prediction penalties.
```
if (a > b)
    x = a;
else
    x = b;
```
This program contains a conditional branch.

After if-conversion, the compiler may use conditional instructions to select the correct value without changing the control flow.
#### How does it works?
Traditional control flow:

```
          Condition
          /      \
       True      False
        |          |
      x = a      x = b
         \        /
          Continue
```

After if-conversion:

```
      Evaluate condition
             |
      Conditional select
             |
          Continue
```

The processor executes conditional operations instead of choosing between two separate instruction paths.

### Conditional move
Conditional move is an instruction that updates a destination register only when a specified condition is true.
```
MOV R1, R2
CMOVGT R1, R3
```
Explanation:

- First, copy the value of R2 into R1.
- Then, if the condition is greater than is true, copy R3 into R1.
- Otherwise, R1 retains its original value.
if (a > b)
    x = a;
else
    x = b;

### Instruction Level Parallelism
Instruction-Level Parallelism (ILP) is the ability of a processor to execute multiple independent instructions simultaneously or in overlapping time periods.
The purpose is to improve processor performance by using available execution resources efficiently.
```
I1: ADD R1, R2, R3
I2: SUB R4, R5, R6
I3: MUL R7, R8, R9
```
All three instructions are independent because they use different registers.

Therefore, the processor may execute them in parallel if sufficient execution units are available.
### **2. Techniques to achieve ILP**

**A. Pipelining**

Different instructions execute in different pipeline stages simultaneously.

**B. Superscalar execution**

A superscalar processor can issue multiple instructions in one clock cycle using multiple execution units.

**C. Out-of-order execution**

The processor executes ready instructions before earlier instructions that are waiting for data, while preserving the correct architectural result.

**D. Compiler instruction scheduling**

The compiler rearranges independent instructions to reduce delays.

### **3. Instruction dependencies**

Instruction dependencies occur when one instruction depends on the result or ordering of another instruction.
There are two important dependencies in this unit:

**A. RAW – Read After Write**

Also called a true data dependency.

Example:

```
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
```

Explanation:

- I1 writes its result into R1.
- I2 reads R1.
- Therefore, I2 must wait for the correct value produced by I1.

**B. WAW – Write After Write**

Also called an output dependency.

Example:

```
I1: ADD R1, R2, R3
I2: SUB R1, R4, R5
```

Explanation:

- Both instructions write into R1.
- The final value of R1 must come from I2.
- If I2 completes before I1 in an out-of-order processor, I1 could incorrectly overwrite the newer value.
### **Register optimization – Register renaming**

Register renaming is a technique used to remove false dependencies such as WAR and WAW.

It assigns different physical registers to instructions that use the same architectural register.

Example:

Original instructions:

```
I1: ADD R1, R2, R3
I2: SUB R1, R4, R5
```

After register renaming:

```
I1: ADD P1, R2, R3
I2: SUB P2, R4, R5
```

Now both instructions write to different physical registers.

This eliminates the WAW dependency.

### **5. Duplicating register values**

Another way to reduce register-related dependencies is to duplicate a value into another register.

Example:

```
MOV R8, R1
ADD R1, R2, R3
SUB R4, R8, R5
```

Here:

- R8 stores a copy of the original value of R1.
- The ADD instruction can update R1.
- The SUB instruction can still read the old value from R8.

This helps avoid a read-after-write conflict when the original value is needed later.

### **6. Advantages of ILP**

1. Improves processor throughput.
2. Uses multiple execution units efficiently.
3. Reduces idle processor cycles.
4. Improves overall performance.
5. Allows independent instructions to execute concurrently.

### **7. Limitations of ILP**

1. Data dependencies restrict parallel execution.
2. Branches create control dependencies.
3. Hardware complexity increases.
4. More execution units increase power consumption.
5. Memory delays can limit parallelism.