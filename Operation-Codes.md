# Memory Opcodes
## Registers

"A" Register:<br>
11: Load number, single byte<br>
21: Load from Memory, two bytes<br>
51: Store value in A to Memory, two bytes

"X" Register<br>
13: Load number, single byte<br>
23: Load from Memory, two bytes<br>
52: Store value in X to Memory, two bytes

"Y" Register<br>
14: Load number, single byte<br>
24: Load from Memory, two bytes<br>
53: Store value in X to Memory, two bytes<br>

All Registers:
E1: Clears all the registers

## Stack
08: Pushes A to stack<br>
09: Pushes a number to stack, single byte<br>
0A: Pushes data from Memory to stack, two bytes<br>
0B: Pops value into A

## Flags
E2: Clears all flags<br>
F1: Clears Negative flag<br>
F2: Clears Less flag<br>
F3: Clears More flag<br>
F4: Clears Zero flag

## Other
05: Writes N amount of bytes into Memory. Minimum of 4 bytes needed: Length(1), Memory(2), Data(1-255)

# Input & Output

## Input
CA: Takes N amount of bytes and stores it to Memory. 3 Bytes: Max Input Length(1), Memory(2)<br>
CB: Takes number from user and stores it in Memory. Single byte.

## Output
C8: Takes N amount of data from Memory. 3 Bytes: Length(1), Memory(2)<br>
C9: Prints number from Memory. Two byte.<br>
D9: Prints a number. Single byte.<br>
E0: Prints all registers and flags

# Math
## Addition
41: Increments A by 1<br>
42: Increments X by 1<br>
43: Increments Y by 1<br>
46: Adds X to A<br>
47: Adds Y to A<br>
48: Adds a number to A. Single byte.<br>
49: Adds number from Memory to a. Two bytes.

## Subtraction
44: Decrement A by 1<br>
45: Decrement X by 1<br>
55: Decrement Y by 1<br>
56: Subtract A by X<br>
57: Subtract A by Y<br>
58: Subtract A by a Number. Single byte.<br>
59: Subtract A by Number in Memory. Two Bytes.<br>

## Division
4A: Divide A by a Number. Single byte.<br>
4B: Divide A by a Number in Memory. Two Bytes.<br>
66: Divide A by X<br>
67: Divide A by Y

## Multiplication
5A: Multiply A by a Number. Single byte<br>
5B: Multiply A by a Number in Memory. Two Bytes.<br>
76: Multiply A by X<br>
77: Multiply A by Y

# Compares & Branches
## Compares
60: Compare A with a Number. Single Byte.<br>
61: Compare A with X<br>
70: Compare A with a Number from Memory. Two Bytes.<br>
71: Compare A with Y

## Branches
63: Branch to N if Zero flag is true. 4 bytes (Byte position in Code).<br>
64: Branch to N if Less flag is true. 4 bytes (Byte position in Code).<br>
73: Branch to N if Zero flag is false. 4 bytes (Byte position in Code).<br>
74: Branch to N if More flag is true. 4 bytes (Byte position in Code).

# Bitwise Operations
68: Bitwise and on A with a Number. Single Byte.<br>
69: Bitwise and on A with Number from Memory. Two Bytes.<br>
6A: Bitwise xor on A with Number. Single Byte.<br>
6B: Bitwise xor on A with Number from Memory. Two Bytes.<br>
78: Bitwise or on A with Number. Single Byte<br>
79: Bitwise or on A with Number from Memory. Two Bytes.<br>
7A: Bitshift A to the right by N bits. Single Byte.<br>
7B: Bitshift Number in Memory to the right by 1 and store in A.<br>
7C: Bitshift A to the left by N bits. Single Byte.<br>
7D: Bitshift Number in Memory to the left by 1 and store in A.<br>

# Other
FF: Header. Takes 4 Bytes: Reader(3), Version(1).
90: Load Library. Takes at minimum 2 Bytes. File name length(1) (Excl. ".py"), file name(1-255) (Excl. ".py")
91: Use opcode from Library. Takes at least 3 Bytes. Lib ID(1), Arguments count(1), Opcode+Arguments (1-255)



