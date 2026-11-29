⏱ 35 min

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_polygon_map box.launch.py
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=5
> ```

After the four walls, about 20 points are left. They lie on the object. RANSAC for a circle works as for a line, with three changes. This time you also write the least-squares fit.

> **📖 Lecture script, section 2.2.3, example: RANSAC for circles**
>
> *Sample*: $`s = 3`$ points; three points not on a line define one circle. *Score*: point $`i`$ is an inlier if $`\big|\sqrt{(\hat x_i - \tilde x_0)^2 + (\hat y_i - \tilde y_0)^2} - \tilde r\big| < \tau`$. *Refit*: the least-squares circle (2.37), (2.38) on all inliers. Applied to three points, the same formulas return the circle through them.

> **📖 Lecture script, section 2.2.3, the least-squares circle**
>
> The circle that minimises $`\epsilon = \sum_i E_i^2`$ with $`E_i = (\hat x_i - \tilde x_0)^2 + (\hat y_i - \tilde y_0)^2 - \tilde r^2`$ needs no iteration. With the sums $`S_x = \sum \hat x_i`$, $`S_{xx} = \sum \hat x_i^2`$, $`S_{xy} = \sum \hat x_i \hat y_i`$, $`S_{xyy} = \sum \hat x_i \hat y_i^2`$ and so on, the centre solves a linear system:
>
> ```math
> a_1 \tilde x_0 + b_1 \tilde y_0 = c_1, \qquad a_2 \tilde x_0 + b_2 \tilde y_0 = c_2, \qquad\qquad (2.36)
> ```
>
> ```math
> \begin{aligned}
> a_1 &= 2\left(S_x^2 - n S_{xx}\right), & c_1 &= S_x \left(S_{xx} + S_{yy}\right) - n \left(S_{xxx} + S_{xyy}\right), \\
> b_2 &= 2\left(S_y^2 - n S_{yy}\right), & c_2 &= S_y \left(S_{xx} + S_{yy}\right) - n \left(S_{xxy} + S_{yyy}\right), \\
> b_1 = a_2 &= 2\left(S_x S_y - n S_{xy}\right),
> \end{aligned}
> ```
>
> ```math
> \begin{pmatrix} \tilde x_0 \\ \tilde y_0 \end{pmatrix} = \frac{1}{a_1 b_2 - a_2 b_1} \begin{pmatrix} c_1 b_2 - c_2 b_1 \\ a_1 c_2 - a_2 c_1 \end{pmatrix}, \qquad\qquad (2.37)
> ```
>
> ```math
> \tilde r = \sqrt{\tfrac{1}{n}\left(S_{xx} - 2\tilde x_0 S_x + n\tilde x_0^2 + S_{yy} - 2\tilde y_0 S_y + n\tilde y_0^2\right)} . \qquad\qquad (2.38)
> ```
>
> For points on a line, $`a_1 b_2 - a_2 b_1 = 0`$ and there is no circle.

> Your file this time: `student/circle_fitting.py`. In `fit_circle` the nine sums are already computed, and so is the check for points on a line.

> ✏️ **STUDENT 5.1** &nbsp; 📄 [`student/circle_fitting.py`, line 33](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/circle_fitting.py#L33) &nbsp; 💡 `python3 hint.py 5.1`
>
> `fit_circle(points)`: the six coefficients $`a_1, b_1, a_2, b_2, c_1, c_2`$ of (2.36).

> ✏️ **STUDENT 5.2** &nbsp; 📄 [`student/circle_fitting.py`, line 39](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/circle_fitting.py#L39) &nbsp; 💡 `python3 hint.py 5.2`
>
> `fit_circle(points)`: the centre with (2.37) and the radius with (2.38). Check with the exercise of the script: $`(0, 0)`$, $`(2, 0)`$, $`(0, 2)`$ give the centre $`(1, 1)`$ and $`\tilde r = \sqrt 2`$.

> ✏️ **STUDENT 5.3** &nbsp; 📄 [`student/circle_fitting.py`, line 50](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/circle_fitting.py#L50) &nbsp; 💡 `python3 hint.py 5.3`
>
> `circle_distance(point, circle)`: the distance of the *score* in the first script box.

> ✏️ **STUDENT 5.4** &nbsp; 📄 [`student/circle_fitting.py`, line 66](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/circle_fitting.py#L66) &nbsp; 💡 `python3 hint.py 5.4`
>
> `ransac_circle(points, tau, iterations, rng, r_max)`: as in `ransac_line`, the loop already draws three points and fits the circle through them; circles larger than `r_max` are skipped (three points almost on a line give a huge circle). You write *score* and *keep*, with `circle_distance`. The refit on all inliers at the end is given.

Run the node with `stage:=5`. The node uses $`w = 0.5`$, so $`k = 35`$.

- Centre and radius of the circle? Compare with `config/box.json`. The file uses hall coordinates. Why do the numbers not match directly?
- How many iterations would (2.30) need on the *whole* scan, $`w = 20/360`$, $`s = 3`$? What does that say about the order of tasks 3 and 5?

> **👁 What you should see**
>
> <img src="images/rviz_stage5.png" alt="rviz_stage5">
>
> terminal 2:
>
> ```text
> [3] 360 points: 4 lines (k = 49 each), 22 points left over
>     wall 1: y =  -0.364 x + -1.595 ( -20.0 deg), 132 inliers
>     wall 2: y =   2.747 x +  5.846 (  70.0 deg), 103 inliers
>     wall 3: y =  -0.365 x +  4.791 ( -20.1 deg), 73 inliers
>     wall 4: y =   2.733 x + -20.371 (  69.9 deg), 30 inliers
> [4] 4 corners: (-2.392, -0.725), (6.062, -3.801), (8.121, 1.825), (-0.339, 4.915)
>     sides 8.996, 5.991, 9.006, 6.001 m, angles 90.0, 90.1, 90.0, 89.9 deg
> [5] circle centre (4.530, 0.787), r = 0.787 m, 20 of 22 points (k = 35)
> ```

> **✅ Checkpoint**
>
> `python3 check.py 5` passes. A red circle lies on the object, the radius is $`0.8\,\mathrm{m}`$ within a few centimetres.
