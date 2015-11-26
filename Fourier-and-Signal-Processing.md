# Introduction

Doggie provides fast, easy to use and type safe fourier transform and signal processing library. It's no need to worry about pointers and direct use (no fft-setup).

# Syntax

## Fourier Transform
Perform fourier transform directly:
```swift
let fourier = Fourier([1, 2, 3, 4, 5])  // [6.71+0.00𝒊, -1.12+1.54𝒊, -1.12+0.36𝒊, -1.12-0.36𝒊, -1.12-1.54𝒊]
```
Perform inverse fourier transform:
```swift
let result = InverseFourier(fourier)  // [1.00-0.00𝒊, 2.00+0.00𝒊, 3.00+0.00𝒊, 4.00+0.00𝒊, 5.00-0.00𝒊]
```

## Convolution

Doggie defines plentiful methods for convolution or correlation calculation. And it's easy to use.

```swift
let result = Convolve([1, 2, 3, 4], [5, 6, 7])  // [5.0, 16.0, 34.0, 52.0, 45.0, 28.0]
```

```swift
let result = CircularConvolve([1, 2, 3, 4], [5, 6, 7])  // [50.0, 44.0, 34.0, 52.0]
```

```swift
let result = NegacyclicConvolve([1, 2, 3, 4], [5, 6, 7])  // [-40.0, -12.0, 34.0, 52.0]
```

## Discrete Sine/Cosine Transform

```swift
let result = DCTII([1, 2, 3, 4, 5])  // [6.70820393249937, -3.14949988895055, -1.40566380129752e-15, -0.283990227825648, -2.35127878624043e-15]
```

```swift
let result = DCTIII([1, 2, 3, 4, 5])  // [5.64940700208514, -4.35994904637289, 1.71212465956731, -1.03493354415326, 0.26941890637348]
```

```swift
let result = DCTIV([1, 2, 3, 4, 5])  // [4.73655817831764, -4.51456293056127, 2.23606797749979, -2.04242697556169, 1.73557777668194]
```

```swift
let result = DSTII([1, 2, 3, 4, 5])  // [6.14000728322031, -2.68999404785583, 2.34527409101826, -1.66250775110982, 1.34164078649987]
```

```swift
let result = DSTIII([1, 2, 3, 4, 5])  // [7.11600919484028, -1.42207240896918, 0.971156913432437, -0.854091953317889, 0.817009416939172]
```

```swift
let result = DSTIV([1, 2, 3, 4, 5])  // [7.39226903129422, -0.335253898346848, 0.447213595499956, 0.0870373376534884, 0.185439732705441]
```
