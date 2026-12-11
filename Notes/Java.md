- If both operands are integers, Java performs integer division. Cast at least one operand to double before division when you need a fractional result.
- An integer division by zero gives rise to an exception which, if not caught, will terminate your program.
- A floating-point division by zero yields an infinite value or NaN, without causing an exception.
- If the first condition is false, the second condition is not evaluated. This “short circuit” evaluation is useful when the second condition could cause an error. Short circuit evaluation is also used for “or” operations, but then the evaluation stops as soon as an operand is true.

## `var` — Local Variable Type Inference (Java 10)

### Why was `var` introduced?
To reduce redundant type declarations and improve readability when the variable's type is obvious from its initializer.

### Syntax
```java
var generator = new Random();
```

The compiler infers the type from the initialization expression. This is equivalent to:

```java
Random generator = new Random();
```

### Key Points
- Introduced in **Java 10**.
- `var` is **type inference**, not dynamic typing.
- Java remains statically typed.
- Once inferred, the variable's type cannot change.
- Can be used only for local variables with an initializer.
- Cannot be used for instance variables, method parameters, return types, or uninitialized variables.

### Examples
```java
var age = 25;                            // int
var name = "Shreya";                     // String
var employees = new ArrayList<Employee>(); // ArrayList<Employee>
var numbers = List.of(1, 2, 3);          // List<Integer>
```

### Invalid Usage
```java
var age;                  // Compilation error: no initializer
var name = null;          // Compilation error: type cannot be inferred
```

### Best Practice
Use `var` when the type is obvious and improves readability. Avoid it when the inferred type makes the code difficult to understand.

**Remember:** `var` reduces repetition; it does not make Java dynamically typed.


# UNDERSTAND LATER
- Consider this problem. You compute the position of the hour hand of a clock. An adjustment is applied, and you want to normalize to a number between 0 and 11. That is easy: (position + adjustment) % 12. But what if adjustment makes the position negative? Then you might get a negative number. So you have to introduce a branch, or use ((position + adjustment) % 12 + 12) % 12. Either way, it is a hassle.

In this case, it is easier to use the Math.floorMod method: Math.floorMod(position + adjustment, 12) always yields a value between 0 and 11.

Sadly, floorMod gives negative results for negative divisors, but that situation doesn’t often occur in practice.

- 
