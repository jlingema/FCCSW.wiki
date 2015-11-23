# FCCSW Guidelines for C++ Code

The first sentences of each section is an executive summary of the section.

## Goal
Some common sense guidelines on how to write code that is easier to maintain. Please keep in mind that such a document can never be complete but only a starting point.

## Contents
t.b.d.

## Repository Rules
As mentioned in the README, the contributions to the code are reviewed in pull-requests. 

### Code in the master-branch:
Code that is committed and pushed to the master branch has to compile without warnings.

### Code in topic / development branches:
Code pushed in dedicated topic branches that are used by a sub-group has to compile.

## Scope
Place variables / objects in the narrowest scope possible and initialize variables where you declare them.

**Examples**

```C++
vector<int> v = {1, 2};`
int i = f();
```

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

## Pointers and References
The code should not contain `new` outside of braces.

Raw C++ pointers should be avoided. Only use them when you are certain that you have to. Consider using `std::unique_ptr`, `std::shared_ptr` and references instead.

Pass by const reference instead of const pointer.

_If you **really** need to_ initialise a pointer without instantiating the corresponding object, use `nullptr`. Avoid `nullptr`s wherever possible.

## Constness
Functions without side-effects are preferable and should be marked as such. Declare member-functions that do not change the state of the object as const.

## Best Practices in Parallelism
### Statelessness
Write stateless functions and classes wherever possible.

### Re-entrancy
If a function cannot be stateless, the state should be local.

## Useful C++11 Syntax
### Auto
Where the type of an object can be inferred by the compiler, `auto` can be used.

It can be useful to decouple from specific implementations of data-structures.

**Examples**
```C++
auto vectorIterator = myVector.begin();
auto trackCollection = getTracks();
```

### For Loops
Use the C++11 for-loop syntax to avoid common mistakes.

In combination with `auto`, iterators are even easier to use in C++ and should be preferred over index loops when looping over container contents. C++11 also defines a syntax for a loop that iterates automatically over each object in a container.

**Examples**
```C++
std::vector<int> myVec{1, 2, 3, 4, 5};
// Iterate over all contents
for (const auto& cntr : myVec) {
  std::cout << cntr << std::endl;
}

// Using auto and iterators in loops
for (auto it = myVec.begin(); it != myVec.end(); ++it) {
  std::cout << *it << std::endl;
} 
```

### Const-Expressions

### Move semantics
A destructive(!) variant of copy which can optimise performance.

Sometimes it makes sense not to duplicate the data contained in an object but just to adjust pointers instead. This makes only sense in certain cases:
- You want to swap objects
- The object that is moved somewhere else cannot be used afterwards

Example use case: Storing objects instead of pointers in `std::vector` can be made efficient when implementing the move constructor:
```C++ 
Foo(Foo&& other);
```

## Know the STL


## Avoid C syntax
While most C-code compiles as C++, it is strongly discouraged.

An incomplete list:
- Use const-expressions instead of macros (see below for details)
- Use enums or `static const` variables instead of constants
- Forget about `malloc`, etc.
- Prefer C++ style casts: `static_cast<int>(variable);` instead of `(int) variable`

## Other Things to Avoid
- Singletons
- Global variables, anything in the global namespace
- non-const static functions and members