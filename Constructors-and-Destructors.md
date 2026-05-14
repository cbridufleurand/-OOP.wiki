# Constructors and Destructors

## Definition

A constructor runs automatically when an object is created.

A destructor runs automatically when an object is destroyed.

---

## Why It Matters

Constructors initialize objects.

Destructors clean up memory/resources.

---

## Code Example

```cpp
class Dog {
public:
    Dog() {
        cout << "Dog created" << endl;
    }

    ~Dog() {
        cout << "Dog destroyed" << endl;
    }
};
```

---

## Common Mistakes

- Forgetting destructors
- Confusing constructors with regular methods

---

## Related Concepts

- [Classes and Objects](Classes-and-Objects)