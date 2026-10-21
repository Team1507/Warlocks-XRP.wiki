# Lesson 4: Solution

[← Back to Lesson 4](Lesson-04-Methods-and-Booleans)

> Only look at this after you've finished Lesson 4, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/subsystems/Sensors.java`:

```java
public boolean isBlack(double reflectanceValue) {
    return reflectanceValue > LINE_THRESHOLD;
}

public boolean isLeftOnLine() {
    return isBlack(getLeftReflectance());
}

public boolean isRightOnLine() {
    return isBlack(getRightReflectance());
}

public boolean isOnLine() {
    return isLeftOnLine() || isRightOnLine();
}

public boolean isOnMarker() {
    return isLeftOnLine() && isRightOnLine();
}
```

## Why it works

- **`isBlack` holds the only comparison.** Every other method asks it, so changing `LINE_THRESHOLD` (Lesson 5) changes them all.
- **`isLeftOnLine()` and `isRightOnLine()` are the same method called with different arguments.** That's what parameters are for.
- **`isOnLine()` uses `||`** because one sensor on the line is enough. **`isOnMarker()` uses `&&`** because the wide marker covers both sensors at once.
- Each method is one line, and each answers one question. If something's wrong, the name tells you which method to look at.

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| `&&` in `isOnLine()` | Only true when centered on the line | "Either" is `\|\|` |
| `\|\|` in `isOnMarker()` | Says "marker" whenever it touches the line | "Both" is `&&` |
| `isBlack(LINE_THRESHOLD)` | Always false | The argument should be the sensor reading, not the threshold |
| `getLeftReflectance() > LINE_THRESHOLD` in `isLeftOnLine()` | Passes, but… | Works today; now the comparison is in three places to keep in sync |
| `<` instead of `>` in `isBlack` | Everything backwards | Black is the **high** number (1.0) |

## Stretch answers

1. Both of these are correct, and they always give the same answer (De Morgan's law: "not either" is the same as "neither this nor that"):
   ```java
   public boolean isLost() {
       return !(isLeftOnLine() || isRightOnLine());
   }
   // same as:
   //   return !isLeftOnLine() && !isRightOnLine();
   // or simply:
   //   return !isOnLine();
   ```
2. ```java
   public boolean isLineLeftOfCenter() {
       return isLeftOnLine() && !isRightOnLine();
   }
   ```
3. It still works: a parameter's name only matters inside its method. But `reflectanceValue` tells the next reader what to pass in; `x` tells them nothing.

## Skipped this lesson?

Paste the code from **The code** above into `Sensors.java` (replacing the five placeholder methods), and run the Lesson 4 check. Lesson 11's line follower needs these.

---

Next: [Lesson 5: Reading Sensor Data](Lesson-05-Reading-Sensor-Data)
