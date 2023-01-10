Simplez follows a Von Neumann computer architecture:
* Shared **Memory** between _data_ and _intructions_
* Shared **Data bus** between _data_ and _instructions_
* **Processing unit** with an **Arithmetic logic unit** (ALU) and **internal register**
* **Control unit** with a **program counter** and one **intruction register**
* Simple _input/output_ mechanisms

<img src ="https://user-images.githubusercontent.com/121232471/211202466-392ec4fb-a4aa-40e6-b754-808d0ff4bb34.png" alt="drawing" width="600"/>

>CPU internal structure


The processor can only execute one instruction at a time.

<img src ="https://user-images.githubusercontent.com/121232471/211220807-ff5c5d8c-bb97-4524-9ae4-86b356bc2e1b.png" alt="drawing" width="800"/>

> Example of complete structure by Obijuan


***

## Processor components
The main components of the processor are:

### Registers
_Registers_ are used all throughout the processor. Their main function is to store information temporarily outside of the main **memory**. The black box model of a register can be defined as: 

**Inputs** 
* **data**: _Array_ being stored
* **ld**: Enable data input
* **clk**: Clock signal (Not present in _asynchronous registers_)
* **clr**: Clears _array_ stored (Ignores _clk_) 

**Outputs**: 
* **out**: Outputs the array being stored 

The three main types used in the processor are as follows:
* **Ansynchronous registers**: Stores data whenever _ld_ is active
* **Synchronous registers**: Stores data on a _falling edge_ if _ld_ is active
* **Incrementable registers**: A synchronous register able to increment its value _synchronously_

### Arithmetic Logic Unit (ALU)
Performs all operations **asynchronously** involving _data_.

**Inputs**: _Operand 1_, _operand 2_ and the microinstructions mentioned ahead.

**Outputs**: Operation _output_ and the _Z bit_.

Available operations:
* **pac**: Set the output to zero, ignore operands.
* **sum**: Sets the output to the input operands added together.
* **tra2**: Transfers _operand 2_ to the _output_, ignores _operand 1_.
* **dec1**: Subtracts 1 from the _operand 1_, ignores _operand 2_.

The Z bit is set to 1 only if the output is zero.

<img src ="https://user-images.githubusercontent.com/121232471/211202506-adc40771-d904-46d5-8dbe-7ffd747d6402.png" alt="drawing" width="300"/>


### Sequencer
Translates the input instruction to its corresponding microinstructions.

**Inputs** :
* **CO**: Instruction register's _Operation field_
* **clk**: Clock signal
* **_Z bit_**: Active if _Acc_ is 0 

**Outputs**: 
* **eac**: _Accumulator_ input enable
* **eri**: _Instruction register_ input enable
* **incp**: Increment _program counter_
* **ecp**: _Program counter_ input enable
* **ccp**: Set to 0 _program counter_
* **era**: _Address register_ input enable
* **pac**: _ALU_ operation

* **sum**: _ALU_ operation 
* **tra2**: _ALU_ operation
* **dec1**: _ALU_ operation
* **lec**: Read _memory_ or _input port_
* **esc**: Write in _memory_ or _output port_
* **sac**: _Acc_ output enable
* **sri**: Instruction's _Data field_ output enable
* **scp**: _Program counter_ output enable

The sequencer is a **Finite State Machine** (FSM) composed of 4 states:
* **I0** (Instruction 0): Read next instruction in memory.
* **I1** (Instruction 1): Performs the instruction and prepares the next instruction on data-less instructions. Prepares the data on if necessary.
* **O0** (Operation 0): Performs the operation the instruction demands.
* **O1** (Operation 1): Prepares the next instruction.


<img src ="https://user-images.githubusercontent.com/121232471/211198043-487275f3-e058-44af-baed-d8e9daf50a1b.png" alt="drawing" width="200"/>

### Main memory
The simplez processor's memory is entirely **_synchronous_ Random Access Memory** (RAM).
It lacks **caches** or **Read Only Memory** (ROM). _Synchronous_ memory simplifies the entire process of reading/writing data, despite its physical limitations.

### Clock module
The clock module is responsible for transforming the _base clock signal_ to the processor's demands. It also has a _trace mode_ used for debugging.

