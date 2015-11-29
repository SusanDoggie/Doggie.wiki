# Hacking Way

Example:
```swift
extension NSString {
    
    func myDescription() -> String {
        print("myDescription is called")
        return "myDescription: " + myDescription()
    }
}
```

```swift

NSString.exchangeInstanceMethodImplementations("description", to: "myDescription")

let str: NSString = "Hello, Doggie"

print(str.description)  // "myDescription: Hello, Playground"

```