⏱ 40 min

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
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=1
> ```

A scan of the room has points on four walls and on the object. A least-squares line through all of them fits none of the walls. RANSAC instead draws two points, puts a line through them and counts how many points agree with it.

> **📖 Lecture script, section 2.2.3, robust fitting: RANSAC**
>
> Repeat $`k`$ times: *sample* the minimum number of points (two for a line), *fit* the model, *score* it by its inliers, the points closer than $`\tau`$. *Keep* the model with the most inliers. To draw at least one all-inlier sample with probability $`p`$, with inlier ratio $`w`$ and sample size $`s`$:
>
> ```math
> k = \frac{\log(1 - p)}{\log\left(1 - w^s\right)} . \qquad\qquad (2.30)
> ```

> ✏️ **STUDENT 1.1** &nbsp; 📄 [`student/line_fitting.py`, line 38](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L38) &nbsp; 💡 `python3 hint.py 1.1`
>
> `line_through(p, q)`: the line $`y = m x + t`$ through two points, $`m = (y_2 - y_1)/(x_2 - x_1)`$, $`t = y_1 - m\,x_1`$. Two points above each other are already caught.

> ✏️ **STUDENT 1.2** &nbsp; 📄 [`student/line_fitting.py`, line 48](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L48) &nbsp; 💡 `python3 hint.py 1.2`
>
> `num_iterations(w, s, p)` with (2.30), rounded up (`math.ceil`). Check with the exercise of the script: $`w = 0.8`$ gives 5, $`w = 0.5`$ gives 17.

> Given in `geometry.py`: `line_distance(point, line)` is the distance perpendicular to the line, $`d = |m x - y + t| / \sqrt{1 + m^2}`$, and `split_line(points, line, tau)` returns `(inliers, outliers)`. `rng.sample(points, 2)` draws two different points.

> ✏️ **STUDENT 1.3** &nbsp; 📄 [`student/line_fitting.py`, line 66](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L66) &nbsp; 💡 `python3 hint.py 1.3`
>
> `ransac_line(points, tau, iterations, rng)`: the loop already draws two points and puts a line through them (*sample*, *fit*). You write *score* and *keep*: the inliers of the line, and if there are more than for the best line so far, this line becomes the best line. `split_line` returns a pair: unpack it, `inliers, outliers = split_line(...)`. Taken as one value, `len(inliers)` is always 2, and RViz cannot draw the points.

Run the node with `stage:=1`. RViz shows the scan in grey, the inliers and the line in red. The node uses $`w = 0.3`$ and $`p = 0.99`$.

- Which wall does RANSAC find? Why that one?
- Run it with `-p seed:=2` up to `seed:=5`. Does the result change?
- Set `-p w_line:=0.9`. How many iterations is that? What happens?

> **👁 What you should see**
>
> <img src="images/rviz_stage1.png" alt="rviz_stage1">
>
> terminal 2:
>
> ```text
> [1] 360 points, k = 49: RANSAC line y =  -0.364 x + -1.587 ( -20.0 deg), 133 inliers
> ```

> **✅ Checkpoint**
>
> `python3 check.py 1` passes. In RViz the red line lies on a wall.
