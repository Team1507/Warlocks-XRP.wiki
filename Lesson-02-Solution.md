# Lesson 2: Solution

[← Back to Lesson 2](Lesson-02-Variables-and-Math)

> Only look at this after you've finished Lesson 2, or really tried and talked to a mentor.

## On paper

1. One wheel turn rolls one **circumference**: π × 0.060 m ≈ **0.1885 m**.
2. One count is that divided by 585: 0.1885 / 585 ≈ **0.000322 m** (about a third of a millimeter).

## The code

In `src/main/java/org/team1507/robot/subsystems/Drivetrain.java`:

```java
/** Encoder counts per wheel revolution: 12 counts per motor turn × 48.75:1 gearbox. */
private static final double COUNTS_PER_WHEEL_REV = 585.0;
private static final double WHEEL_DIAMETER_METERS = 0.060;

// How far the robot rolls in one wheel turn: the distance around the wheel.
private static final double WHEEL_CIRCUMFERENCE_METERS = Math.PI * WHEEL_DIAMETER_METERS;

// How far the robot rolls for ONE encoder count: one turn's distance, split
// into 585 counts.
private static final double METERS_PER_COUNT = WHEEL_CIRCUMFERENCE_METERS / COUNTS_PER_WHEEL_REV;
```

Your names can be different. What matters: the unit is in the name, and nothing is typed in that can be calculated.

## Why it works

`Drivetrain`'s constructor gives `METERS_PER_COUNT` to each encoder:

```java
leftEncoder.setDistancePerPulse(METERS_PER_COUNT);
```

From then on, `leftEncoder.getDistance()` is **counts × METERS_PER_COUNT**. 585 counts × 0.000322 m = 0.1885 m, one circumference, which is what `Lesson02Test` checks.

Everything that uses distance now works: `getAverageDistance()`, `waitUntilDistance(...)` in autos, and the distance logs.

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| `Math.PI * 60` | 1000× too big | Millimeters, not meters. This is why the unit is in the name. |
| `2 * Math.PI * WHEEL_DIAMETER_METERS` | 2× too big | 2πr uses the **radius**; with the diameter it's πd |
| `METERS_PER_COUNT = 0.000322;` | Passes, but… | Works today, and silently goes wrong when someone changes the wheel size. Calculate it. |
| Named it `CIRC` or `x` | Passes, but… | Six months from now, nobody knows what `x` is or what unit it's in |

## Stretch answers

1. **Counts in 1 meter:** 1 / 0.000322 ≈ **3104 counts**. Or: 1 m / 0.1885 m per turn ≈ 5.3 turns, × 585 ≈ 3104.
2. **The whole-number trap:** `1 / 2` prints **0**. When both sides of `/` are `int`s, Java does whole-number division and throws away the remainder. `1.0 / 2` prints **0.5**. In our code, `WHEEL_CIRCUMFERENCE_METERS` is already a `double` (it came from `Math.PI`), so `WHEEL_CIRCUMFERENCE_METERS / 585` would still be right. But writing `585.0` makes "this is a decimal number" obvious, and protects against a future edit like `1 / COUNTS_PER_WHEEL_REV`.
3. **Unit-less constants:** things like `TURN_KP` or `MIN_TURN_SPEED` are fractions of full motor power (0 to 1), so there's no unit to write. The comment above each one says what it is.

## Skipped this lesson?

Replace the `METERS_PER_COUNT` line in `Drivetrain.java` with the two lines from **The code** above, and run the Lesson 2 check. Driving a distance (Lesson 9 and the final project) needs it.

---

Next: [Lesson 3: Decisions](Lesson-03-Decisions)
