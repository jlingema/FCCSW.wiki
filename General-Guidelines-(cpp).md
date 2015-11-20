# FCCSW Guidelines for C++ Code

## Goal
Some common sense guidelines on how to write code that is easier to maintain.

## Contents
t.b.d.

## Repository Rules
As mentioned in the README, the contributions to the code are reviewed in pull-requests.

### Code in the master-branch:
Code that is committed to the master branch has to compile without warnings.

### Code in topic / development branches:
Code in dedicated topic branches that are used by a sub-group has to compile.

## Pointers and References
Raw C++ pointers should be avoided. Only use them when you are certain that you have to. Consider using `std::unique_ptr`, `std::shared_ptr` and references instead.

Pass by const reference instead of const pointer.

## Constness
Functions without side-effects are preferable and should be marked as such. Declare member-functions that do not change the state of the object as const.
