# Description
A stack is a linear data structure that follows the last in first out (LIFO) philosophy. This simply means we access elements from the newest to the oldest. The insertion operation of a stack is called a **push** while the deletion is called a **pop**. These two operations have a time complexity of O(1). A stack can be implemented either as a resizable array or linked list. 

Why would one choose to implement a stack as an array? One would choose to implement a stack as an array for better **cache performance**. Modern computers use cache to speed up the access of frequently or recently used data or instructions; cache works by storing recently or frequently accessed data or instructions. Whenever the CPU needs to load instructions or data from memory it first checks cache. Accessing cache is faster than accessing the main memory. This means whenever a cache miss occurs the CPU spends more resources accessing needed instructions or data. 

Accessing an element in an array based stack means the CPU will load as much of that memory region into cache for future accesses because of spatial locality. Spatial locality states that data near each other in memory has higher probability of being accessed than data further away in memory. Having the stack as an array means we can access numerous elements quicker because the entire memory region may have been loaded into cache during the last access versus that of a linked list based stack where we each link may be a potential cache miss which is costly.

## Array Based Stack

Our library has an array based stack implementation. The array based stack is represented by this structure: 
`
struct r2_arrstack{
        void **data;/*data array*/
        r2_uint64 top; /*position where next element will be inserted*/
        r2_uint64 ncount; /*number of elements*/
        r2_uint64 ssize; /*size of stack*/
        r2_fd fd; /*A callback function to free each item in data array*/; 
        r2_cpy cpy; /*A callback function used to copy each item in data array */
        r2_cmp cmp; /*A comparison callback function used to compare data items in array*/
}; 
`
