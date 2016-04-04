`void` pointers are often used in various applications for the purpose of passing data between functions. The usage can be understood/visualized if we consider an array of function pointers, all having the same input parameters but want to operate differently on the input parameters.

Let's take the same example as our [array of function pointers](https://github.com/Mrunmoy/HelloPointers/wiki/Arrays-and-Function-Pointers) program which we described earlier.

In the earlier case, all the arithmetic functions accept only integers. What if we want them to accept any type and operate depending upon the type and return the result depending upon the input parameters type?

We could define another enum called DataType_t as   
```
typedef enum DataType_t   
{   
    TYPE_INT=0,   
    TYPE_FLOAT,   
    TYPE_MAX   
}DataType_t ;   
```
We could define each of the arithmetic functions of the following type:-

`static void (*Calculate[MAX_FUNCTIONS])(void *a, void *b, DataType_t dtype, void *result)`

Now, we can pass any data type as void pointers and pass the enum to indicate which datatype we are passing to the function, switch on the datatype to act on the input parameters depending upon their type and finally return the result as a void pointer. The Add function is given below as an example.
```
static int Add(void *a, void *b, DataType_t dtype, void *result)
{
        switch(dtype)
        {
            case TYPE_INT:
	        ("%s(%d,%d)\n", __FUNCTION__, *((int *)a), *((int *)b));
	        *((int *)result) =  *((int *)a) + *((int *)b);
            break;

            case TYPE_FLOAT:
	        printf("%s(%.02f,%.02f)\n", __FUNCTION__, *((float *)b), *((float *)b));
	        *((float *)result) =  *((float *)a) + *((float *)b);
            break;

            default:
	        printf("unknown datatype\n");
            break;
        }
}
```
You can call the Calculate function as follows:-
```
int a = 6;
int b = 3;
int result;
Calculate[ADD]((void *)&a, (void *)&b, TYPE_INT, (void *)&result);
```


