# Lesson 10: Solution

[← Back to Lesson 10](Lesson-10-Using-the-Ultrasonic-Sensor)

> Only look at this after you've finished Lesson 10, or really tried and talked to a mentor.

Your numbers come from **your** measurements. What matters is the shape of the code.

## Wall Stop

`auto/routines/WallStopAuto.java`:

```java
import org.team1507.robot.auto.AutoBuilder;
// ... (the other imports from TemplateAuto)

@Autonomous(name = "Wall Stop")
public final class WallStopAuto extends AutoOpMode {

    private static final double WALL_SPEED = 0.6;

    /** Start stopping here so the robot coasts to 15 cm. Measured: average of 3 runs. */
    private static final double WALL_STOP_METERS = 0.18;

    /**
     * Steps:
     *   1. Drive at the wall until it's WALL_STOP_METERS away.
     *   2. Stop.
     */
    @Override
    protected Command build() {
        return new AutoSequence()
            .driveStraight(WALL_SPEED)
                .waitUntil(() -> AutoBuilder.robot.sensors.getRangeMeters() <= WALL_STOP_METERS)
            .stop()
            .build();
    }
}
```

With no coasting to make up for, `.waitUntil(() -> AutoBuilder.robot.sensors.isObjectClose())` is the simplest version.

## Bounce

```java
return new AutoSequence()
    .driveStraight(WALL_SPEED)
        .waitUntil(() -> AutoBuilder.robot.sensors.getRangeMeters() <= WALL_STOP_METERS)
    .waitUntilStopped()
    .turnBy(180)
    .driveStraight(WALL_SPEED)
        .waitUntil(() -> AutoBuilder.robot.sensors.getRangeMeters() <= WALL_STOP_METERS)
    .stop()
    .build();
```

## Corner

The same as Bounce, with `turnBy(-90)` (right) instead of `turnBy(180)`.

## Why it works

- The lambda is checked **every loop** while the robot drives, so the drive ends the moment the sensor sees the wall at the stop distance.
- `WALL_STOP_METERS` is a little more than 15 cm because the robot keeps rolling after the motors stop.
- `waitUntilStopped()` before a turn means the turn starts from a standstill, which makes it more accurate.

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| `.waitUntil(AutoBuilder.robot.sensors.isObjectClose())` | Build error | `waitUntil` needs a condition to check later, not a true/false answer now: add `() ->` |
| Missing `AutoBuilder` import | "cannot find symbol" | Add the import |
| `turnBy(90)` for the Corner | Turns left, into nothing | Right is negative |
| Tuning `CLOSE_METERS` in Constants for this | Changes `isObjectClose()` everywhere | Use your own constant in the auto |

## Stretch answers

1. ```java
   .driveStraight(0.8).waitUntil(() -> AutoBuilder.robot.sensors.getRangeZone().equals("NEAR"))
   .driveStraight(0.45).waitUntil(() -> AutoBuilder.robot.sensors.getRangeMeters() <= WALL_STOP_METERS)
   ```
   Usually more accurate (it arrives slowly, so it coasts less), and still quick.
2. The sensor version stops at the same gap from any start; distance driving would stop at a fixed distance from the **start**, wherever the wall is.
3. Two common backups: a **distance limit** (stop after, say, 1.5 m even if no wall was seen), or a **time limit** (stop after a few seconds). Either one turns "drives into the wall forever" into "stops a bit late". Real robots almost always have a backup like this. In code, it's a condition with `||`: "the wall is close **or** we've gone too far". The distance has to be measured from the start of that drive, which needs a small addition to AutoSequence; ask a mentor if you want to build it.

## Skipped this lesson?

There's nothing to paste: this lesson's work is the testing. Copy Wall Stop above if you need it, but **measure your own `WALL_STOP_METERS`**.

---

Next: [Lesson 11: Following a Line](Lesson-11-Following-a-Line)
