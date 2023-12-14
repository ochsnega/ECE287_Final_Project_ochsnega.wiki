# Description

The goal of this project was to build a system capable of solving systems of three variable linear equations with a single real solution. The user inputs a coefficient matrix and a constant matrix for their system using a keyboard protocol and is then able to see the solution displayed on the seven segment displays on the FPGA.

# Background

Solving systems of linear equations from basic hardware principles is nontrivial because this process almost always requires division, which is itself nontrivial, and often exits the integers, which also complicates the problem. On Dr. Jamieson's recommendation, the LU Decomposition algorithm for solving systems of linear equations was chosen to be implemented.

A system of three variables was chosen because it would be possible to compute each step by hand, where a system of n variables would require a more complex machine. The algorithm is implemented using signed 16 bit fixed point arithmetic, with the first 12 bits representing the integers and the final four bits being fractional. To reduce the complexity of the input system, only integer values (positive or negative) are permitted as input values.

# Basic Design

There are three main pieces of the project, with a couple of helper modules, listed here in chronological order of successful implementation, with citations included where appropriate.

## Output Display

The seven segment displays on the FPGA are used along with a series of slide switches to show the value of the chosen signal. Only the first two fractional digits are shown because of the limited number of seven segment displays on the device. Since the fractional values are multiples of one sixteenth, this is sufficient to know the other fractional digits.

![FPGA_Number_Example](https://github.com/ochsnega/ECE287_Final_Project_ochsnega/assets/153142907/2d57c29d-6e8e-4df9-b9fd-36f6011ab59f)

The above shows the representation of the number -1234.5625. Only the first six digits are shown, and the fractional digits precede the integer digits.

Additionally, the LEDs on the board are used to output certain useful signals within the system. The average user can ignore these, but a key is provided:

* Error due to overflow in the LU algorithm: LEDR[1]
* Error due to dividing by zero in the LU algorithm: LEDR[2]
* Error in the Finite State Machine in the LU algorithm: LEDR[3]
* Test signal, always negative: LEDR[4]
* State encoding of the main finite state machine: LEDR[9:5]
* State encoding of the finite state machine for keyboard input: LEDR[13:10]
* Signal to show that the keyboard finite state machine is at the START state: LEDG[0]
* Error due to entering a four digit number larger than 12 bits at the keyboard: LEDG[1]
* Done signal for the whole system: LEDG[8]

The complex part of this was translating the 16 bit fixed point number into a decimal number without an overflow error. The module that does this is labelled twelve_four_fixed_decimal_w_neg. The seven_segment and seven_segment_negative modules translate decimal digits or a negative signal into seven segment decoding for the FPGA.

## LU Decomposition Algorithm

With the help of [this](https://math.libretexts.org/Bookshelves/Linear_Algebra/Introduction_to_Matrix_Algebra_(Kaw)/01%3A_Chapters/1.07%3A_LU_Decomposition_Method_for_Solving_Simultaneous_Linear_Equations) linear algebra textbook, the LU Decomposition algorithm was broken into doable steps as seen below:

![LU_Decomposition](https://github.com/ochsnega/ECE287_Final_Project_ochsnega/assets/153142907/187f18cb-ed46-435e-8119-d9d67dd78a40)

Because the system was going to utilize fixed point arithmetic, it was necessary to find a module (or learn how) to implement signed fixed-point multiplication and division. While addition and subtraction are also utilized in the algorithm, they are trivial to implement. I was able to use modules from Project F's repository: [Division](https://github.com/projf/projf-explore/blob/main/lib/maths/div.sv) and [Multiplication](https://github.com/projf/projf-explore/blob/main/lib/maths/mul.sv) to do those respective operations. After implementing the algorithm with one instantiation of each module was not successful, the final project was implemented with a separate instantiation for each computation. Due to the limited size of the numbers and rounding that occurs during computation, final answers may not be exactly the expected value, but they will be reasonably close.

The module LU_Decomposition_parallel computes the solution given the initial coefficient and constant matrices. It contains a simple finite state machine that was partially optimized to reduce the number of states by having it do as many computations in parallel as possible before moving to the next state, which will contain computations dependent on the previous results.

## Keyboard Input

The final step was to allow the user to input the values for the coefficient and constant matrix using the keyboard. Information on how the keyboard works, as well as a module for the PS2 protocol used for the keyboard were found at [this](https://www.instructables.com/PS2-Keyboard-for-FPGA/) instructible. Using this module (named keyboard), it was possible to set up a protocol for a user to input values for the system. The user is able to input positive or negative integers, but not fractional values. Because the PS2 protocol utilized sends a signal both when a key is pressed and when it is released, it was necessary to add extra steps to the user protocol to avoid timing issues and double inputs. [This](https://techdocs.altium.com/display/FPGA/PS2+Keyboard+Scan+Codes) website had a table that translated the PS2 signal into which key was pressed, and [this](https://www.ecb.torontomu.ca/~courses/coe608/labs/DE2_115_User_Manual.pdf) page gave the pin assignments for the entire project.

All of the logic for interpreting the results of the PS2 protocol is in the main_3_vari_equation_solver module, which was also the top-level module for the project. This meant that there were two Finite State Machines in this module (one labelled K2N, the other main), one to get input from the keyboard and the other to control the whole system.

### Sample Keyboard Protocol

The following is an example of how a user would enter the number -1234 into the keyboard:
Note that the user can only use the number pad to enter numbers.

1. User presses "+" to indicate that they are beginning a number. 
2. To make the number negative, they press "-".
3. To leave the MINUS state, they press "+".
4. The user presses "1" as the most significant digit.
5. To continue entering numbers, they press "+". If they only want one digit, they would press "enter".
6. Repeat steps 4, 5 where each successive digit is the next most significant digit. If the user enters more than four digits, the system will overflow into the next input.
7. The sign of the number can be changed at any time before the last digit of the number by pressing "-" as in steps 2 and 3.

If the user makes a mistake in entering the inputs, they must reset the board and start over.

## Control

The final step was to put all of the pieces together into something resembling an interesting output. This is accomplished as a simple finite state machine (either without designation or called main) that cycles through the keyboard input process the appropriate number of times before calling the LU Decomposition module to calculate the results. This state machine has a significant number of buffer states to account for the keyboard sending double signals.

# Results

A video of the project working can be found [here](https://youtu.be/Ro2KcVcv034?feature=shared). This video shows two different systems of three variables being solved. The LU Decomposition algorithm that was implemented is extremely simplistic in that it cannot handle most weird cases, such as dependent systems or rows of all zeros. This means it only has functionality for three variable systems. The project does successfully get inputs from the keyboard, but it uses a rather clunky system to do so. 

Possible extensions to the project would be to display the outputs on the VGA monitor for increased legibility, allowing fractional input values, allowing the user to correct errors during the input process, achieving higher accuracy by extending the number of fractional bits, expanding to an n variable system, or implementing fancier versions of the algorithm that can handle weird orientations of inputs.

# Citations

The module for getting an input from a keyboard was found [here](https://www.instructables.com/PS2-Keyboard-for-FPGA/).
 
Other useful information about the keyboard was found [here](https://techdocs.altium.com/display/FPGA/PS2+Keyboard+Scan+Codes) and [here](https://www.ecb.torontomu.ca/~courses/coe608/labs/DE2_115_User_Manual.pdf).

Division and multiplication modules came from Project F: [Division](https://github.com/projf/projf-explore/blob/main/lib/maths/div.sv) [Multiplication](https://github.com/projf/projf-explore/blob/main/lib/maths/mul.sv)

Information on how the LU Decomposition algorithm works was found in [this](https://math.libretexts.org/Bookshelves/Linear_Algebra/Introduction_to_Matrix_Algebra_(Kaw)/01%3A_Chapters/1.07%3A_LU_Decomposition_Method_for_Solving_Simultaneous_Linear_Equations) Linear Algebra textbook.