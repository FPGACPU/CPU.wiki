### Simplez CPU 

## Contents
1. Arquitecture
2. Behaviour
3. Assembler syntax

## 1. Arquitecture
Simplez follows a Von Neumann computer arquitecture:
* Shared ****Memory**** between _data_ and _intructions_
* Shared ****Data bus**** between _data_ and _instructions_
* ****Processing unit**** with an ****Arithmetic logic unit**** and ****internal registers****
* ****Control unit**** with a ****program counter**** and one ****intruction register****
* Simple _input/output_ mechanisms

The processor can only execute one instruction at a time.
The main components of the processor are:

### Arithmetic Logic Unit (ALU)
Performs all operations ****asynchronously**** involving _data_.

**Inputs** _operand 1_, _operand 2_ and the microinstructions mentioned ahead.

**Outputs**: operation _output_.

Available operations:
* ****pac****: set to cero output
* ****sum****: adds input operands
* ****tra2****: transfers _operand 2_ to the _output_
* ****dec1****: subtracts 1 the _operand 1_

### Secuencer
Translates the input instructution to its corresponding microinstructions.

**Inputs** :
 Instruction's _Operation field_, _clock_ and _Z bit_.

**Outputs**: 
* **eac**: _Accumulator_ input open
* **eri**: _Instruction register_ input open
* **incp**: Increment _program counter_
* **ecp**: _Program counter_ input open
* **ccp**: set to 0 _program counter_
* **era**: _Address register_ input open
* **pac**: _ALU_ operation

* **sum**: _ALU_ operation 
* **tra2**: _ALU_ operation
* **dec1**: _ALU_ operation
* **lec**: Read _memory_ or _input port_
* **esc**: Write in _memory_ or _output port_
* **sac**: _Acc_ output open
* **sri**: Instruction's _Data field_ output open
* **scp**: _Program counter_ output open 

The sequencer is a **Finite State Machine** (FSM) composed of 4 states:
* **I0** (Instruction 0): Read next instruction in memory.
* **I1** (Instruction 1): Performs the instruction and prepares the next instruction on data-less instructions. Prepares the data on if necessary.
* **O0** (Operation 0): Performs the operation the instruction demands.
* **O1** (Operation 1): Prepares the next instruction.


<img src ="https://user-images.githubusercontent.com/121232471/211198043-487275f3-e058-44af-baed-d8e9daf50a1b.png" alt="drawing" width="200"/>


