# Entry 0
I will clarify that I have worked on this project a small bit before starting this wiki/entry list. Nothing too major, but I have implemented the Instruction and Registers classes, and have begun work implementing the CPU Instructions in the CPU class. Like any other computer, the GameBoy CPU uses instructions to manipulate data stored in Registers. So, I will attempt to explain the steps I have taken to get my project where it is now. 

### Instruction Class
A very simple class which implements two enums, and one struct. Each `Instruction` struct instance contains an `InstructionType` and `ArithmeticTarget` enum value. In other words, each piece of Instruction 'data' contains information on the type of Instruction, (Add, Subtract, Etc.) and the target Register for the Instruction. The header file is below:
```

// Copyright 2024 Michael White
#ifndef _GMEBOY_INCLUDE_INSTRUCTIONS_H_
#define _GMEBOY_INCLUDE_INSTRUCTIONS_H_

enum InstructionType {
    ADD, ADDHL, ADC, SUB, SBC, AND, OR, XOR, CP, INC, DEC, CCF, SCF, RRA, RLA, RRCA, RRLA,
    CPL, BIT, RESET, SET, SRL, RR, RL, RRC, RLC, SRA, SLA, SWAP
};

enum ArithmeticTarget {
    A, B, C, D, E, H, L
};

struct Instruction {
    InstructionType type_;
    ArithmeticTarget target;

    explicit Instruction(InstructionType type) : type_(type) {}

    Instruction(InstructionType type, ArithmeticTarget tar) : type_(type), target(tar) {}
};

#endif  // _GMEBOY_INCLUDE_INSTRUCTIONS_H_
```

### Register Class
Another simple class which implements the different Game-Boy Registers that were built into the hardware. There are 8 Registers, with Register A being used for operation result storage, and Register F being used as a flag storage. Flags tell extra data about the result of an operation, such as if the operation had a bit-wise carry result from it. This is represented in the `FlagsRegister` struct. We have some basic getters and setters for a combination of Registers, and hardcoded values for bit positions of flag byte positions. (Since the flag object can be converted to a `uint8_t` object). Finally, we have methods to turn a `FlagsRegister` object into a `uint8_t` value for storage, and vice-versa. The code is below: 
```

// Copyright 2024 Michael White
#ifndef _GMEBOY_INCLUDE_REGISTERS_H_
#define _GMEBOY_INCLUDE_REGISTERS_H_

#include <cstdint>

struct FlagsRegister {
        bool zero;
        bool subtract;
        bool half_carry;
        bool carry;
};

class Register {
 public:
    uint8_t a;
    uint8_t b;
    uint8_t c;
    uint8_t d;
    uint8_t e;
    FlagsRegister f;
    uint8_t h;
    uint8_t l;

    uint16_t get_bc() const;

    uint16_t get_af() const;

    uint16_t get_de() const;

    uint16_t get_hl() const;

    void set_bc(u_int16_t value);

    void set_af(u_int16_t value);

    void set_de(u_int16_t value);

    void set_hl(u_int16_t value);
};

const uint8_t ZERO_FLAG_BYTE_POSITION = 7;
const uint8_t SUBTRACT_FLAG_BYTE_POSITION = 6;
const uint8_t HALF_CARRY_FLAG_BYTE_POSITION = 5;
const uint8_t CARRY_FLAG_BYTE_POSITION = 4;

uint8_t flagsRegisterToByte(const FlagsRegister& flag);

FlagsRegister byteToFlagsRegister(uint8_t byte);

#endif  // _GMEBOY_INCLUDE_REGISTERS_H_

```

### CPU Class
Finally, the most recently worked on class. This class executes instructions based on the previously defined data it receives. It contains definitions of operations, and is the main "brains" of the Game-Boy. Currently this class is still being worked on, but the current header file is as follows:
```

// Copyright 2024 Michael White
#ifndef _GMEBOY_INCLUDE_CPU_H_
#define _GMEBOY_INCLUDE_CPU_H_

#include <instructions.h>
#include <registers.h>
#include <functional>
#include <array>
#include <iostream>

class CPU {
 public:
    CPU();
    // Executes a specific instruction on a register. 
    // Instructions are defined in the Instruction file.
    // @param Instruction Object Reference
    // @return void
    void execute(Instruction& instruction);

    // Instruction to add a uint8_t value in register
    // @param value uint8_t Value to be added
    // @return uint8_t
    uint8_t add(uint8_t value);

    // Instruction to add a uint8_t value to HL register
    // @param value uint8_t Value to be added
    // @return uint8_t
    uint8_t addhl(uint8_t value);

    // Instruction to add with carry a uint8_t value
    // @param value uint8_t Value to be added
    // @return uint8_t
    uint8_t adc(uint8_t value);

    // Instruction to subtract a uint8_t value in register
    // @param value uint8_t Value to be subtracted
    // @return uint8_t
    uint8_t sub(uint8_t value);
   
    // Instruction to subtract a uint8_t value in register with carry
    // @param value uint8_t Value to be subtracted
    // @return uint8_t
    uint8_t sbc(uint8_t value);

    // Instruction to do a bitwise and on the value 
    // in a specific register and the value in the A register
    // @param value uint8_t Value to be and'd
    // @return uint8_t
    uint8_t land(uint8_t value); 

    // Instruction to do a bitwise or on the value
    // in a specific register and the value in the A register
    // @param value uint*-t Value to be and'd
    // @return uint8_t
    uint8_t lor(uint8_t value);

    // Instruction to do a bitwise xor on the value
    // in a specific register and the value in the A register
    // @param value uint8_t Value to be xor'd
    // @return uint8_t
    uint8_t lxor(uint8_t value);

    // Instruction to do a subtraction but 
    // not put result into A
    // @param value uint8_t Value to be compared
    // @return uint8_t
    uint8_t cp(uint8_t value);

    // Instruction to increment a register's value
    // @param value uint8_t Value to be incremented
    // @return uint8_t
    uint8_t inc(uint8_t value);

    // Instruction to decrement a register's value
    // @param value uint8_t Value to be decremented
    // @return uint8_t
    uint8_t dec(uint8_t value);

    // Instruction to toggle the value of the carry flag
    // @param value bool Value to be toggled
    // @return bool
    bool ccf(bool value);

    // Instruction to set the carry flag to true
    // @param value bool Value of carry flag
    // @return bool
    bool scf(bool value);

    
 private:
    Register REGISTERS;
    // Function helper for instruction set
    // @param target ArithmeticTarget target Register, Pointer to CPU function with input uint8_t and output uint8_t
    // @return void
    void executeFunc(ArithmeticTarget target, uint8_t (CPU::*func)(uint8_t));
};
#endif  // _GMEBOY_INCLUDE_CPU_H_
```
Don't pay too much attention to this code, as it's still very much in dev phase. The main idea, however, is to call whichever function is needed based on the Instruction and Register efficiently and quickly.

The next update will be finishing up the implementation of CPU instruction functions, and the beginning of ROM!