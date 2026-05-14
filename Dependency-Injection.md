# Dependency Injection

## Definition

Dependency injection provides objects from outside a class.

---

## Why It Matters

It improves flexibility and testing.

---

## Code Example

```cpp
class Engine {
};

class Car {
private:
    Engine* e;

public:
    Car(Engine* eng) {
        e = eng;
    }
};
```