## Instructions 
### Overview
**Simplez** has considerably small and simple set of instructions (8 instructions in total). **Words** are 12 bits long. All instructions have **word** length and are divided into 2 parts:
* **Opcode** (CO): Operation code (_ST_, _LD_, _ADD_, etc)
* **Operand** (CD): Data used in the operation (ignored if not used)
<img src="https://user-images.githubusercontent.com/121232471/211212557-9cef29f8-363f-4ff5-8f9a-227be43f84d6.png" width="500"/>

### Instruction set
Simplez has 8 distinct instructions:
* **000 ST (Store)**: Acc &rarr; M[operand]
* **001 LD (Load)**: Acc &larr; M[operand]
* **010 ADD (Add)**: Acc &larr; Acc + M[operand]
* **011 BR (Branch)**: PC &larr; operand
* **100 BZ (Conditional branch)**: if Z = 1 PC &larr; operand
* **101 CLR (Clear)**: Acc &larr; 0
* **110 DEC (Decrement)**: Acc &larr; Acc - 1
* **111 HALT (Halt)**: Halts processor
