## Runtime Code Versus Compile-time Code
&ensp; The mostly old code is written for runtime optimisation, but it is possibly too late to be well optimised. The adoption of template programming can help do the compile-time code optimisation, that is, compile-time code. The following code samples for factorial function are two examples:
```c++
// general code for factorial function. The unknown value n is only available till code runtime phase. 
unsigned factorial(unsigned n) {
	return n == 0 ? 1 : n * factorial(n - 1); 
}

// Usage examples:
// factorial(0) would yield 1;
// factorial(4) would yield 24.
```
  
```c++
// TMP code for factorial function. The value n and function will be available at compile-time phase, 
// so optimisation like loop unrolling can be well achieved. 
template <unsigned N>
struct factorial {
	static constexpr unsigned value = N * factorial<N - 1>::value;
};

template <>
struct factorial<0> {
	static constexpr unsigned value = 1;
};

// Usage examples:
// factorial<0>::value would yield 1;
// factorial<4>::value would yield 24.
```