In this file we define four functions to demonstrate the use of arrays and pointers:-   

* `GetIntArrayFromVarArray()`
   This function shows that when you pass an array to a function, you can access all the elements of the array in the called function. It is in fact passed by-reference, even though the function comments says that the array is passed by-value.
    
* `GetIntArrayFromPtr()`
   This function shows that when you pass an array to a function, you can access all the elements of the array in the called function. It is passed by-reference as before. This function demonstrates three different ways of accessing the array using the pointer. All the three methods yield the same result.
    
* `ModifyIntArrayByUsingValue()`
   This function shows that when you pass an array to a function, you can change the elements of the array in the called function. It is, once again, passed by-reference, even though the function comments says that the array is passed by-value.
    
* `ModifyIntArrayByUsingReference()`
   This function shows that when you pass an array to a function, you can change the elements of the array in the called function. It is, as mentioned, passed by-reference.
    