# Lesson 3: Decisions

⏱️ about 45 minutes · 🤖 robot optional

## What you'll learn

- How the **ultrasonic sensor** measures distance
- **Comparisons** (`<`, `<=`, `>`, `>=`, `==`, `!=`) and the true/false answers they give
- Making decisions with **`if` / `else if` / `else`**, and why the order of the checks matters

## Why this matters

A robot is constantly deciding: *is there a game piece in the intake? Is the arm at the top? Is there a wall ahead?* Each of those is a sensor reading compared with a number. In season you'll write exactly these kinds of methods for the robot's subsystems. On the XRP, the final project needs one to know when to stop at the wall.

---

## The idea

### The ultrasonic sensor

The rangefinder on the front of the XRP is an **ultrasonic** sensor. It sends out a click of sound too high for people to hear, and times how long the echo takes to come back, like a bat. The longer the wait, the farther away the thing is.

`getRangeMeters()` in `Sensors.java` gives you that distance in meters. A few things to know:
- It reads **4 m** when nothing is in front of it.
- It sees **flat, hard** things best. Soft or angled things scatter the sound.
- It sees a cone in front of it, not a thin beam, so something off to the side can count.

### Comparisons

A comparison asks a question, and the answer is a `boolean`: `true` or `false`.

| Java | Asks | `5 ? 3` gives |
|---|---|---|
| `a < b` | less than? | `5 < 3` → false |
| `a <= b` | less than or equal? | `5 <= 3` → false |
| `a > b` | greater than? | `5 > 3` → true |
| `a >= b` | greater than or equal? | `5 >= 3` → true |
| `a == b` | equal? (**two** equals signs) | `5 == 3` → false |
| `a != b` | not equal? | `5 != 3` → true |

`=` (one sign) **stores** a value; `==` (two signs) **asks** whether two values are equal. Mixing them up is one of the most common mistakes in programming.

### if / else

```java
if (speed > 0.5) {
    // runs only when the comparison is true
} else {
    // runs only when it's false
}
```

With more than two choices, chain them with `else if`. Java checks them **top to bottom** and runs **only the first one that's true**:

```java
if (score >= 90) {
    grade = "A";
} else if (score >= 80) {
    grade = "B";
} else {
    grade = "C or below";
}
```

A score of 95 is also `>= 80`, but it never gets there: the first check already matched. **Order matters.**

### Returning a decision

A method that answers a yes/no question returns a `boolean`:

```java
public boolean isFast() {
    if (speed > 0.5) {
        return true;
    } else {
        return false;
    }
}
```

`return` hands the answer back and **ends the method right there**.

---

## Core

### 1. Find the code

Open `src/main/java/org/team1507/robot/subsystems/Sensors.java` and find the **LESSON 3** section:

```java
public boolean isObjectClose() {
    // LESSON 3: TODO. Use getRangeMeters() and CLOSE_METERS.
    return false;
}

public String getRangeZone() {
    // LESSON 3: TODO. Use if / else if / else.
    return "TODO";
}
```

Then open `Constants.java` and find `kSensors`. You'll use `CLOSE_METERS` (0.15), `NEAR_METERS` (0.30) and `TOO_CLOSE_METERS` (0.05). They're already imported into `Sensors.java`, so you can use the names directly.

### 2. Write `isObjectClose()`

It should return `true` when something is **15 cm or closer** (`CLOSE_METERS`), and `false` otherwise.

1. Write it with an `if` / `else`, like `isFast()` above.
2. Run the check (step 4). Once it passes, look at the Stretch for a shorter way to write it.

### 3. Write `getRangeZone()`

It returns a `String`, one of three answers:

| Distance | Return |
|---|---|
| closer than `TOO_CLOSE_METERS` (5 cm) | `"TOO_CLOSE"` |
| closer than `NEAR_METERS` (30 cm) | `"NEAR"` |
| anything else | `"FAR"` |

Use `if` / `else if` / `else`. Think about **which check goes first**. (Hint: 3 cm is also closer than 30 cm.)

> **Tip:** call `getRangeMeters()` **once**, at the top, and keep the answer in a variable (`double range = getRangeMeters();`). Then every check uses the same reading, and the code is easier to read.

### 4. Check your work

```
.\gradlew lessonTest --tests "*Lesson03*"
```

The check pretends something is at different distances (3 cm, 10 cm, 25 cm, 50 cm, 3 m...) and checks your answers. Read any FAILED message: it says which distance gave the wrong answer.

### 5. See it on the robot 🤖 (optional)

Simulate with the XRP connected (you don't need to enable it). In AdvantageScope, watch `Telemetry/Sensors/RangeMeters` while you move your hand or a book in front of the sensor.
- What does it read with nothing in front?
- Hold a book 10, 25 and 50 cm away (use a ruler). Does the reading match? Which zone should each one be?
- Try a soft sweater instead of a book. What happens?

(You'll make the robot show your zone directly in Lesson 5.)

### 6. Commit

```
git add -A
git commit -m "Lesson 3: isObjectClose and range zones from the ultrasonic sensor"
git push
```

---

## Stretch

1. **Shorter `isObjectClose()`.** A comparison already *is* true or false, so you can return it directly:
   ```java
   return getRangeMeters() <= CLOSE_METERS;
   ```
   Rewrite yours this way and run the check again. Which version is easier to read?
2. **`<` or `<=`?** At exactly 0.15 m, is the object close? Does your code agree? Which one does `isObjectClose()`'s comment ask for?
3. **Break it on purpose.** Swap the order of your `if` and `else if` in `getRangeZone()` and run the check. Which test fails, and why? Put it back.
4. **`isPathClear()`.** Add a new method that returns `true` when something is **not** close. Can you write it by calling `isObjectClose()`? (Lesson 4 teaches the `!` operator for this.)

## Check your work

- [ ] `isObjectClose()` and `getRangeZone()` are written
- [ ] `getRangeZone()` checks TOO_CLOSE before NEAR
- [ ] `lessonTest` for Lesson 3 says **PASSED** (both tests)
- [ ] You committed and pushed, and GitHub shows ✅

**Mentor checkpoint:** explain to a mentor why the order of the checks in `getRangeZone()` matters.

<details>
<summary>Stuck? Hint 1: how do I compare the distance with CLOSE_METERS?</summary>

`getRangeMeters()` gives you a number. Compare it like any other number:
```java
if (getRangeMeters() <= CLOSE_METERS) {
```
</details>

<details>
<summary>Stuck? Hint 2: "missing return statement"</summary>

Java needs **every** path through the method to return something. If you have an `if` that returns, you also need an `else` (or a `return` after the `if`) for when it's false.
</details>

<details>
<summary>Stuck? Hint 3: getRangeZone() says NEAR when it should say TOO_CLOSE</summary>

Java stops at the **first** check that's true. 3 cm is less than 30 cm, so if your NEAR check comes first, it matches first. Put the TOO_CLOSE check at the top.
</details>

---

**Finished?** Compare with the [Lesson 3 solution](Lesson-03-Solution). Next: [Lesson 4: Methods and Booleans](Lesson-04-Methods-and-Booleans)
