# Lesson 6: Commands

⏱️ about 45 minutes · 🤖 robot in Lesson 7

## What you'll learn

- What a **command** is, and why robots use them instead of plain methods
- Writing a Commands v3 command: `run(coroutine -> { ... })` and `.named(...)`
- **Loops** (`for` and `while`), and **`coroutine.await(...)`**: running another command and waiting for it
- Why a loop in a command must **give control back** every loop (`yield`)

## Why this matters

Almost everything a robot *does* is a command: run the intake, move the arm to the top, shoot. In season, students write these for every subsystem. And the same rules apply there: a command must never hold up the robot loop, and every command needs a clear name so the logs say what the robot was doing.

---

## The idea

### Methods vs. commands

A **method** like `arm.setAngle(90)` happens instantly and is over. But moving an arm **takes time**: the servo needs about half a second to get there. A **command** is an action that takes time. It starts, keeps going across many 20 ms loops, and then ends (or gets interrupted).

A command also says which **subsystem** it uses. Only one command can use the arm at a time, so if the driver presses "arm down" while "arm up" is running, the new command takes over instead of the two fighting.

### Writing one (Commands v3)

Look at `goTo` in `subsystems/Arm.java`:

```java
public Command goTo(double degrees) {
    return run(coroutine -> {
        setAngle(degrees);
        coroutine.wait(Seconds.of(kArm.MOVE_SECONDS));
    }).named("Arm.goTo");
}
```

| Part | Means |
|---|---|
| `run(coroutine -> { ... })` | A command that uses **this** subsystem (the arm). The code inside runs top to bottom, over as many loops as it needs. |
| `coroutine.wait(...)` | Wait this long, letting the rest of the robot keep running meanwhile |
| `.named("Arm.goTo")` | Its name in the logs. **Every command needs one**: `"Subsystem.action"`. |

`coroutine -> { ... }` is a **lambda**: a piece of code handed to `run`, to be run later by the command system.

### Waiting for another command

`up()` and `down()` are commands too. Inside a command, `coroutine.await(...)` starts another command and waits until it finishes:

```java
coroutine.await(up());     // arm goes up; wait until it's there
coroutine.await(down());   // then down; wait again
```

### Loops

A `for` loop repeats a block a set number of times:

```java
for (int i = 0; i < 3; i++) {
    // runs 3 times: i = 0, 1, 2
}
```

A `while` loop repeats as long as a condition is true:

```java
while (!isDone()) {
    // runs until isDone() is true
}
```

### The one rule: give control back

The robot loop runs every subsystem and every command, **one after another, 50 times a second**. A command doesn't get its own computer. It gets a turn. When it's waiting (`wait`, `await`, `waitUntil`), it hands its turn back automatically. But a loop that just spins:

```java
while (true) {
    setAngle(90);      // never waits, never gives the turn back!
}
```

never gives control back, and **the whole robot program freezes**: no other commands, no logging, and the robot ignores the gamepad. A loop that has nothing to wait for must call `coroutine.yield()` each time around ("my turn is done, come back next loop"). That's why every loop in this project either waits on something or calls `yield()`.

---

## Core

### 1. Find the code

In `subsystems/Arm.java`, find the **LESSON 6** placeholder:

```java
public Command wave(int times) {
    return run(coroutine -> {
        // LESSON 6: TODO ...
    }).named("Arm.wave");
}
```

### 2. Write `wave(times)`

Inside the `run(coroutine -> { ... })`, write a loop that runs `times` times. Each time: move the arm up **and wait for it**, then down **and wait for it**. Use `up()`, `down()` and `coroutine.await(...)`.

### 3. Check your work

```
.\gradlew lessonTest --tests "*Lesson06*"
```

The check runs `wave(2)` loop by loop and watches the arm. It must go up twice and down twice, take long enough for a real servo, and then finish by itself.

You'll try it on the robot in Lesson 7, once it has a button.

### 4. Commit

```
git add -A
git commit -m "Lesson 6: arm wave command"
git push
```

---

## Stretch

1. **A pause between waves.** Add a second parameter: `wave(int times, double pauseSeconds)`, which waits between each wave with `coroutine.wait(Seconds.of(pauseSeconds))`. Keep the original `wave(int times)` too. (Two methods with the same name and different parameters is called **overloading**.)
2. **Rewrite it with `while`.** Use a counter variable that goes up each time. Which version is easier to read?
3. **See the freeze (simulation only, XRP turned off).** Add a test command with `while (true) { }` and no `yield()`, bind it to a button (Lesson 7), and press it. What happens to the Sim GUI? To `Telemetry/Robot/LoopPeriodMs`? Then delete it. **Never do this with the robot on**: a frozen program can't stop the motors.

## Check your work

- [ ] `wave(times)` uses a loop, `up()`, `down()` and `coroutine.await(...)`
- [ ] `lessonTest` for Lesson 6 says **PASSED**
- [ ] You can explain why a loop without `yield()` (or a wait) freezes the robot
- [ ] You committed and pushed

**Mentor checkpoint:** explain to a mentor, in your own words, what `coroutine.await(up())` does that `up()` alone doesn't.

<details>
<summary>Stuck? Hint 1: what does the loop look like?</summary>

```java
for (int i = 0; i < times; i++) {
    // two lines here: up, then down
}
```
</details>

<details>
<summary>Stuck? Hint 2: the check says it was "too fast for a real servo"</summary>

You moved the arm without waiting. `setAngle(...)` or plain `up();` doesn't wait. Wrap each move in `coroutine.await(...)`.
</details>

<details>
<summary>Stuck? Hint 3: the arm only goes up once</summary>

Check your loop counts from 0 up to (not including) `times`, and that both moves are **inside** the loop's `{ }`.
</details>

---

**Finished?** Compare with the [Lesson 6 solution](Lesson-06-Solution). Next: [Lesson 7: Buttons and Teleop](Lesson-07-Buttons-and-Teleop)
