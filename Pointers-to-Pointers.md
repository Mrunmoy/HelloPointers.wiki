This file demonstrates the use of pointers to pointers in the same way as [Basic Pointers](https://github.com/Mrunmoy/HelloPointers/wiki/Basic-Pointers). In this case, instead of using a variable, we use a pointer to a variable.

Once again we have four functions:-

* `GetIntFromPtr()`
   This function shows that when a pointer is passed to a function, the value of the pointer is copied to the input parameter of the function. Using the de-reference operator "*" we can reach the value of the variable.

* `GetIntFromPtrToPtr()`
   This function shows that when a pointer to a pointer is passed to a function, the value of the pointer is copied to the input parameter of the function. Using the de-reference operator "*" we can reach the value of the pointer first. Then using a second de-reference operator "*" we can reach to the value of the variable.   

* `ModifyIntPtrByUsingValue()`
   This function demonstrates that by __passing__ a variable's __pointer__ to a function, we __cannot modify the value__ of the __pointer__. This is similar to the fact that by passing a variable to a function we cannot change the value of the variable inside the calling function. If we try to modify the value, then only the value of the local copy will be changed and the value of the variable in the calling function remains intact.   

* `ModifyIntPtrByUsingReference()`
   This function demonstrates that by passing a pointer to a pointer to a variable, we can modify the value of the pointer. This is similar to the fact that by passing a variable's pointer to a function we can change the value of the variable inside the calling function. The first level pointer, acts as the variable and the pointer to this pointer acts as it's pointer.