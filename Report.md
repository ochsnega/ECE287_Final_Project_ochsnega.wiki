# Description

The goal of this project was to build a system capable of solving systems of three variable linear equations with a single real solution. The user inputs a coefficient matrix and a constant matrix for their system using a keyboard protocol and is then able to see the solution displayed on the seven segment displays on the FPGA.

# Background

Solving systems of linear equations from basic hardware principles is nontrivial because this process almost always requires division, which is itself nontrivial, and often exits the integers, which also complicates the problem. 

A system of three variables was chosen because it would be possible to compute the steps by hand, where a system of n variables would require a more complex machine. The algorithm is implemented using signed 16 bit fixed point arithmetic, with the first 12 bits representing the integers and the final four bits being fractional. To reduce the complexity of the input system, only integer values (positive or negative) are permitted as input values.



# Basic Design

# Results

# Conclusion

# Media

# Citations

The module for getting an input from a keyboard was found [here](https://www.instructables.com/PS2-Keyboard-for-FPGA/).
 
Other useful information about the keyboard was found [here](https://techdocs.altium.com/display/FPGA/PS2+Keyboard+Scan+Codes) and [here](https://www.ecb.torontomu.ca/~courses/coe608/labs/DE2_115_User_Manual.pdf).

Division and multiplication modules came from Project F: [Division](https://github.com/projf/projf-explore/blob/main/lib/maths/div.sv) [Multiplication](https://github.com/projf/projf-explore/blob/main/lib/maths/mul.sv)

Information on how the LU Decomposition algorithm works was found in [this](https://math.libretexts.org/Bookshelves/Linear_Algebra/Introduction_to_Matrix_Algebra_(Kaw)/01%3A_Chapters/1.07%3A_LU_Decomposition_Method_for_Solving_Simultaneous_Linear_Equations) Linear Algebra textbook.