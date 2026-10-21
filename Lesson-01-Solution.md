# Lesson 1: Solution

[← Back to Lesson 1](Lesson-01-Getting-Started)

> Only look at this after you've finished Lesson 1, or really tried and talked to a mentor.

## The code change

In `src/main/java/org/team1507/robot/Robot.java`:

```java
public static final String PROGRAMMER_NAME = "Alex";
```

That's the whole code change. The rest of this lesson was learning the tools.

## Why it works

- `"Alex"` is a **String**: text, written between double quotes.
- The constructor of `Robot` runs once when the program starts, and does:
  ```java
  System.out.println("Robot code by " + PROGRAMMER_NAME);
  ```
  `+` between two Strings sticks them together, so it prints `Robot code by Alex`.
- The lesson check (`Lesson01Test`) just makes sure the name isn't still `"TODO"` and isn't empty.

## Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Deleted the quotes: `= Alex;` | Build error "cannot find symbol Alex": without quotes, Java thinks `Alex` is the name of something | Put the quotes back |
| Single quotes: `= 'Alex';` | Build error: single quotes are for one character only | Use double quotes |
| Deleted the `;` | Build error "';' expected" | Every statement ends with `;` |
| Committed on `main` | Your commit is on the shared branch | Ask a mentor; it's fixable |
| Forgot `git push` | The commit is only on your laptop, and GitHub shows no change | `git push` |

## The git commands, explained

| Command | What it does |
|---|---|
| `git checkout -b student/alex` | Makes a new branch and switches to it |
| `git push -u origin student/alex` | Puts the branch on GitHub, and remembers that's where `git push` goes |
| `git add -A` | Picks **all** your changes to go in the next commit |
| `git commit -m "..."` | Saves those changes, with a message, on your laptop |
| `git push` | Sends your commits to GitHub |

**Stretch answer:** with `0.5` instead of `0.8`, the robot drives slower for the same 1 second, so it goes a shorter distance. It still comes back to about where it started, because both directions changed.

---

Next: [Lesson 2: Variables and Math](Lesson-02-Variables-and-Math)
