# Lesson 3: Solution

[← Back to Lesson 3](Lesson-03-Decisions)

> Only look at this after you've finished Lesson 3, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/subsystems/Sensors.java`:

```java
public boolean isObjectClose() {
    return getRangeMeters() <= CLOSE_METERS;
}

public String getRangeZone() {
    double range = getRangeMeters();
    if (range < TOO_CLOSE_METERS) {
        return "TOO_CLOSE";
    } else if (range < NEAR_METERS) {
        return "NEAR";
    } else {
        return "FAR";
    }
}
```

The longer `isObjectClose()` with `if` / `else` is just as correct:

```java
public boolean isObjectClose() {
    if (getRangeMeters() <= CLOSE_METERS) {
        return true;
    } else {
        return false;
    }
}
```

## Why it works

- `getRangeMeters() <= CLOSE_METERS` is already `true` or `false`, so returning it directly gives the same answer as the `if` / `else` version.
- `getRangeZone()` checks **from closest to farthest**. Java runs only the first branch that's true, so something 3 cm away matches TOO_CLOSE and never reaches the NEAR check, even though 3 cm is also less than 30 cm.
- Reading the sensor once into `range` means all three checks use the same reading. (Two calls to `getRangeMeters()` could give slightly different numbers.)

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| NEAR check before TOO_CLOSE | 3 cm says "NEAR" | The first true check wins |
| `range = TOO_CLOSE_METERS` | Build error | One `=` stores a value; comparing needs `<`, `<=`, `==`... |
| `return "Near";` | Check fails | Strings must match exactly, capital letters included: `"NEAR"` |
| `if` that returns, but no `else` | Build error "missing return statement" | Every path must return something |
| `range > CLOSE_METERS` in `isObjectClose()` | Backwards: says close when it's far | Close means *smaller* distance |

## Stretch answers

1. The one-line `return` version is above. Most programmers find it easier to read once they're used to it.
2. `isObjectClose()` should say **close** at exactly 0.15 m (its comment says "or closer"), so it uses `<=`. The zones say "closer than", so they use `<`. Neither choice is wrong in itself; what matters is that the code does what the comment promises.
3. With NEAR first, `rangeZones()` fails at 3 cm: it says "NEAR" instead of "TOO_CLOSE".
4. ```java
   public boolean isPathClear() {
       return !isObjectClose();
   }
   ```

## Skipped this lesson?

Paste the code from **The code** above into `Sensors.java` (replacing the two placeholder methods), and run the Lesson 3 check to be sure.

---

Next: [Lesson 4: Methods and Booleans](Lesson-04-Methods-and-Booleans)
