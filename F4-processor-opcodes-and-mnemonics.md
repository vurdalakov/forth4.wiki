| Opcode | Mnemonic | Name | Syntax | Example |
| ------ | -------- | ---- | ------ | ------- |
| 0 | NOP | No operation | `NOP` | `NOP` |
| 1 | HLT | Halt | `HLT` | `HLT` |
| 2 | JMP | Jump | `JMP <label|offset>` | `JMP loop` |
| 3 | JMZ | Jump if zero | `JMZ <label|offset>` | `JMZ loop` |
| 4 | PUT | Put | `PUT <reg> <value>` | `PUT R0 0xFF` |
| 5 | INC | Increment | `INC <reg>` | `INC R2` |
| 6 | DEC | Decrement | `DEC <reg>` | `DEC R2` |
| 7 | OUT | Output | `OUT <reg> <port>` | `OUT R0 0` |
| 8 | LOD | Load | `LOD <reg1> <reg2>` | `LOD R0 R1` |
| 9 | MOV | Move | `MOV <reg1> <reg2>` | `MOV R0 R1` |
| 10 | AND | And | `AND <reg1> <reg2>` | `AND R0 R1` |
| 11 | OR | Or | `OR <reg1> <reg2>` | `OR R0 R1` |
| 12 | XOR | Xor | `XOR <reg1> <reg2>` | `XOR R0 R1` |
| 13 | NOT | Not | `NOT <reg>` | `NOT R1` |
| 14 | SHL | Shift left | `SHL <reg> <value>` | `SHL R0 8` |
| 15 | SHR | Shift right | `SHR <reg> <value>` | `SHR R0 8` |
| 16 | PSH | Push | `PUSH <reg>` | `PUSH R1` |
| 17 | POP | Pop | `POP <reg>` | `POP R1` |
| 18 | CALL | Call | `CALL <label>` | `CALL printstr` |
| 19 | RET | Return | `RET` | `RET` |
| 20 | STO | Store | `STO <reg1> <reg2>` | `STO R0 R1` |
