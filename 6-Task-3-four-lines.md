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
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=3
> ```

For one wall, the points of the other three walls are outliers. *Sequential RANSAC* therefore removes the inliers of each wall it finds and runs again on the remaining points.

> ✏️ **STUDENT 3.1** &nbsp; 📄 [`student/line_fitting.py`, lines 104–108](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L104-L108) &nbsp; 💡 `python3 hint.py 3.1`
>
> `find_lines(points, n, tau, iterations, min_inliers, rng)` repeats $`n`$ times:
>
> 1. `ransac_line` on the remaining points (given),
> 2. stop if it has fewer than `min_inliers` (given),
> 3. `fit_line` on its inliers,
> 4. `split_line` of the remaining points with this line: the inliers belong to the wall, the outliers are the new remaining points,
> 5. append `(line, inliers)` to `lines`.
>
> You write steps 3 to 5, three lines.
>
> <details><summary>Placeholder 3.1 in <code>student/line_fitting.py</code></summary>
>
> ```python
> # 3. make the rough line of RANSAC exact: least squares on its inliers (task 2)
> # 4. with the exact line, part the points that are left into this wall's points and the rest
> # 5. keep the wall together with its points
> # TODO STUDENT 3.1
> raise NotImplementedError("STUDENT 3.1")
> ```
>
> </details>

Run the node with `stage:=3`. Each wall gets its own colour. Fill in table 3: $`N`$ is the number of points at the start of the round (round 1: all points, the node prints them; then subtract the inliers of the round before), $`n`$ the inliers of the line found, $`w = n/N`$, and $`k`$ the iterations (2.30) would ask for with this $`w`$.

**Table 3:** Sequential RANSAC, round by round. Fill in.

| round | wall | $`N`$ | $`n`$ | $`w = n/N`$ | $`k`$ |
|---|---|---|---|---|---|
| 1 |   |   |   |   |   |
| 2 |   |   |   |   |   |
| 3 |   |   |   |   |   |
| 4 |   |   |   |   |   |

- The node uses $`k = 49`$ ($`w = 0.3`$) in every round. Too many, too few?
- Why does one wall have far fewer points than the others? ([fig. 1](Home#1-overview))
- What would happen without `min_inliers`, if you asked for five lines?

> **👁 What you should see**
>
> <img src="images/rviz_stage3.png" alt="rviz_stage3">
>
> terminal 2:
>
> ```text
> [3] 360 points: 4 lines (k = 49 each), 20 points left over
>     wall 1: y =  -0.364 x + -1.595 ( -20.0 deg), 133 inliers
>     wall 2: y =   2.745 x +  5.848 (  70.0 deg), 102 inliers
>     wall 3: y =  -0.363 x +  4.788 ( -20.0 deg), 74 inliers
>     wall 4: y =   2.743 x + -20.435 (  70.0 deg), 31 inliers
> ```

> **✅ Checkpoint**
>
> `python3 check.py 3` passes. Four walls in four colours, about 20 points left over.
