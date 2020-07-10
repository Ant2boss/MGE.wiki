# Base classes

## MGEngine::uint
Behind the scenes:

`
typedef unsigned int uint
`

What _uint_ means is that the value of the integer cannot be negative. If a function requires an _uint_, that means that the argument cannot be a negative number

## MGEngine::Color
Example:

`
MGEngine::uint C = MGEngine::Color::Red;
`

_Color_ is a structure containing the 16 avaliable colors, the colors are stored as _uint_ and you can do basic math operations with them.

This might not mean anything to you, but all the members of the structure are static, which means you don't need to make a _Color_ variable in order to use it (this might become clearer further down the line)

## MGEngine::Point2