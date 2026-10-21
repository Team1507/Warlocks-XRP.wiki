# Lesson 9: Driving a Distance

⏱️ about 50 minutes · 🤖 robot needed · 📏 [Setup 1](The-Course#setup-1-distance-lesson-9)

## What you'll learn

- Driving by **encoder distance** instead of time, and why it's better
- **Measuring** what the robot really did, and **correcting** your code from the measurements
- Using **named constants** for the numbers you tune

## Why this matters

Driving "for 1 second" goes a different distance every time: a full battery goes farther than a tired one. Driving "until the wheels have gone 1 meter" doesn't care about the battery. That's why almost every real auto drives by distance. And no robot stops exactly where you asked the first time; good auto programmers measure, adjust and test again. This is Section A of the [final project](Final-Project).

> **Needs Lesson 2.** Distances are only right if `METERS_PER_COUNT` is right. Run the Lesson 2 check first.

---

## The idea

### waitUntilDistance

```java
.driveStraight(0.6).waitUntilDistance(1.0)
```

The wheel encoders (Lesson 2) count how far the wheels have turned. `waitUntilDistance(1.0)` ends the drive once the wheels have gone **1.0 m since this step started**, forward or backward. `driveStraight` uses the gyro to hold the robot's starting direction, so it drives in a line.

### Why it doesn't stop exactly on the mark

When the wait step ends, the motors stop, but the robot **coasts** a little farther. The faster it was going, the farther it coasts. Wheels can also slip a little. So the robot usually goes slightly **past** where you asked.

### Measure, then correct

1. Run it, and **measure** how far it really went, with a tape measure.
2. Do that **3 times**, so one odd run doesn't fool you.
3. Work out the average error, and change your code to make up for it.
4. Test again.

Put the numbers you tune in **constants** at the top of your auto, so they're easy to find and change:

```java
private static final double DASH_SPEED = 0.6;
private static final double DASH_METERS = 1.0;
```

---

## Core

### 1. The 1-Meter Dash

1. Copy `TemplateAuto.java` to `OneMeterDashAuto.java`. Rename the class, and set `@Autonomous(name = "1-Meter Dash")`.
2. Add constants for the speed and the distance (like the ones above).
3. Write `build()`: drive straight until the wheels have gone 1 m, then stop.
4. Build, then run it on [Setup 1](The-Course#setup-1-distance-lesson-9): the robot's **front edge** starts on the start line.

### 2. Measure

Run it 3 times. Measure from the start line to the robot's front edge each time:

| Run | Distance (cm) | Error (cm) = distance − 100 |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| **Average** | | |

### 3. Correct

If it averages, say, 4 cm too far, the robot needs to stop driving 4 cm **earlier**. Change your code to make up for the error, using a named constant (e.g. `COAST_METERS`) rather than just changing 1.0 to 0.96, so the next person knows why. Run it 3 more times.

**Goal: front edge within 2 cm of the 100 cm line, 3 times in a row.**

### 4. More challenges

Copy your auto for each one:

| Challenge | Goal |
|---|---|
| **There and Back** | Drive 100 cm, then back 100 cm; end inside the start box |
| **The Square** | 50 cm sides, four turns; end inside the start box, facing the way you started |

Does your coasting correction work going backward too? Do the turns add error?

### 5. Commit

```
git add -A
git commit -m "Lesson 9: 1-meter dash within 2 cm, there and back, square"
git push
```

---

## Stretch

1. **Speed vs. accuracy.** Try the dash at 0.4, 0.6 and 0.8. Measure the error at each. Is the correction the same? Make a table.
2. **Slow down at the end.** Drive most of the way fast, then the last part slow (two drive steps in a row, each with its own wait). Is it more accurate? Is it slower overall?
3. **Straightness.** Put a lane guide next to the robot's path. How far does it drift sideways over 1 m? (This is a bonus category in the final project.)

## Check your work

- [ ] Your autos use named constants for speeds and distances
- [ ] You measured 3 runs, and corrected from the average
- [ ] 1-Meter Dash: within 2 cm, 3 times in a row
- [ ] There and Back, and The Square, end in the start box
- [ ] You committed and pushed

**Mentor checkpoint:** show a mentor your measurement table and the 1-Meter Dash hitting the line.

<details>
<summary>Stuck? Hint 1: it stops almost immediately</summary>

`METERS_PER_COUNT` is still the Lesson 2 placeholder (1.0), so the robot thinks it has gone a meter after a few millimeters. Do Lesson 2.
</details>

<details>
<summary>Stuck? Hint 2: it goes a different distance every run</summary>

Start the robot exactly on the line each time, make sure the battery is charged, and check the wheels aren't slipping (a dusty floor does that). Lower speeds are more repeatable.
</details>

<details>
<summary>Stuck? Hint 3: The Square ends up facing the wrong way</summary>

Four turns of 90° each must all be the same direction: all `turnBy(90)` or all `turnBy(-90)`.
</details>

---

**Finished?** Compare with the [Lesson 9 solution](Lesson-09-Solution). Next: [Lesson 10: Using the Ultrasonic Sensor](Lesson-10-Using-the-Ultrasonic-Sensor)
