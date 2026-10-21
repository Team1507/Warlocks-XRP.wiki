# Lesson 5: Solution

[← Back to Lesson 5](Lesson-05-Reading-Sensor-Data)

> Only look at this after you've finished Lesson 5, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/subsystems/Sensors.java`:

```java
@Override
public void periodic() {
    log("RangeMeters",      getRangeMeters());
    log("LeftReflectance",  getLeftReflectance());
    log("RightReflectance", getRightReflectance());

    log("ObjectClose", isObjectClose());
    log("RangeZone",   getRangeZone());
    log("LeftOnLine",  isLeftOnLine());
    log("RightOnLine", isRightOnLine());
    log("OnMarker",    isOnMarker());

    warnIf(getRangeZone().equals("TOO_CLOSE"), "Something is too close to the rangefinder");
}
```

And in `Constants.java`, `LINE_THRESHOLD` set from **your** measurements (see below).

## Calibration, worked example

These numbers are only an example. Yours depend on your floor, your tape and your robot.

| Surface | Left | Right |
|---|---|---|
| Bare floor | 0.12 | 0.15 |
| Painter's tape | 0.30 | 0.33 |
| Black tape | 0.88 | 0.91 |

1. Highest "not black": **0.33** (painter's tape)
2. Lowest "black": **0.88**
3. Halfway: (0.33 + 0.88) / 2 ≈ **0.6**, so `LINE_THRESHOLD = 0.6;`

Halfway leaves the same amount of room on both sides. A threshold of 0.85 would also work today, but a slightly worn piece of tape at 0.84 would suddenly read "not black".

## Why it works

- `periodic()` runs every 20 ms, so the logs and the alert are always up to date, enabled or not.
- `warnIf` is checked every loop. It turns on and off with the condition, and only prints to the Driver Station when it turns **on**, so it doesn't flood the console.
- Strings are compared with `.equals(...)`. `==` on two Strings asks "are these the same object?", which isn't the same question.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `getRangeZone() == "TOO_CLOSE"` | May never turn on | Use `.equals("TOO_CLOSE")` |
| `warnIf(...)` in a method other than `periodic()` | Only checked when that method is called | Put it in `periodic()` |
| Threshold right next to the black reading | Line detection flickers | Choose halfway |
| Two `log` calls with the same name | One overwrites the other | Give every value its own name |

## Skipped this lesson?

Paste the `periodic()` code above into `Sensors.java`. Then **do the calibration anyway** (step 4): the line follower in Lesson 11 depends on `LINE_THRESHOLD` being right for your course.

---

Next: [Lesson 6: Commands](Lesson-06-Commands)
