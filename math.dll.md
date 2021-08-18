math.dll is a library containing 36 math related functions and 3 constants.
### content:
name | description
--- | ---
E | Mathematical constant. E &thickapprox; 2.7182818
PI | Mathematical constant. PI &thickapprox; 3.1415926
PHI | Constant, the golden ratio. PHI &thickapprox; 1.6180339
<br/>|<br/> 
abs(x) | Returns the absolute value of a number
sign(x) | Returns the sign of a number (-1 / 0 / 1)
floor(f) | Returns a float rounded down to the nearest int
ceil(f) | Returns a float rounded up to the nearest int
round(f) | Returns a float rounded to the nearest int
fract(f) | Returns the fractional part of a float (aka `f mod 1` or `f - floor(f)`)
factorial(n) | Returns factorial of int n!
gcd(n1, n2) | Returns the Greatest Common Divisor of two integers
gamma(f) | Returns the value of the gamma function at float f
erf(f) | Returns the value of the error function at float f
<br/>|<br/>
log(x, b) | Returns the logarithm in base b of x = log<sub>10</sub>(x)
ln(x) | Returns the natural log of x = log<sub>e</sub>(x)
log10 | Returns the logarithm in base 10 of x = log<sub>10</sub>(x)
log2 | Returns the logarithm in base 2 of x = log<sub>2</sub>(x)
<br/>|<br/>
sin(x) | Returns sine of angle x in radians
asin(x) | Returns angle in radians of arcsine
sinh(x) | Returns value of the hyperbolic sine
asinh(x) | Returns the inverse of the hyperbolic sine
cos(x) | Returns cosine of angle x in radians
acos(x) | Returns angle in radians of arccosine
cosh(x) | Returns value of the hyperbolic cosine
acosh(x) | Returns the inverse of the hyperbolic cosine
tan(x) | Returns tangent of angle x in radians
atan(x) | Returns angle in radians of arctangent
tanh(x) | Returns value of the hyperbolic tangent
atanh(x) | Returns the inverse of the hyperbolic tangent
atan2(y, x) | Returns the angle in radians between a ray to the point (x, y) and the positive x axis
degrees(x) | Converts angle x from radians to degrees
radians(x) | Converts angle x from degrees to radians
distance(p1, p2) | Finds distance between two points. points can be represented as a single number (1-dimensional), a tuple or a list. `distance((1,2), (5,4))`, `distance([4,5,6], [1,9,-5.5])`, `distance(3, 6)`
<br/>|<br/>
min(x1, x2...) | Returns the smallest value out of all arguments. A single list can be passed instead.
max(x1, x2...) | Returns the largest value our of all arguments. A single list ca be passed instead.
clamp(x, min, max) | Returns the argument x, or min / max if it is outside of their range.
<br/>|<br/>
sum(x1, x2...) | Returns the sum of all arguments. A single list can be passed instead.
product(x1, x2...) | Returns the product of all arguments. A single list can be passed instead.
average(x1, x2...) | Returns the average of all arguments. A single list can be passed instead.

### use examples
Use the library with the line `#include math.dll`
```
#include math.dll
list l = [1,5,3,4];
int largest = max(l);
print(largest);

float d = distance((0, 0), (3, 4));
print(d);
```
output:
```
5
5
```
