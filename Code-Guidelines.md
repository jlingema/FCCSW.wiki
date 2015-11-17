# FCCSW Code Guidelines

Clashing coding styles are avoided by broadly following the [LHCb](https://twiki.cern.ch/twiki/bin/view/LHCb/LHCbCodingGuidelines) / Gaudi style guides.

One particular exception is that we removed the strict 80 characters per line requirement. However, please consider that too long lines reduce readability.

## Goal
Give guidelines on naming conventions and how to structure code.

General tips on how to write good code can be found in ... (add link)

## Contents
* [Naming Conventions](#naming-conventions)
   * [Variable Names](#variable-names)
      * [Names of Member Variables](#names-of-member-variables)

## Naming Conventions
### Variable Names
Names should be as descriptive as possible.

Do not worry about space; Worry about how understandable the name is. Avoid unclear abbriviations.

**Examples**:
```C++
int trackParameter;  // no abbrivations
int numErrors;       // num is unambigous
// Do not:
int n;               // meaningless
```

#### Names of Member Variables
Member variables should be prefixed with `m_` otherwise the same rules as above apply.

This does not apply to (public) member variables of structs.

#### Names of constants
Constant variables should start with `k`.

#### Consideration:
It might be clearer to the reader if variables are prefixed with a letter corresponding to its scope / type. This is not a strict rule, but consider to follow:
- Function arguments can be prefixed with `a`
- variables with local scope can be prefixed with `l`

### Type names
Types start with an upper case letter, capital letter for each new word. Generally they should be a noun and singular. Consider using plural for collection names.

This applies for all types: Classes, enums, typedefs, structs and type template parameters

### Function names
Functions (both member or non-member) start with lower case and capital letter for each new word.

#### Member functions
As noted above, member functions follow the same naming convention as non-member functions. 

Additionally, getter functions do *not* start with get. Instead, the related variable name (omitting the `m_`) is used with lower case for the first word.

Setter functions start with `set` and continue with the related variable name (omitting the `m_`).

**Example**
```C++
class Foo {
    public:
        // ctor + dtor should be here
        int bar() const { return m_bar; }
        void setBar(int bar) { m_bar = bar; }
    private:
        int m_bar;
};
```

### Namespace names
Namespaces are all lower case.

### Enumerator names
Enumerators should follow the same rules as constants (start with k):
```C++
enum ErrorCode {
  kSuccess, kFileNotFound, kError
};
```

***

## Class declaration
### Declaration order
Follow this order: `public` before `protected` before `private`; methods before data members. Omit empty sections.

More specifically, within each section follow this order:
- Typedef + Enums
- Constants (static const data members)
- Constructors
- Destructors
- Methods
- Data members

### Inline functions
Only trivial implementations should be inlined in the class definition. Consider additional `.impl` files for performance critical `inline` functions that are longer than one line.

***

## Function declaration
### Parameter ordering:
Parameter order is: Inputs, then outputs (if any).

Inputs should generally be const references or values. Outputs should be references.

***
## Code structuring
### Folder structure
A 

### File names
Header files end with `.h`, source files end with `.cpp`, standalone executable implementations end with `.cxx`.

When an additional "implementation header file" is needed (e.g. in order to not clutter the header file of a templated class) an additional file `.impl` can be included in the header file. 

***

## Scope
Place variables / objects in the narrowest scope possible and initialize variables where you declare them.

**Examples***
`vector<int> v = {1, 2};` and `int i = f();`

Variables needed for loops should be declared within the statements to confine to scope:
```C++
for ( int i = 0; i < 1000; ++i) {
  doSomething(i);
}
```
Caveat: Objects needed in the loop should not be created on each iteration:
```C++
Foo f();
for ( int i = 0; i < 1000; ++i) {
  f.doSomething(i);
}
```

***

## General header rules
### Include Ordering
Standard order for readability: Related header, C library, C++ library, other libraries, project headers, e.g. for class `Foo` in `Foo.cpp`:

1. Related header: `#include "Package/Foo/Foo.h"` or `#include Foo.h`
2. C-system files: `#include <sys/types.h>` 
3. C++ system files: `#include <vector>`
4. Other libraries: `#include "boost/ptree.h"
5. Other project headers: `#include "Package/Foo/Bar.h"`

### Forward declaration:
Prefer forward declaration over including the corresponding header-files.

### One class per header
Each header file should only contain the declaration of one class.

***

## Code Formatting
### Indentation
Indentations should be done with spaces. To follow PEP-8 recommendations and keep styles similar between python configs and C++ files use 4 spaces per indentation step.

Indent by scope with the exception of namespaces:


**Example**:
```C++
namespace foo {
class Foo {
   public:
       Foo();
       ~Foo();
   private:
       int m_foo;
};
}
```

### Curly braces
Opening curly braces should be placed in the same line; Closing curly braces should be in a new line.

**Examples**:
```C++
class Foo() {
    // my class definition
};
```

```C++
if (condition) {
    // doSomething
}
```

```C++
if (condition) {
    // doSomething
} else {
    // doSomethingElse
}
```

```C++
for (int a = 10; a < 20; ++a) {
    // doSomethingRepeatedly
}
```

### Commenting
Comments should be abundant and non-trivial. 

Both `/* */` and `//` style comments are OK. Inline comments should be short, prefer to comment before the relevant code block.

Keep in mind doxygen pages are created and read through the [how-to for doxygen comments](http://www.stack.nl/~dimitri/doxygen/manual/docblocks.html).