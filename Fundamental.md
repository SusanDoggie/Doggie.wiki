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
let concated = array.concat([5, 6, 7, 8])  // [1, 2, 3, 4, 5, 6, 7, 8]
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

# Data Structure

## Directed Graph

```swift
public struct Graph<Node : Hashable, Link> : CollectionType {

    /// Create an empty graph.
    public init()

    /// The number of links in the graph.
    ///
    /// - Complexity: O(`count of from nodes`).
    public var count: Int { get }

    /// - Complexity: O(1).
    public func generate() -> GraphGenerator<Node, Link>

    /// The position of the first element in a non-empty dictionary.
    ///
    /// Identical to `endIndex` in an empty dictionary.
    ///
    /// - Complexity: Amortized O(1).
    public var startIndex: GraphIndex<Node, Link> { get }

    /// The collection's "past the end" position.
    ///
    /// `endIndex` is not a valid argument to `subscript`, and is always
    /// reachable from `startIndex` by zero or more applications of
    /// `successor()`.
    ///
    /// - Complexity: Amortized O(1).
    public var endIndex: GraphIndex<Node, Link> { get }

    /// - Complexity: Amortized O(1).
    public subscript (idx: GraphIndex<Node, Link>) -> (from: Node, to: Node, Link) { get }

    /// - Complexity: Amortized O(1).
    public subscript (from fromNode: Node, to toNode: Node) -> Link? { get set }

    /// Return `true` iff it has link from `fromNode` to `toNode`.
    ///
    /// - Complexity: Amortized O(1).
    @warn_unused_result
    public func isLinked(from fromNode: Node, to toNode: Node) -> Bool

    /// - Complexity: Amortized O(1).
    @warn_unused_result
    public func linkValue(from fromNode: Node, to toNode: Node) -> Link?

    /// - Complexity: Amortized O(1).
    public mutating func updateLink(from fromNode: Node, to toNode: Node, with link: Link) -> Link?

    /// - Complexity: Amortized O(1).
    public mutating func removeLink(from fromNode: Node, to toNode: Node) -> Link?

    /// `true` iff `self` contains `node`.
    ///
    /// - Complexity: O(`count of nodes`).
    @warn_unused_result
    public func contains(node: Node) -> Bool

    /// `true` iff `count == 0`.
    public var isEmpty: Bool { get }

    /// Remove a node with all connections with it.
    ///
    /// - Complexity: O(`count of nodes`).
    public mutating func removeNode(node: Node)

    /// Remove all elements.
    ///
    /// - parameter keepCapacity: If `true`, the operation preserves the
    ///   storage capacity that the collection has, otherwise the underlying
    ///   storage is released.  The default is `false`.
    ///
    /// - Complexity: O(`count of nodes`).
    public mutating func removeAll(keepCapacity: Bool = default)

    /// A collection containing just the links of `self`.
    public var links: LazyMapCollection<Graph<Node, Link>, Link> { get }

    /// A set containing just the nodes of `self`.
    ///
    /// - Complexity: O(`count of nodes`).
    public var nodes: Set<Node> { get }

    /// A set of nodes which has connection with `nearNode`.
    @warn_unused_result
    public func nodes(near nearNode: Node) -> Set<Node>

    /// A collection of nodes which connected from `fromNode`.
    @warn_unused_result
    public func nodes(from fromNode: Node) -> AnyForwardCollection<(Node, Link)>

    /// A collection of nodes which connected to `toNode`.
    @warn_unused_result
    public func nodes(to toNode: Node) -> AnyForwardCollection<(Node, Link)>
}
```

## Undirected Graph

```swift
public struct UndirectedGraph<Node : Hashable, Link> : CollectionType {

    /// Create an empty graph.
    public init()

    /// The number of links in the graph.
    ///
    /// - Complexity: O(`count of from nodes`).
    public var count: Int { get }

    /// - Complexity: O(1).
    public func generate() -> UndirectedGraphGenerator<Node, Link>

    /// The position of the first element in a non-empty dictionary.
    ///
    /// Identical to `endIndex` in an empty dictionary.
    ///
    /// - Complexity: Amortized O(1).
    public var startIndex: UndirectedGraphIndex<Node, Link> { get }

    /// The collection's "past the end" position.
    ///
    /// `endIndex` is not a valid argument to `subscript`, and is always
    /// reachable from `startIndex` by zero or more applications of
    /// `successor()`.
    ///
    /// - Complexity: Amortized O(1).
    public var endIndex: UndirectedGraphIndex<Node, Link> { get }

    /// - Complexity: Amortized O(1).
    public subscript (idx: UndirectedGraphIndex<Node, Link>) -> (Node, Node, Link) { get }

    /// - Complexity: Amortized O(1).
    public subscript (fromNode: Node, toNode: Node) -> Link? { get set }

    /// Return `true` iff it has link with `fromNode` and `toNode`.
    ///
    /// - Complexity: Amortized O(1).
    @warn_unused_result
    public func isLinked(fromNode: Node, _ toNode: Node) -> Bool

    /// - Complexity: Amortized O(1).
    @warn_unused_result
    public func linkValue(fromNode: Node, _ toNode: Node) -> Link?

    /// - Complexity: Amortized O(1).
    public mutating func updateLink(fromNode: Node, _ toNode: Node, with link: Link) -> Link?

    /// - Complexity: Amortized O(1).
    public mutating func removeLink(fromNode: Node, _ toNode: Node) -> Link?

    /// `true` iff `self` contains `node`.
    ///
    /// - Complexity: O(`count of nodes`).
    @warn_unused_result
    public func contains(node: Node) -> Bool

    /// `true` iff `count == 0`.
    public var isEmpty: Bool { get }

    /// Remove a node with all connections with it.
    ///
    /// - Complexity: O(`count of nodes`).
    public mutating func removeNode(node: Node)

    /// Remove all elements.
    ///
    /// - parameter keepCapacity: If `true`, the operation preserves the
    ///   storage capacity that the collection has, otherwise the underlying
    ///   storage is released.  The default is `false`.
    ///
    /// - Complexity: O(`count of nodes`).
    public mutating func removeAll(keepCapacity: Bool = default)

    /// A collection containing just the links of `self`.
    public var links: LazyMapCollection<UndirectedGraph<Node, Link>, Link> { get }

    /// A set containing just the nodes of `self`.
    ///
    /// - Complexity: O(`count of nodes`).
    public var nodes: Set<Node> { get }

    /// A collection of nodes which has connection with `nearNode`.
    @warn_unused_result
    public func nodes(near nearNode: Node) -> ConcatCollection<AnyForwardCollection<(Node, Link)>, AnyForwardCollection<(Node, Link)>>
}
```