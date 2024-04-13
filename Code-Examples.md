This page will show basic applications possible along side giving examples of opcodes isolated.<br>

## Hello, World!
The program will look like this:<br>
```FF 46 48 56 02 05 0D 00 00 48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 C8 0D 00 00 00```<br>
So, let's explain each part of it.

First we see `FF 46 48 56 01`, this is our header. Whilst it isn't _required_ it is still best practice to use it as not every reader can read it. As we can read, it says "FHV" proceeded by "02" meaning version 2. For the sake of this wiki we will not write this again.

After the header is the `05` opcode used. This is the Write to Memory opcode. As we can read in the Opcodes list, it takes 3 parameters. Here the 3 are: Message length, where to store it, the message.<br>
In this example the length is 13 or 0x0D and we store it at address `00 00`. The message is "Hello, World!"

Finally we have `C8 0D 00 00`, which is the print opcode with the arguments of length and address. Here we provide a length of 13 (0D) and address of `00 00`.

And then to end it "00".

## Loading Libraries
For this we'll use the exampleLib.py Library for this section. <br>
The code for this program looks like this (Excl. Header): `90 0A 65 78 61 6D 70 6C 65 4C 69 62 91 0F 01 05 00` <br>
First of we do `90 0A 65 78 61 6D 70 6C 65 4C 69 62`. We use opcode 90 and tell it the library name is 10 characters long, then we type "exampleLib". <br>
After loading it we do `91 0F 01 05`, which uses the "Use Library" opcode 91. We tell it to use library with ID 0F, we give it 1 argument(the opcode) and that we wanna use opcode 05. In this case it just prints "Lib worked!"

## Basic Calculator
The calculator app looks like this (Excl. Header): `05 02 00 00 2B 2D 05 0C 01 00 49 6E 70 75 74 20 4E 75 6D 62 65 72 05 0E 01 0F 4D 61 74 68 20 4F 70 65 72 61 74 69 6F 6E C8 0C 01 00 CB 02 00 C8 0E 01 0F CA 01 02 01 C8 0C 01 00 CB 02 02 21 02 01 70 00 00 63 00 00 00 57 70 00 01 63 00 00 00 64 00 21 02 00 49 02 02 51 00 03 C9 00 03 00 21 02 00 59 02 02 51 00 03 C9 00 03 00`. Pretty advanced looking right?

Let's split it up into digestible chunks.

### Storing Data
First of we have `05 02 00 00 2B 2D 05 0C 01 00 49 6E 70 75 74 20 4E 75 6D 62 65 72 05 0E 01 0F 4D 61 74 68 20 4F 70 65 72 61 74 69 6F 6E`. This small part is doing 3 separate write commands! <br>
The first write command `05 02 00 00 2B 2D`. It just writes "+-" to memory addresses 0000-0001. <br>
The 2nd write command is `05 0C 01 00 49 6E 70 75 74 20 4E 75 6D 62 65 72`. This one writes "Input Number" to memory 0100-010B. <br>
And finally `05 0E 01 0F 4D 61 74 68 20 4F 70 65 72 61 74 69 6F 6E` which writes "Math Operation" to memory 010F-011C.


### Getting Input
Next up is where we get input from the user. `C8 0C 01 00 CB 02 00 C8 0E 01 0F CA 01 02 01 C8 0C 01 00 CB 02 02`.
Obviously we cannot just do "Hey, give me input!", we gotta say what we want from the user! <br>
So to account for this we begin with `C8 0C 01 00`. This prints what we've stored in 0100-010B, which you might recall to be "Input Number". <br>
After that we do `CB 02 00` which uses the "Input Number" opcode `CB` and stores the input at address 0200.
Then we do another print, `C8 0E 01 0F` (Guess what this prints). Followed by getting a string input using CA, `CA 01 02 01`, and storing it in 0201. Then finally we print and get a number, `C8 0C 01 00 CB 02 02`.


### Comparing User Input
Now we do 2 comparisons. We do this with the code snippet `21 02 01 70 00 00 63 00 00 00 57 70 00 01 63 00 00 00 64 00`. <br>
First, we store the math operation the user inputted into A with `21 02 01`. Then we do a comparison with `70 00 00`. 70 does a comparison with A and a Memory Address, in this case 0000. <br>
If the previous comparison is true, we jump to 0x57 in ROM with `63 00 00 00 57` which uses the "Branch if Zero" command 63. If true, we do addition <br>
Elsewise compare A with 0001 using `70 00 01`, this checks for subtraction. If true, jump to 0x64 with `63 00 00 00 64`. <br>
If none of the comparisons are true, quit the program with 00.


### The Math Part
We do all the math needed with `21 02 00 49 02 02 51 00 03 C9 00 03 00 21 02 00 59 02 02 51 00 03 C9 00 03 00`. <br>
To addition half is `21 02 00 49 02 02 51 00 03 C9 00 03 00` and the subtraction `21 02 00 59 02 02 51 00 03 C9 00 03 00` <br>
In both of them we do `21 02 00`, this simply loads the first number into A. <br>
For addition we do `49 02 02`, and subtraction `59 02 02`. <br>
After doing the math we print the number with `51 00 03 C9 00 03` on both sides. This first stores the value of A into 0003 and then prints it. <br>
And finally, 00 to end the program.
