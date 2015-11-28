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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

## Scalar-Complex Vector Operations

```swift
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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

Remark: method can compute in-place with input and output buffers.

```swift
public func Add(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Sub(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Mul(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulAdd(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Complex>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulSub(count: Int, _ a: UnsafePointer<Double>, _ a_stride: Int, _ b: UnsafePointer<Complex>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Div(count: Int, _ left: UnsafePointer<Double>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

## Complex-Scalar Vector Operations

```swift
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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

Remark: method can compute in-place with input and output buffers.

```swift
public func Add(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Sub(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Mul(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulAdd(count: Int, _ a: UnsafePointer<Complex>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulSub(count: Int, _ a: UnsafePointer<Complex>, _ a_stride: Int, _ b: UnsafePointer<Double>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulConj(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

Remark: method can compute in-place with input and output buffers.

```swift
public func Div(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Double>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.


## Complex Vector Operations

```swift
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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] + Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] - Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] * Right[index]

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

Remark: method can compute in-place with input and output buffers.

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
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This performs the following operation: Out[index] = Left[index] / Right[index]

Remark: method can compute in-place with input and output buffers.

```swift
public func Add(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Sub(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func Mul(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulAdd(count: Int, _ a: UnsafePointer<Complex>, _ a_stride: Int, _ b: UnsafePointer<Complex>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulSub(count: Int, _ a: UnsafePointer<Complex>, _ a_stride: Int, _ b: UnsafePointer<Complex>, _ b_stride: Int, _ c: UnsafePointer<Complex>, _ c_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.

```swift
public func MulConj(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

This performs the following operation: Out[index] = Conj(Left[index]) * Right[index]

Remark: method can compute in-place with input and output buffers.

```swift
public func Div(count: Int, _ left: UnsafePointer<Complex>, _ left_stride: Int, _ right: UnsafePointer<Complex>, _ right_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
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

Remark: method can compute in-place with input and output buffers.


# Matrix

```swift
public func Transpose<T>(row: Int, _ column: Int, _ input: UnsafePointer<T>, _ in_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
```
Parameters | Description
----- | -----
row | The number of elements in a row.
column | The number of elements in a column.
input | left vector.
in_stride | Address stride for input.
output | output vector.
out_stride | Address stride for output.

This method transpose the matrix.

```swift
public func Transpose(row: Int, _ column: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Transpose(row: Int, _ column: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
row | The number of elements in a row.
column | The number of elements in a column.
real | real part of complex input vector.
imag | imag part of complex input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This method transpose the matrix.


# Complex Number

```swift
public func ToRect(count: Int, _ rho: UnsafePointer<Float>, _ theta: UnsafePointer<Float>, _ in_stride: Int, _ real: UnsafeMutablePointer<Float>, _ imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func ToPolar(count: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ rho: UnsafeMutablePointer<Float>, _ theta: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func ToRect(count: Int, _ rho: UnsafePointer<Double>, _ theta: UnsafePointer<Double>, _ in_stride: Int, _ real: UnsafeMutablePointer<Double>, _ imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func ToPolar(count: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ rho: UnsafeMutablePointer<Double>, _ theta: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func ToRect(count: Int, _ rho: UnsafePointer<Double>, _ theta: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func ToPolar(count: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, rho: UnsafeMutablePointer<Double>, theta: UnsafeMutablePointer<Double>, _ out_stride: Int)
```

# Memory

```swift
public func Move<T>(count: Int, _ input: UnsafePointer<T>, _ in_stride: Int, _ output: UnsafeMutablePointer<T>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
input | left vector.
in_stride | Address stride for input.
output | output vector.
out_stride | Address stride for output.

This method copy the input elements to output buffer.

```swift
public func Move(count: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Move(count: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
real | real part of complex input vector.
imag | imag part of complex input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

This method copy the input elements to output buffer.


# Conversion

```swift
public func Convert(count: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
input | left vector.
in_stride | Address stride for input.
output | output vector.
out_stride | Address stride for output.

Convert Float to Double.

```swift
public func Convert(count: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int)
```
Parameters | Description
----- | -----
count | The number of elements to process.
input | left vector.
in_stride | Address stride for input.
output | output vector.
out_stride | Address stride for output.

Convert Double to Float.


# Fast Fourier Transform

## 1-D Radix 2 Cooley-Tukey algorithm

```swift
public func HalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchHalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func HalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchHalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

Perform half length of Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func HalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int)
public func DispatchHalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ tp_stride: Int)
public func HalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int)
public func DispatchHalfInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ tp_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
real | real part of complex input vector.
imag | imag part of complex input vector.
in_stride | Address stride for input.
output | real output vector.
out_stride | Address stride for output.
treal | real part of complex temp vector.
timag | imag part of complex temp vector.
tp_stride | Address stride for temp.

Perform half length of inverse Radix 2 Cooley-Tukey algorithm. (Complex to Real)

Remark: method can compute in-place with input and temp buffers.

```swift
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

Perform full length of Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func Radix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func Radix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
real | real part of complex input vector.
imag | imag part of complex input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

Perform Radix 2 Cooley-Tukey algorithm.

```swift
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

Perform full length of inverse Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func InverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride: Int)
public func InverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
real | real part of complex input vector.
imag | imag part of complex input vector.
in_stride | Address stride for input.
_real | real part of complex output vector.
_imag | imag part of complex output vector.
out_stride | Address stride for output.

Perform inverse Radix 2 Cooley-Tukey algorithm.

```swift
public func HalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func DispatchHalfRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
output | complex output vector.
out_stride | Address stride for output.

Perform half length of Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func HalfInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, temp: UnsafePointer<Complex>, tp_stride: Int)
public func DispatchHalfInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, temp: UnsafePointer<Complex>, tp_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | complex input vector.
in_stride | Address stride for input.
output | real output vector.
out_stride | Address stride for output.
temp | complex temp vector.
tp_stride | Address stride for temp.

Perform half length of inverse Radix 2 Cooley-Tukey algorithm. (Complex to Real)

Remark: method can compute in-place with input and temp buffers.

```swift
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
output | complex output vector.
out_stride | Address stride for output.

Perform full length of Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func Radix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func DispatchRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | complex input vector.
in_stride | Address stride for input.
output | complex output vector.
out_stride | Address stride for output.

Perform Radix 2 Cooley-Tukey algorithm.

```swift
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | real input vector.
in_stride | Address stride for input.
output | complex output vector.
out_stride | Address stride for output.

Perform full length of inverse Radix 2 Cooley-Tukey algorithm. (Real to Complex)

```swift
public func InverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
public func DispatchInverseRadix2CooleyTukey(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int)
```
Parameters | Description
----- | -----
level | Log2(length of input).
input | complex input vector.
in_stride | Address stride for input.
output | complex output vector.
out_stride | Address stride for output.

Perform inverse Radix 2 Cooley-Tukey algorithm.

## 2-D Radix 2 Cooley-Tukey algorithm

```swift
public func HalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

```swift
public func HalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

```swift
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

```swift
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

```swift
public func InverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Float>, _ imag: UnsafePointer<Float>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Float>, _ _imag: UnsafeMutablePointer<Float>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Float>, _ timag: UnsafeMutablePointer<Float>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func InverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ real: UnsafePointer<Double>, _ imag: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ _real: UnsafeMutablePointer<Double>, _ _imag: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ treal: UnsafeMutablePointer<Double>, _ timag: UnsafeMutablePointer<Double>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

```swift
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func InverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func HalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchHalfInverseRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Complex>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func Radix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
public func DispatchRadix2CooleyTukey(levelRow: Int, _ levelCol: Int, _ input: UnsafePointer<Double>, _ in_stride_row: Int, _ in_stride_col: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride_row: Int, _ out_stride_col: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride_row: Int, _ temp_stride_col: Int)
```

## Parallel Radix 2 Cooley-Tukey algorithm

```swift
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

public func ParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func ParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, out_rows_stride: Int, temp: UnsafePointer<Complex>, tp_stride: Int, tp_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func ParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func ParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func DispatchParallelHalfRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func DispatchParallelHalfInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Double>, _ out_stride: Int, out_rows_stride: Int, temp: UnsafePointer<Complex>, tp_stride: Int, tp_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func DispatchParallelRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Double>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
public func DispatchParallelInverseRadix2CooleyTukey(rows: Int, _ level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, in_rows_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, out_rows_stride: Int)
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
public func Radix2CircularConvolve(level: Int, _ signal: UnsafePointer<Complex>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
public func DispatchRadix2CircularConvolve(level: Int, _ signal: UnsafePointer<Complex>, _ signal_stride: Int, _ kernel: UnsafePointer<Complex>, _ kernel_stride: Int, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
public func Radix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ n: Double, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
public func DispatchRadix2PowerCircularConvolve(level: Int, _ input: UnsafePointer<Complex>, _ in_stride: Int, _ n: Double, _ output: UnsafeMutablePointer<Complex>, _ out_stride: Int, _ temp: UnsafeMutablePointer<Complex>, _ temp_stride: Int)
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
public func add(lhs: [Complex], _ rhs: [Complex]) -> [Complex]
public func sub(lhs: [Complex], _ rhs: [Complex]) -> [Complex]
public func mul(lhs: [Complex], _ rhs: [Complex]) -> [Complex]
public func mulAdd(a: [Complex], _ b: [Complex], _ c: [Complex])
public func mulSub(a: [Complex], _ b: [Complex], _ c: [Complex])
public func mulConj(lhs: [Complex], _ rhs: [Complex]) -> [Complex]
public func div(lhs: [Complex], _ rhs: [Complex]) -> [Complex]
public func transpose<T>(row: Int, _ column: Int, _ data: [T]) -> [T]
public func Radix2CooleyTukey(buffer: [Complex]) -> [Complex]
public func InverseRadix2CooleyTukey(buffer: [Complex]) -> [Complex]
public func Radix2FiniteImpulseFilter(signal: [Complex], _ kernel: [Complex]) -> [Complex]
public func Radix2CircularConvolve(signal: [Double], _ kernel: [Double]) -> [Double]
public func Radix2CircularConvolve(signal: [Complex], _ kernel: [Complex]) -> [Complex]
public func Radix2PowerCircularConvolve(signal: [Double], _ n: Double) -> [Double]
public func Radix2PowerCircularConvolve(signal: [Complex], _ n: Double) -> [Complex]
public func NumberTheoreticTransform(buffer: [UInt32]) -> [UInt32]
public func InverseNumberTheoreticTransform(buffer: [UInt32]) -> [UInt32]
public func Radix2CircularConvolve(signal: [UInt32], _ kernel: [UInt32]) -> [UInt32]
```
