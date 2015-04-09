| Opcode | Mnemonic | Name | Syntax | Comment |
| ------ | -------- | ---- | ------ | ------- |
| 0 | NOP | No operation | `NOP` | |
| 1 | HLT | Halt | `HLT` | |
| 2 | JMP | Jump | `JMP <reg>` | Relative address |
| 3 | JMZ | Jump if zero | `JMZ <reg1> <reg2>` | Relative address (reg1), if 0 == reg2 |
| 4 | PUT | Put | `PUT <reg> <value|label>` | reg = value |
| 5 | INC | Increment | `INC <reg>` | reg++ |
| 6 | DEC | Decrement | `DEC <reg>` | reg-- |
| 7 | OUT | Output | `OUT <reg1> <reg2>` | reg2 -> port/reg1 |
| 8 | LOD | Load | `LOD <reg1> <reg2>` | reg1 = (reg2) |
| 9 | MOV | Move | `MOV <reg1> <reg2>` | reg1 = reg2 |
| 10 | AND | And | `AND <reg1> <reg2>` | reg1 = reg1 & reg2 |
| 11 | OR | Or | `OR <reg1> <reg2>` | reg1 = reg1 &#124; reg2 |
| 12 | XOR | Xor | `XOR <reg1> <reg2>` | reg1 = reg1 ^ reg2 |
| 13 | NOT | Not | `NOT <reg>` | reg = ~reg |
| 14 | SHL | Shift left | `SHL <reg1> <reg2>` | reg1 = reg1 << reg2 |
| 15 | SHR | Shift right | `SHR <reg1> <reg2>` | reg1 = reg1 >> reg2 |
| 16 | PSH | Push | `PUSH <reg>` | hardware stack |
| 17 | POP | Pop | `POP <reg>` | hardware stack |
| 18 | CLL | Call | `CALL <reg>` | IP = reg |
| 19 | RET | Return | `RET` | |
| 20 | STO | Store | `STO <reg1> <reg2>` | (reg1) = reg2 |
| 21 | ADD | Add | `ADD <reg1> <reg2>` | reg1 = reg1 + reg2 |
| 22 | NEG | Negate | `NEG <reg>` | reg = -reg |
| 23 | MUL | Multiply | `MUL <reg1> <reg2>` | reg1 = reg1 * reg2 |
| 24 | DIV | Divide | `DIV <reg1> <reg2>` | reg1 = reg1 / reg2<br />reg2 = reg1 % reg2 |
| 25 | GTO | Go to | `GTO <reg>` | Absolute address |
| 26 | GTZ | Go to if zero | `GTZ <reg1> <reg2>` | Absolute address (reg1), if 0 == reg2 |
