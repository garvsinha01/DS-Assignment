# C++ Templates Examples — Class, Function & Variable Templates

## Features
* **Class Template (`Geek<T>`):** Stores a pair of values of generic type `T` and displays them via `getValues()` (`int` and `double` instances)
* **Function Template (`myMax<T>`):** Returns the greater of two values for `int`, `double`, and `char` types
* **Variable Template (`pi<T>`):** Defines a `constexpr` mathematical constant `pi` instantiated for `float` and `double`

## Concepts Used
* **Generic Programming (`template <typename T>`):** Parameterizes types so a single definition works across multiple data types
* **Class Templates:** Generic data members and member functions instantiated with explicit type arguments (`Geek<int>`, `Geek<double>`)
* **Function Templates:** Type-parameterized function returning the maximum of two arguments (`myMax<int>`, `myMax<double>`, `myMax<char>`)
* **Variable Templates & `constexpr`:** Compile-time constant template family (`pi<float>`, `pi<double>`)

## Sample Output
```text
10 20
3.14 6.28
7
7
g
Pi as float: 3.14159
Pi as double: 3.14159
