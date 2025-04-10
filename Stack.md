# Array Stack
A stack is a linear data structure that follows the last in first out (LIFO) philosophy. This simply means we access elements from the newest to the oldest. The insertion operation of a stack is called a **push** while the deletion is called a **pop**. These two operations have a time complexity of O(1). A stack can be implemented either as a resizable array or linked list. 

Why would one choose to implement a stack as an array? One would choose to implement a stack as an array for better **cache performance**. Modern computers use cache to speed up the access of frequently or recently accessed data or instructions; cache works by storing frequently or recently accessed data or instructions. Whenever the CPU needs to load instructions or data from memory it first checks cache. Accessing cache is faster than accessing the main memory. This means whenever a cache miss occurs the CPU spends more resources accessing needed instructions or data. 

Accessing an element in an array based stack means the CPU will load as much of that memory region into cache for future accesses because of spatial locality. Spatial locality states that data in closer proximity in memory has a higher probability of being accessed in the future than data farther away in memory. Implementing the stack as an array means we can access numerous elements quicker because the entire memory region may have been loaded into cache during the last access versus that of a linked based stack where each link may be a potential cache miss which is costly.

On the other hand, one would choose to implement a stack as a linked structure because an array based stack maybe fixed in terms of size if it is not implemented as a resizable array and even if it is implemented as a resizable array resizing is expensive. A linked structure is not fixed in terms of size. It grows as along as memory is available.

Our library has a resizable array based stack implementation which can be accessed by including the header file **r2_arrstack.h**. Our array based stack is represented by this structure: 

```C
struct r2_arrstack{
        void **data;/*data array*/
        r2_uint64 top;/*position where next element will be inserted*/
        r2_uint64 ncount;/*number of elements*/
        r2_uint64 ssize;/*size of stack*/
        r2_fd fd;/*A callback function to free each item in data array*/; 
        r2_cpy cpy;/*A callback function used to copy each item in data array */
        r2_cmp cmp;/*A comparison callback function used to compare data items in array*/
};
``` 
Under no circumstances should the fields _**data, top, ncount, ssize**_ be accessed or modified. Modifying any of these fields will result in the stack operating incorrectly. 

Below we demonstrate how to create an array based stack: 
```C
struct r2_arrstack *stack = r2_create_arrstack(size, fd, cpy, cmp);
```

**r2_create_stack** takes four arguments namely _**size, fd, cpy, and cmp**_. The default and minimum allowable size is 16. 
To use the default size we pass 0 for the size parameter.

Our stack stores pointers to variables and not the variables themselves. During a pop or destroy operation the caller may which to de-allocate memory pointed to by the pointers in our stack. fd is the callback function that both _**r2_arrstack_pop**_ and _**r2_destroy_arrstack**_ call internally to handle the de-allocation of memory pointed to by the pointers in our stack. If pointers in our stack points to dynamically allocated memory and the caller function wishes to de-allocate the memory during a pop or destruction of the stack then the fd parameter should not be **NULL**. cpy stands for copy; if user wishes to make a deep copy of the stack then they should ensure cpy is not **NULL** whenever _**r2_arrstack_copy**_ is called. cmp is a callback function used to compare elements. Although stacks aren't generally compared, we implemented a comparison function called _**r2_arrstack_compare**_ which compares two stacks. To do a deep comparison ensure cmp is not **NULL ** whenever **r2_arrstack_compare** is called.

Below we demonstrate how to destroy a stack: 
```C
stack = r2_destroy_arrstack(stack);
```

Whenever any data structure is destroyed properly in our library the destroy function returns a **NULL** pointer. Checking for the **NULL** pointer means the stack was destroyed successfully.

Below we demonstrate how to push an element onto the stack: 
```C
r2_arrstack_push(stack, data);
```
A successful push operation returns **TRUE** while an unsuccessful push operation returns **FALSE**. 

Below we demonstrate how to pop an element from the stack:
```C
r2_arrstack_pop(stack);
```
A successful pop operation returns **TRUE** while an unsuccessful push operation returns **FALSE**. 

The other functions in **r2_arrstack.h** are intuitive and are demonstrate in **r2_arrstack_test.c**.

# Linked Stack

To use our linked stack include the header file **r2_stack.h**.

The linked stack is represented by the structure:

```C
struct r2_stack{
        struct r2_stacknode *top;/*top of stack*/
        r2_int64 ssize;/*number of elements in stack*/
        r2_cmp cmp;/*A callback comparison function*/
        r2_cpy cpy;/*A callback copy function*/
        r2_fd fd;/*A callback function to free memory occupied by data*/           
};
```

Similar to the array stack implementation the fields **top** and **ssize** should not be modified or accessed.

Creating a linked stack is similar to how we created the array stack. The only difference is we don't pass a size parameter. 

```C
struct r2_stack *stack = r2_create_stack(cmp, cpy, fd);
```

Destroying a linked stack is the exact same and we can test for **NULL** to determine if the stack was destroyed properly.

```C
r2_destroy_stack(stack);
```

Pushing an element onto the stack: 

```C
r2_stack_push(stack, data);
```

Similarly we can check the return value for **TRUE** which indicates the push was successful.

Popping an element from the stack: 
```C
r2_stack_pop(stack);
```

Similarly we can check the return value for **TRUE** which indicates the pop was successful.

Top of stack:

We can retrieve the top of the stack by using the function r2_stack_peek which returns a pointer of type _**r2_stacknode**_. Accessing the element on top of the stack is simply accessing the structure field data.
```C
struct r2_stacknode *top = r2_stack_peek(stack);
/*Accessing data*/ 
int *data = top->data;
printf("\nThe last number stored on top of the stack is: %d", *data);
```

The other functions are intuitive and are demonstrated in **r2_stack_test.c**.
