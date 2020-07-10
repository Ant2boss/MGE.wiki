# **Base classes**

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
A template structure containing an x and y variable, and a few overloaded operators that allow you to perform mathematical operations on the _Point2_

**Constructors:**

`Point2()` -> Creates a new Point2 with 0 on both x and y

`Point2(T x, T y)` -> Creates a new Point2 with the values put in the constructor

**Methods:**

`Init(T x, T y)` -> This initializes the Point2 to the specified value

`Offset(T x, T y)` -> This adds the values to the point altering it (similar to adding two points together)

`Temp_Offset(T x, T y)` -> This performs the offset method and returns the result without altering the original point

`Compare(T x, T y)` -> Checks if the Point2's values are equal to the x and y inputed

**Overloaded opeartors:**

`+, -` -> You can add and subtract Points with one another

`*, / ` -> You can multiply and divide points with scalars, then both x and y values will be multipliyed/ divided by the given value

`==, !=` -> You can compare two points


### Information
As far as _Point2_ goes I have humbly provied you with 2 typedefs, that I have used everywhere

`typedef Point2<int> Point2i;`

`typedef Point2<double> Point2d;`

Point2i is type int, which means that both X and Y are integers, this one is used in almost all other classes to represent size and positions

## MGEngine::Domain
A Point2 simply holds information regarding a position. However, a domain holds information about a regions information. It consist of the following elements:

`MGEngine::Point2i Position;`

`MGEngine::Point2i Size;`

All of the elemnts that contain a position and size are able to create domains. Domains are handy for colision detection, and I have just the thing for that:

`bool MGEngine::DoDomainsOverlap(const MGEngine::Domain, const MGEngine::Domain);` -> This function will return if two domains are on top of one another

## MGEngine::Timer
A class which just uses the std::chrono library behind the scenes to meassure time

`void StartTimer();` -> Start/resets the timer

`double GetElapsed_seconds();`

`double GetElapsed_miliseconds();`

`double GetElapsed_microseconds();`