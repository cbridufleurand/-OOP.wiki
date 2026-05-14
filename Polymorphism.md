# Polymorphism

## Definition

Polymorphism allows objects to behave differently using the same function name.

---

## Why It Matters

It makes programs flexible and reusable.

---

## Code Example

```cpp
class Animal {
public:
    virtual void sound() {
        cout << "Animal sound" << endl;
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Woof!" << endl;
    }
};
```

---

## Common Mistakes

- Forgetting virtual
- Forgetting override

---

## Related Concepts

- [Inheritance](Inheritance)
- [Virtual Functions](Virtual-Functions)