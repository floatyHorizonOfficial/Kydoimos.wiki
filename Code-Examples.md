This page will show basic applications possible along side giving examples of opcodes isolated.<br>

# Hello, World!
The program will look like this:<br>
```FF 46 48 56 01 05 0D 00 00 48 65 6C 6C 6F 2C 20 57 6F 72 6C 64 21 C8 13 00 00 00```<br>
So, let's explain each part of it.

First we see ```FF 46 48 56 01```, this is our header. Whilst it isn't _required_ it is still best practice to use it as not every reader can read it. As we can read, it says "FHV" proceeded by "01" meaning version 1. For the sake of this wiki we will not write this again.

After the header is the ```05``` opcode used. This is the Write to Memory opcode. As we can read in the Opcodes list, it takes 3 parameters. Here the 3 are: Message length, where to store it, the message.<br>
In this example the length is 13 or 0x0D and we store it at address ```00 00```. The message is "Hello, World!"

Finally we have ```C8 0D 00 00```, which is the print opcode with the arguments of length and address. Here we provide a length of 13 (0D) and address of ```00 00```.

And then to end it "00".