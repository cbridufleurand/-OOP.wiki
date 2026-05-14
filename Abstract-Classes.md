# Abstract Classes

## Definition

Abstract classes cannot create objects directly.

---

## Why It Matters

They act as blueprints for derived classes.

---

## Code Example

```cpp
class Animal {
public:
    virtual void sound() = 0;
};
```

---

## Common Mistakes

- Trying to instantiate abstract classes

---

## Related Concepts

- [Virtual Functions](Virtual-Functions)