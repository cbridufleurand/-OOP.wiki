# Virtual Functions

## Definition

Virtual functions allow derived classes to override methods.

---

## Why It Matters

They enable runtime polymorphism.

---

## Code Example

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
};
```

---

## Common Mistakes

- Forgetting virtual
- Not using override

---

## Related Concepts

- [Polymorphism](Polymorphism)