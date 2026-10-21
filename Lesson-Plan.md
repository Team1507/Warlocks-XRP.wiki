# Lesson Plan (for mentors)

**Goal:** students learn basic Java and how to program an FRC robot, the way they'll work in season: **they write the subsystem logic (sensors, mechanism commands) and the autos**, on top of base code mentors provide (here: the drivetrain, AutoSequence, the framework; in season: 1507Base and its swerve). No drivetrain internals, feedback control, vision or AI here; those are for advanced students on the FRC robot.

**The course ends in a [Final Project](Final-Project):** one auto that drives the [course](The-Course) using the encoders, the ultrasonic sensor and the line sensors. Every lesson adds a tool the project needs.

## The lessons

| # | Lesson | Java idea | What students write (XRP) | Same skill in season | Check |
|---|---|---|---|---|---|
| | **Part 1: Java basics, with the sensors** | | | | |
| 1 ✅ | Getting Started | Tools, git, Strings | `Robot.PROGRAMMER_NAME` | Branches, commits, builds | auto |
| 2 ✅ | Variables and Math | Types, constants, units | `Drivetrain.METERS_PER_COUNT` | Constants, unit conversions | auto |
| 3 | Decisions | `if` / `else if` / `else` | **Ultrasonic:** `Sensors.isObjectClose()`, `getRangeZone()` | "Do we have a game piece?" | auto |
| 4 | Methods and Booleans | Parameters, returns, `&&` `\|\|` `!` | **Reflectance:** `isLeftOnLine()`, `isRightOnLine()`, `isOnLine()`, `isOnMarker()` | Subsystem getters | auto |
| 5 | Reading Sensor Data | `periodic()`, `log()`, alerts | Log the sensors; **calibrate** the line threshold on your course; a `warnIf` | Debugging a mechanism from logs | self-check with the sensor |
| | **Part 2: Programming the robot** | | | | |
| 6 | Commands | `while`, lambdas, `yield()` | `Arm.wave(times)` | Intake / arm commands | auto |
| 7 | Buttons and Teleop | Triggers, `onTrue` / `whileTrue` | Bind their commands to buttons | Operator controls | auto |
| 8 | Autonomous Routines | Sequences, the builder | Fill in TemplateAuto (drive by time, arm steps) | Auto routines | auto (builds) |
| | **Part 3: Driving with sensors** | | | | |
| 9 | Driving a Distance | Using a measured value | Autos with `waitUntilDistance`; measure and correct | Driving a set distance | mini challenges |
| 10 | Using the Ultrasonic Sensor | Conditions as lambdas | `.waitUntil(() -> robot.sensors.isObjectClose())` | Waiting on a sensor in auto | mini challenges |
| 11 | Following a Line | Decisions in a loop | Their own line follower: if left sees tape, steer left... | Sensor-driven commands | auto + mini challenges |
| ⭐ | **Final Project** | Putting it together | One auto for the whole course | A full auto | course run (pass + 100 bonus) |
| | **Optional / advanced** | | | | |
| + | Robot Behaviors | Combining commands | A drivetrain + arm behavior, used in teleop and auto | "Score", "pick up" | auto |
| + | Build a Subsystem | A class end to end | `OnBoard` (LED + button) from the template | Building a season subsystem | auto + mentor review |

## Timeline (1 hour a week, 2 robots)

- Lessons 1–8: one per week.
- Lessons 9–11: one per week, robot-heavy. Run the mini challenges on separate small setups so both robots are busy (see [The Course](The-Course)).
- Final project: 1–2 sessions.
- That's about 12–13 weeks for the core path. **If time is short:** merge 6 and 7 (Commands + Buttons) into one session, and skip the optional lessons. Lessons 3, 4, 8 and 9–11 are the ones the project needs.
- **Students with experience:** Lesson 1, then try Lessons 2–4's checks cold; skip any lesson whose check passes in about 10 minutes.

## Design rules

1. **Placeholders are wrong but safe.** Each stub builds and keeps the robot running, just badly in a way students can see (Lesson 2's distance stops early; Lesson 11's line follower drives straight past the curve).
2. **Safety code is never stubbed:** arm angle limits, stopping motors when a command is canceled, the failsafe, turn time limits.
3. **A stub breaks only what its lesson is about**, so a skipped or unfinished lesson doesn't break a later one.
4. **Skipping a lesson:** each solution page ends with a block you can paste in so later lessons and the project still work.
5. **Students call the drivetrain; they don't write it.** `driveStraight`, `turnBy`, `stop`... are given, like swerve in 1507Base. The line follower (Lesson 11) is the one place they make driving decisions, and it's only `if`/`else`.

## Code changes still to make (as each lesson is built)

| Lesson | Change |
|---|---|
| 3 | Add `kSensors.CLOSE_METERS`; stub `Sensors.isObjectClose()` and a new `getRangeZone()` |
| 4 | Stub `Sensors.isLeftOnLine()` / `isRightOnLine()` / `isOnLine()` / `isOnMarker()` (currently pre-written) |
| 5 | Lesson check is self-check; no stub beyond the threshold constant |
| 6 | Stub `Arm.wave(times)` |
| 7 | Lesson check presses simulated gamepad buttons and checks the command runs |
| 8 | TemplateAuto is already the stub |
| 10 | Add `AutoSequence.waitUntil(condition)`; remove the pre-written `waitUntilRange` / `waitUntilMarker` steps |
| 11 | Replace Drivetrain's PID `followLine` with a student stub in `RobotBehaviors`; the PID version goes on the solution page as "the advanced version" |
| Project | A test that every student's course auto builds (already covered by AutoRoutinesTest) |

## Status

| Lesson | Wiki page | Solution | Code stub + check |
|---|---|---|---|
| 1, 2 | ✅ | ✅ | ✅ |
| Course, Final Project | ✅ | — | — |
| 3–11, optional | 🚧 placeholder | — | — |
