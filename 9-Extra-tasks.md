## Z.1: a vertical wall

Stop the simulator and start it with the robot turned to $`0^\circ`$:

> **▶ Running**
>
> terminal 1:
>
> ```bash
> ros2 launch ohm_polygon_map box.launch.py start:=straight
> ```
>
> terminal 2:
>
> ```bash
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=4
> ```
>
> or:
>
> ```bash
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=4 -p hesse:=true
> ```

Run the node with `stage:=4`. What happens to the map? Look at $`m`$ of the walls that run along $`y`$. The form $`y = m x + t`$ measures the error only in $`y`$ and cannot describe a vertical line. The Hesse normal form $`x\cos\alpha + y\sin\alpha = r`$ has neither problem.

> **📖 Lecture script, section 2.2.3, orthogonal least squares and the Hesse normal form**
>
> ```math
> q_x = \sum_{i=1}^n (\hat x_i - \overline{\hat x})^2, \qquad q_y = \sum_{i=1}^n (\hat y_i - \overline{\hat y})^2, \qquad q_{xy} = \sum_{i=1}^n (\hat x_i - \overline{\hat x})(\hat y_i - \overline{\hat y}), \qquad\qquad (2.25)
> ```
>
> ```math
> \alpha = \tfrac12 \mathrm{atan2}\!\left(-2\,q_{xy},\ q_y - q_x\right), \qquad r = \overline{\hat x}\cos\alpha + \overline{\hat y}\sin\alpha . \qquad\qquad (2.29)
> ```
>
> If $`r`$ comes out negative, add $`\pi`$ to $`\alpha`$ and flip the sign of $`r`$.

> ✏️ **STUDENT Z.1** &nbsp; 📄 [`student/line_fitting.py`, lines 136–139](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L136-L139) &nbsp; 💡 `python3 hint.py Z.1`
>
> `fit_line_hesse(points)` in `line_fitting.py`: $`q_x, q_y, q_{xy}`$ with (2.25), then $`\alpha`$ and $`r`$ with (2.29). The means and the sign of $`r`$ are already handled. Test with `python3 check.py Z.1`, then run the node with `-p stage:=4 -p hesse:=true`: tasks 3 and 4 now use your function instead of `fit_line`.
>
> <details><summary>Placeholder Z.1 in <code>student/line_fitting.py</code></summary>
>
> ```python
> # the three sums of deviations from the means (eq. 2.25), then the angle of the normal and the
> # distance of the line from the laser (eq. 2.29)
> # TODO STUDENT Z.1
> raise NotImplementedError("STUDENT Z.1")
> ```
>
> </details>

> **👁 What you should see**
>
> <img src="images/rviz_z1_ols.png" alt="rviz_z1_ols">
>
> `-p hesse:=false`, $`y = m x + t`$
>
> <img src="images/rviz_z1_hesse.png" alt="rviz_z1_hesse">
>
> `-p hesse:=true`, your `fit_line_hesse`
>
> terminal 2:
>
> ```text
> # -p hesse:=false
> [4] 4 corners: (-2.605, -1.497), (-2.214, -1.497), (-1.006, 4.500), (-1.663, 4.500)
>     sides 0.392, 6.117, 0.657, 6.070 m, angles 81.1, 101.4, 78.6, 98.9 deg
> # -p hesse:=true
> [4] 4 corners: (-1.998, -1.501), (7.001, -1.496), (7.014, 4.501), (-2.001, 4.500)
>     sides 8.999, 5.997, 9.015, 6.001 m, angles 90.0, 90.2, 89.9, 90.0 deg
> ```

Why does RANSAC still find the vertical walls with `line_through`, which only gives $`m`$ and $`t`$?

## Z.2: how exact is the circle?

The node evaluates a new scan every 2 s. Note the radius of ten evaluations and compute its mean and $`\sigma`$ with your `mean_and_std`. Then compare with the circle seen from closer: how would you expect $`\sigma`$ of the radius to change with the distance to the object, and why?
