⏱ 25 min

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
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=2
> ```

The RANSAC line goes through two noisy points. A least-squares line through all its inliers is more exact.

> **📖 Lecture script, section 2.2.3, the two-dimensional case**
>
> The line $`y = \tilde m x + \tilde t`$ that minimises the squared error in $`y`$, $`\epsilon = \sum_i \big(\hat y_i - (\tilde m\,\hat x_i + \tilde t)\big)^2`$, has
>
> ```math
> \tilde m = \frac{\sum\limits_{i=1}^n (\hat x_i - \overline{\hat x})(\hat y_i - \overline{\hat y})} {\sum\limits_{i=1}^n (\hat x_i - \overline{\hat x})^2}, \qquad\qquad (2.23)
> ```
>
> ```math
> \tilde t = \overline{\hat y} - \tilde m\,\overline{\hat x} . \qquad\qquad (2.24)
> ```

> ✏️ **STUDENT 2.1** &nbsp; 📄 [`student/line_fitting.py`, lines 81–85](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L81-L85) &nbsp; 💡 `python3 hint.py 2.1`
>
> `fit_line(points)`: $`\tilde m`$ with (2.23) and $`\tilde t`$ with (2.24). The means $`\overline{\hat x}`$, $`\overline{\hat y}`$ are already computed.
>
> <details><summary>Placeholder 2.1 in <code>student/line_fitting.py</code></summary>
>
> ```python
> # slope (eq. 2.23) and offset (eq. 2.24) of the line with the smallest squared errors;
> # the means of both coordinates are already above
> # TODO STUDENT 2.1
> raise NotImplementedError("STUDENT 2.1")
> return m, t
> ```
>
> </details>

`python3 check.py 2` also tries the exercise of the script: the points $`(0, 1.1)`$, $`(1, 2.9)`$, $`(2, 5.2)`$, $`(3, 6.8)`$ give $`\tilde m = 1.94`$ and $`\tilde t = 1.09`$.

The node fits your line to the inliers of the RANSAC line and then takes the inliers of the new line. Run it with `stage:=2`: grey is the RANSAC line, red the least-squares line.

- Compare $`m`$ and $`t`$ of both lines over a few evaluations. Which one changes less?
- Has the number of inliers changed?

> **👁 What you should see**
>
> <img src="images/rviz_stage2.png" alt="rviz_stage2">
>
> terminal 2:
>
> ```text
> [1] 360 points, k = 49: RANSAC line y =  -0.357 x + -1.596 ( -19.6 deg), 132 inliers
> [2] least squares y =  -0.364 x + -1.595 ( -20.0 deg), 132 inliers
> ```

> **✅ Checkpoint**
>
> `python3 check.py 2` passes. The least-squares line is steadier from scan to scan than the RANSAC line.
