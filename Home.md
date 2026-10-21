# Warlocks-XRP Lessons

Welcome! These lessons teach programming on the **XRP**, a small robot built with the same code style as our competition robot ([1507Base](https://github.com/Team1507/1507Base)). Everything you learn here carries straight over to the real robot.

**No programming experience? Start at Lesson 1.** If you worked on robot code last year, skim Lessons 1–2 and do their checks, then go on to the first lesson that teaches something new to you.

## Where you're headed

The lessons end with the **[Final Project](Final-Project)**: program the XRP to drive a [course](The-Course) by itself, using all three of its sensors: the wheel **encoders** to drive a distance, the **ultrasonic** sensor to stop at a wall, and the **line sensors** to follow a line. Every lesson gives you one more tool you'll need.

## How each lesson works

1. **Read the lesson page** (in the sidebar, in order). Each one explains one idea, then gives you an exercise.
2. **Find your part of the code.** It's marked with a comment like `// LESSON 2: ... TODO`.
3. **Write it, then run the lesson check.** It tells you whether you got it right, and if not, what's wrong:
   ```
   .\gradlew lessonTest --tests "*Lesson02*"
   ```
   Or open `src/test/java/org/team1507/lessons/Lesson02Test.java` and click the green ▶ next to the class name.
4. **Try it on the robot** when it's your turn with an XRP. We have two, so most of the work happens on your laptop.
5. **Commit and push** to your own branch.
6. **Compare with the solution** (link at the bottom of each lesson) **after** you've finished, or after you've really tried and talked to a mentor. You learn by getting stuck and getting unstuck, not by copying.

Each lesson has a **Core** part (everyone) and a **Stretch** part (if you finish early). Plan on about 45 minutes per lesson.

## Your branch

Everyone works on their own branch, `student/<yourfirstname>`. Lesson 1 shows you how to make it. **Never merge your branch into `main`.**

## Stuck?

- Open the **hints** on the lesson page, one at a time.
- Read the error message slowly, all of it. It usually says the file and line.
- Ask the person next to you, then a mentor.
