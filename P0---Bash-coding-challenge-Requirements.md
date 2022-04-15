# Bash coding challenge Requirements 

***

## Create a bash command line terminal 
**The flow of the program will be:** 
1. The user starts the bash script. 
1. The script welcomes the user 
1. The script presents the user with a menu that allows the user to choose between the options add, subtract, multiply, or divide. 
1. After the user chooses a calculation type, they are prompted to enter the two integers. This can be one integer at a time. 
1. After pressing enter, the result is presented to the user. 
1. The user can choose to exit the program or choose to make another calculation. 

# Requirements for programming: 
* You must allow the user to choose which calculation to make. 
* You must get both integers from the user. 
* You must create a different function for each calculation type and call each function to do that calculation. 
* The calculation functions cannot print the result to the screen as this violates the single-responsibility principle (We’ll learn about this later). 
* Print the result to the screen by calling a separate function called result. 
* After the result is printed to the screen, you must present the user with the option to make another calculation or quit the program. 