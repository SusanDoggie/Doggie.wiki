# Introduction

Foundation.swift is a lightweight, noninvasive fundamental swift support library.

# Integers

Reverse bits:
```swift
let a: Int64 = 5
print(a.reverse)  // -6917529027641081856
```

Highest bits:
```swift
print(a.hibit)  // 4
```

Is power of 2:
```swift
print(a.isPower2)  // false
```

# Sequence and Collection

Return True if all of elements satisfies predicate:
```swift
let array = [1, 2, 3, 4]
print(array.all { $0 < 5 })  // true
```

Return first of elements satisfies predicate:
```swift
print(array.firstOf { $0 & 1 == 0 })  // 2
```

Return collection of result of reduce method (lazy version is provided):
```swift
print(array.scan(0, combine: +))  // [0, 1, 3, 6, 10]
```

Concat with other sequence (always perform on lazy):
```swift
let concerted = array.concat([5, 6, 7, 8])  // [1, 2, 3, 4, 5, 6, 7, 8]
```

Pack any `SequenceType` or `GeneratorType` into array:
```swift
let newArray = concerted.array
```

Collect elements with specific index (lazy version is provided):
```swift
let collects = array.collect([1, 3])  // [2, 4]
```