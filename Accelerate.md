# Introduction

Accelerate framework is a collection of efficient functions which used for vector and matrix arithmetic, fourier transforms, convolution and digital signal processing. All of function are not using any external memory except dispatch functions, which would perform tasks with a global thread pool.

WARNING: Most of function access memory directly via unsafe pointer. Which should consider wrapping function.

# Basic Arithmetic

## Scalar Vector Operations

```swift
public func Add<T : IntegerType>(count: Int, _ left: UnsafePointer<T>, _ left_stride: Int, _ right: UnsafePointer<T>, _ right_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Add(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Add(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

```swift
public func Sub<T : IntegerType>(count: Int, _ left: UnsafePointer<T>, _ left_stride: Int, _ right: UnsafePointer<T>, _ right_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Sub(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Sub(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

```swift
public func Mul<T : IntegerType>(count: Int, _ left: UnsafePointer<T>, _ left_stride: Int, _ right: UnsafePointer<T>, _ right_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Mul(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Mul(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

```swift
public func Div<T : IntegerType>(count: Int, _ left: UnsafePointer<T>, _ left_stride: Int, _ right: UnsafePointer<T>, _ right_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Div(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Div(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

```swift
public func Mod<T : IntegerType>(count: Int, _ left: UnsafePointer<T>, _ left_stride: Int, _ right: UnsafePointer<T>, _ right_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Mod(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Mod(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] % Right[index]

```swift
public func MulAdd(count: Int, _ a: UnsafePointer<Float>, _ a_stride: Int, _ b: UnsafePointer<Float>, _ b_stride: Int, _ c: UnsafePointer<Float>, _ c_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulAdd(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ c: UnsafePointer<Double>, _ c_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
a | vector A.
a_stride | Address stride for a.
b | vector B.
b_stride | Address stride for b.
c | vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] + C[index]

```swift
public func MulSub(count: Int, _ a: UnsafePointer<Float>, _ a_stride: Int, _ b: UnsafePointer<Float>, _ b_stride: Int, _ c: UnsafePointer<Float>, _ c_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulSub(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ c: UnsafePointer<Double>, _ c_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
a | vector A.
a_stride | Address stride for a.
b | vector B.
b_stride | Address stride for b.
c | vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] - C[index]

```swift

## Scalar-Complex Vector Operations

public func Add(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Add(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

```swift
public func Sub(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Sub(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

```swift
public func Mul(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Mul(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

```swift
public func MulAdd(count: Int, _ a: UnsafePointer<Float>, _ a_stride: Int, _ breal: UnsafePointer<Float>, _ bimag: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulAdd(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ breal: UnsafePointer<Double>, _ bimag: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
a | vector A.
a_stride | Address stride for a.
breal | real part of vector B.
bimag | imag part of vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] + C[index]

```swift
public func MulSub(count: Int, _ a: UnsafePointer<Float>, _ a_stride: Int, _ breal: UnsafePointer<Float>, _ bimag: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulSub(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ breal: UnsafePointer<Double>, _ bimag: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
a | vector A.
a_stride | Address stride for a.
breal | real part of vector B.
bimag | imag part of vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] - C[index]

```swift
public func Div(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Div(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

```swift

## Complex-Scalar Vector Operations

public func Add(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Add(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

```swift
public func Sub(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Sub(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

```swift
public func Mul(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Mul(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

```swift
public func MulAdd(count: Int, _ areal: UnsafePointer<Float>, _ aimag: UnsafePointer<Float>, _ a_stride: Int, _ b: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulAdd(count: Int, _ areal: UnsafePointer<Double>, _ aimag: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
areal | real part of vector A.
aimag | imag part of vector A.
a_stride | Address stride for a.
b | vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] + C[index]

```swift
public func MulSub(count: Int, _ areal: UnsafePointer<Float>, _ aimag: UnsafePointer<Float>, _ a_stride: Int, _ b: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulSub(count: Int, _ areal: UnsafePointer<Double>, _ aimag: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
areal | real part of vector A.
aimag | imag part of vector A.
a_stride | Address stride for a.
b | vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] - C[index]

```swift
public func MulConj(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulConj(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

```swift
public func Div(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Div(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
right | right vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

```swift

## Complex Vector Operations

public func Add(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Add(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

```swift
public func Sub(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Sub(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

```swift
public func Mul(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Mul(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

```swift
public func MulAdd(count: Int, _ areal: UnsafePointer<Float>, _ aimag: UnsafePointer<Float>, _ a_stride: Int, _ breal: UnsafePointer<Float>, _ bimag: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulAdd(count: Int, _ areal: UnsafePointer<Double>, _ aimag: UnsafePointer<Double>, _ a_stride: Int, _ breal: UnsafePointer<Double>, _ bimag: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
areal | real part of vector A.
aimag | imag part of vector A.
a_stride | Address stride for a.
breal | real part of vector B.
bimag | imag part of vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] + C[index]

```swift
public func MulSub(count: Int, _ areal: UnsafePointer<Float>, _ aimag: UnsafePointer<Float>, _ a_stride: Int, _ breal: UnsafePointer<Float>, _ bimag: UnsafePointer<Float>, _ b_stride: Int, _ creal: UnsafePointer<Float>, _ cimag: UnsafePointer<Float>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulSub(count: Int, _ areal: UnsafePointer<Double>, _ aimag: UnsafePointer<Double>, _ a_stride: Int, _ breal: UnsafePointer<Double>, _ bimag: UnsafePointer<Double>, _ b_stride: Int, _ creal: UnsafePointer<Double>, _ cimag: UnsafePointer<Double>, _ c_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
areal | real part of vector A.
aimag | imag part of vector A.
a_stride | Address stride for a.
breal | real part of vector B.
bimag | imag part of vector B.
b_stride | Address stride for b.
creal | real part of vector C.
cimag | imag part of vector C.
c_stride | Address stride for c.
output | output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = A[index] * B[index] - C[index]

```swift
public func MulConj(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func MulConj(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

```swift
public func Div(count: Int, _ lreal: UnsafePointer<Float>, _ limag: UnsafePointer<Float>, _ left_stride: Int, _ rreal: UnsafePointer<Float>, _ rimag: UnsafePointer<Float>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Div(count: Int, _ lreal: UnsafePointer<Double>, _ limag: UnsafePointer<Double>, _ left_stride: Int, _ rreal: UnsafePointer<Double>, _ rimag: UnsafePointer<Double>, _ right_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
lreal | real part of left complex vector.
limag | imag part of left complex vector.
left_stride | Address stride for left.
rreal | real part of right complex vector.
rimag | imag part of right complex vector.
right_stride | Address stride for right.
_real | real part of output complex vector.
_imag | imag part of output complex vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

```swift
public func Dot(count: Int, _ left: UnsafePointer<Float>, _ left_stride: Int, _ right: UnsafePointer<Float>, _ right_stride: Int) -> Float
public func Dot(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int) -> Double
```
Parameters | Description
----- | -----
count | The number of elements to process.
left | left complex vector.
left_stride | Address stride for left.
right | right complex vector.
right_stride | Address stride for right.

Return dot product of two vectors.

# Matrix

```swift
public func Transpose<T>(row: Int, _ column: Int, _ input: UnsafePointer<T>, _ in_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Transpose(row: Int, _ column: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Transpose(row: Int, _ column: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```

# Complex Number

```swift
public func ToRect(count: Int, _ rho: UnsafePointer<Float>, _ theta: UnsafePointer<Float>, _ in_stride: Int, _ real: UnsafeMutablePointer<Float>, _ imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func ToPolar(count: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ rho: UnsafeMutablePointer<Float>, _ theta: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func ToRect(count: Int, _ rho: UnsafePointer<Double>, _ theta: UnsafePointer<Double>, _ in_stride: Int, _ real: UnsafeMutablePointer<Double>, _ imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func ToPolar(count: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ rho: UnsafeMutablePointer<Double>, _ theta: UnsafeMutablePointer<Double>, _ out_stride: Int)
```

# Memory

```swift
public func Move<T>(count: Int, _ input: UnsafePointer<T>, _ in_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
public func Move(count: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Move(count: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```

# Conversion

```swift
public func Convert(count: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func Convert(count: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
```

# Fast Fourier Transform

```swift
public func HalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func HalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int)
public func HalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func HalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int)
public func HalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Radix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func InverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func Radix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func InverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchHalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int)
public func DispatchHalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchHalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int)
public func DispatchHalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func ParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int, _ tp_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int, _ tp_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int, _ tp_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int, _ tp_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ in_rows_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ out_rows_stride: Int)
```

# Convolution

```swift
public func DiscreteConvolve(signal_count: Int, _ signal: UnsafePointer<Float>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Float>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DiscreteConvolve(signal_count: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Double>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DiscreteConvolve(signal_count: Int, _ signal: UnsafePointer<Complex>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)

public func Radix2CircularConvolve(level: Int, _ signal: UnsafePointer<Float>, _ signal_stride: Int, _ kernel: UnsafePointer<Float>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func Radix2CircularConvolve(level: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel: UnsafePointer<Double>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func Radix2CircularConvolve(level: Int, _ sreal: UnsafePointer<Float>, _ simag: UnsafePointer<Float>, _ signal_stride: Int, _ kreal: UnsafePointer<Float>, _ kimag: UnsafePointer<Float>, _ kernel_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func Radix2CircularConvolve(level: Int, _ sreal: UnsafePointer<Double>, _ simag: UnsafePointer<Double>, _ signal_stride: Int, _ kreal: UnsafePointer<Double>, _ kimag: UnsafePointer<Double>, _ kernel_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve(level: Int, _ signal: UnsafePointer<Float>, _ signal_stride: Int, _ kernel: UnsafePointer<Float>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve(level: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel: UnsafePointer<Double>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve(level: Int, _ sreal: UnsafePointer<Float>, _ simag: UnsafePointer<Float>, _ signal_stride: Int, _ kreal: UnsafePointer<Float>, _ kimag: UnsafePointer<Float>, _ kernel_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve(level: Int, _ sreal: UnsafePointer<Double>, _ simag: UnsafePointer<Double>, _ signal_stride: Int, _ kreal: UnsafePointer<Double>, _ kimag: UnsafePointer<Double>, _ kernel_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func Radix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ n: Float, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func Radix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ n: Double, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func Radix2PowerCircularConvolve(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ n: Float, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func Radix2PowerCircularConvolve(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ n: Double, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func DispatchRadix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ n: Float, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func DispatchRadix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ n: Double, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func DispatchRadix2PowerCircularConvolve(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ n: Float, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride: Int)
public func DispatchRadix2PowerCircularConvolve(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ n: Double, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride: Int)
```

# Number Theoretic Transform

```swift
public func NumberTheoreticTransform_2(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func NumberTheoreticTransform_4(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func NumberTheoreticTransform_8(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func NumberTheoreticTransform_16(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func NumberTheoreticTransform_32(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchNumberTheoreticTransform_8(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchNumberTheoreticTransform_16(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchNumberTheoreticTransform_32(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_2(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_4(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_8(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_16(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_32(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchInverseNumberTheoreticTransform_8(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchInverseNumberTheoreticTransform_16(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func DispatchInverseNumberTheoreticTransform_32(input: UnsafePointer<UInt32>, _ in_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int)
public func Radix2CircularConvolve_2(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func Radix2CircularConvolve_4(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func Radix2CircularConvolve_8(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func Radix2CircularConvolve_16(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func Radix2CircularConvolve_32(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve_8(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve_16(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve_32(signal: UnsafePointer<UInt32>, _ signal_stride: Int, _ kernel: UnsafePointer<UInt32>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<UInt32>, _ out_stride: Int, _ temp: UnsafeMutablePointer<UInt32>, _ temp_stride: Int)
public func NumberTheoreticTransform_2<U : UnsignedIntegerType>(input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func NumberTheoreticTransform<U : UnsignedIntegerType>(level: Int, _ input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func DispatchNumberTheoreticTransform<U : UnsignedIntegerType>(level: Int, _ input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func InverseNumberTheoreticTransform_2<U : UnsignedIntegerType>(input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func InverseNumberTheoreticTransform<U : UnsignedIntegerType>(level: Int, _ input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func DispatchInverseNumberTheoreticTransform<U : UnsignedIntegerType>(level: Int, _ input: UnsafePointer<U>, _ in_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int)
public func Radix2CircularConvolve<U : UnsignedIntegerType>(level: Int, _ signal: UnsafePointer<U>, _ signal_stride: Int, _ kernel: UnsafePointer<U>, _ kernel_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int, _ temp: UnsafeMutablePointer<U>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve<U : UnsignedIntegerType>(level: Int, _ signal: UnsafePointer<U>, _ signal_stride: Int, _ kernel: UnsafePointer<U>, _ kernel_stride: Int, _ alpha: U, _ mod: U, _ output: UnsafeMutablePointer<U>, _ out_stride: Int, _ temp: UnsafeMutablePointer<U>, _ temp_stride: Int)
```

# Digital Signal Processing

```swift
public func Radix2FiniteImpulseFilter(level: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func Radix2FiniteImpulseFilter(level: Int, _ signal: UnsafePointer<Complex>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
public func DispatchRadix2FiniteImpulseFilter(level: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Double>, _ temp_stride: Int)
public func DispatchRadix2FiniteImpulseFilter(level: Int, _ signal: UnsafePointer<Complex>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
```

# Others

```swift
public func Deconvolve(signal_count: Int, _ signal: UnsafePointer<Float>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Float>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Deconvolve(signal_count: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Double>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func Deconvolve(signal_count: Int, _ signal: UnsafePointer<Float>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Float>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ residue: UnsafeMutablePointer<Float>, _ residue_stride: Int)
public func Deconvolve(signal_count: Int, _ signal: UnsafePointer<Double>, _ signal_stride: Int, _ kernel_count: Int, _ kernel: UnsafePointer<Double>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ residue: UnsafeMutablePointer<Double>, _ residue_stride: Int)
```

# Safety Function

```swift
public func add<T : IntegerType>(lhs: [T], _ rhs: [T]) -> [T]
public func sub<T : IntegerType>(lhs: [T], _ rhs: [T]) -> [T]
public func mul<T : IntegerType>(lhs: [T], _ rhs: [T]) -> [T]
public func div<T : IntegerType>(lhs: [T], _ rhs: [T]) -> [T]
public func mod<T : IntegerType>(lhs: [T], _ rhs: [T]) -> [T]
public func add(lhs: [Float], _ rhs: [Float]) -> [Float]
public func sub(lhs: [Float], _ rhs: [Float]) -> [Float]
public func mul(lhs: [Float], _ rhs: [Float]) -> [Float]
public func div(lhs: [Float], _ rhs: [Float]) -> [Float]
public func mod(lhs: [Float], _ rhs: [Float]) -> [Float]
public func mulAdd(a: [Float], _ b: [Float], _ c: [Float]) -> [Float]
public func mulSub(a: [Float], _ b: [Float], _ c: [Float]) -> [Float]
public func add(lhs: [Double], _ rhs: [Double]) -> [Double]
public func sub(lhs: [Double], _ rhs: [Double]) -> [Double]
public func mul(lhs: [Double], _ rhs: [Double]) -> [Double]
public func div(lhs: [Double], _ rhs: [Double]) -> [Double]
public func mod(lhs: [Double], _ rhs: [Double]) -> [Double]
public func mulAdd(a: [Double], _ b: [Double], _ c: [Double]) -> [Double]
public func mulSub(a: [Double], _ b: [Double], _ c: [Double]) -> [Double]
public func dot(a: [Float], _ b: [Float]) -> Float
public func dot(a: [Double], _ b: [Double]) -> Double
public func add(lhs: [Complex], _ rhs: [Complex]) -> <<error type>>
public func sub(lhs: [Complex], _ rhs: [Complex]) -> <<error type>>
public func mul(lhs: [Complex], _ rhs: [Complex]) -> <<error type>>
public func mulAdd(a: [Complex], _ b: [Complex], _ c: [Complex]) -> <<error type>>
public func mulSub(a: [Complex], _ b: [Complex], _ c: [Complex]) -> <<error type>>
public func mulConj(lhs: [Complex], _ rhs: [Complex]) -> <<error type>>
public func div(lhs: [Complex], _ rhs: [Complex]) -> <<error type>>
public func transpose<T>(row: Int, _ column: Int, _ data: [T]) -> [T]
public func Radix2CooleyTukey(buffer: [Complex]) -> <<error type>>
public func InverseRadix2CooleyTukey(buffer: [Complex]) -> <<error type>>
public func Radix2FiniteImpulseFilter(signal: [Complex], _ kernel: [Complex]) -> <<error type>>
public func Radix2CircularConvolve(signal: [Double], _ kernel: [Double]) -> [Double]
public func Radix2CircularConvolve(signal: [Complex], _ kernel: [Complex]) -> <<error type>>
public func Radix2PowerCircularConvolve(signal: [Double], _ n: Double) -> [Double]
public func Radix2PowerCircularConvolve(signal: [Complex], _ n: Double) -> <<error type>>
public func NumberTheoreticTransform(buffer: [UInt32]) -> [UInt32]
public func InverseNumberTheoreticTransform(buffer: [UInt32]) -> [UInt32]
public func Radix2CircularConvolve(signal: [UInt32], _ kernel: [UInt32]) -> [UInt32]
```

# Benchmark

Real to complex Radix 2 Cooley-Tukey (time in second):

Log(n) | vDSP - vDSP_fft_zropD(Half length) | Doggie - HalfRadix2CooleyTukey(Half length) | Doggie - Radix2CooleyTukey(Full length)
----- | ----- | ----- | -----
2 | 8e-07 | 5e-07 | 5e-07
3 | 9e-07 | 9e-07 | 5e-07
4 | 9e-07 | 5e-07 | 7e-07
5 | 7e-07 | 9e-07 | 1.2e-06
6 | 9e-07 | 1.3e-06 | 1.8e-06
7 | 1e-06 | 2.2e-06 | 2.2e-06
8 | 1.5e-06 | 4.3e-06 | 4.7e-06
9 | 2.6e-06 | 8.9e-06 | 8.8e-06
10 | 4.7e-06 | 1.84e-05 | 1.86e-05
11 | 1.13e-05 | 3.89e-05 | 4.18e-05
12 | 2.3e-05 | 8.41e-05 | 8.54e-05
13 | 5.63e-05 | 0.000179 | 0.0001802
14 | 0.000121 | 0.0003829 | 0.0003825
15 | 0.0002964 | 0.0008038 | 0.0007956
16 | 0.0007503 | 0.0018305 | 0.0016818
17 | 0.0013825 | 0.0037203 | 0.0041209
18 | 0.0049216 | 0.0101282 | 0.0110208
19 | 0.0222736 | 0.0260269 | 0.0278754
20 | 0.0542149 | 0.0558044 | 0.0596883

Complex to complex Radix 2 Cooley-Tukey (time in second):

Log(n) | vDSP - vDSP_fft_zopD | Doggie - Radix2CooleyTukey
----- | ----- | -----
2 | 1e-06 | 4e-07
3 | 1.4e-06 | 7e-07
4 | 7e-07 | 9e-07
5 | 7e-07 | 1.3e-06
6 | 8e-07 | 2.3e-06
7 | 1.2e-06 | 4e-06
8 | 2.6e-06 | 9.2e-06
9 | 5.2e-06 | 1.73e-05
10 | 1e-05 | 3.41e-05
11 | 2.01e-05 | 7.48e-05
12 | 4.92e-05 | 0.0001649
13 | 9.97e-05 | 0.0003494
14 | 0.0002454 | 0.000749
15 | 0.0005086 | 0.0017483
16 | 0.0012301 | 0.0032617
17 | 0.003645 | 0.0094316
18 | 0.020886 | 0.0267119
19 | 0.0501573 | 0.0610655
20 | 0.1102911 | 0.1287243