#Welcome to the HelloPointers wiki!

### This project explains the use of pointers in C.  


Begin by analyzing the first file: basic_pointers.c   
In this file we define four functions to demonstrate the use of pointers:-  
* `GetIntFromVar()`
   This function shows that when a variable is passed by-value to a function, a copy of it's __value__ is created in the called function's input parameter.
* `GetIntFromPtr()`
   This function shows that when a variable is passed by-reference to a function, a copy of it's __address__ is created in the called function's input parameter. This address can be used to access the variable's value.
* `ModifyIntByUsingValue()`
   This function shows that when a variable is passed by-value to a function, a copy of it's __value__ is created in the called function's input parameter. If the value of this copy is modified inside the called function, then it does not modify the actual variable's value in the calling function.
* `ModifyIntByUsingReference()`
   This function shows that when a variable is passed by-reference to a function, a copy of it's __address__ is created in the called function's input parameter. If the value of this copy is modified inside the called function, then it modifies the actual variable's value in the calling function too.