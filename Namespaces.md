You can use namespaces to further organize code. If you know C++ this should look pretty familiar:
```swift
namespace math {
    func sub(a: Int, b: Int) -> Int {
        return a - b
    }
}

func main() {
    std::print_int(math::sub(10, 3))
}
```