**Your own copy.** Clone `ohm-polygon-map` into the `src/` folder of your workspace:

```bash
git clone https://github.com/christianpfitzner/ohm-polygon-map.git
```

Optional: fork it on GitHub first (button *Fork* at the top right) and clone your fork instead, `git@github.com:<your-name>/ohm-polygon-map.git`. Then you can commit after every task and push, so nothing is lost at the end of the session. The simulator is still there from lab 1; update it:

```bash
git -C ir-mecanum-lab pull
```

**Build.** Build once, then source the workspace in every new terminal:

```bash
colcon build --symlink-install --packages-select mecanum_lab_interfaces mecanum_lab ohm_polygon_map
```

```bash
source install/setup.bash
```

After a change to your code, start the node again. There is no need to build again.

**Simulator.** One launch file starts the simulator in the hall `box` and RViz. The robot stands still; the keys do not move it.

```bash
ros2 launch ohm_polygon_map box.launch.py
```

**Your files.** `student/line_fitting.py` (tasks 0 to 4) and `student/circle_fitting.py` (task 5), plain Python without ROS. In every function the checks (too few points, `None`, parallel lines, …) are already there. You write only the few lines in the middle, marked

```python
# the slope from the two points, then the offset from one point that lies on the line
# TODO STUDENT 1.1
raise NotImplementedError("STUDENT 1.1")
```

The comment above it says in words what goes there; the equation is in the task of this handout, and the `return` below shows the names to use. Replace the `raise` line by your code. Use only Python and `math`, no `numpy`. The helpers you call are given in `ohm_polygon_map/geometry.py`, the drawing in RViz in `ohm_polygon_map/rviz_draw.py`. You do not change these files.

**The node.** `student/polygon_map_node.py` is given. It subscribes to the scan, calls your functions and draws the result in RViz. The parameter `stage` says how far it goes, from 0 (the noise) to 5 (the circle). It runs in a second terminal:

```bash
ros2 run ohm_polygon_map polygon_map_node.py --ros-args -p stage:=1
```

Every 2 s it takes the newest scan and prints what it found. If a function is not written yet, the node stops with `NotImplementedError: STUDENT 1.1`. That block is the next one to write.

**Self check.** The tests try your functions on made-up points, one stage at a time. In the folder `ohm_polygon_map`:

```bash
python3 check.py 1
```

The same from any folder:

```bash
ros2 run ohm_polygon_map check.py 1
```

`check.py 1` lists every block of stage 1 as *empty*, *fails* or *passes*, `check.py 1.2` runs the tests of stage 1 and shows what went wrong, `check.py` alone every stage of the lab.

**Three terminals.** All of them in the workspace, sourced.

|  |  |  |
|---|---|---|
| terminal 1 | simulator and RViz | stays open the whole session |
| terminal 2 | your node | Ctrl-C and start again after every change |
| terminal 3 | tests, hints, `ros2 topic` |   |

Every task starts with a box *Running*: what terminals 1 and 2 run. It ends with *What you should see*: RViz and terminal 2 when the task is done. RViz shows only the scan and what your node draws, not the walls of the hall. The numbers change a little from scan to scan.

**Hints.** Every block has three hints: the idea, how to write it in Python, and the code. Each call opens the next one, in the folder `ohm-polygon-map`:

```bash
python3 hint.py 1.3
```

`python3 hint.py` alone shows the hints you have opened. The first hint of a block opens at once, the next one only after a try of your own (the `raise` line is gone) and five minutes after the previous one.

<img src="images/pipeline.png" alt="pipeline">

*Figure 2: From the scan to the map. Red: you write it (the number is the task). Grey: given.*
