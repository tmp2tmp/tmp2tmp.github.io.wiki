aaaa
---

multi-method also includes meta programming facilities  
two implemtations of multi-method
- calling with ordinal polymorphic arguments
- calling with wrapper classes



muti-function or multi-method concept


terms:
- multi-function or multi-method
- virtual argument
- static argument

Basic syntax:
- declaring the function type
```c++
using type = int(int, const Base*, const AnotherBase&);
```
- defining the domains of the parameters
- specifying the set of function specializations
- calling the multi_func


Usage & Features
- not messy syntax
- no need to attach complicated messy gears to existing classes; the only requirement on classes is polymorphism,  
- The number of arguments: Arbitrary number of arguments are supported
- Supported virtual argument types are: (const) T [*|&|&&]
- you cane use non-virtual arguments interleaved
- a virtual_func is virtual  //can switch the set of functions at runtime
- Virtual and multiple inheritance are supported
- Covariance is supported

requirements
- gcc 5.4.0, clang 3.8.1
