# Lesson 9: Solution

[← Back to Lesson 9](Lesson-09-Driving-a-Distance)

> Only look at this after you've finished Lesson 9, or really tried and talked to a mentor.

Your numbers will be different: they come from **your** measurements on **your** robot. What matters is the shape of the code and the method.

## 1-Meter Dash

`auto/routines/OneMeterDashAuto.java`:

```java
@Autonomous(name = "1-Meter Dash")
public final class OneMeterDashAuto extends AutoOpMode {

    private static final double DASH_SPEED = 0.6;
    private static final double DASH_METERS = 1.0;

    /** How far the robot coasts after the motors stop, measured: average of 3 runs. */
    private static final double COAST_METERS = 0.04;

    /**
     * Steps:
     *   1. Drive 1 m (stopping early by the coast distance).
     *   2. Stop.
     */
    @Override
    protected Command build() {
        return new AutoSequence()
            .driveStraight(DASH_SPEED).waitUntilDistance(DASH_METERS - COAST_METERS)
            .stop()
            .build();
    }
}
```

## There and Back

```java
return new AutoSequence()
    .driveStraight(DASH_SPEED).waitUntilDistance(DASH_METERS - COAST_METERS)
    .waitUntilStopped()
    .driveStraight(-DASH_SPEED).waitUntilDistance(DASH_METERS - COAST_METERS)
    .stop()
    .build();
```

`waitUntilStopped()` lets the robot finish coasting before it reverses, so the coast doesn't get counted in the second leg.

## The Square

```java
private static final double SIDE_METERS = 0.5;

return new AutoSequence()
    .driveStraight(DASH_SPEED).waitUntilDistance(SIDE_METERS - COAST_METERS)
    .turnBy(90)
    .driveStraight(DASH_SPEED).waitUntilDistance(SIDE_METERS - COAST_METERS)
    .turnBy(90)
    .driveStraight(DASH_SPEED).waitUntilDistance(SIDE_METERS - COAST_METERS)
    .turnBy(90)
    .driveStraight(DASH_SPEED).waitUntilDistance(SIDE_METERS - COAST_METERS)
    .turnBy(90)
    .stop()
    .build();
```

## Why it works

- `waitUntilDistance` measures **from where that step started**, so each side of the square is measured separately.
- `COAST_METERS` is a measured number with a name and a comment, so the next person knows where it came from and when to re-measure (a new robot, a new floor, a different speed).
- A turn makes the next side start in a new direction; `driveStraight` holds whatever heading it starts with.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Changed `1.0` to `0.96` with no constant | Works, but nobody knows why | Name the correction |
| Corrected from one run | Next run is off again | Average 3 or more |
| No `waitUntilStopped()` before reversing | Second leg is short | Let the robot settle first |
| Different speed, same correction | Error comes back | Coasting depends on speed: re-measure |

## Skipped this lesson?

There's nothing to paste: this lesson's work is the measuring. Copy the 1-Meter Dash above if you need it for the final project, but **measure your own `COAST_METERS`**.

---

Next: [Lesson 10: Using the Ultrasonic Sensor](Lesson-10-Using-the-Ultrasonic-Sensor)
