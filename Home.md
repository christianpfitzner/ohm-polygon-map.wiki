[Handout as PDF](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/docs/polygon_map.pdf)

**Intelligent Robotics (ASY2) · Lab 2**

# Polygon map

*Least squares and RANSAC on a laser scan*

|  |  |  |  |
|---|---|---|---|
| ⏱ Duration | 180 minutes | 👥 Work in | pairs |
| 📖 Script | Cycle 2, section 2.2.3 | 📂 Files | `ohm-polygon-map/student/` |

## 1 Overview

A robot stands in a room. We know two things about the room: it is a rectangle, and there is one round object in it. From a single laser scan you build a map of the room:

- the four walls as straight lines,
- the four corners as the intersections of these lines,
- the round object as a circle.

One corner lies behind the object ([fig. 1](#1-overview)), and no beam reaches it. The map still contains it.

<img src="images/hall.png" alt="hall">

*Figure 1: The hall `box` from above. The laser looks along $`x`$; all points, lines and circles in this lab are in its frame.*

**Table 1:** Schedule.

| min | task | done when |
|---|---|---|
| 0–20 | [section 3](3-Task-0-the-scan-and-its-noise) The scan and its noise | [table 2](3-Task-0-the-scan-and-its-noise) is filled in |
| 20–60 | [section 4](4-Task-1-RANSAC-one-line) RANSAC: one line | a red line lies on a wall |
| 60–85 | [section 5](5-Task-2-least-squares) Least squares | the refined line fits better |
| 85–95 | break |   |
| 95–120 | [section 6](6-Task-3-four-lines) Four lines | four walls in four colours |
| 120–140 | [section 7](7-Task-4-corners) Corners | a red rectangle, $`9 \times 6`$ m |
| 140–175 | [section 8](8-Task-5-the-circle) The circle | a red circle on the object |
| 175–180 | [section 9](9-Extra-tasks) Extra tasks |   |

**Notation** as in the script: a point is $`(\hat x_i, \hat y_i)`$, a line is $`y = \tilde m\,x + \tilde t`$, a circle has the centre $`(\tilde x_0, \tilde y_0)`$ and the radius $`\tilde r`$. In the code: points `(x, y)`, lines `(m, t)`, circles `(x0, y0, r)`, all in metres in the frame of the laser. The equations you need are repeated in the tasks, with the numbers they have in the script.
