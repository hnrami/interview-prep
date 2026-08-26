# Java 17 — Modern Java Features

## Sealed Classes, Pattern Matching for `instanceof`, and Switch Expressions

> **Purpose:** This document is a revision reference for the three Java features we learned step by step.

---

# 1. Sealed Classes

## 1.1 What problem do Sealed Classes solve?

Before sealed classes, Java inheritance was mostly controlled using:

* `public`
* `protected`
* package-private
* `final`

For example:

```java
public class Payment {
}
```

Any class that has access to `Payment` could potentially extend it:

```java
public class CreditCardPayment extends Payment {
}

public class UpiPayment extends Payment {
}

public class CashPayment extends Payment {
}

public class RandomPayment extends Payment {
}
```

Sometimes the domain should have a **fixed and controlled set of subclasses**.

For example:

```text
Payment
 ├── CreditCardPayment
 ├── UpiPayment
 └── CashPayment
```

We don't want arbitrary classes to extend `Payment`.

Java introduced **sealed classes and interfaces** to solve this problem.

---

# 1.2 Basic Syntax

```java
public sealed class Payment
        permits CreditCardPayment, UpiPayment, CashPayment {
}
```

Now only these classes can directly extend `Payment`:

```java
public final class CreditCardPayment extends Payment {
}

public final class UpiPayment extends Payment {
}

public final class CashPayment extends Payment {
}
```

This is NOT allowed:

```java
public class BitcoinPayment extends Payment {
}
```

Because `BitcoinPayment` is not listed in the `permits` clause.

---

# 1.3 Important Rule for Permitted Subclasses

Every direct subclass of a sealed class must declare one of:

1. `final`
2. `sealed`
3. `non-sealed`

Example:

```java
public sealed class Payment
        permits CreditCardPayment, UpiPayment {
}
```

This is invalid:

```java
public class CreditCardPayment extends Payment {
}
```

It must be:

```java
public final class CreditCardPayment extends Payment {
}
```

or:

```java
public sealed class CreditCardPayment extends Payment
        permits VisaPayment, MastercardPayment {
}
```

or:

```java
public non-sealed class CreditCardPayment extends Payment {
}
```

---

# 1.4 `final`

`final` means:

> Nobody can extend this class.

Example:

```java
public final class CreditCardPayment extends Payment {
}
```

This is not allowed:

```java
public class VisaPayment extends CreditCardPayment {
}
```

However, `final` does NOT prevent object creation.

This is valid:

```java
CreditCardPayment payment = new CreditCardPayment();
```

### Remember

```text
final = stop inheritance
```

NOT:

```text
final = cannot create object
```

---

# 1.5 `sealed`

A permitted subclass can itself be sealed.

Example:

```java
public sealed class Payment
        permits CardPayment, UpiPayment {
}
```

Then:

```java
public sealed class CardPayment extends Payment
        permits CreditCardPayment, DebitCardPayment {
}
```

Hierarchy:

```text
Payment (sealed)
    |
    +--- CardPayment (sealed)
    |       |
    |       +--- CreditCardPayment
    |       +--- DebitCardPayment
    |
    +--- UpiPayment
```

This allows controlled inheritance at multiple levels.

---

# 1.6 `non-sealed`

`non-sealed` opens inheritance again.

Example:

```java
public sealed class Payment
        permits CardPayment {
}
```

Then:

```java
public non-sealed class CardPayment extends Payment {
}
```

Now anybody can extend `CardPayment`:

```java
public class VisaPayment extends CardPayment {
}

public class MastercardPayment extends CardPayment {
}

public class AmexPayment extends CardPayment {
}
```

Hierarchy:

```text
Payment (sealed)
    |
    +--- CardPayment (non-sealed)
            |
            +--- VisaPayment
            +--- MastercardPayment
            +--- AmexPayment
            +--- ...
```

### Remember

```text
sealed     = controlled inheritance
final      = stop inheritance
non-sealed = open inheritance again
```

---

# 1.7 Sealed Interface

Sealed types are not limited to classes.

We can use a sealed interface:

```java
public sealed interface Payment
        permits Upi, Card, Cash {
}
```

Implementations:

```java
public final class Upi implements Payment {
}

public final class Card implements Payment {
}

public final class Cash implements Payment {
}
```

This is very useful for modeling a fixed domain.

Example:

```text
Payment
   |
   +--- Upi
   +--- Card
   +--- Cash
```

---

# 1.8 Real-World Example

Consider a telecom system.

```java
public sealed interface NetworkElement
        permits Router, Switch, Firewall {
}
```

Implementations:

```java
public final class Router implements NetworkElement {
}

public final class Switch implements NetworkElement {
}

public final class Firewall implements NetworkElement {
}
```

Now the domain explicitly says:

> A `NetworkElement` can only be a Router, Switch, or Firewall.

This gives the compiler more knowledge about the domain model.

---

# 1.9 Why Sealed Classes Are Useful

Sealed classes/interfaces provide:

* Controlled inheritance
* Better domain modeling
* Stronger compiler checking
* Better maintainability
* More predictable APIs
* Better support for exhaustive pattern matching

The last point becomes particularly important when combined with `switch`.

---

# 1.10 Interview Questions

### Q1. What is a sealed class?

A sealed class restricts which classes are allowed to directly extend it.

---

### Q2. What can a permitted subclass be?

A direct permitted subclass must be:

```text
final
sealed
non-sealed
```

---

### Q3. Does `final` prevent object creation?

No.

`final` prevents inheritance.

---

### Q4. What does `non-sealed` do?

It removes the inheritance restriction at that point in the hierarchy.

---

# 2. Pattern Matching for `instanceof`

## 2.1 Old Java Problem

Before pattern matching, we commonly wrote:

```java
Object value = "Hello Java";

if (value instanceof String) {
    String text = (String) value;
    System.out.println(text.length());
}
```

There are two operations:

```text
1. Check the type
2. Cast the object
```

Java allows us to combine them.

---

# 2.2 Java Pattern Matching

Modern Java:

```java
Object value = "Hello Java";

if (value instanceof String text) {
    System.out.println(text.length());
}
```

This:

```java
value instanceof String text
```

does two things:

1. Checks whether `value` is a `String`
2. Creates a pattern variable called `text`

If the match succeeds:

```java
text
```

is available as a `String`.

---

# 2.3 Pattern Variable

Example:

```java
Object value = "Hello";

if (value instanceof String text) {
    System.out.println(text.length());
}
```

Here:

```text
String = pattern type
text   = pattern variable
```

The pattern variable is available where Java knows that the pattern matched.

---

# 2.4 Why is it called Pattern Matching?

Because Java checks whether the object matches a particular type pattern:

```java
value instanceof String text
```

Conceptually:

```text
value
  |
  +--- Does it match String?
          |
       YES
          |
          +--- bind it to text
```

---

# 2.5 `&&` with Pattern Matching

This is valid:

```java
Object value = "Hello Java";

if (value instanceof String text && text.length() > 5) {
    System.out.println(text);
}
```

Why?

Because `&&` evaluates the right-hand side only if the left-hand side is true.

Flow:

```text
value instanceof String text
             |
            TRUE
             |
             v
      text definitely exists
             |
             v
      text.length() > 5
```

Therefore:

```java
text.length()
```

is safe.

---

# 2.6 `||` with Pattern Matching

This is NOT valid:

```java
if (value instanceof String text || text.length() > 5) {
}
```

Why?

Because the first condition could be false.

Example:

```java
Object value = 100;
```

Then:

```text
value instanceof String text
             |
           FALSE
             |
             v
Second side of || must be evaluated
             |
             v
text.length()
             |
             v
text does not exist
```

Therefore Java rejects this at compile time.

---

# 2.7 Key Difference Between `&&` and `||`

### `&&`

```java
if (value instanceof String text && text.length() > 5)
```

The second expression is evaluated only when the first expression succeeds.

Therefore `text` is definitely matched.

### `||`

```java
if (value instanceof String text || text.length() > 5)
```

The second expression may execute even when the first pattern fails.

Therefore `text` is not definitely available.

---

# 2.8 Negation and Flow Scoping

Consider:

```java
if (!(value instanceof String text)) {
    return;
}

System.out.println(text.length());
```

This works.

Why?

Assume:

```java
Object value = "Hello Java";
```

Then:

```java
value instanceof String text
```

is:

```text
TRUE
```

Negation:

```java
!(TRUE)
```

becomes:

```text
FALSE
```

Therefore the `return` does not execute.

Execution reaches:

```java
System.out.println(text.length());
```

Java knows that if execution reached this point, the pattern must have matched.

Therefore `text` is definitely a `String`.

This is called **flow scoping**.

---

# 2.9 Pattern Variable Scope

Consider:

```java
Object value = "Hello";

if (value instanceof String text) {
    System.out.println(text.length());
}

System.out.println(text.length());
```

The first usage is valid:

```java
System.out.println(text.length());
```

The second usage is invalid:

```java
System.out.println(text.length());
```

because the pattern variable `text` is not available there.

### Important distinction

```text
value → normal variable scope

text → pattern/flow scope
```

The compiler tracks where `text` is definitely matched.

---

# 2.10 Runtime Value vs Compile-Time Flow Analysis

This is an important interview concept.

Even if we know:

```java
Object value = "Hello";
```

the compiler still applies pattern-flow rules.

Java does not simply say:

> "The current value is a String, so I'll allow `text` everywhere."

Instead, it asks:

> "Is `text` definitely matched on every possible execution path reaching this point?"

That is flow scoping.

---

# 2.11 Old vs New

### Old

```java
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
```

### Modern

```java
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

Advantages:

* Less boilerplate
* Less casting
* Better readability
* Type-safe
* Compiler understands variable flow

---

# 2.12 Interview Questions

### Q1. What is pattern matching for `instanceof`?

It combines type checking and casting into a single expression.

---

### Q2. What is a pattern variable?

In:

```java
obj instanceof String s
```

`String` is the pattern type and `s` is the pattern variable.

---

### Q3. Why does `&&` work but `||` generally not?

Because `&&` guarantees the right side is evaluated only after the pattern succeeds. `||` can evaluate the right side when the pattern failed.

---

### Q4. What is flow scoping?

Flow scoping means a pattern variable is available only where the compiler can prove that the pattern has definitely matched.

---

# 3. Switch Expressions

## 3.1 Traditional Switch

Old Java commonly used:

```java
String result;

switch (type) {
    case "A":
        result = "Apple";
        break;

    case "B":
        result = "Banana";
        break;

    default:
        result = "Unknown";
        break;
}
```

Problems include:

* Boilerplate
* Explicit variable assignment
* `break`
* Fall-through risk

---

# 3.2 Switch Expression

Modern Java allows:

```java
String result = switch (type) {
    case "A" -> "Apple";
    case "B" -> "Banana";
    default -> "Unknown";
};
```

The switch itself produces a value.

Therefore:

```java
String result = switch (...) {
    ...
};
```

is possible.

---

# 3.3 Why No `break`?

With arrow syntax:

```java
case "A" -> "Apple";
```

there is no traditional fall-through.

For example:

```java
int result = switch (type) {
    case "A" -> 10;
    case "B" -> 20;
    default -> 0;
};
```

If:

```java
type = "A";
```

then:

```text
"A"
 |
 v
case "A"
 |
 v
10
 |
 v
result = 10
```

No `break` is required.

---

# 3.4 Traditional Fall-Through

Old switch:

```java
switch (type) {
    case "A":
        System.out.println("A");

    case "B":
        System.out.println("B");
}
```

Without `break`, execution can continue from `"A"` into `"B"`.

This is called **fall-through**.

Modern arrow syntax avoids this behavior.

---

# 3.5 Switch Expression Returns a Value

Example:

```java
int result = switch (type) {
    case "A" -> 10;
    case "B" -> 20;
    default -> 0;
};
```

The cases produce values:

```text
"A" → 10
"B" → 20
other → 0
```

The entire switch expression therefore produces one value.

---

# 3.6 Multiple Statements in a Case

Sometimes we need more than one statement.

Example:

```java
int result = switch (type) {
    case "A" -> {
        System.out.println("Processing A");
        int value = 10;
        yield value;
    }

    case "B" -> 20;

    default -> 0;
};
```

Here:

```java
yield value;
```

provides the value for the switch expression.

---

# 3.7 `yield`

`yield` means:

> Produce a value from this switch case/block.

Example:

```java
case "A" -> {
    System.out.println("A");
    yield 10;
}
```

Execution:

```text
case A
  |
  +--- print "A"
  |
  +--- yield 10
  |
  +--- switch produces 10
```

Then:

```java
result = 10;
```

---

# 3.8 `yield` vs `return`

This distinction is important.

### `return`

Returns from the method:

```java
public int calculate() {
    return 10;
}
```

### `yield`

Produces a value from a switch expression:

```java
int result = switch (type) {
    case "A" -> {
        yield 10;
    }
    default -> 0;
};
```

Remember:

```text
return → method
yield  → switch expression
```

---

# 3.9 Exhaustiveness

A switch **expression must be exhaustive**.

For example:

```java
int result = switch (type) {
    case "A" -> 10;
    case "B" -> 20;
};
```

For a normal `String`, this is not exhaustive.

Why?

Because `type` could be:

```text
"A"
"B"
"C"
"XYZ"
"AnythingElse"
```

Java needs to know what value the expression produces for every possible input.

Therefore we normally use:

```java
int result = switch (type) {
    case "A" -> 10;
    case "B" -> 20;
    default -> 0;
};
```

---

# 3.10 Why Sealed Types Are Important Here

Now connect this to sealed interfaces.

```java
public sealed interface Payment
        permits Upi, Card, Cash {
}
```

Implementations:

```java
public final class Upi implements Payment {
}

public final class Card implements Payment {
}

public final class Cash implements Payment {
}
```

The compiler knows the complete permitted hierarchy:

```text
Payment
 ├── Upi
 ├── Card
 └── Cash
```

Therefore a switch can potentially be exhaustive without `default` when all permitted cases are covered.

Example with pattern matching:

```java
String process(Payment payment) {
    return switch (payment) {
        case Upi u -> "Processing UPI";
        case Card c -> "Processing Card";
        case Cash c -> "Processing Cash";
    };
}
```

The compiler can reason about the sealed hierarchy.

---

# 3.11 Switch Pattern Matching

This connects directly with our `instanceof` pattern matching concept.

Instead of checking:

```java
if (payment instanceof Upi u) {
    return "Processing UPI";
}
```

we can use type patterns in modern switch syntax:

```java
return switch (payment) {
    case Upi u -> "Processing UPI";
    case Card c -> "Processing Card";
    case Cash c -> "Processing Cash";
};
```

Here:

```text
Upi  → pattern type
u    → pattern variable
```

This is the same pattern-matching idea we learned with:

```java
payment instanceof Upi u
```

---

# 3.12 Important Java Version Note

Be precise in interviews about the Java versions.

### Switch expressions

Switch expressions became a permanent Java feature before Java 17 and are available in Java 17.

Modern syntax:

```java
case "A" -> 10;
```

and:

```java
yield value;
```

are part of the modern switch-expression model.

### Pattern matching for `instanceof`

Pattern matching for `instanceof` became permanent before Java 17 and is available in Java 17.

Example:

```java
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

### Pattern matching for `switch`

Pattern matching for `switch` was still a **preview feature in Java 17**.

It became a permanent feature in **Java 21**.

So for Java 17 interviews, don't incorrectly say:

> "Pattern matching for switch is a permanent Java 17 feature."

Instead:

> "Pattern matching for switch was preview in Java 17 and became permanent in Java 21."

This distinction is important.

---

# 4. Putting All Three Concepts Together

Now combine everything.

## Step 1 — Sealed hierarchy

```java
public sealed interface Payment
        permits Upi, Card, Cash {
}

public final class Upi implements Payment {
}

public final class Card implements Payment {
}

public final class Cash implements Payment {
}
```

We have:

```text
Payment (sealed)
   |
   +--- Upi
   +--- Card
   +--- Cash
```

---

## Step 2 — Pattern matching

Traditional:

```java
if (payment instanceof Upi u) {
    return "UPI";
}
```

Modern pattern matching gives us:

```text
type check + variable binding
```

---

## Step 3 — Switch expression

We can combine the concepts:

```java
String process(Payment payment) {
    return switch (payment) {
        case Upi u -> "Processing UPI";
        case Card c -> "Processing Card";
        case Cash c -> "Processing Cash";
    };
}
```

Conceptually:

```text
Sealed Interface
       |
       v
Known permitted types
       |
       v
Pattern matching
       |
       v
Switch expression
       |
       v
Return a value
```

This is one of the key ideas behind modern Java's more expressive type system.

---

# 5. Quick Comparison

| Feature                           | Main Problem Solved                    |
| --------------------------------- | -------------------------------------- |
| Sealed Classes                    | Control inheritance                    |
| Pattern Matching for `instanceof` | Remove explicit casting                |
| Switch Expressions                | Make switch produce values cleanly     |
| `yield`                           | Produce a value from a switch block    |
| Pattern Matching for `switch`     | Match based on object type             |
| Exhaustive switch                 | Compiler ensures all cases are handled |

---

# 6. Interview Cheat Sheet

## Sealed Classes

### Question:

What is a sealed class?

### Answer:

A sealed class restricts which classes can directly extend it using the `permits` clause.

---

### Question:

What must a permitted subclass declare?

### Answer:

One of:

```text
final
sealed
non-sealed
```

---

### Question:

What is `non-sealed`?

### Answer:

It reopens inheritance at that point in the hierarchy.

---

# Pattern Matching

### Question:

What problem does pattern matching for `instanceof` solve?

### Answer:

It combines type checking and casting.

Old:

```java
if (obj instanceof String) {
    String s = (String) obj;
}
```

Modern:

```java
if (obj instanceof String s) {
}
```

---

### Question:

Why does `&&` work?

```java
obj instanceof String s && s.length() > 5
```

Because the right side is evaluated only when the pattern matches.

---

### Question:

Why does `||` generally not work?

```java
obj instanceof String s || s.length() > 5
```

Because the right side could execute when the pattern did not match, meaning `s` is not definitely available.

---

### Question:

What is flow scoping?

### Answer:

The compiler makes a pattern variable available only on execution paths where it can prove the pattern has definitely matched.

---

# Switch Expressions

### Question:

Why don't we need `break` with `->`?

### Answer:

Arrow switch cases do not have traditional fall-through behavior.

---

### Question:

What is `yield`?

### Answer:

`yield` provides the value produced by a switch case/block.

---

### Question:

What is the difference between `return` and `yield`?

```text
return → returns from method
yield  → produces value for switch expression
```

---

### Question:

Why does a switch expression need to be exhaustive?

### Answer:

Because the switch expression must produce a value for every possible input.

---

# 7. Common Mistakes to Avoid

## Mistake 1

> `final` means an object cannot be created.

❌ Wrong.

Correct:

> `final` prevents inheritance.

---

## Mistake 2

> Records are completely deeply immutable.

❌ Not necessarily.

Correct:

> Record components are final references, but referenced mutable objects can still be modified.

Example:

```java
record Employee(String name, List<String> skills) {
}
```

The list can potentially be modified.

---

## Mistake 3

> Pattern matching automatically returns from the method.

❌ Wrong.

Pattern matching does not imply `return`.

---

## Mistake 4

> `yield` returns from the method.

❌ Wrong.

`yield` provides a value for the switch expression.

---

## Mistake 5

> Pattern matching for switch was permanent in Java 17.

❌ Wrong.

Pattern matching for switch was preview in Java 17 and became permanent in Java 21.

---

# 8. Practical Spring Boot Examples

## DTO with Record

Modern Spring Boot DTO:

```java
public record EmployeeResponse(
        Long id,
        String name,
        String department
) {
}
```

Usage:

```java
@GetMapping("/employees/{id}")
public EmployeeResponse getEmployee(@PathVariable Long id) {

    return new EmployeeResponse(
            id,
            "Hemang",
            "Engineering"
    );
}
```

---

## Validation with Record

```java
public record EmployeeRequest(
        String name,
        int age
) {

    public EmployeeRequest {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }

        if (age < 0) {
            throw new IllegalArgumentException("Age cannot be negative");
        }
    }
}
```

---

## Sealed Domain Model

```java
public sealed interface Payment
        permits Upi, Card, Cash {
}
```

Then:

```java
public final class Upi implements Payment {
}

public final class Card implements Payment {
}

public final class Cash implements Payment {
}
```

---

## Modern Processing

With pattern matching for switch:

```java
String process(Payment payment) {

    return switch (payment) {

        case Upi u -> "Processing UPI";

        case Card c -> "Processing Card";

        case Cash c -> "Processing Cash";
    };
}
```

This is a clean example of how modern Java features can work together.

---

# 9. Final Mental Model

Remember these three features like this:

```text
                    MODERN JAVA
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
     SEALED          PATTERN           SWITCH
     CLASSES         MATCHING         EXPRESSIONS
        |                |                |
        v                v                v
   Control            Check +          Produce
 inheritance           bind             value
        |                |                |
        +----------------+----------------+
                         |
                         v
                 Better domain modeling
```

### Sealed

```java
sealed
```

means:

> "I control who can extend/implement me."

### Pattern Matching

```java
instanceof String s
```

means:

> "Check the type and give me the correctly typed variable."

### Switch Expression

```java
case X -> value
```

means:

> "Match this case and produce a value."

### `yield`

```java
yield value;
```

means:

> "This switch block produces this value."

---

# 10. Three Features — One Example

```java
public sealed interface Payment
        permits Upi, Card, Cash {
}

public final class Upi implements Payment {
}

public final class Card implements Payment {
}

public final class Cash implements Payment {
}

public class PaymentService {

    public String process(Payment payment) {

        return switch (payment) {

            case Upi u -> "Processing UPI";

            case Card c -> "Processing Card";

            case Cash c -> "Processing Cash";
        };
    }
}
```

### What is happening?

```text
1. sealed
   ↓
   Payment controls its implementations

2. pattern matching
   ↓
   Upi u / Card c / Cash c
   identify the object type and bind it

3. switch expression
   ↓
   produces the final String
```

This is the core connection you should remember for interviews.

---

# 11. Revision Questions

Before moving to the next Java feature, you should be able to answer these without looking at the notes.

### Sealed Classes

1. What problem does a sealed class solve?
2. What does `permits` mean?
3. What are the three options for a direct permitted subclass?
4. Difference between `final`, `sealed`, and `non-sealed`?
5. Does `final` prevent object creation?

### Pattern Matching

6. What problem does `instanceof String s` solve?
7. What is a pattern variable?
8. Why does `&&` allow the pattern variable on the right side?
9. Why does `||` generally not allow it?
10. What is flow scoping?
11. Why can a pattern variable be available after an `if` with an early `return`?
12. Why isn't the pattern variable available after a normal `if` block?

### Switch

13. What is a switch expression?
14. Why don't arrow cases need `break`?
15. What is fall-through?
16. What does `yield` do?
17. Difference between `yield` and `return`?
18. Why must a switch expression be exhaustive?
19. Why can a sealed hierarchy help make a switch exhaustive?
20. When did pattern matching for `switch` become permanent?

---

# 12. One-Line Revision

If you have only 30 seconds before an interview:

```text
Sealed Classes
→ Control inheritance.

Pattern Matching for instanceof
→ Type check + cast/binding in one operation.

Switch Expressions
→ Switch can produce a value.

yield
→ Produces the value from a switch block.

Flow Scoping
→ Pattern variable is available only where the compiler knows the pattern definitely matched.

Sealed + Pattern Matching + Switch
→ Powerful combination for type-safe, exhaustive domain modeling.
```

---

## Version Reminder

| Feature                           | Java Version                            |
| --------------------------------- | --------------------------------------- |
| Sealed Classes / Interfaces       | Java 17 permanent                       |
| Pattern Matching for `instanceof` | Java 16 permanent; available in Java 17 |
| Switch Expressions                | Java 14 permanent; available in Java 17 |
| Pattern Matching for `switch`     | Preview in Java 17                      |
| Pattern Matching for `switch`     | Java 21 permanent                       |

---

**End of Java 17 Feature Notes — Part 1**
