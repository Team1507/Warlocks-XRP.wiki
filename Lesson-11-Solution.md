# Lesson 11: Solution

[← Back to Lesson 11](Lesson-11-Following-a-Line)

> Only look at this after you've finished Lesson 11, or really tried and talked to a mentor.

## The line follower

In `src/main/java/org/team1507/robot/RobotBehaviors.java`, inside `followLine`:

```java
/** How much slower the inside wheel goes when steering (tune on the robot). */
private static final double STEER_FRACTION = 0.5;

public static Command followLine(Robot robot, double speed) {
    return Command.requiring(robot.drivetrain).executing(coroutine -> {
        while (true) {
            boolean left = robot.sensors.isLeftOnLine();
            boolean right = robot.sensors.isRightOnLine();
            if (left && !right) {
                robot.drivetrain.tankDriveLinear(speed * STEER_FRACTION, speed);   // line is left: steer left
            } else if (right && !left) {
                robot.drivetrain.tankDriveLinear(speed, speed * STEER_FRACTION);   // line is right: steer right
            } else {
                robot.drivetrain.tankDriveLinear(speed, speed);                    // centered (or lost): straight
            }
            coroutine.yield();
        }
    }).whenCanceled(robot.drivetrain::stopMotors).named("FollowLine");
}
```

(`STEER_FRACTION` goes with the other constants at the top of the class.)

## Line Sprint

```java
return new AutoSequence()
    .followLine(0.5).waitUntil(() -> AutoBuilder.robot.sensors.isOnMarker())
    .stop()
    .build();
```

## Find the Line

```java
return new AutoSequence()
    .driveStraight(0.5).waitUntil(() -> AutoBuilder.robot.sensors.isOnLine())
    .followLine(0.5).waitUntil(() -> AutoBuilder.robot.sensors.isOnMarker())
    .stop()
    .build();
```

## Why it works

- Every loop (20 ms) it reads the sensors again, so it corrects as soon as the line moves to one side.
- Making the **inside** wheel slower curves the robot back toward the line. Both wheels keep moving forward, so the robot never stops to steer.
- `coroutine.yield()` gives the rest of the robot its turn each loop. Without it, the robot program freezes.
- `whenCanceled(...)` stops the motors when the wait step ends the follower. That's provided for you, because forgetting it would leave the motors running.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Slower wheel on the wrong side | Steers away from the line | The robot curves toward the slower wheel |
| Deleted `coroutine.yield()` | Robot program freezes | Keep it at the end of the loop |
| `STEER_FRACTION` too small (e.g. 0.1) | Slow wheel doesn't turn; robot jerks | The XRP's motors need some power to move at all |
| Checked `left` before `left && !right` | "Both on" steers left | Check the one-sided cases with `&& !` |

## The advanced version

The 2026 XRP code followed the line with a **PID controller**: instead of "steer or don't", it steered by an amount based on how far off the line it was. It's smoother and faster, but harder to tune. It's here for students who want to compare:

```java
// import org.wpilib.math.controller.PIDController;
PIDController linePid = new PIDController(0.5, 0.0, 0.05);
double base = Math.max(0.4, Math.abs(speed));
while (true) {
    double error = robot.sensors.getRightReflectance() - robot.sensors.getLeftReflectance();
    double correction = linePid.calculate(error, 0.0);
    double left  = Math.min(1.0, base + Math.max(0,  correction));
    double right = Math.min(1.0, base + Math.max(0, -correction));
    robot.drivetrain.tankDriveLinear(left, right);
    coroutine.yield();
}
```

It speeds up the outside wheel instead of slowing the inside one, so neither wheel drops below `base`. Feedback control like this is an advanced topic, covered on the competition robot.

## Skipped this lesson?

Paste **The line follower** above into `RobotBehaviors.java`, replacing the placeholder `followLine`, and run the Lesson 11 check. The final project needs it.

---

Next: **[Final Project: The Course](Final-Project)**
