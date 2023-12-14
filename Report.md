# Description

The goal of this project was to build a system capable of solving systems of three variable linear equations with a single real solution. The user inputs a coefficient matrix and a constant matrix for their system using a keyboard protocol and is then able to see the solution displayed on the seven segment displays on the FPGA.

# Background

Solving systems of linear equations from basic hardware principles is nontrivial because this process almost always requires division, which is itself nontrivial, and often exits the integers, which also complicates the problem. On Dr. Jamieson's recommendation, the LU Decomposition algorithm for solving systems of linear equations was chosen to be implemented.

A system of three variables was chosen because it would be possible to compute the steps by hand, where a system of n variables would require a more complex machine. The algorithm is implemented using signed 16 bit fixed point arithmetic, with the first 12 bits representing the integers and the final four bits being fractional. To reduce the complexity of the input system, only integer values (positive or negative) are permitted as input values.

# Basic Design

There are three main pieces of the project, with a couple of helper modules, listed here in chronological order of successful implementation, with citations included where appropriate.

## Output Display

The seven segment displays on the FPGA are used along with a series of slide switches to show the value of the chosen signal. Only the first two fractional digits are shown because of the limited number of seven segment displays on the device. Since the fractional values are multiples of one sixteenth, this is sufficient to know the other fractional digits.

![FPGA_Number_Example](https://github.com/ochsnega/ECE287_Final_Project_ochsnega/assets/153142907/2d57c29d-6e8e-4df9-b9fd-36f6011ab59f)

The above shows the representation of the number -1234.5625. Only the first six digits are shown, and the fractional digits precede the integer digits.

The complex part of this was translating the 16 bit fixed point number into a decimal number. Once a translation was figured out, a multiplication overflow made this difficult to debug. The module that does this is labelled twelve_four_fixed_decimal_w_neg. The seven_segment and seven_segment_negative modules translate decimal digits or a negative signal into seven segment decoding for the FPGA.

## LU Decomposition Algorithm

With the help of [this](https://math.libretexts.org/Bookshelves/Linear_Algebra/Introduction_to_Matrix_Algebra_(Kaw)/01%3A_Chapters/1.07%3A_LU_Decomposition_Method_for_Solving_Simultaneous_Linear_Equations) linear algebra textbook, the LU Decomposition algorithm was broken into doable steps.

![LU_Decomposition](https://github.com/ochsnega/ECE287_Final_Project_ochsnega/assets/153142907/187f18cb-ed46-435e-8119-d9d67dd78a40)

Because the system was going to utilize fixed point arithmetic, it was necessary to find a module (or learn how) to implement signed fixed-point multiplication and division. While addition and subtraction are also utilized in the algorithm, they are trivial to implement. I was able to use the modules from Project F's repository: [Division](https://github.com/projf/projf-explore/blob/main/lib/maths/div.sv) and [Multiplication](https://github.com/projf/projf-explore/blob/main/lib/maths/mul.sv). After implementing the algorithm with one instantiation of each module was not successful, the final project was implemented with a separate instantiation for each computation. The module LU_Decomposition_parallel computes the solution given the initial coefficient and constant matrices.

## Keyboard Input

The final step was to allow the user to input the values for the coefficient and constant matrix using the keyboard. Information on how the keyboard works, as well as a module for the PS2 protocol used for the keyboard were found at [this](https://www.instructables.com/PS2-Keyboard-for-FPGA/) instructible. Using this module (named keyboard), it was possible to set up a protocol for a user to input values for the system. The user is able to input positive or negative integers, but not fractional values. Because the PS2 protocol utilized sends a signal both when a key is pressed and when it is released, it was necessary to add extra steps to the user protocol to avoid timing issues and double inputs. [This](https://techdocs.altium.com/display/FPGA/PS2+Keyboard+Scan+Codes) website had a table that translated the PS2 signal into which key was pressed, and [this](https://www.ecb.torontomu.ca/~courses/coe608/labs/DE2_115_User_Manual.pdf) page gave the pin assignments for the entire project.

All of the logic for interpreting the results of the PS2 protocol is in the main_3_vari_equation_solver module, which was also the top-level module for the project. This meant that there were two Finite State Machines in this module (one labelled K2N, the other main), one to get input from the keyboard and the other to control the whole system.

# Results



# Conclusion

# Media

# Citations

The module for getting an input from a keyboard was found [here](https://www.instructables.com/PS2-Keyboard-for-FPGA/).
 
Other useful information about the keyboard was found [here](https://techdocs.altium.com/display/FPGA/PS2+Keyboard+Scan+Codes) and [here](https://www.ecb.torontomu.ca/~courses/coe608/labs/DE2_115_User_Manual.pdf).

Division and multiplication modules came from Project F: [Division](https://github.com/projf/projf-explore/blob/main/lib/maths/div.sv) [Multiplication](https://github.com/projf/projf-explore/blob/main/lib/maths/mul.sv)

Information on how the LU Decomposition algorithm works was found in [this](https://math.libretexts.org/Bookshelves/Linear_Algebra/Introduction_to_Matrix_Algebra_(Kaw)/01%3A_Chapters/1.07%3A_LU_Decomposition_Method_for_Solving_Simultaneous_Linear_Equations) Linear Algebra textbook.