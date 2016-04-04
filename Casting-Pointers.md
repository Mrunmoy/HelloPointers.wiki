Casting pointers from one data type to another is often used in many applications. Here we will see what a casting can result in, if we don't know what we are doing.

First we use each to print their own data type by running through each array separately. The size of each datatype is also printed on each line. This is to show you that the pointers increment by the _size of the data type they point to_.

Next, we use the integer pointer to point to the char array. See what happens when we iterate through the array - the element's value is quite different from what the array actually has. Also note the amount by which the pointer increments - 4 bytes. The entire char array is contained in the first 4 bytes. That means the first element value which is printed actually contains the entire char array elements! The second, third and fourth elements accessed by the integer pointer are actually some other locations in the memory not used by us. This is dangerous!

Then we use the character pointer to point to the integer array. The char pointer increments one byte at a time, so all the four values printed for four elements are actually the value of the first element of the integer array.

In both cases, when we use incorrect data type pointer to access array elements, we get incorrect values.