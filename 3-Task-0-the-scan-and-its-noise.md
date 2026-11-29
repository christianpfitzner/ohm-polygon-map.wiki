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
> ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=0
> ```

1. In terminal 3, look at one scan:

   ```bash
   ros2 topic echo /muster/scan --once
   ```

   Fill in the first rows of table 2. How many beams are there? In which direction does beam 0 point, in which beam 90?
2. Read `scan_to_points` in `geometry.py`. Which beams does it drop, and why?

The range to a wall changes from scan to scan, because the laser is noisy. RANSAC needs a threshold $`\tau`$ for “close to the line”, so you measure the noise first.

> **📖 Lecture script, section 2.2.3, the one-dimensional case**
>
> The least-squares estimate of a constant from the readings $`\hat x_1 \dots \hat x_n`$ is their mean:
>
> ```math
> \tilde c = \frac 1n \sum_{i=1}^n \hat x_i . \qquad\qquad (2.18)
> ```

> ✏️ **STUDENT 0.1** &nbsp; 📄 [`student/line_fitting.py`, lines 22–25](https://github.com/christianpfitzner/ohm-polygon-map/blob/master/student/line_fitting.py#L22-L25) &nbsp; 💡 `python3 hint.py 0.1`
>
> `line_fitting.py`, `mean_and_std(values)`: the mean (2.18) and the sample standard deviation $`\sigma = \sqrt{\frac{1}{n-1}\sum_i (\hat x_i - \tilde c)^2}`$.
>
> <details><summary>Placeholder 0.1 in <code>student/line_fitting.py</code></summary>
>
> ```python
> # the mean of the values (eq. 2.18), and the sample standard deviation: how far they scatter around it
> # TODO STUDENT 0.1
> raise NotImplementedError("STUDENT 0.1")
> return mean, std
> ```
>
> </details>

Run the node with `stage:=0`. It collects beam 250 over 100 scans (5 s), which hits the lower wall at a right angle ([fig. 1](Home#1-overview)). It prints the mean, $`\sigma`$ and $`\tau = 3\sigma`$. Repeat with another beam, e.g. `-p noise_beam:=90`.

**Table 2:** The scan and its noise. Fill in.

|  | beam 250 | beam 90 |
|---|---|---|
| `angle_increment`, number of beams |   |   |
| `range_max`, a beam without echo |   |   |
| mean range $`\tilde c`$ |   |   |
| $`\sigma`$ |   |   |
| $`\tau = 3\sigma`$ |   |   |

> **👁 What you should see**
>
> <img src="images/rviz_stage0.png" alt="rviz_stage0">
>
> tick `raw scan` in the list of displays of RViz; terminal 2:
>
> ```text
> [0] beam 250 over 100 scans: mean 1.4992 m, sigma 14.6 mm -> tau = 3 sigma = 43.8 mm
> ```

> **✅ Checkpoint**
>
> $`\sigma`$ is about the same for both beams. Why $`3\sigma`$? What share of the points on a wall lies closer than $`\tau`$ to it?
