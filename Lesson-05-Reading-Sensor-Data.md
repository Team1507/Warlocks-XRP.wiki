# Lesson 5: Reading Sensor Data

⏱️ about 45 minutes · 🤖 robot needed

## What you'll learn

- How the robot program runs: the **20 ms loop** and `periodic()`
- **Logging** values and watching them live in **AdvantageScope**
- **Calibrating** a sensor: measuring what it really reads, and choosing a threshold from your measurements
- **Alerts** with `warnIf`, which tell the driver about a problem

## Why this matters

When a mechanism misbehaves in season, the first question is always *"what did the sensor actually read?"* Logs answer it. And every sensor needs calibrating: the robot's line sensor reads your floor differently from someone else's, the same way a game piece sensor on the competition robot reads each game piece a little differently. Guessing a threshold works until it doesn't; measuring it works.

---

## The idea

### The robot loop

The robot program doesn't run top to bottom once. It runs a **loop, 50 times a second** (every 20 ms). Each time around, every subsystem's `periodic()` method runs, then the commands. So anything in `periodic()` happens **every 20 ms**, forever, while the program runs, even when the robot is disabled.

That makes `periodic()` the right place to read sensors and record what they say.

### Logging

```java
log("RangeMeters", getRangeMeters());
```

`log(name, value)` records a value under the subsystem's name: this one shows up as `Telemetry/Sensors/RangeMeters`. It's live (you can watch it change) and it's saved to a log file in the project's `logs/` folder, so you can look back after a run. Name logged values like constants: what it is, plus its unit.

### Alerts

```java
warnIf(condition, "message");
```

While `condition` is true, a yellow alert shows on the dashboard, and the message prints in the Driver Station the moment it turns on. When the condition becomes false, the alert clears by itself. Because it's in `periodic()`, it's checked every 20 ms.

### Calibration

A **threshold** is the line between "yes" and "no": `LINE_THRESHOLD = 0.7` means "above 0.7 counts as black". Where should it be? **Halfway between** the darkest thing that should be "no" (your floor, painter's tape) and the lightest thing that should be "yes" (the black tape). That gives the most room for error on both sides.

---

## Core

### 1. Log your answers

Open `subsystems/Sensors.java` and find `periodic()`. It already logs the three raw readings. Below them, at the **LESSON 5** comment, log the answers from your Lesson 3 and 4 methods:

```java
log("ObjectClose", isObjectClose());
```

Do the same for `getRangeZone()`, `isLeftOnLine()`, `isRightOnLine()` and `isOnMarker()`. Pick clear names.

### 2. Watch them live 🤖

1. Turn on the XRP, join its Wi-Fi, and **Simulate Robot Code**. You don't need to enable it.
2. Open **AdvantageScope** (from the WPILib 2027 tools). Choose **File → Connect to Simulator**.
3. In the list on the left, open `Telemetry` → `Sensors`. Drag `RangeMeters` and your new values onto the graph.

### 3. Test the ultrasonic sensor

Move your hand (or a book) slowly toward the front of the robot. Watch `RangeMeters`, your zone and `ObjectClose` change.

- [ ] Far away, the zone says FAR
- [ ] Around 20 cm, it says NEAR
- [ ] At 15 cm and closer, `ObjectClose` turns true
- [ ] Under 5 cm, it says TOO_CLOSE

If one doesn't, that's a bug in your Lesson 3 code (or a wrong guess about what the sensor reads). Find out which.

### 4. Calibrate the line sensors

Put the robot on your course (or a piece of the same floor and tape). For each surface, slide the robot so **both** sensors are over it, and write down what `LeftReflectance` and `RightReflectance` read:

| Surface | Left | Right |
|---|---|---|
| Bare floor | | |
| Painter's tape (blue marks) | | |
| Black tape | | |
| **Centered on the line** (robot straddling it, as when following) | | |

Now choose your threshold:
1. **Highest** reading that should NOT be black (floor, painter's tape): ______
2. **Lowest** reading that should be black (black tape): ______
3. Halfway between them: ______

Open `Constants.java`, find `LINE_THRESHOLD` in `kSensors`, and set it to your number. Simulate again and slide the robot across the tape: `LeftOnLine` should turn true exactly over the tape, and false over everything else.

> Write down the "centered on the line" row. **If both sensors read black when the robot is centered on the line**, tell a mentor: it matters in Lesson 11, where `isOnMarker()` is how the robot knows it has reached the finish.

### 5. Add an alert

In `periodic()`, add a `warnIf` that's on while something is **too close** to the rangefinder. Use your Lesson 3 method, and write a message a driver would understand.

Test it: hold your hand very close to the sensor. The message appears in the Driver Station. Move your hand away: the alert clears.

### 6. Check your work

This lesson's check is **you**, testing it on the robot:
- [ ] All five values show up in AdvantageScope and change when they should
- [ ] Your calibration table is filled in, and `LINE_THRESHOLD` is set from it
- [ ] `LeftOnLine` / `RightOnLine` are true over black tape and false everywhere else on your course
- [ ] Your alert turns on when something is too close, and clears by itself
- [ ] The Lesson 4 check still passes: `.\gradlew lessonTest --tests "*Lesson04*"`

### 7. Commit

```
git add -A
git commit -m "Lesson 5: log sensor answers, calibrate line threshold to 0.xx, too-close alert"
git push
```

Put your threshold in the commit message: anyone reading the history can see what you measured.

---

## Stretch

1. **How fast is the loop really?** Find `Telemetry/Robot/LoopPeriodMs`. What does it usually read? Does it ever jump?
2. **Range limits.** How close can something be before the rangefinder gives a wrong reading? How far can it see your hand? A book? A wall?
3. **A second alert.** Add a `warnIf` for something else a driver should know, e.g. both line sensors on black for more than a moment.
4. **Recalibrate somewhere else.** Try a different floor or table. Would your threshold still work? What would a team do at a competition with a new floor?

**Mentor checkpoint:** show a mentor your calibration table and explain how you chose the threshold.

<details>
<summary>Stuck? Hint 1: AdvantageScope doesn't show anything</summary>

The robot program must be running (**Simulate Robot Code**), and AdvantageScope must be connected to the **simulator** (not to a robot address). Values only appear after the program has logged them at least once.
</details>

<details>
<summary>Stuck? Hint 2: what goes inside warnIf?</summary>

The condition is anything true/false. Your Lesson 3 method already answers "how close":
```java
warnIf(getRangeZone().equals("TOO_CLOSE"), "...");
```
(Strings are compared with `.equals(...)`, not `==`.)
</details>

<details>
<summary>Stuck? Hint 3: the floor and the tape read almost the same</summary>

Check the robot isn't tilted, and that the tape is really black electrical tape (some "black" tapes are shiny and reflect). Try a mentor's tape, and ask for help before picking a threshold.
</details>

---

**Finished?** Compare with the [Lesson 5 solution](Lesson-05-Solution). Next: [Lesson 6: Commands](Lesson-06-Commands)
