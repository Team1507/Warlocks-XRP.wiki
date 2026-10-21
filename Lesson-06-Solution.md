# Lesson 6: Solution

[← Back to Lesson 6](Lesson-06-Commands)

> Only look at this after you've finished Lesson 6, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/subsystems/Arm.java`:

```java
public Command wave(int times) {
    return run(coroutine -> {
        for (int i = 0; i < times; i++) {
            coroutine.await(up());
            coroutine.await(down());
        }
    }).named("Arm.wave");
}
```

## Why it works

- `run(...)` makes a command that uses the arm, so no other command uses the arm at the same time. (A newer arm command can still take over; see Lesson 7.)
- `up()` and `down()` each return a **command** (they don't move the arm by themselves). `coroutine.await(...)` starts that command and waits until it ends: about half a second, the time `goTo` waits for the servo.
- While it waits, the command gives its turn back, so the rest of the robot keeps running every 20 ms. That's why this loop doesn't need `yield()`: every pass through it waits.
- When the loop ends, the code inside `run` ends, and so does the command.

## Common mistakes

| Mistake | Result | Why |
|---|---|---|
| `up(); down();` without `await` | Nothing happens | That only *makes* the commands; nobody runs them |
| `setAngle(UP_DEG); setAngle(DOWN_DEG);` | Check says "too fast" | No waiting: the arm is told up and down in the same instant |
| `i <= times` | One wave too many | Counting from 0, `< times` runs exactly `times` times |
| Forgot `.named(...)` | Build error | Commands v3 requires a name |

## Stretch answers

1. ```java
   public Command wave(int times, double pauseSeconds) {
       return run(coroutine -> {
           for (int i = 0; i < times; i++) {
               coroutine.await(up());
               coroutine.await(down());
               coroutine.wait(Seconds.of(pauseSeconds));
           }
       }).named("Arm.wave");
   }
   ```
2. ```java
   int count = 0;
   while (count < times) {
       coroutine.await(up());
       coroutine.await(down());
       count++;
   }
   ```
   Most people find the `for` loop easier for "do this N times"; `while` is better for "keep going until something happens".
3. The Sim GUI stops updating, logging stops, and the Driver Station can't do anything with the robot. Nothing else gets a turn until the program is stopped.

## Skipped this lesson?

Paste **The code** above into `Arm.java`, replacing the placeholder `wave` method. Lesson 7's B button uses it.

---

Next: [Lesson 7: Buttons and Teleop](Lesson-07-Buttons-and-Teleop)
