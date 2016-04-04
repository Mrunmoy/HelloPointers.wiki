Pointers can not only point to data type objects, they can point to functions too!

A function pointer is defined as   
`<return-type> (*<function-pointer name>)(<input parameters....>)`

In this file, we define a function called `TestFunction()' which accepts two integer parameters and returns the sum of those two as an integer result.

We have two functions to demonstrate the use of pointers to functions:-

* `ExecuteFunctionPassedbyValue()`
   This function accepts a pointer to a function as its input parameter. It then calls the function with two integer parameters 3 and 4 using the function pointer, captures the result in a variable and prints the result.   
 
* `ExecuteFunctionPassedbyReference()`
   This function accepts a pointer to a pointer to a function. Just to demonstrate that even a pointer to a function can have its own pointer! Similar to the way we demonstrated pointers to pointers, we use the de-reference operator to call the actual function.