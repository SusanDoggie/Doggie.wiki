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

# Sequences and Collections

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

Inner join method (lazy version is provided):
```swift
enum Sex {
    
    case Boy
    case Girl
}

struct Master {
    
    var name: String
    var pet: String
    var sex: Sex
}

struct Pet {
    
    var name: String
    var sex: Sex
}

let masters = [
    Master(name: "Marilyn", pet: "Max", sex: .Girl),
    Master(name: "Angela", pet: "Lucy", sex: .Girl),
    Master(name: "Julia", pet: "Jake", sex: .Girl),
    Master(name: "Grace", pet: "Maggie", sex: .Girl),
    Master(name: "Marilyn", pet: "Ginger", sex: .Girl)
]

let pets = [
    Pet(name: "Max", sex: .Boy),
    Pet(name: "Lucy", sex: .Girl),
    Pet(name: "Ginger", sex: .Girl),
    Pet(name: "Maggie", sex: .Girl),
    Pet(name: "Jake", sex: .Boy),
]

print(masters.merge(pets) { $0.pet == $1.name })
// [
//     (Master(name: "Marilyn", pet: "Max", sex: Sex.Girl), Pet(name: "Max", sex: Sex.Boy)),
//     (Master(name: "Angela", pet: "Lucy", sex: Sex.Girl), Pet(name: "Lucy", sex: Sex.Girl)),
//     (Master(name: "Julia", pet: "Jake", sex: Sex.Girl), Pet(name: "Jake", sex: Sex.Boy)),
//     (Master(name: "Grace", pet: "Maggie", sex: Sex.Girl), Pet(name: "Maggie", sex: Sex.Girl)),
//     (Master(name: "Marilyn", pet: "Ginger", sex: Sex.Girl), Pet(name: "Ginger", sex: Sex.Girl))
// ]
```

Grouped by method:
```swift
print(masters.group { $0.name })
// [
//     ("Marilyn", [Master(name: "Marilyn", pet: "Max", sex: Sex.Girl), Master(name: "Marilyn", pet: "Ginger", sex: Sex.Girl)]),
//     ("Angela", [Master(name: "Angela", pet: "Lucy", sex: Sex.Girl)]),
//     ("Julia", [Master(name: "Julia", pet: "Jake", sex: Sex.Girl)]),
//     ("Grace", [Master(name: "Grace", pet: "Maggie", sex: Sex.Girl)])
// ]
```

Chunked by method:
```swift
print([1, 1, 1, 2, 3, 4, 4, 1, 1].chunk { $0 })
// [
//     (1, [1, 1, 1]),
//     (2, [2]),
//     (3, [3]),
//     (4, [4, 4]),
//     (1, [1, 1])
// ]
```

Sorted by method:
```swift
print(masters.sort { $0.name })
// [
//     Master(name: "Angela", pet: "Lucy", sex: Sex.Girl),
//     Master(name: "Grace", pet: "Maggie", sex: Sex.Girl),
//     Master(name: "Julia", pet: "Jake", sex: Sex.Girl),
//     Master(name: "Marilyn", pet: "Max", sex: Sex.Girl),
//     Master(name: "Marilyn", pet: "Ginger", sex: Sex.Girl)
// ]
```

Min/Max element by method:
```swift
[3, 7, 5, 2].minElement { $0 % 4 }  // 5
[3, 7, 5, 2].maxElement { $0 % 4 }  // 3
```

Replace all content with other sequence:
```swift
var array2 = [4, 3]
array2.replace(with: array)  // [1, 2, 3, 4]
```