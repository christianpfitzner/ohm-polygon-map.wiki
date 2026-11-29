⏱ 20 min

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
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=4
> ```

Two walls meet in a corner: where both line equations hold,

```math
m_1 x + t_1 = m_2 x + t_2 \quad\Rightarrow\quad x = \frac{t_2 - t_1}{m_1 - m_2}, \qquad y = m_1 x + t_1 . \qquad\qquad (1)
```

Four lines make six pairs. Two of these pairs are opposite walls, which are parallel and have no corner.

> ✏️ **STUDENT 4.1** &nbsp; 📄 [`student/line_fitting.py`, lines 120–123](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L120-L123) &nbsp; 💡 `python3 hint.py 4.1`
>
> `intersect(l1, l2, min_angle)`: $`x`$ and $`y`$ with eq. (1). Parallel lines (an angle below `min_angle`) are already caught.
>
> <details><summary>Placeholder 4.1 in <code>student/line_fitting.py</code></summary>
>
> ```python
> # the corner lies on both lines: first where along the axis they are equally high, then that height
> # TODO STUDENT 4.1
> raise NotImplementedError("STUDENT 4.1")
> return x, y
> ```
>
> </details>

The given `room_corners(lines, intersect)` calls your `intersect` on all pairs, drops the `None`s and orders the corners around their centre, so that they form a polygon. Run the node with `stage:=4`. RViz draws the room polygon in red with the length of each side; the node also prints the angles at the corners.

**Table 4:** The room. Fill in.

|  | side 1 | side 2 | side 3 | side 4 |
|---|---|---|---|---|
| length in m |   |   |   |   |
| angle at its first corner |   |   |   |   |

- Which corner was never measured? How far is it from the nearest scan point?
- Why is `min_angle` needed, and not `m1 == m2`?

> **👁 What you should see**
>
> <img src="images/rviz_stage4.png" alt="rviz_stage4">
>
> terminal 2:
>
> ```text
> [3] 360 points: 4 lines (k = 49 each), 20 points left over
>     wall 1: y =  -0.364 x + -1.597 ( -20.0 deg), 133 inliers
>     wall 2: y =   2.737 x +  5.836 (  69.9 deg), 102 inliers
>     wall 3: y =  -0.363 x +  4.785 ( -19.9 deg), 74 inliers
>     wall 4: y =   2.770 x + -20.597 (  70.2 deg), 31 inliers
> [4] 4 corners: (-2.397, -0.725), (6.062, -3.803), (8.102, 1.848), (-0.339, 4.908)
>     sides 9.002, 6.008, 8.979, 5.997 m, angles 89.9, 89.9, 90.1, 90.1 deg
> ```

> **✅ Checkpoint**
>
> `python3 check.py 4` passes. The sides are $`9`$ and $`6\,\mathrm{m}`$ within a few centimetres, the angles $`90^\circ`$ within a few tenths of a degree.
