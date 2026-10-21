# Lesson 8: Autonomous Routines

⏱️ about 45 minutes · 🤖 robot needed for step 4

## What you'll learn

- What **autonomous** ("auto") is, and how an auto routine is written here
- The **builder pattern**: `new AutoSequence().step().step().build()`
- **Drive steps** and **wait steps**: how the robot knows when to stop
- How the build **catches mistakes** in an auto before the robot moves

## Why this matters

Every FRC match starts with 15 seconds of autonomous, where the robot drives itself and every point counts. On our team, **students write the autos**. The tools (AutoSequence, the drivetrain) are ready-made before the season, the same way they are here, and the auto programs themselves are yours. This lesson is how they're put together.

---

## The idea

### An auto is a list of steps

Open `auto/routines/ForwardAndBackAuto.java`:

```java
@Autonomous(name = "Forward and Back")
public final class ForwardAndBackAuto extends AutoOpMode {

    @Override
    protected Command build() {
        return new AutoSequence()
            .driveStraight(0.8).waitUntilTime(1.0)
            .driveStraight(-0.8).waitUntilTime(2.0)
            .stop()
            .build();
    }
}
```

| Part | Means |
|---|---|
| `@Autonomous(name = "...")` | Lists it in the Driver Station's autonomous drop-down. No other registering needed. |
| `extends AutoOpMode` | It's an auto routine. `build()` runs when the robot is enabled. |
| `new AutoSequence()` | Start an empty list of steps |
| `.driveStraight(0.8)` ... | Each `.step()` adds one step, in order, top to bottom |
| `.build()` | Turn the list into the command the robot runs |

Writing one step per line, each starting with `.`, is the **builder pattern**: it reads like a to-do list.

### Drive steps and wait steps

A **drive step** (`driveStraight`, `followLine`) starts the robot moving and **keeps it moving until the next wait step finishes**:

```java
.driveStraight(0.8).waitUntilTime(1.0)      // drive at 0.8 until the auto clock reads 1 s
```

A **wait step** on its own just waits:

```java
.waitSeconds(2.0)                            // sit still for 2 seconds
```

**Action steps** (`turnBy`, `turnTo`, `stop`, `armUp`, ...) do one thing and then the next step starts. The full list of steps is in the comment at the top of `TemplateAuto.java`.

| Step | Does |
|---|---|
| `.driveStraight(speed)` | Drive forward (negative = backward), holding a straight line |
| `.waitSeconds(s)` | Wait this many seconds |
| `.waitUntilTime(s)` | Wait until this many seconds since auto started |
| `.turnBy(degrees)` | Turn in place: **+ is left**, − is right |
| `.armUp()`, `.armDown()`, `.armTo(degrees)` | Move the arm |
| `.stop()` | Motors to 0 |

### Mistakes are caught before the robot moves

If a drive step has no wait step after it, the robot would drive forever. `build()` refuses, and **your build fails** with a message saying what to fix. Every auto is built on every build (`AutoRoutinesTest`), so a broken auto never reaches the robot.

---

## Core

### 1. Run the example 🤖

Run **Forward and Back** on the XRP. Watch it, and match each line of `build()` to what the robot does.

### 2. Fill in the template

Open `auto/routines/TemplateAuto.java`. **Keep its name** (the Lesson 8 check looks for it). In `build()`, replace the TODO with steps that:

1. drive forward at 0.6 for 1 second,
2. turn **left** 90°,
3. raise the arm, then lower it,
4. stop.

Then update the comment above `build()` so it lists your steps.

### 3. Check your work

```
.\gradlew lessonTest --tests "*Lesson08*"
```

The check runs your auto in simulated time and makes sure it makes the robot do something, and finishes by itself.

### 4. Run it on the robot 🤖

Pick **My Auto (Template)** as the autonomous mode, place the robot with room around it, and **Enable**.

- Did it turn **left**? (+90 is left.)
- Did it go straight, or curve a little?

### 5. Break it on purpose

Delete the wait step after your `driveStraight` and build (`.\gradlew build`). Read the error message. Put it back.

### 6. Commit

```
git add -A
git commit -m "Lesson 8: first auto from the template"
git push
```

---

## Stretch

1. **Your own auto.** Copy `TemplateAuto.java` to a new file, e.g. `BoxDanceAuto.java`. Rename the class to match the file, change `@Autonomous(name = ...)`, and write a short routine of your own. It shows up in the Driver Station by itself.
2. **`waitUntilTime` vs `waitSeconds`.** Rewrite Forward and Back's timing with `waitSeconds` instead. Which numbers change? When would each be more useful in a 15-second match?
3. **Celebrate.** Add `.celebrate()` at the end of your auto. Where is it defined? (Look in `RobotBehaviors.java`.)

## Check your work

- [ ] TemplateAuto drives, turns left, moves the arm and stops
- [ ] The comment above `build()` lists your steps
- [ ] `lessonTest` for Lesson 8 says **PASSED**
- [ ] It ran on the robot
- [ ] You committed and pushed

**Mentor checkpoint:** show a mentor the error message from step 5 and explain what it means.

<details>
<summary>Stuck? Hint 1: how do I drive for 1 second?</summary>

A drive step, then a wait step that decides when it ends:
```java
.driveStraight(0.6).waitSeconds(1.0)
```
</details>

<details>
<summary>Stuck? Hint 2: it turned right</summary>

`turnBy(90)` is left and `turnBy(-90)` is right, because angles count **counterclockwise**, the same as in math class.
</details>

<details>
<summary>Stuck? Hint 3: the check says it's still running after 30 s</summary>

Some drive step never ends. Every `driveStraight(...)` needs a wait step right after it.
</details>

---

**Finished?** Compare with the [Lesson 8 solution](Lesson-08-Solution). Next: [Lesson 9: Driving a Distance](Lesson-09-Driving-a-Distance)
