# Basic Formatting

The root namespace under which all game code is place is `tec`. The following basic formatting rules must be followed and will be ideally enforced via pre-commit checks with a tool such as clang-format.

## Indentation

* Indentation: 4 spaces
* Line length: Ideally 80 or less, but no more than 120

## Bracing
### Flow control
The opening brace of a flow control statement such as an `if`, `for`, or `do/while` should be on the same line as the statement. For `else` branches the `else` statement should be left align on a **new** line after the if's closing brace.
```
if (x < 0) {
    puts("Negative");
    negative(x);
}
else {
    puts("Non-negative");
    nonnegative(x);
}
```
### Switch
The opening brace should be on the same line as the `switch` statement.

`Case` labels should be left aligned with the switch statement and their contents should be indented.

Local scope within a `case` should have its bracing follow the **local scope** formatting rules where its opening brace is on a new line and its closing brace is also on a new line. 

```
switch (suffix) {
case 'G':
case 'g':
{
    // new scope
    break;
}
case 'M':
    [[fallthrough]]; // Must be explicit see https://en.cppreference.com/w/cpp/language/attributes/fallthrough
default:
    break;
}
```
### Lambda
**TBD**

### Local Scope
When needing to create a local scope place the opening brace on an empty line, indent the block, and then place the closing brace on the following line.
```
{
    // new scope that will be destructed on closing
}
```

### Namespace
Left align all `namespace` and place their opening brace on the same line.

Closing braces should have a trailing comment to indicate which `namespace` they close.
```
namespace trillek {
namespace galaxy {
namespace jupiter {

static const int IM_IMPORTANT = 32;

class Foo {
public:
    int x;
    ...
private:
    int i;
    ...
};
...

} // End of namespace jupiter
} // End of namespace galaxy
} // End of namespace trillek
```

### Class/Struct
The opening brace should be on the same lines as the class/struct name.

Access modifiers should be left aligned with the class/struct statement and their contents indented. `public` should generally come first and try to avoid duplication of access modifiers.
```
class Foo {
public:
    int x;
    ...
private:
    int i;
    ...
};
```

# Pointers
Whenever you need pointers, use `std::unique_ptr` in most cases, `std::shared_ptr` only when necessary and raw pointers only when it is required.

When you initialize a class or declare a pointer, set it to `nullptr`. Also, when you free a pointer, first check if it is 1= of `nullptr` and then free it, later set it to `nullptr`. This allow to keep better control of memory managed by new/delete & malloc/free, as we can assume that if the pointer is `nullptr` then was free or never was initialized.

# Specialized template member functions

Templatizing a member function is common, but specializing it for fixed parameter values and using the specialized functions requires some tricks. Here is an example using a templated function MyClass::MyFunction():

+ Put the template declaration and optional default implementation in the class in the header file `MyClass.hpp`:
```
class MyClass {
    template<class T> void Myfunction();
}
```
+ Put the specialized functions in `MyClassTemplates.cpp`:
```
#include "MyClass.hpp"
template<> void MyClass::MyFunction<MyType1>() {...}
template<> void MyClass::MyFunction<MyType2>() {...}
```
+ Put the `extern` declaration in `MyClassTemplates.hpp`:
```
#include "MyClass.hpp"
extern template void MyClass::MyFunction<MyType1>();
extern template void MyClass::MyFunction<MyType2>();
```
+ Include `MyClassTemplates.hpp` wherever the specialized functions are used, but **do not include it in `MyClassTemplates.cpp`** as you would normally do.