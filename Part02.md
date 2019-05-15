# Boolean Arithmetic
The focus here was to use our previous elementary gates to create simple boolean arithmetic operations _pictured below_. Then combine all to create an ALU (Arithmetic Logic Unit), a critical part of our future CPU.
![Part02](https://github.com/bravo-is/System-from-Scratch/blob/master/pics/Part02.png)

***

The figure below is the ALU truth table. An important thing to note is that although the **f** input _(or function input)_ is binary there are a total of 18 operations that can be done. This is achieved by choosing an operation we want and then setting the 6 control bits __(zx,nx,zy,ny,f,no)__ according to this table to perform that operation.
![Part02ALU](https://github.com/bravo-is/System-from-Scratch/blob/master/pics/Part02ALU.png)
 