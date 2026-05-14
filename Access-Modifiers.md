# Access Modifiers

## Definition

Access modifiers control access to class members.

---

## Types

- public
- private
- protected

---

## Code Example

```cpp
class Student {
private:
    int grade;

public:
    void setGrade(int g) {
        grade = g;
    }
};
```

---

## Common Mistakes

- Making everything public
- Forgetting encapsulation

---

## Related Concepts

- [Encapsulation](Encapsulation)