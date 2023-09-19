These are notes for myself, because I *will* forget them in time.

# "'X' is unreachable" or "module :partial needs to be imported to use type 'X'"
Even if some type in a partial module is not exported, clang still needs an 'export' in front of the module declaration.

The error message from clang is useless.

```cpp
// A.cpp
module test:partial; // The normal way to do it
// export module test:partial; // needed by clang to work, even though 'X' is not exported
struct X {};

// B.cpp
import :partial;
X x; // <-- 
```
Errors:
* "error: definition of 'X' must be imported from module 'test:partial' before it is required"
* "note: definition here is not reachable"

# Functions marked 'static' in modules cause errors
clang will not tell you this, it will just say it can not find 'g()'

```cpp
// A.cpp
export module test:fail_static;
static int g() { return 1; }
int f() { return g(); }

// B.cpp
import :fail_static;
int main() {
  return f(); // <-- fails
}
```
Errors:
* "error: no matching function for call to 'g()'"


# ODR violations
clang will sometimes complain about nonsense ODR violations, caused by regular includes in the module global scope.

```cpp
// A.cpp
module;
#include <execution>
module M:A;

// B.cpp
module;
#include <span>
module M:B;
```
Errors:
* "error: 'std::align' has different definitions in different modules; definition in module 'M:A.<global>' first difference is function body"
* "note: but in '' found a different body" (yes, '' is always empty in the note. Clang.)

Here, 'std::align' is located in `<memory>`, so keep adding it to the affected files until clang shuts up about its bogus ODR violations.
