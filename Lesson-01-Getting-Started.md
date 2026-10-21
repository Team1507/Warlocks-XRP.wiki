# Lesson 1: Getting Started

⏱️ about 45 minutes · 🤖 robot needed for step 7 only

## What you'll learn

- How to get the robot code onto your laptop, and how to make **your own branch**
- How to **build**, **simulate**, and **run** the code on the XRP
- How to make a change and save it with **git** (commit and push)

## Before you start

- A laptop with **WPILib 2027 alpha 7** installed, which includes its own VS Code. Ask a mentor if it's not installed yet.
- **Git** installed, and a **GitHub account** that a mentor has added to the Team1507/Warlocks-XRP repo.

## Why this matters

Every programmer on the team, from rookies to the people writing the competition code, does these same steps every day: get the code, make a branch, change something, test it, commit it. Doing them until they're automatic means you can think about the code instead of the tools.

---

## Core

### 1. Get the code

1. Open **WPILib VS Code 2027** (not a normal VS Code, and not the 2026 one).
2. Press `Ctrl+Shift+P`, type **Git: Clone**, and paste:
   `https://github.com/Team1507/Warlocks-XRP.git`
3. Pick a folder (e.g. `Documents\1507`), then click **Open** when it asks.

> **What just happened?** *Cloning* downloads the whole project and its history. You now have your own copy on your laptop.

### 2. Make your branch

A **branch** is your own line of work. You can change anything on it without affecting anyone else.

1. Open the terminal: **Terminal → New Terminal**.
2. Type these, using **your** first name in lowercase:
   ```
   git checkout -b student/alex
   git push -u origin student/alex
   ```
3. The bottom-left corner of VS Code now shows `student/alex`. Check it's there before every session.

> **The one rule:** never merge your branch into `main`. `main` is everyone's starting point.

### 3. Look around

Open these files from the Explorer on the left (`src/main/java/org/team1507/robot/`). Don't change anything yet, just look:

| File | What it is |
|---|---|
| `Robot.java` | The robot itself: its parts (subsystems) and the gamepad |
| `subsystems/Drivetrain.java` | The wheels: how the robot drives and turns |
| `auto/routines/ForwardAndBackAuto.java` | A complete autonomous routine |
| `Constants.java` | Numbers you might want to change, all in one place |

Every file starts with the Warlocks logo, then a comment explaining **why** the file exists. Read the comment at the top of `Robot.java`.

### 4. Your first change

1. Open `Robot.java`. Near the top, find:
   ```java
   public static final String PROGRAMMER_NAME = "TODO";
   ```
2. Replace `TODO` with your name. Keep the quotes: `"Alex"`.
3. Save (`Ctrl+S`).

> The quotes make it a **String**, which is text. Lesson 2 explains what the other words (`public static final`) mean.

### 5. Build and check your work

In the terminal:
```
$env:JAVA_HOME = "C:\Users\Public\wpilib\2027_alpha7\jdk"
.\gradlew lessonTest --tests "*Lesson01*"
```
(The first line tells the build which Java to use; you need it once per terminal.) Wait for it to finish. You want to see:
```
Lesson01Test > programmerNameIsFilledIn() PASSED
BUILD SUCCESSFUL
```
If it says **FAILED**, read the message under it. It tells you what's wrong.

### 6. Run it in the simulator

1. Press `Ctrl+Shift+P` → **WPILib: Simulate Robot Code**.
2. A window called the **Sim GUI** opens. In the VS Code terminal, look for:
   ```
   Robot code by Alex
   ```
   That's your code running.
3. Close the Sim GUI window to stop.

### 7. Run it on the XRP 🤖

When it's your turn with a robot:

1. Turn on the XRP and connect your laptop to the **XRP's Wi-Fi** (ask a mentor for the name and password).
2. **WPILib: Simulate Robot Code** again. On the XRP, the program still runs on your laptop and talks to the robot over Wi-Fi.
3. In the Sim GUI, find the **Driver Station** panel and pick **Forward and Back** as the autonomous mode. (The 2027 Driver Station panel is new; ask a mentor the first time.)
4. Put the robot on the floor with room in front and behind, then **Enable**. It drives forward, then back.
5. Plug in a gamepad, drag it onto **Joystick 0** in the Sim GUI, pick the **Driver** teleop, and enable. Drive around. Bumpers move the arm.
6. **Disable** when you're done.

### 8. Save your work with git

1. In the terminal:
   ```
   git add -A
   git commit -m "Lesson 1: add my name"
   git push
   ```
2. Open your branch on GitHub (`https://github.com/Team1507/Warlocks-XRP/tree/student/alex`). Next to your commit, wait for a ✅ green check: GitHub built your code and it passed.

> **Commit messages say what you changed and why**, so future-you can understand them: "Lesson 1: add my name", not "stuff".

---

## Stretch

- Open `ForwardAndBackAuto.java`. Change `0.8` (both of them) to `0.5`. Predict what will happen, then run it on the robot. Were you right? Change them back, or keep it and commit with a message saying why.
- Make a second change to `PROGRAMMER_NAME`, e.g. add your last initial, commit again, and look at your branch's history on GitHub (click the commit count).
- In the terminal, try `git log --oneline`. What do the lines mean?

## Check your work

- [ ] VS Code shows `student/<yourname>` in the bottom-left corner
- [ ] `lessonTest` for Lesson 1 says **PASSED**
- [ ] "Robot code by \<you\>" appears when you simulate
- [ ] You ran Forward and Back on the XRP (or watched a teammate's run)
- [ ] Your commit has a ✅ on GitHub

**Mentor checkpoint:** show a mentor your green check on GitHub.

<details>
<summary>Stuck? Hint 1: the build says "JAVA_HOME is not set" or uses the wrong Java</summary>

Run the `$env:JAVA_HOME = ...` line again. Each new terminal needs it once. Make sure you're in the WPILib 2027 VS Code.
</details>

<details>
<summary>Stuck? Hint 2: git says "please tell me who you are"</summary>

Git needs your name once per laptop:
```
git config --global user.name "Alex Smith"
git config --global user.email "the email on your GitHub account"
```
</details>

<details>
<summary>Stuck? Hint 3: <code>git push</code> is refused</summary>

Ask a mentor to check that your GitHub account has been added to the repo. Also check that you're on your branch, not `main` (bottom-left corner).
</details>

---

**Finished?** Compare with the [Lesson 1 solution](Lesson-01-Solution). Next: [Lesson 2: Variables and Math](Lesson-02-Variables-and-Math)
