# Lesson 7: Buttons and Teleop

⏱️ about 40 minutes · 🤖 robot needed for step 4

## What you'll learn

- What **teleop** is, and how the Driver Station picks it (**OpModes**)
- **Triggers**: connecting a gamepad button to a command
- The difference between **`onTrue`**, **`whileTrue`** and **`toggleOnTrue`**

## Why this matters

In season, the driver and operator control the robot through button bindings: hold a button to run the intake, press one to move the arm to the scoring height. Choosing the right kind of binding is what makes a robot easy (or frustrating) to drive. And binding a command you wrote to a button is how you test it on the real robot.

---

## The idea

### Teleop and OpModes

**Teleop** is the part of a match where people drive. In 2027, each mode is its own class that the Driver Station lists in its drop-downs. Our teleop is `teleop/DriverTeleop.java`, shown as **"Driver"**. Its constructor runs when you pick "Driver" in the Driver Station, and that's where the buttons are connected.

### Triggers

```java
robot.driver.leftBumper().onTrue(robot.arm.up());
```

Read it left to right: *the driver's* **left bumper**, *when it becomes pressed*, *start* `arm.up()`.

`robot.driver` is the gamepad. Buttons are named by **position**, so any gamepad works:

| Method | Button (Xbox layout) |
|---|---|
| `faceDown()` | A (bottom) |
| `faceRight()` | B (right) |
| `faceLeft()` | X (left) |
| `faceUp()` | Y (top) |
| `leftBumper()`, `rightBumper()` | the shoulder buttons |
| `back()`, `start()` | the small middle buttons |

### Kinds of binding

| Binding | Starts the command when... | Stops it when... | Good for |
|---|---|---|---|
| `onTrue(cmd)` | the button is pressed | the command finishes by itself | "do this once": move the arm to a spot |
| `whileTrue(cmd)` | the button is pressed | the button is **released** (or it finishes) | "keep doing this while I hold it": run the intake |
| `toggleOnTrue(cmd)` | pressed | pressed **again** | on/off switches |

**Two commands can't use the arm at once.** If you press "arm down" while the wave is still running, the newest command takes over the arm, and the wave is interrupted.

---

## Core

### 1. Find the code

In `teleop/DriverTeleop.java`, find the **LESSON 7** comment under "Your buttons". Read the bindings above it: driving, the bumpers, A (celebrate).

### 2. Bind two buttons

1. **B** (`faceRight`) waves the arm **3 times** (your Lesson 6 command).
2. **X** (`faceLeft`) moves the arm to **90°** (`arm.goTo(...)`).

Both should be `onTrue`: one press, one action.

### 3. Check your work

```
.\gradlew lessonTest --tests "*Lesson07*"
```

The check sets up the Driver teleop, presses pretend B and X buttons, and checks the right command starts.

### 4. Try it on the robot 🤖

1. Simulate with the XRP connected. Plug in a gamepad and drag it onto **Joystick 0** in the Sim GUI.
2. Pick **Driver** in the Driver Station, and **Enable**.
3. Press B. Press X. Press B, then a bumper while it's still waving. What happens to the wave?
4. Press **Back** (failsafe) during a wave. What happens?

### 5. Commit

```
git add -A
git commit -m "Lesson 7: B waves the arm, X moves it to 90"
git push
```

---

## Stretch

1. **Hold to raise.** Bind Y (`faceUp`) with `whileTrue(robot.arm.up())`. Press and hold it, then let go. Does the arm come back down? Why not? (Hint: what does the arm's default command do?)
2. **A toggle.** Bind something with `toggleOnTrue`. What happens if the command finishes by itself before you press again?
3. **Pick bindings like a driver.** Which buttons would you choose for an operator who has to do three things quickly? Write your choices in a comment above your bindings, with a reason for each.

## Check your work

- [ ] B waves the arm 3 times; X moves it to 90°
- [ ] `lessonTest` for Lesson 7 says **PASSED**
- [ ] You tried both on the robot, and saw what happens when a new command interrupts the wave
- [ ] You committed and pushed

**Mentor checkpoint:** tell a mentor when you'd use `whileTrue` instead of `onTrue`, with a real robot example.

<details>
<summary>Stuck? Hint 1: what does a binding line look like?</summary>

Copy the shape of the bumper lines:
```java
robot.driver.faceRight().onTrue(/* the command */);
```
</details>

<details>
<summary>Stuck? Hint 2: the check says Arm.wave didn't start</summary>

Make sure your line is **inside** the `DriverTeleop(Robot robot) { ... }` constructor, and that you used `faceRight()` for B.
</details>

---

**Finished?** Compare with the [Lesson 7 solution](Lesson-07-Solution). Next: [Lesson 8: Autonomous Routines](Lesson-08-Autonomous-Routines)
