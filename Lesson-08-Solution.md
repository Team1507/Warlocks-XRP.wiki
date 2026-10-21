# Lesson 8: Solution

[← Back to Lesson 8](Lesson-08-Autonomous-Routines)

> Only look at this after you've finished Lesson 8, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/auto/routines/TemplateAuto.java`:

```java
/**
 * Steps:
 *   1. Drive forward at 0.6 for 1 second.
 *   2. Turn left 90°.
 *   3. Raise the arm, then lower it.
 *   4. Stop.
 */
@Override
protected Command build() {
    return new AutoSequence()
        .driveStraight(0.6).waitSeconds(1.0)
        .turnBy(90)
        .armUp()
        .armDown()
        .stop()
        .build();
}
```

## Why it works

- `driveStraight(0.6)` starts driving; `waitSeconds(1.0)` decides when that drive ends. Together they're one "drive for 1 second" step.
- `turnBy(90)`: positive is counterclockwise, so left.
- `armUp()` and `armDown()` each wait for the servo before the next step starts.
- `stop()` makes sure the motors are at 0 at the end.

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| `.driveStraight(0.6).turnBy(90)` | Build fails: "turnBy comes right after driveStraight, which is still driving" | A drive needs a wait step to end it |
| `turnBy(-90)` | Turns right | − is clockwise |
| `waitUntilTime(1.0)` after something that already took 1 s | That step ends immediately | `waitUntilTime` reads the clock from the **start of auto** |
| Renamed TemplateAuto | Lesson 8 check can't find it | Copy it for new autos instead |

## Stretch answers

2. With `waitSeconds`, both legs are `1.0`: "drive 1 more second". With `waitUntilTime`, the second is `2.0`: "until 2 s into auto". `waitUntilTime` is handy when something must happen by a set time in the match, no matter how long earlier steps took.
3. `.celebrate()` is a one-line wrapper in `AutoSequence.java` around `RobotBehaviors.celebrate(...)`, the same behavior the A button runs in teleop.

## Skipped this lesson?

Paste the `build()` above into `TemplateAuto.java`.

---

Next: [Lesson 9: Driving a Distance](Lesson-09-Driving-a-Distance)
