# Lesson 10: Using the Ultrasonic Sensor

⏱️ about 50 minutes · 🤖 robot needed · 📏 [Setup 2](The-Course#setup-2-ultrasonic-lesson-10)

## What you'll learn

- Writing your **own** stop condition for an auto, with a **lambda**: `() -> ...`
- Reaching the robot's subsystems from an auto with **`AutoBuilder.robot`**
- Stopping at a wall with the ultrasonic sensor, and correcting for coasting

## Why this matters

Distance driving (Lesson 9) only works if the robot starts in exactly the right place. A sensor that sees the actual wall, game piece or field element doesn't care where it started. In season, autos are full of "drive until the sensor sees it". This is Section B of the [final project](Final-Project).

> **Needs Lesson 3.** You'll use your `isObjectClose()`.

---

## The idea

### Your own wait condition

```java
.driveStraight(0.6).waitUntil(() -> AutoBuilder.robot.sensors.isObjectClose())
```

`waitUntil(...)` keeps waiting until a condition is true. **You write the condition.**

`() -> AutoBuilder.robot.sensors.isObjectClose()` is a **lambda**: a small piece of code that you hand over without running it yet. The auto runs it **every loop** (every 20 ms) while it waits, and moves on the first time it gives back `true`.

| Without `() ->` | With `() ->` |
|---|---|
| `isObjectClose()` runs **once**, right now, while the auto is being built, and the answer never changes | the check runs **again every loop**, so it sees the wall when it gets there |

### Reaching the robot

An auto routine doesn't have the robot's subsystems as fields. `AutoBuilder.robot` is the robot, so `AutoBuilder.robot.sensors` is the Sensors subsystem. Add this import at the top of your auto:

```java
import org.team1507.robot.auto.AutoBuilder;
```

### Coasting, again

Like in Lesson 9, the robot coasts a little after the motors stop. If it should end **15 cm** from the wall, it has to start stopping a bit before that. You can write any condition you want in a lambda, including your own number:

```java
.waitUntil(() -> AutoBuilder.robot.sensors.getRangeMeters() <= WALL_STOP_METERS)
```

---

## Core

### 1. Wall Stop

1. Copy `TemplateAuto.java` to `WallStopAuto.java`. Rename the class, set `@Autonomous(name = "Wall Stop")`, and add the `AutoBuilder` import.
2. `build()`: drive straight until `isObjectClose()`, then stop.
3. On [Setup 2](The-Course#setup-2-ultrasonic-lesson-10), start the robot about 100 cm from a wall, facing it, and run it.

### 2. Measure and correct

Run it 3 times, measuring from the robot's front to the wall:

| Run | Gap (cm) | Error (cm) = gap − 15 |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| **Average** | | |

If it stops too close, use your own condition with a named constant (`WALL_STOP_METERS`) instead of `isObjectClose()`, and tune it. **Goal: 15 cm ± 2 cm, 3 times in a row.**

### 3. Bounce

Copy your auto again. Stop 15 cm from one wall, **turn around**, drive to the other wall, and stop 15 cm from it.

### 4. Corner

Drive to a wall, turn **right** 90° (`turnBy(-90)`), drive to the second wall, and stop 15 cm from it. This is Section B of the course.

### 5. Commit

```
git add -A
git commit -m "Lesson 10: wall stop, bounce and corner with the ultrasonic sensor"
git push
```

---

## Stretch

1. **Slow down near the wall.** Use your `getRangeZone()`: drive fast while it's `"FAR"`, then slow until close. That's two drive steps, each with its own `waitUntil`. More accurate? Faster overall?
2. **Start anywhere.** Run Wall Stop from 50 cm, 100 cm and 150 cm away. Does it still stop 15 cm from the wall? Would Lesson 9's distance driving?
3. **What if the sensor misses the wall?** Your Wall Stop would drive forever. Think of two ways the robot could protect itself. Which sensors or numbers would you use? Discuss with a mentor how you'd add one.

## Check your work

- [ ] Your autos use `waitUntil(() -> ...)` with your own conditions
- [ ] Wall Stop: 15 cm ± 2 cm, 3 times in a row
- [ ] Bounce and Corner work
- [ ] You committed and pushed

**Mentor checkpoint:** explain to a mentor what would go wrong without the `() ->`.

<details>
<summary>Stuck? Hint 1: "cannot find symbol: AutoBuilder"</summary>

Add `import org.team1507.robot.auto.AutoBuilder;` at the top of your file, with the other imports.
</details>

<details>
<summary>Stuck? Hint 2: it drives into the wall</summary>

- Is your Lesson 3 `isObjectClose()` done? Run the Lesson 3 check.
- Watch `Telemetry/Sensors/RangeMeters` while you move the robot toward the wall by hand. Does the sensor see the wall? A soft or angled wall scatters the sound.
- Driving fast makes it coast farther: try a lower speed.
</details>

<details>
<summary>Stuck? Hint 3: how do I turn around?</summary>

`turnBy(180)`. Add `waitUntilStopped()` before turning, so the robot isn't still rolling.
</details>

---

**Finished?** Compare with the [Lesson 10 solution](Lesson-10-Solution). Next: [Lesson 11: Following a Line](Lesson-11-Following-a-Line)
