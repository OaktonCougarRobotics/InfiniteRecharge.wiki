## Cougar Robotics Code Standards
Code standards let us keep our code both consistent and readable.
The most important thing about coding standards is not how optimized
they are, it's how consistent it's applied across the codebase
(assuming the standards are reasonable).

Some of these are pulled from [Google's c++ standard guide](https://google.github.io/styleguide/cppguide.html), while some are pulled from old style guides.

0. All header (`*.h`) files should start with the header guard `#pragma once`.
0. Includes should be logically organized, with newlines showing groupings of similar files.
0. All code should be in `namespace frc2020`.
0. Local variables should be declared and initualized at the same time
0. All primitive types should be passed to functions by value, everything else should be passed by reference.
0. Use a `struct` only for passive objects that carry data; everything else should be made a `class`.
0. No more then one pointer type should be declared per line.
0. Use `nullptr` as the null pointer value, and `\0` for a null character value, instead of `0`.
0. `lowerCamelCase` should be used when naming variables.
0. `UpperCamelCase` should be used when naming classes, files, methods, and functions.
0. `SCREAMING_SNAKE_CASS` should be used when naming macros and `const` variables.
0. The class name should match the file name.
0. Every `cpp` file should have an appropriete header file, with the same name and directory structure, in `src/main/incluce/`.
0. It's prefered for constants to be in `const` variables instead of macros, for type safety.
0. Use `//` for small comments, and `/* */` for bigger comments.
0. Indentation is done in tabs, unless aligning across several lines
0. Opening curly brackets must be placed on the **same** line, with else and else if clauses on the same line as their curly brackets. However, starting and ending a pair of curly brackets on the **same** line is allowed as long as nothing is inside, or when the code inside is very short.
0. instance variables, static variables, and other members should be seperated by type and logical order. Functions should have at least one newline between them.
0. Static, mutating state should be avoided if cleanly possible.
0. Prefer to write structs instead of using tuples.
0. Composition is often more approptiate than inheritance.
0. Prefer to write shorter, more focused functions. 
0. Avoid using exceptions for anything less then exceptional cases. 
0. Feel free to ask how you can format something.
