# Final Project: The Course

**Write one autonomous routine that drives the whole [course](The-Course), using all three sensors.**

Every lesson gave you a piece: driving a distance with the encoders (Lesson 9), stopping at a wall with the ultrasonic sensor (Lesson 10), and following a line (Lesson 11). Now put them together, in one auto, start to finish.

## Rules

1. **One `@Autonomous` routine**, in its own file in `auto/routines/`, named after you (e.g. `AlexCourseAuto`, shown as "Alex: Course").
2. Place the robot in the start box, then **Enable**. After that, **nobody touches the robot** until it stops or you disable it.
3. Your code must use **all three sensors**: the encoders for Section A, the ultrasonic sensor for Section B, and the line sensors for Section C. No driving by time on any section.
4. Numbers you might tune (speeds, distances) go in **named constants** with the unit in the name, not scattered through the code.
5. Commit and push your routine before you're scored. The commit you're scored on gets a ✅ on GitHub.

## Passing ✅

You pass when, in one run, the robot:

- [ ] leaves the start box and stops at Target A (front edge within **10 cm** of it)
- [ ] turns right, drives toward Wall 1 and stops **without touching it**
- [ ] turns left, finds the line, follows it around the curve
- [ ] stops with **both line sensors on the finish marker**

You can try as many times as you need.

## Bonus: go for 100 points ⭐

Passing is the goal. Points are for pushing further: accuracy, control, and doing it again and again.

| Bonus | How it's measured | Points |
|---|---|---|
| **Target A accuracy** | Front edge to Target A: within 2 cm = **15**, within 5 cm = **8** | 15 |
| **Driving straight** | At Target A, the gap from the lane guide to the robot's side should be 3.5 cm: within 1 cm = **10**, within 3 cm = **5** | 10 |
| **Wall stop accuracy** | Front of the robot to Wall 1: 15 cm ± 2 = **15**, ± 5 = **8** | 15 |
| **Square turns** | After each turn, the robot is square to the course (check with a carpenter's square): within about 5°, **5 per turn** | 10 |
| **Clean finish** | Fully stopped inside the finish box, both sensors on the marker, not past it | 10 |
| **Repeatability** | Three passing runs in a row = **10**; and all three Target A stops within 3 cm of each other = **+5** | 15 |
| **Speed** | Whole course in 30 s or less = **10**, 45 s or less = **5** | 10 |
| **Clean code** | A mentor reads it: named constants, a comment listing the steps, one step per line, good commit messages | 10 |
| **Celebrate!** | Raise the arm after stopping at the finish | 5 |
| | **Total** | **100** |

Score your **best single run** for accuracy, driving straight, turns, finish, speed and celebrate. Repeatability uses three runs in a row.

> **Speed vs. accuracy:** going faster makes every stop less accurate. Finding the balance is the real challenge. A 30-second run that misses every target scores less than a careful 45-second one.

## Scoring sheet

Copy this for each attempt:

```
Name: ____________   Date: ________   Commit: ________

Pass:  A [ ]   B [ ]   C [ ]   finish [ ]

Target A error: ____ cm         Lane gap: ____ cm (want 3.5)
Wall gap: ____ cm (want 15)     Turns square:  1 [ ]  2 [ ]
Finish clean [ ]                Time: ____ s
Runs in a row: ____  A-stop spread: ____ cm
Code review [ ]                 Arm up at finish [ ]

Total: ____ / 100
```

## Tips

- Build it **one section at a time**. Get A perfect, commit, then add B, and so on.
- Watch your logs (Lesson 5) to see where the robot thinks it is, compared with where it really is.
- Battery level changes how the robot drives. Charge it before scored runs.
