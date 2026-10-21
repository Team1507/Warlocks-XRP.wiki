# Lesson 11: Following a Line

⏱️ about 50 minutes · 🤖 robot needed · 📏 [Setup 3](The-Course#setup-3-line-lesson-11)

## What you'll learn

- Writing a command that **decides every loop**: read the sensors, choose what to do, repeat
- How a robot **steers** by driving its wheels at different speeds
- Putting your Lesson 4 methods to work

## Why this matters

Following a line is the classic "sensor in a loop" problem: look, decide, act, 50 times a second. The same pattern runs a lot of real robot code: an intake that runs until its sensor sees a game piece, an arm that slows down as it nears the top. This is Section C of the [final project](Final-Project), and the one part of driving you write yourself.

> **Needs Lessons 4 and 5.** Your line sensor methods must work (run the Lesson 4 check), and `LINE_THRESHOLD` must be calibrated for your course.

---

## The idea

### Steering with two wheels

The XRP has no steering wheel: it turns by driving its two wheels at **different speeds**. The robot curves toward the **slower** wheel.

| Left wheel | Right wheel | The robot |
|---|---|---|
| same | same | goes straight |
| slower | faster | curves **left** |
| faster | slower | curves **right** |

`robot.drivetrain.tankDriveLinear(left, right)` sets each wheel's power (0 to 1).

### The plan

Use the table from Lesson 4:

| Left sensor | Right sensor | The line is... | So steer... |
|---|---|---|---|
| on | off | to the left | **left** |
| off | on | to the right | **right** |
| on | on | under the middle | straight |
| off | off | lost! | straight (for now) |

Every loop: look at both sensors, pick the row, set the wheel speeds, then `coroutine.yield()` (Lesson 6) to wait for the next loop. That's the whole line follower.

### Where it lives

The line follower uses **two** subsystems: it reads `Sensors` and drives the `Drivetrain`. Code that combines subsystems goes in `RobotBehaviors.java`. Your auto uses it with the `.followLine(speed)` step.

---

## Core

### 1. Find the code

In `RobotBehaviors.java`, find `followLine` and the **LESSON 11** comment. Right now it ignores the sensors and drives straight:

```java
while (true) {
    // LESSON 11: TODO ...
    robot.drivetrain.tankDriveLinear(speed, speed);
    coroutine.yield();
}
```

Keep the `while (true)` and the `coroutine.yield()`. Replace the middle.

### 2. Write the decision

Inside the loop:
1. Ask the sensors: `robot.sensors.isLeftOnLine()` and `robot.sensors.isRightOnLine()`. Keep the answers in two `boolean` variables.
2. Use `if` / `else if` / `else` (Lesson 3) and `&&` / `!` (Lesson 4) to pick a row from the plan.
3. For each row, call `tankDriveLinear(...)`. To steer, make one wheel slower than the other. **How much** slower is up to you: start with half (`speed * 0.5`) and tune it on the robot.

### 3. Check your work

```
.\gradlew lessonTest --tests "*Lesson11*"
```

The check pretends the line is under the left sensor, then the right, then both, and checks which way your code steers.

### 4. Line Sprint 🤖

1. Copy `TemplateAuto.java` to `LineSprintAuto.java`, rename the class, set `@Autonomous(name = "Line Sprint")`, and add the `AutoBuilder` import.
2. `build()`: follow the line until the robot is on the finish marker (`isOnMarker()`, in a `waitUntil` like Lesson 10), then stop.
3. On [Setup 3](The-Course#setup-3-line-lesson-11), start with the sensors over the start of the line, and run it.

> **Check this first:** in Lesson 5's calibration, did both sensors read **black** when the robot was centered on the line? If so, `isOnMarker()` is already true the moment you start following, and the auto ends at once. Tell a mentor; the fix depends on your robot and tape.

### 5. Tune it

Watch the robot follow the line:
- **Wiggles a lot, or loses the line on the curve?** Try a gentler steer (e.g. `speed * 0.7` for the slow wheel) or a lower speed.
- **Drifts off and doesn't come back?** Steer harder (e.g. `speed * 0.3`).
- **Doesn't move at all when steering?** The slow wheel's power is too low to turn the motor. Raise it.

Put the steering amount in a named constant.

### 6. The Curve, and Find the Line

| Challenge | Goal |
|---|---|
| **The Curve** | Follow a line with a 50 cm curve and stop on the marker |
| **Find the Line** | Start 20 cm before the line; drive straight until a sensor sees it (`isOnLine()`), then follow it to the marker. This is Section C of the course. |

### 7. Commit

```
git add -A
git commit -m "Lesson 11: line follower, line sprint, curve, find the line"
git push
```

---

## Stretch

1. **Don't lose the line.** When both sensors are off, the robot is lost. Remember which side saw the line last (a variable outside the `if`s, updated every loop) and keep turning that way to find it again.
2. **Smoother steering.** Instead of "steer" or "don't", steer **more** the farther off the line you are: use the raw readings, e.g. `getLeftReflectance() - getRightReflectance()`, to decide how much slower one wheel is. (This is the idea behind the advanced line follower on the solution page.)
3. **How fast can it go?** Find the highest speed that still makes it around the curve every time.

## Check your work

- [ ] Your follower reads both sensors every loop and steers toward the line
- [ ] `lessonTest` for Lesson 11 says **PASSED**
- [ ] Line Sprint and The Curve end on the marker
- [ ] Find the Line works (this is Section C of the course)
- [ ] You committed and pushed

**Mentor checkpoint:** explain to a mentor what your follower does in each of the four rows of the plan.

<details>
<summary>Stuck? Hint 1: what does the decision look like?</summary>

```java
boolean left = robot.sensors.isLeftOnLine();
boolean right = robot.sensors.isRightOnLine();
if (left && !right) {
    // line is to the left: steer left (which wheel slower?)
} else if (/* ... */) {
    // ...
} else {
    // straight
}
```
</details>

<details>
<summary>Stuck? Hint 2: it steers the wrong way</summary>

The robot curves toward the **slower** wheel. To go left, the **left** wheel is slower: `tankDriveLinear(speed * 0.5, speed)`.
</details>

<details>
<summary>Stuck? Hint 3: the check fails but it looks right</summary>

Run the Lesson 4 check. This lesson's check uses your Lesson 4 methods, so if `isLeftOnLine()` is wrong, this fails too.
</details>

---

**Finished?** Compare with the [Lesson 11 solution](Lesson-11-Solution). Next: **[Final Project: The Course](Final-Project)**
