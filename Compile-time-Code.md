## Runtime Code Versus Compile-time Code
&ensp; The mostly old code is written for runtime optimisation, but it is possibly too late to be well optimised. The adoption of template programming can help do the compile-time code optimisation, that is, compile-time code. The following code samples for factorial function are two examples:
```c++
// general code for factorial function.
unsigned factorial(unsigned n) {
	return n == 0 ? 1 : n * factorial(n - 1); 
}

// Usage examples:
// factorial(0) would yield 1;
// factorial(4) would yield 24.
```