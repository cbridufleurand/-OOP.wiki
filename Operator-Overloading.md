# Operator Overloading

## Definition

Operator overloading allows operators to work with objects.

---

## Why It Matters

It makes custom classes easier to use.

---

## Code Example

```cpp
class Point {
public:
    int x, y;

    Point operator+(Point p) {
        Point temp;
        temp.x = x + p.x;
        temp.y = y + p.y;
        return temp;
    }
};
```

---

## Common Mistakes

- Returning wrong object types
- Overcomplicating operators

---

## Related Concepts

- [Method Overloading](Method-Overloading)