# Method Overloading

## Definition

Method overloading means using the same function name with different parameters.

---

## Why It Matters

It improves readability and flexibility.

---

## Code Example

```cpp
class Math {
public:
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};
```

---

## Common Mistakes

- Using identical parameter lists
- Confusing overloading with overriding

---

## Related Concepts

- [Polymorphism](Polymorphism)