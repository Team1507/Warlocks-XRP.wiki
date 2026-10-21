# Lesson 2: Variables and Math

⏱️ about 45 minutes · 🤖 robot optional

## What you'll learn

- What a **variable** is, and the main **types**: `double`, `int`, `boolean`, `String`
- What `final` and `static final` mean, and why constants are named `LIKE_THIS`
- Doing **math** in Java, and why units belong in names
- How the robot turns "the wheel turned 585 ticks" into "the robot drove 0.188 meters"

## Why this matters

The XRP doesn't know how far it has driven. Each wheel has an **encoder**: a sensor that counts tiny ticks ("counts") as the wheel turns. To drive "0.5 meters", the code has to turn counts into meters, and that's a math problem you're about to solve. Right now it's wrong on purpose, so any auto that drives by distance stops almost at once.

---

## The idea

### Variables

A **variable** is a named box that holds a value:

```java
double speed = 0.8;          // a number with a decimal point
int count = 585;             // a whole number
boolean isStopped = true;    // true or false
String name = "Alex";        // text
```

The word in front (`double`, `int`, ...) is the **type**: what kind of value the box can hold. Java checks it: `int count = 0.5;` is a build error, because 0.5 isn't a whole number.

### Constants

Some values should never change while the robot runs: the size of the wheels, for example. Those are **constants**:

```java
private static final double WHEEL_DIAMETER_METERS = 0.060;
```

| Word | Means |
|---|---|
| `private` | Only this file can use it |
| `static` | There's one of it for the whole program, not one per object (Lesson 5 explains this) |
| `final` | It can never be changed after this line. Trying is a build error. |
| `ALL_CAPS_NAME` | Team convention: constants are named in capitals, so you can spot them |

### Math

| Java | Means |
|---|---|
| `a + b`, `a - b` | add, subtract |
| `a * b` | multiply |
| `a / b` | divide (careful with whole numbers, see the Stretch) |
| `Math.PI` | π, 3.14159... |
| `(a + b) * c` | parentheses first, like in math class |

You can use constants to make new constants:

```java
private static final double SECONDS_PER_MINUTE = 60.0;
private static final double SECONDS_PER_HOUR = SECONDS_PER_MINUTE * 60.0;
```

### Units go in the name

`WHEEL_DIAMETER_METERS` is `0.060`. If it were just called `WHEEL_DIAMETER`, someone would put in `60` (millimeters), and the robot would think it drove 1000 times farther than it did. Putting the unit in the name prevents that kind of mistake.

---

## Core

### 1. Do the math on paper first

The XRP's wheel is **60 mm** across (its **diameter**). One full turn of the wheel is **585 encoder counts**.

1. When the wheel turns once, how far does the robot roll? (Hint: it rolls the distance around the outside of the wheel.)
2. So how far does it roll for **one** count?

Write both answers down, in meters, before you code anything.

### 2. Find the code

Open `src/main/java/org/team1507/robot/subsystems/Drivetrain.java` and find:

```java
private static final double COUNTS_PER_WHEEL_REV = 585.0;
private static final double WHEEL_DIAMETER_METERS = 0.060;

// LESSON 2: ...
private static final double METERS_PER_COUNT = 1.0;   // TODO
```

`1.0` means "every count is a whole meter". That's wildly wrong: one wheel turn would count as 585 meters!

### 3. Write it

1. Add a new constant, **between** the two existing ones and `METERS_PER_COUNT`, for the distance of one wheel turn. Name it so the unit is in the name.
2. Change `METERS_PER_COUNT` so it's **calculated** from your new constant and `COUNTS_PER_WHEEL_REV`. Use the constant names, not numbers you worked out on paper.
3. Delete the `// TODO` and update the `// LESSON 2` comment so it explains your math.

> **Why calculate instead of typing the answer (0.000322...)?** If someone puts bigger wheels on, they change ONE number, the diameter, and everything else follows. A typed-in answer would silently stay wrong.

### 4. Check your work

```
.\gradlew lessonTest --tests "*Lesson02*"
```

The check pretends the wheels turned exactly once (585 counts) and ten times (5850 counts), and checks the distance the Drivetrain reports. Both should say **PASSED**.

### 5. See it on the robot 🤖 (optional)

1. Simulate with the XRP connected, but **don't enable** it.
2. Open AdvantageScope (from the WPILib 2027 tools) and connect to the simulator. Find `Telemetry/Drivetrain/LeftDistanceMeters`.
3. Roll the robot forward by hand, one full turn of the wheel (put a piece of tape on the tire to count). Does it read about **0.19**?
4. Roll it 1 meter along a tape measure. Does it read about **1.0**?

### 6. Commit

```
git add -A
git commit -m "Lesson 2: meters per encoder count from wheel size"
git push
```

---

## Stretch

1. **Predict, then check:** how many counts is 1 meter? Work it out, then roll the robot 1 m and look at the encoder (or ask a mentor how to see the raw count).
2. **The whole-number trap.** What do you think this prints? Try it in a scratch file or ask a mentor how to run it.
   ```java
   System.out.println(1 / 2);
   System.out.println(1.0 / 2);
   ```
   Why is `COUNTS_PER_WHEEL_REV` written as `585.0` and not `585`? Would your `METERS_PER_COUNT` still be right if it were `585`? (Look carefully at which numbers are divided.)
3. **Where else?** Find two more constants in `Constants.java` that have a unit in their name, and one that doesn't need one. Why doesn't it?

## Check your work

- [ ] You worked out the answers on paper first
- [ ] You added a new constant with the unit in its name
- [ ] `METERS_PER_COUNT` is calculated from constants, not typed in
- [ ] `lessonTest` for Lesson 2 says **PASSED** (both tests)
- [ ] You committed and pushed, and GitHub shows ✅

**Mentor checkpoint:** explain to a mentor, in your own words, why the answer is calculated instead of typed in.

<details>
<summary>Stuck? Hint 1: how far does the wheel roll in one turn?</summary>

The distance around a circle is its **circumference**: π × diameter.
</details>

<details>
<summary>Stuck? Hint 2: what does my new constant look like?</summary>

It has the same shape as the two above it:
```java
private static final double WHEEL_CIRCUMFERENCE_METERS = /* π times the diameter */;
```
Remember `Math.PI`, and use `WHEEL_DIAMETER_METERS`, not `0.060`.
</details>

<details>
<summary>Stuck? Hint 3: the check fails with a number that's way too big or too small</summary>

- About **1000 times too big**? Check your units: the diameter is in meters (0.060), not millimeters.
- About **585 times too small**? You divided by 585 twice somewhere.
- Exactly **2 times** off? Did you use the radius somewhere instead of the diameter, or `2 * Math.PI * diameter`?
- Still 585? You didn't save the file, or you changed a different line.
</details>

---

**Finished?** Compare with the [Lesson 2 solution](Lesson-02-Solution). Next: [Lesson 3: Decisions](Lesson-03-Decisions)
