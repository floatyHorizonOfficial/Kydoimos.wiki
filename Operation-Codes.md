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

## Input & Output

### Input
CA: Takes N amount of bytes and stores it to Memory. 3 Bytes: Max Input Length(1), Memory(2)<br>
CB: Takes number from user and stores it in Memory. Single byte.

### Output
C8: Takes N amount of data from Memory. 3 Bytes: Length(1), Memory(2)<br>
C9: Prints number from Memory. Two byte.<br>
D9: Prints a number. Single byte.<br>
E0: Prints all registers and flags

## Math
### Addition
41: Increments A by 1<br>
42: Increments X by 1<br>
43: Increments Y by 1<br>
46: Adds X to A<br>
47: Adds Y to A<br>
48: Adds a number to A. Single byte.<br>
49: Adds number from Memory to a. Two bytes.

### Subtraction
44: Decrement A by 1<br>
45: Decrement X by 1<br>
55: Decrement Y by 1<br>
56: Subtract A by X<br>
57: Subtract A by Y<br>
58: Subtract A by a Number. Single byte.
59: Subtract A by Number in Memory. Two Bytes.


