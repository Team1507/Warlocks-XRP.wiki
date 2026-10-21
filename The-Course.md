# The Course

The course has three sections, one for each sensor. The [Final Project](Final-Project) is to drive the whole thing in one autonomous routine. Lessons 9–11 each practice one section first, with mini challenges.

![Course layout, to scale](images/course.png)

| Section | Sensor | The robot... |
|---|---|---|
| **A** | Encoders | drives straight **100 cm** and stops on Target A |
| **B** | Ultrasonic (distance) | turns right, drives toward Wall 1, and stops **15 cm** from it |
| **C** | Reflectance (line) | turns left, drives forward until it finds the line, follows it around the curve, and stops on the finish marker |

## Measurements

All positions in cm, measured from the **bottom-left corner** of the course area. **x** goes to the right, **y** goes away from the start. The whole course fits in **240 × 270 cm**. Leave a little extra room around it.

| Piece | Where | Made of |
|---|---|---|
| Start box | 25 × 25 square, x = 27.5–52.5, y = 10–35. The robot starts with its **back edge on y = 10**, centered at x = 40, facing +y. | Painter's tape |
| Lane guide | A line at x = 26, from y = 35 to y = 131 (3.5 cm left of the robot's side) | Painter's tape |
| Target A | A 12 cm mark at y = 131, from x = 12 to 24. The robot's **front edge** should stop level with it. | Painter's tape |
| Wall 1 | Face at x = 150, from y = 90 to y = 150, at least 20 cm tall, flat and upright | Cardboard box or foam board |
| Stop mark | A 10 cm mark at x = 135, from y = 95 to 105 (15 cm from the wall) | Painter's tape |
| The line | Straight up x = 124.5 from y = 151 to 191, then a right curve (radius 50 cm, center at (174.5, 191)) to (174.5, 241), then straight to x = 214.5 | **19 mm black electrical tape** |
| Finish marker | A crossbar at the end of the line: x = 212.5–216.5, y = 231–251 (two strips of tape side by side) | Black electrical tape |
| Finish box | Corner marks only, x = 188–228, y = 224–258 | Painter's tape |

## Building it

**You need:** a smooth, light-colored floor (or white poster board), a tape measure, a carpenter's square, one roll of 19 mm black electrical tape, one roll of painter's tape, and a flat box or foam board for the wall.

1. Mark the bottom-left corner (0, 0) and run a tape measure along each edge. Small pencil dots or bits of tape work as reference points.
2. Tape the **start box**, the **lane guide** and **Target A**.
3. Stand up **Wall 1** square to the course, and tape the **stop mark**.
4. Lay the **line**. Do the straight parts first, then the curve: tie a string to a pencil, hold the other end at the curve's center (174.5, 191), and draw a 50 cm arc to follow with the tape. Stretch electrical tape gently around curves; pulling hard makes it peel later.
5. Add the **finish marker** and the **finish box** corners.

**Why painter's tape for marks:** the line sensors only care about black. Keep every painter's-tape mark at least 10 cm away from the black line, so the sensors never see it. In Lesson 5 you'll check what your floor, painter's tape and black tape actually read.

**Why the wall must be flat and tall:** the ultrasonic sensor bounces sound off the wall. A soft, angled or short wall can scatter the sound, and the robot won't see it.

## Mini challenge setups

Each skill lesson has small challenges. Use a section of the course, or a small setup like these so several students can practice at once.

### Setup 1: Distance (Lesson 9)

A start line, a lane guide, and target lines at **50 cm** and **100 cm** past the robot's front edge.

| Challenge | Goal |
|---|---|
| 1-Meter Dash | Stop with the front edge within **2 cm** of the 100 cm line |
| There and Back | Drive 100 cm, then back 100 cm; end inside the start box |
| The Square | Drive a square with 50 cm sides; end inside the start box, facing the way you started |

### Setup 2: Ultrasonic (Lesson 10)

Two walls facing each other, **150 cm apart** (inside face to inside face), and a third wall at a right angle for the corner challenge.

| Challenge | Goal |
|---|---|
| Wall Stop | Start 100 cm from a wall; stop **15 cm** (±2 cm) from it |
| Bounce | Stop 15 cm from one wall, turn around, drive to the other wall, and stop 15 cm from it |
| Corner | Drive to a wall, turn 90°, drive to the second wall, and stop 15 cm from it (this is course Section B) |

### Setup 3: Line (Lesson 11)

A straight **100 cm** line with a finish marker at the end; then add a curve like the course's (radius 50 cm).

| Challenge | Goal |
|---|---|
| Line Sprint | Follow the straight line and stop on the marker |
| The Curve | Follow a line with a curve and stop on the marker |
| Find the Line | Start 20 cm before the line, drive until a sensor sees it, then follow it (this is course Section C) |
