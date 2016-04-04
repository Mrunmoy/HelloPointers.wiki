In this file, we demonstrate the use of structures as function parameters as well as in what efficient ways can we pass them to the functions.

There are two functions in this module:-
* `StructPassbyValue()`
   This function accepts a struct variable as its input argument. In this case, the entire structure is copied member-wise into the input parameter. Modifying the values of this input parameter will NOT modify the values of the structure in the calling function - `StructuresAndPointers()` 
   
* `StructPassbyReference()`
   This function accepts a pointer to the struct as its input argument. In this case, the structure's address is copied into the input parameter. Modifying the values of this structure by de-referencing the input parameter will modify the values of the structure in the calling function - `StructuresAndPointers()` 
