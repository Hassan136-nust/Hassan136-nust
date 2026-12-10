# CS-339 Computer Architecture — Lab 13: Open-Ended Lab

## User request

Give task-wise code for the VitalCore lab.

### Lab specification

A medical-devices company needs a tiny processor, VitalCore, to process heart-rate readings. It has no data memory or branches. Before every run, readings, age and limits are encoded as immediate values in the program. Results remain in registers for the display unit.

| Block | Specification |
|---|---|
| PC | 5 bits, reset to 0, increment each clock, stop after HALT |
| Instruction memory | 32 × 16 bits, combinational read, initialized using `$readmemh` |
| Register file | 8 × 16 bits, R0 always zero, two operand read ports, one rising-edge write port, third display read port |
| ALU | 16-bit combinational |
| Immediate | Unsigned 9 bits (0–511) |

R-type: opcode [15:12], rd [11:9], rs1 [8:6], rs2 [5:3], 000 [2:0].

I-type (LI only): opcode [15:12], rd [11:9], immediate [8:0].

Core instructions: LI (0000), ADD, SUB, PACK, HALT (1111). Choose at least five of HRV, AVG, PEAK, LOWEST, BRADY, TACHY, HRMAX and ZONE. PACK combines the high and low limits into one 16-bit value. AVG must round down without overflow.

Instructor's worked example: LI R1,72 (0248); LI R2,76 (044C); AVG R3,R1,R2 = 74; HRV R4,R1,R2 = 4; PEAK R5,R1,R2 = 76; LI R6,100 (0C64); TACHY R6,R5,R6 = 0; LI R7,45 (0E2D); HRMAX R7,R7 = 175; HALT.

---

# Complete task-wise solution

VitalCore is a 16-bit single-cycle customized processor using Verilog, rather than a complete RISC-V processor. We implement all eight optional functions. The lab does not specify numbered tasks, so the solution is divided into eight tasks.

## Task 1: Define instruction set and opcodes

| Instruction | Binary opcode | Hex | Operation |
|---|---|---|---|
| LI | 0000 | 0 | Load immediate |
| ADD | 0001 | 1 | Addition |
| SUB | 0010 | 2 | Subtraction |
| PACK | 0011 | 3 | Combine high and low limits |
| HRV | 0100 | 4 | Absolute difference |
| AVG | 0101 | 5 | Average |
| PEAK | 0110 | 6 | Maximum reading |
| LOWEST | 0111 | 7 | Minimum reading |
| BRADY | 1000 | 8 | Slow heart-rate alarm |
| TACHY | 1001 | 9 | Fast heart-rate alarm |
| HRMAX | 1010 | A | 220 − age |
| ZONE | 1011 | B | Heart-rate classification |
| HALT | 1111 | F | Stop execution |

### Instruction formats

| Format | [15:12] | [11:9] | [8:6] | [5:3] | [2:0] |
|---|---|---|---|---|---|
| R-type | Opcode | rd | rs1 | rs2 | 000 |

| Format | [15:12] | [11:9] | [8:0] |
|---|---|---|---|
| I-type | 0000 | rd | Immediate |

## Task 2: Program counter

**File: `program_counter.v`**

The PC is 5 bits, starts from zero, increments after every instruction and stops at HALT.

```verilog
module program_counter (
    input clk,
    input reset,
    input halt,
    output reg [4:0] pc
);
    always @(posedge clk or posedge reset) begin
        if (reset)
            pc <= 5'd0;
        else if (!halt)
            pc <= pc + 5'd1;
    end
endmodule
```

## Task 3: Instruction memory

**File: `instruction_memory.v`**

```verilog
module instruction_memory (
    input [4:0] address,
    output [15:0] instruction
);
    reg [15:0] memory [0:31];
    integer i;
    initial begin
        // Fill unused locations with HALT
        for (i = 0; i < 32; i = i + 1)
            memory[i] = 16'hF000;
        $readmemh("program.hex", memory);
    end
    assign instruction = memory[address];
endmodule
```

The memory is combinational: whenever the PC changes, the instruction output changes automatically.

## Task 4: Register file

**File: `register_file.v`**

Eight 16-bit registers, two ALU read ports, one write port, and one display port. R0 always remains zero.

```verilog
module register_file (
    input clk,
    input reset,
    input reg_write,
    input [2:0] rs1,
    input [2:0] rs2,
    input [2:0] rd,
    input [15:0] write_data,
    input [2:0] display_addr,
    output [15:0] read_data1,
    output [15:0] read_data2,
    output [15:0] display_data
);
    reg [15:0] registers [0:7];
    integer i;
    // Combinational read ports
    assign read_data1 = (rs1 == 0) ? 16'd0 : registers[rs1];
    assign read_data2 = (rs2 == 0) ? 16'd0 : registers[rs2];
    assign display_data = (display_addr == 0) ?
                          16'd0 : registers[display_addr];
    // Register writing
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            for (i = 0; i < 8; i = i + 1)
                registers[i] <= 16'd0;
        end
        else if (reg_write && rd != 3'd0) begin
            registers[rd] <= write_data;
        end
    end
endmodule
```

## Task 5: ALU with all eight heart-rate functions

**File: `alu.v`**

```verilog
module alu (
    input [15:0] a,
    input [15:0] b,
    input [3:0] opcode,
    output reg [15:0] result
);
    // Extra bit prevents overflow during averaging
    wire [16:0] sum_extended;
    assign sum_extended = {1'b0, a} + {1'b0, b};

    always @(*) begin
        case (opcode)
            // ADD
            4'h1: result = a + b;
            // SUB
            4'h2: result = a - b;
            // PACK
            4'h3: result = {a[7:0], b[7:0]};
            // A1: HRV - Absolute difference
            4'h4: begin
                if (a >= b)
                    result = a - b;
                else
                    result = b - a;
            end
            // A2: AVG - Average without overflow
            4'h5: result = sum_extended[16:1];
            // A3: PEAK - Maximum reading
            4'h6: result = (a > b) ? a : b;
            // A4: LOWEST - Minimum reading
            4'h7: result = (a < b) ? a : b;
            // A5: BRADY - Slow heart-rate alarm
            4'h8: result = (a < b) ? 16'd1 : 16'd0;
            // A6: TACHY - Fast heart-rate alarm
            4'h9: result = (a > b) ? 16'd1 : 16'd0;
            // A7: HRMAX - Age-predicted maximum
            4'hA: result = 16'd220 - a;
            // A8: ZONE - Heart-rate classification
            4'hB: begin
                if (a < {8'b0, b[7:0]})
                    result = 16'd0;
                else if (a > {8'b0, b[15:8]})
                    result = 16'd2;
                else
                    result = 16'd1;
            end
            default: result = 16'd0;
        endcase
    end
endmodule
```

### Understanding ZONE, BRADY and TACHY

With low limit 60 and high limit 100:

| Reading | BRADY | TACHY | ZONE |
|---|---:|---:|---:|
| Below 60 | 1 | 0 | 0 (slow) |
| 60–100 inclusive | 0 | 0 | 1 (normal) |
| Above 100 | 0 | 1 | 2 (fast) |

PACK = (100 << 8) OR 60 = 0x643C. These are the lab's example limits, not clinical diagnostic rules.

## Task 6: Control unit

**File: `control_unit.v`**

| Instruction | reg_write | imm_select | halt |
|---|---:|---:|---:|
| LI | 1 | 1 | 0 |
| ALU instructions | 1 | 0 | 0 |
| HALT | 0 | 0 | 1 |
| Undefined opcode | 0 | 0 | 0 |

```verilog
module control_unit (
    input [3:0] opcode,
    output reg reg_write,
    output reg imm_select,
    output reg halt
);
    always @(*) begin
        reg_write = 1'b0;
        imm_select = 1'b0;
        halt = 1'b0;
        case (opcode)
            4'h0: begin
                reg_write = 1'b1;
                imm_select = 1'b1;
            end
            4'h1, 4'h2, 4'h3,
            4'h4, 4'h5, 4'h6,
            4'h7, 4'h8, 4'h9,
            4'hA, 4'hB: begin
                reg_write = 1'b1;
                imm_select = 1'b0;
            end
            4'hF: begin
                reg_write = 1'b0;
                halt = 1'b1;
            end
            default: begin
                reg_write = 1'b0;
                imm_select = 1'b0;
                halt = 1'b0;
            end
        endcase
    end
endmodule
```

## Task 7: Integrate all modules

### Datapath

```mermaid
flowchart TD
    PC["5-bit PC"] --> IM["Instruction memory"]
    IM -->|Opcode| CU["Control unit"]
    IM -->|rd, rs1, rs2| RF["Register file"]
    IM -->|imm9| ZE["Zero extend"]
    RF -->|A and B| ALU["16-bit ALU"]
    ZE --> MUX
    ALU --> MUX["Write-back MUX"]
    MUX -->|Write data| RF
    CU -->|HALT| PC
    CU -->|Register write| RF
    CU -->|Immediate select| MUX
    IM -->|Opcode| ALU
    RF --> DISP["Display data"]
```

**File: `vitalcore.v`**

```verilog
module vitalcore (
    input clk,
    input reset,
    input [2:0] display_addr,
    output [15:0] display_data,
    output [4:0] pc,
    output [15:0] instruction,
    output halt
);
    wire [3:0] opcode;
    wire [2:0] rd;
    wire [2:0] rs1;
    wire [2:0] rs2;
    wire [15:0] immediate;
    wire [15:0] read_data1;
    wire [15:0] read_data2;
    wire [15:0] alu_result;
    wire [15:0] write_data;
    wire reg_write;
    wire imm_select;

    assign opcode = instruction[15:12];
    assign rd     = instruction[11:9];
    assign rs1    = instruction[8:6];
    assign rs2    = instruction[5:3];
    assign immediate = {7'b0, instruction[8:0]};

    program_counter PC (
        .clk(clk), .reset(reset), .halt(halt), .pc(pc)
    );
    instruction_memory IM (
        .address(pc), .instruction(instruction)
    );
    control_unit CU (
        .opcode(opcode), .reg_write(reg_write),
        .imm_select(imm_select), .halt(halt)
    );
    register_file RF (
        .clk(clk), .reset(reset),
        .reg_write(reg_write && !halt),
        .rs1(rs1), .rs2(rs2), .rd(rd),
        .write_data(write_data),
        .display_addr(display_addr),
        .read_data1(read_data1),
        .read_data2(read_data2),
        .display_data(display_data)
    );
    alu ALU (
        .a(read_data1), .b(read_data2),
        .opcode(opcode), .result(alu_result)
    );
    assign write_data = imm_select ? immediate : alu_result;
endmodule
```

## Task 8: Program and testbenches

### Part A: Assembly program

We use readings of 54 and 112 BPM, age 35 years, low limit 60 and high limit 100.

| PC | Assembly instruction | Hex code | Result |
|---:|---|---|---|
| 0 | LI R1, 54 | 0236 | R1 = 54 |
| 1 | LI R2, 112 | 0470 | R2 = 112 |
| 2 | AVG R3, R1, R2 | 5650 | R3 = 83 |
| 3 | HRV R4, R1, R2 | 4850 | R4 = 58 |
| 4 | PEAK R5, R1, R2 | 6A50 | R5 = 112 |
| 5 | LOWEST R6, R1, R2 | 7C50 | R6 = 54 |
| 6 | LI R7, 60 | 0E3C | R7 = 60 |
| 7 | BRADY R6, R6, R7 | 8DB8 | R6 = 1 |
| 8 | LI R7, 100 | 0E64 | R7 = 100 |
| 9 | TACHY R5, R5, R7 | 9B78 | R5 = 1 |
| 10 | LI R7, 60 | 0E3C | R7 = 60 |
| 11 | LI R6, 100 | 0C64 | R6 = 100 |
| 12 | PACK R7, R6, R7 | 3FB8 | R7 = 25660 |
| 13 | ZONE R6, R1, R7 | BC78 | R6 = 0 |
| 14 | ZONE R5, R2, R7 | BAB8 | R5 = 2 |
| 15 | LI R7, 35 | 0E23 | R7 = 35 |
| 16 | HRMAX R7, R7, R0 | AFC0 | R7 = 185 |
| 17 | HALT | F000 | Stop |

Some registers are reused because only seven registers are writable. Intermediate results can be observed in the simulation waveform or console.

### Part B: Hexadecimal file

**File: `program.hex`**

Do not save this as a .v file.

```text
0236
0470
5650
4850
6A50
7C50
0E3C
8DB8
0E64
9B78
0E3C
0C64
3FB8
BC78
BAB8
0E23
AFC0
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
F000
```

### Part C: Complete processor testbench

**File: `vitalcore_tb.v`**

```verilog
`timescale 1ns/1ps

module vitalcore_tb;
    reg clk;
    reg reset;
    reg [2:0] display_addr;
    wire [15:0] display_data;
    wire [4:0] pc;
    wire [15:0] instruction;
    wire halt;
    integer i;
    integer errors;

    vitalcore DUT (
        .clk(clk), .reset(reset),
        .display_addr(display_addr),
        .display_data(display_data),
        .pc(pc), .instruction(instruction), .halt(halt)
    );

    // Clock period = 10 ns
    initial clk = 0;
    always #5 clk = ~clk;

    // Display execution trace
    always @(posedge clk) begin
        if (!reset && !halt) begin
            $display(
                "PC=%0d | Instruction=%h | R%0d = %0d",
                pc, instruction, DUT.rd, DUT.write_data
            );
        end
    end

    task check_register;
        input [2:0] address;
        input [15:0] expected;
        begin
            display_addr = address;
            #1;
            if (display_data == expected)
                $display("PASS: R%0d = %0d", address, display_data);
            else begin
                $display("FAIL: R%0d = %0d, Expected = %0d",
                         address, display_data, expected);
                errors = errors + 1;
            end
        end
    endtask

    initial begin
        $dumpfile("vitalcore.vcd");
        $dumpvars(0, vitalcore_tb);
        errors = 0;
        reset = 1;
        display_addr = 0;

        #12;
        reset = 0;

        wait(halt == 1'b1);
        #10;

        $display("\n--- FINAL REGISTER VALUES ---");
        for (i = 0; i < 8; i = i + 1) begin
            display_addr = i;
            #1;
            $display("R%0d = %0d", i, display_data);
        end

        $display("\n--- REGISTER VERIFICATION ---");
        check_register(0, 0);
        check_register(1, 54);
        check_register(2, 112);
        check_register(3, 83);
        check_register(4, 58);
        check_register(5, 2);
        check_register(6, 0);
        check_register(7, 185);

        #30;
        if (pc == 5'd17)
            $display("PASS: PC stopped at HALT");
        else begin
            $display("FAIL: PC changed after HALT");
            errors = errors + 1;
        end

        reset = 1;
        #2;
        if (pc == 5'd0)
            $display("PASS: Reset restarted PC");
        else
            errors = errors + 1;

        if (errors == 0)
            $display("\nALL PROCESSOR TESTS PASSED");
        else
            $display("\nTOTAL ERRORS = %0d", errors);
        $finish;
    end

    initial begin
        #1000;
        $display("Simulation timeout");
        $finish;
    end
endmodule
```

### Part D: Separate ALU testbench

**File: `alu_tb.v`**

```verilog
`timescale 1ns/1ps

module alu_tb;
    reg [15:0] a;
    reg [15:0] b;
    reg [3:0] opcode;
    wire [15:0] result;
    integer errors;

    alu DUT (
        .a(a), .b(b), .opcode(opcode), .result(result)
    );

    task test_alu;
        input [3:0] op;
        input [15:0] x;
        input [15:0] y;
        input [15:0] expected;
        begin
            opcode = op;
            a = x;
            b = y;
            #10;
            if (result == expected)
                $display("PASS | OP=%h | A=%0d | B=%0d | Result=%0d",
                         op, x, y, result);
            else begin
                $display("FAIL | OP=%h | Result=%0d | Expected=%0d",
                         op, result, expected);
                errors = errors + 1;
            end
        end
    endtask

    initial begin
        errors = 0;
        // Core instructions
        test_alu(4'h1, 72, 76, 148);
        test_alu(4'h2, 76, 72, 4);
        test_alu(4'h3, 100, 60, 16'h643C);
        // HRV
        test_alu(4'h4, 54, 112, 58);
        test_alu(4'h4, 112, 54, 58);
        test_alu(4'h4, 75, 75, 0);
        // AVG
        test_alu(4'h5, 54, 112, 83);
        test_alu(4'h5, 72, 75, 73);
        test_alu(4'h5, 65535, 65535, 65535);
        // PEAK
        test_alu(4'h6, 54, 112, 112);
        // LOWEST
        test_alu(4'h7, 54, 112, 54);
        // BRADY
        test_alu(4'h8, 54, 60, 1);
        test_alu(4'h8, 72, 60, 0);
        test_alu(4'h8, 60, 60, 0);
        // TACHY
        test_alu(4'h9, 112, 100, 1);
        test_alu(4'h9, 76, 100, 0);
        test_alu(4'h9, 100, 100, 0);
        // HRMAX
        test_alu(4'hA, 35, 0, 185);
        test_alu(4'hA, 45, 0, 175);
        // ZONE and boundary conditions
        test_alu(4'hB, 54, 16'h643C, 0);
        test_alu(4'hB, 76, 16'h643C, 1);
        test_alu(4'hB, 112, 16'h643C, 2);
        test_alu(4'hB, 60, 16'h643C, 1);
        test_alu(4'hB, 100, 16'h643C, 1);

        if (errors == 0)
            $display("\nALL ALU TESTS PASSED");
        else
            $display("\nTOTAL ERRORS = %0d", errors);
        $finish;
    end
endmodule
```

## How to run the complete lab

### Step 1: Folder structure

```text
Lab13_VitalCore/
├── program_counter.v
├── instruction_memory.v
├── register_file.v
├── alu.v
├── control_unit.v
├── vitalcore.v
├── program.hex
├── vitalcore_tb.v
└── alu_tb.v
```

You need nine files.

### Step 2: Run the ALU testbench

Using Icarus Verilog, open the terminal in the project folder.

```bash
iverilog -o alu_sim -s alu_tb alu.v alu_tb.v
vvp alu_sim
```

Expected final message: ALL ALU TESTS PASSED.

### Step 3: Run the complete processor

```bash
iverilog -o vitalcore_sim -s vitalcore_tb program_counter.v instruction_memory.v register_file.v alu.v control_unit.v vitalcore.v vitalcore_tb.v
vvp vitalcore_sim
```

### Step 4: View waveforms

```bash
gtkwave vitalcore.vcd
```

Add clk, reset, pc, instruction, opcode, halt, alu_result, write_data and reg_write to the waveform window.

For Vivado, add hardware modules as Design Sources and testbenches as Simulation Sources. Ensure program.hex is accessible from the simulation working directory.

## Expected final output

| Register | Value | Meaning |
|---|---:|---|
| R0 | 0 | Constant zero |
| R1 | 54 | First reading |
| R2 | 112 | Second reading |
| R3 | 83 | Average |
| R4 | 58 | Heart-rate change |
| R5 | 2 | Second reading zone |
| R6 | 0 | First reading zone |
| R7 | 185 | Age-predicted maximum |

Final PC = 17; HALT = 1.

## Bonus: Machine code generator

The interactive encoder in the chat can be represented using these formulas:

- LI: `(rd << 9) | imm9`
- R-type: `(opcode << 12) | (rd << 9) | (rs1 << 6) | (rs2 << 3)`
- HRMAX: same as R-type, with rs2 = 0.
- HALT: `0xF000`

For example AVG R3,R1,R2 is binary 0101 011 001 010 000 = 0x5650.

## Important viva questions

| Question | Answer |
|---|---|
| Why is the PC 5 bits? | Because 2^5 = 32 instruction locations. |
| Why are register addresses 3 bits? | Because 2^3 = 8 registers. |
| Why is the immediate 9 bits? | Opcode and destination occupy seven of the sixteen bits. |
| Maximum immediate value? | 2^9 − 1 = 511. |
| Why is R0 hardwired to zero? | To provide a constant zero operand. |
| Why use a 17-bit sum in AVG? | To prevent overflow before dividing by two. |
| How is division by two performed? | By shifting right one bit. |
| Why is PACK required? | To store two 8-bit limits in a single register. |
| What happens during HALT? | PC stops incrementing and register writing is disabled. |
| Why is a multiplexer needed? | To select between immediate and ALU result. |
| Why is a third read port required? | To display registers independently of ALU operands. |
| Is VitalCore pipelined? | No, it is a single-cycle processor. |
| Does VitalCore require data memory? | No, all inputs enter through LI. |
| Total instruction memory capacity? | 512 bits or 64 bytes. |
| What happens at exactly 60 or 100 BPM? | Neither alarm triggers at its respective limit; ZONE returns 1. |

**Implementation note:** The opcodes, patient readings, reset behavior and task divisions were selected because the instructor left those design choices open. All eight optional functions are implemented. The code has not been executed in a Verilog simulator here, so outputs are expected rather than verified.

**Markdown conversion note:** The original lab prompt is summarized above; interactive widgets and diagrams are represented as Markdown tables, formulas and a Mermaid diagram. Code formatting is compacted without changing the intended behavior.
