# Inheritance

## Definition

Inheritance allows one class to reuse another class.

---

## Why It Matters

It reduces repeated code.

---

## Code Example

```cpp
class Animal {
public:
    void eat() {
        cout << "Eating" << endl;
    }
};

class Dog : public Animal {
};
```

---

## Common Mistakes

- Using private inheritance accidentally
- Forgetting access specifiers

---

## Related Concepts

- [Polymorphism](Polymorphism)
- [Classes and Objects](Classes-and-Objects)