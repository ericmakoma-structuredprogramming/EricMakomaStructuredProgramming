Pointers and Functions – Short Notes
1. Difference between a Normal Variable and a Pointer
A normal variable stores a value directly (e.g., an integer value) while a pointer stores the memory address of another variable.
A Normal variable accesses data directly. A Pointer accesses data indirectly through memory addresses.
 
Example 1: 
int x = 10;      // stores value 10
int *p = &x;     // stores address of x

2. Variable Declaration vs Pointer Declaration

A variable declaration defines a storage location for a value while a pointer declaration defines a variable that stores an address.
& (address-of operator): gets memory address, * (dereference operator): accesses value at an address.

Example 2:
int num = 5;
int *ptr = &num;

3. Dereferencing a Pointer
Dereferencing means accessing or modifying the value stored at the memory address held by a pointer.

Example 3:
int x = 10;
int *p = &x;
*p = 20;   // modifies x through pointer

4. When Pointers Are Preferred: 
Pointers are preferred when:
Modifying original data inside functions, working with large data efficiently.

Example 4:
Swapping two numbers using a function or Passing arrays to functions

5. Limitations and Risks of Pointers: 
i) Can cause segmentation faults if misused
ii) Dangling pointers lead to undefined behavior
iii) Harder to debug than normal variables

6. Call by Value vs Call by Reference
Call by value: Copies data; original value unchanged
Call by reference: Passes address; original value modified

Example 5:
void func(int x);     // call by value
void func(int *x);   // call by reference

7. When to Use Each
Call by value: When data should not be modified, Simple calculations
Call by reference: When modifying original data, Swapping values ,Efficient memory usage


