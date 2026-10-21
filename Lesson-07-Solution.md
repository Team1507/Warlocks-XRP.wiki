# Lesson 7: Solution

[← Back to Lesson 7](Lesson-07-Buttons-and-Teleop)

> Only look at this after you've finished Lesson 7, or really tried and talked to a mentor.

## The code

In `src/main/java/org/team1507/robot/teleop/DriverTeleop.java`, under "Your buttons":

```java
robot.driver.faceRight().onTrue(robot.arm.wave(3));
robot.driver.faceLeft().onTrue(robot.arm.goTo(90));
```

## Why it works

- `faceRight()` is the B button's **trigger**. `onTrue(...)` starts the command once each time the button goes from not-pressed to pressed.
- The command is made **once**, when the Driver teleop is picked, and the same command starts every time you press the button. That's why it's `robot.arm.wave(3)` here, not inside some method that runs every loop.
- Pressing a bumper during the wave starts a new arm command. Only one command can use the arm, so the newest one wins and the wave is interrupted. That's how the driver stays in control.
- The failsafe (Back) requires every subsystem at the highest priority, so it interrupts everything.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Line outside the constructor | Build error, or the binding never happens | Put it inside `DriverTeleop(Robot robot) { ... }` |
| `faceDown()` for B | A does it instead (and fights celebrate) | B is `faceRight()` |
| `whileTrue` for the wave | The wave stops when you let go | Use `onTrue` for "press once" |
| `robot.arm.wave` without `(3)` | Build error | A method call needs its parentheses and arguments |

## Stretch answers

1. With `whileTrue(robot.arm.up())`, releasing Y cancels the command, but the arm **stays up**. The arm's default command is "idle": leave the servo where it is. To lower it on release, also bind `faceUp().onFalse(robot.arm.down())`.
2. If a toggled command finishes by itself, the next press starts it again (it's already off).
3. Any well-explained choice is right. Common ones: the most-used action on the easiest button to reach (a bumper or A), and nothing dangerous on a button that's easy to bump by accident.

## Skipped this lesson?

Paste **The code** above into `DriverTeleop.java` under "Your buttons".

---

Next: [Lesson 8: Autonomous Routines](Lesson-08-Autonomous-Routines)
