# Complex struct

Complex type is defined as follow:
```swift
public struct Complex {
    public var real = 0.0
    public var imag = 0.0
    public init(_ real: Double)
    public init(real: Double, imag: Double)
}
```

# Usage

Doggie defines useful getter `i` for your coding with better representation.
```swift
let a = 3 + 2.i
let b = 1 - 4.i
let c = a + b  // 4.00-2.00𝒊
```

# And transcendentals overloads

```swift
print(sin(3 + 2.i)) // 0.53-3.59𝒊
```

Here is a list of supported functions:

function | explain
----------- | -----------
norm(z) | Norm of complex
abs(z) | Absolute value of complex
arg(z) | Phase angle of complex
conj(z) | Complex conjugate
polar(r, θ) | Complex from polar components
exp(z) | Exponential of complex
cis(θ) | Euler's formula
cocis(θ) | Conjugate of Euler's formula
sin(z) | Sine of complex
cos(z) | Cosine of complex
tan(z) | Tangent of complex
cot(z) | Cotangent of complex
sec(z) | Secant of complex
csc(z) | Cosecant of complex
sinh(z) | Hyperbolic sine of complex
cosh(z) | Hyperbolic cosine of complex
tanh(z) | Hyperbolic tangent of complex
asin(z) | Arc sine of complex
acos(z) | Arc cosine of complex
atan(z) | Arc tangent of complex
asec(z) | Arc secant of complex
acsc(z) | Arc cosecant of complex
acot(z) | Arc cotangent of complex
asinh(z) | Arc hyperbolic sine of complex
acosh(z) | Arc hyperbolic cosine of complex
atanh(z) | Arc hyperbolic tangent of complex
log(z) | Natural logarithm of complex
log10(z) | Common logarithm of complex
pow(a, b) | Power of complex
sqrt(z) | Square root of complex
cbrt(z) | Cube root of complex