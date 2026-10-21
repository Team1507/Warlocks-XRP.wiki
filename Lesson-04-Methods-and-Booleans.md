# Lesson 4: Methods and Booleans

⏱️ about 45 minutes · 🤖 robot optional

## What you'll learn

- How the **reflectance (line) sensors** see black tape
- How a **method** is built: name, **parameters**, **return type**, and how to **call** one from another
- Combining true/false answers with **`&&`** (and), **`||`** (or) and **`!`** (not)

## Why this matters

Robot code is made of small methods that each answer one question, built on top of each other: *is this sensor on black?* → *is the left side on the line?* → *are we on the finish marker?* Writing it that way means each piece is simple, and when something's wrong, you know where to look. Every subsystem you write in season works like this. And in Lesson 11, your line follower is built from the methods you write today.

---

## The idea

### The reflectance sensors

Under the front of the XRP are two small **reflectance** sensors, left and right. Each one shines invisible (infrared) light at the floor and measures how much bounces back. White reflects a lot; black tape soaks it up. The sensor gives a number from **0.0 (white)** to **1.0 (black)**.

Depending on where the line is under the robot, the two sensors can tell you:

| Left sensor | Right sensor | Where's the line? |
|---|---|---|
| black | black | under the robot's middle (or it's the wide finish marker) |
| black | white | to the **left** |
| white | black | to the **right** |
| white | white | lost it! |

### What a method is made of

```java
public boolean isBlack(double reflectanceValue) {
    return reflectanceValue > LINE_THRESHOLD;
}
```

| Part | Here | Means |
|---|---|---|
| return type | `boolean` | what kind of answer it gives back (`void` = no answer) |
| name | `isBlack` | a question, so it starts with `is` |
| parameter | `double reflectanceValue` | information you hand it each time you call it |
| body | `{ return ...; }` | the code that works out the answer |

**Calling** a method runs it. You give it an **argument**, a value for the parameter:

```java
isBlack(0.9)                     // true: 0.9 is above the threshold
isBlack(getLeftReflectance())    // asks about whatever the left sensor reads right now
```

That second line is the key idea: **one method, reused for both sensors**, instead of writing the same comparison twice.

### Combining booleans

| Java | Read it as | True when |
|---|---|---|
| `a && b` | a **and** b | both are true |
| `a \|\| b` | a **or** b | at least one is true |
| `!a` | **not** a | a is false |

| `a` | `b` | `a && b` | `a \|\| b` |
|---|---|---|---|
| true | true | **true** | **true** |
| true | false | false | **true** |
| false | true | false | **true** |
| false | false | false | false |

(The `|` key is above Enter, with Shift.)

---

## Core

### 1. Find the code

Open `subsystems/Sensors.java` and find the **LESSON 4** section. There are five methods to write, each answering one question. Write them **in order**: each one uses the ones before it.

### 2. `isBlack(double reflectanceValue)`

True when `reflectanceValue` is **above** `LINE_THRESHOLD` (0.7, in `Constants.kSensors`). One line, like Lesson 3's `isObjectClose()`.

### 3. `isLeftOnLine()` and `isRightOnLine()`

True when that sensor is over black. **Don't** compare with `LINE_THRESHOLD` again: call `isBlack(...)` with the sensor's reading.

> **Why reuse `isBlack`?** In Lesson 5 you'll change how "black" is decided (the threshold). If the comparison is in one place, you change it once and every method follows.

### 4. `isOnLine()` and `isOnMarker()`

- `isOnLine()`: true if **either** sensor is on the line. Which operator means "either"?
- `isOnMarker()`: true if **both** sensors are on black (the wide crossbar at the end of a line). Which operator means "both"?

Build them from `isLeftOnLine()` and `isRightOnLine()`.

### 5. Check your work

```
.\gradlew lessonTest --tests "*Lesson04*"
```

The check pretends each sensor sees white or black, in every combination, and checks all five methods.

### 6. See it on the robot 🤖 (optional)

Simulate with the XRP connected (don't enable it). In AdvantageScope, watch `Telemetry/Sensors/LeftReflectance` and `RightReflectance`. Slide the robot slowly by hand across a piece of black tape.
- What do they read on the floor? On the tape? Halfway?
- Is 0.7 a good threshold for your floor? (Lesson 5 is all about this.)

### 7. Commit

```
git add -A
git commit -m "Lesson 4: line sensor methods"
git push
```

---

## Stretch

1. **`isLost()`.** Add a method that's true when **neither** sensor sees the line. Write it two ways: with `!` and `||`, then with `!` and `&&`. Do both give the same answers? (This is called De Morgan's law.)
2. **`isLineLeftOfCenter()`.** True when only the left sensor sees the line. You'll need `&&` and `!`. (You'll use exactly this idea in Lesson 11.)
3. **Parameters can have any name.** In `isBlack`, rename `reflectanceValue` to `x`. Does it still work? Why is `reflectanceValue` the better name? Change it back.

## Check your work

- [ ] All five methods are written, and `isLeftOnLine()` / `isRightOnLine()` call `isBlack(...)`
- [ ] `isOnLine()` and `isOnMarker()` are built from `isLeftOnLine()` and `isRightOnLine()`
- [ ] `lessonTest` for Lesson 4 says **PASSED** (all five tests)
- [ ] You committed and pushed, and GitHub shows ✅

**Mentor checkpoint:** tell a mentor which operator you used for `isOnLine()` and which for `isOnMarker()`, and why.

<details>
<summary>Stuck? Hint 1: how do I call isBlack with the left sensor?</summary>

Put the sensor reading inside the parentheses:
```java
return isBlack(getLeftReflectance());
```
</details>

<details>
<summary>Stuck? Hint 2: isOnLine and isOnMarker give the same answers</summary>

Check your operators. "Either one" is `||`; "both" is `&&`. The check's message says which combination of sensors gave the wrong answer; work it out on paper with the table above.
</details>

<details>
<summary>Stuck? Hint 3: "cannot find symbol: LINE_THRESHOLD"</summary>

It's in `Constants.kSensors`, and `Sensors.java` already imports it at the top (`import static ...kSensors.*;`). Check the spelling: all capitals, with underscores.
</details>

---

**Finished?** Compare with the [Lesson 4 solution](Lesson-04-Solution). Next: [Lesson 5: Reading Sensor Data](Lesson-05-Reading-Sensor-Data)
