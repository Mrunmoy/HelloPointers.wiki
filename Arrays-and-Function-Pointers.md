This file demonstrates the use of function pointers as an example:-

We create an array of functions called `Calculate[]` and use the four arithmetic functions as its elements.

We define an enumeration so that we can use the indices as some meaningful names instead of simply using their integer values. This also demonstrates an example use of enums with function tables.

Finally we loop through the indices to run each function once using their corresponding function pointer element in the array.