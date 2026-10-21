# Mentor Guide

How the lessons are put together, how to run them, and how to add or update one. For **what** each lesson teaches, see the [Lesson Plan](Lesson-Plan).

## How it fits together

| Piece | Where | Notes |
|---|---|---|
| Lesson page | Wiki: `Lesson-NN-Title` | Listed in `_Sidebar` |
| Solution page | Wiki: `Lesson-NN-Solution` | **Not** in the sidebar, linked from the bottom of the lesson |
| Student's code to write | Repo `main`, marked `// LESSON N: ... TODO` | `main` keeps the **unsolved** version |
| Lesson check | Repo: `src/test/java/org/team1507/lessons/LessonNNTest.java`, `@Tag("lesson")` | Skipped by the normal build, so `main` and CI stay green. Run with `.\gradlew lessonTest --tests "*LessonNN*"` |

**About hiding solutions:** a GitHub wiki can't hide a page. Solution pages aren't in the sidebar, but they do appear in the wiki's **Pages** list, and anyone can open them. It's the honor system, backed by the "Mentor checkpoint" in each lesson. If that turns out not to be enough, solutions can move to a private repo later; only the links would change.

**Never commit solutions to `main`.** Students branch from `main`, so whatever is there is their starting point. If you need a working robot for a demo, keep a branch with the solutions filled in (e.g. `mentor/solutions`), knowing students can see it.

## One branch for every lesson

Each student makes **one** branch, `student/<name>`, in Lesson 1, and does **every** lesson on it. Nothing gets commented in or out:

- **Every lesson's placeholder is already in `main`.** Each one is wrong but safe: the code builds and the robot runs, it just doesn't do that lesson's job yet (e.g. `isObjectClose()` always says `false`).
- **Lesson checks aren't part of the normal build**, so a branch with unfinished lessons still builds green on GitHub.
- **Lessons build on each other on the same branch.** Lesson 11's line follower uses the Lesson 4 methods the student wrote; Lesson 10's autos use their Lesson 3 method. If a student skipped a lesson, paste in the code block from that lesson's solution page.

| Lesson | Where the student writes | Check |
|---|---|---|
| 1 | `Robot.java`: `PROGRAMMER_NAME` | `Lesson01Test` |
| 2 | `subsystems/Drivetrain.java`: `METERS_PER_COUNT` | `Lesson02Test` |
| 3 | `subsystems/Sensors.java`: `isObjectClose()`, `getRangeZone()` | `Lesson03Test` |
| 4 | `subsystems/Sensors.java`: `isBlack()`, `isLeftOnLine()`, `isRightOnLine()`, `isOnLine()`, `isOnMarker()` | `Lesson04Test` |
| 5 | `subsystems/Sensors.java`: `periodic()`; `Constants.java`: `LINE_THRESHOLD` | self-check on the robot |
| 6 | `subsystems/Arm.java`: `wave(times)` | `Lesson06Test` |
| 7 | `teleop/DriverTeleop.java`: B and X buttons | `Lesson07Test` |
| 8 | `auto/routines/TemplateAuto.java` | `Lesson08Test` |
| 9 | New autos (copies of TemplateAuto) using `waitUntilDistance` | mini challenges |
| 10 | New autos using `.waitUntil(() -> ...)` | mini challenges |
| 11 | `RobotBehaviors.java`: `followLine(...)` | `Lesson11Test` + mini challenges |
| Project | A new auto, e.g. `AlexCourseAuto` | the course |

### Changing `main` after students have branched

Students got a copy of `main` on the day they branched. To give them a later change, they run `git fetch` and then `git merge origin/main` on their branch. To keep that painless:

- **Add, don't rewrite.** New files and new methods merge cleanly. Changing a line a student has already edited (a stub they filled in) causes a merge conflict.
- **Never change a stub after students have started that lesson.** Fix the wiki page instead, or tell students the fix.
- Before the season starts, finish the code for all lessons (it's in place now) so nobody needs to merge at all.

## Before the first session

- [ ] Every student laptop has **WPILib 2027 alpha 7** and **Git** installed
- [ ] Every student has a GitHub account, added to Team1507/Warlocks-XRP with **write** access (needed to push their branch). Write access also lets them edit the wiki; the wiki's history lets you undo any change.
- [ ] Both XRPs are charged, and you know their Wi-Fi names and passwords
- [ ] One robot run-through yourself: Lesson 1 step 7 (Forward and Back + Driver teleop)
- [ ] The [course](The-Course) is built (needed from Lesson 5 on for calibration, and Lessons 9–11)

**Running a session (about 1 hour, 2 robots):** 5 minutes intro at the whiteboard, then students work from the lesson page. The robots are a "test station": a student (or pair) goes to a robot when their lesson check passes. Experienced students can skip lessons whose check they can pass quickly, and pair with beginners on robot time.

**Lesson 2 changes robot behavior:** until a student finishes Lesson 2, `METERS_PER_COUNT` is a placeholder, so distance-based driving is wrong (it stops almost immediately). Forward and Back drives by time, so Lesson 1 isn't affected.

## Adding a lesson

1. **Code (repo, on a branch, PR into `main`):**
   - Remove or stub the code students will write. Leave a `// LESSON N:` comment saying what to do and pointing to the wiki. The stub must still **build and not crash** (Lesson 2's stub is `1.0`, not `0`, because WPILib refuses 0).
   - Add `src/test/java/org/team1507/lessons/LessonNNTest.java` with `@Tag("lesson")`. Test the **behavior** (what the robot reports), not the exact code, so different correct answers pass. Write failure messages that tell the student what to look at.
   - Check all three: `.\gradlew build` passes with the stub; `lessonTest` fails with the stub; `lessonTest` passes with your solution (then remove your solution before committing).
2. **Wiki:** replace the placeholder page using the template below, add `Lesson-NN-Solution`, and check the sidebar link.
3. Update the previous lesson's "Next:" link if needed.

### Lesson page template

````markdown
# Lesson N: Title

⏱️ about 45 minutes · 🤖 robot needed / optional

## What you'll learn
- ...

## Why this matters
One paragraph: why a robot programmer needs this.

---

## The idea
The concept, with small code examples. Tables for vocabulary.

---

## Core
### 1. ...  (numbered steps: find the code, write it, check it, try it on the robot, commit)

## Stretch
- Extra challenges for students who finish early

## Check your work
- [ ] ...
- [ ] `lessonTest` for Lesson N says **PASSED**

**Mentor checkpoint:** what to show or explain to a mentor.

<details>
<summary>Stuck? Hint 1: ...</summary>

A nudge, not the answer.
</details>

---

**Finished?** Compare with the [Lesson N solution](Lesson-NN-Solution). Next: [Lesson N+1: ...](Lesson-...)
````

### Solution page template

````markdown
# Lesson N: Solution

[← Back to Lesson N](Lesson-NN-Title)

> Only look at this after you've finished Lesson N, or really tried and talked to a mentor.

## The code
## Why it works
## Common mistakes
| Mistake | Result | Why |
## Stretch answers

---

Next: [Lesson N+1: ...](Lesson-...)
````

## Each new season

1. Update WPILib (follow `docs/migration.md`'s checklist in the repo), on a branch.
2. For each lesson: does the code it points to still exist with the same names? Run `lessonTest` with the solutions filled in; every lesson should pass. A failing check means the code moved and the lesson page needs updating.
3. Update version numbers and install links in Lesson 1 and the repo README.
4. Ask students to make **new** branches from the updated `main`.

## Lesson status

See the [Lesson Plan](Lesson-Plan) for the full list, what each lesson's code stub is, and what's built so far.
