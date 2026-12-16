# Nikolaos Kordas

I study Electrical and Computer Engineering at the **National Technical University of Athens (NTUA)**. I'm interested in how robots plan their motion and how feedback controllers keep them on track.

## Diploma thesis · Multi-agent trajectory scaling

How can a group of agents follow planned trajectories when those paths bring them too close together? In my ongoing thesis, I'm studying how spatial scaling changes both the clearance between agents and the distance they travel.

| Ring pinch · 12 agents | Overtaking · 8 agents |
|:---:|:---:|
| ![Twelve agents moving through a ring pinch](assets/ring12_pinch.gif) | ![Eight agents overtaking one another](assets/overtaking_8.gif) |

In both simulations, the original trajectories led to overlap. After scaling, the agents stayed apart, at the cost of longer paths.

| Preliminary simulation results | Ring pinch | Overtaking |
|---|---:|---:|
| Minimum gap before scaling | −0.343 m | −0.360 m |
| Minimum gap after scaling | +0.080 m | +0.069 m |
| Increase in path length | 14.3% | 10.7% |

The gap is measured between agent boundaries. A negative value means overlap. These results describe the two runs shown above.

## Robotics & Mentoring · RoboCup RMRC

**MakerLab Elite — Team Mentor | 2024–2026**

I mentored four high school students preparing for the
RoboCup Rescue Rapidly Manufactured Robot Challenge,
guiding them through software development and robotics
problems.

I also recreated the competition courses in Webots so
the team could test robot behaviour in simulation
alongside physical testing.

<p align="center">
  <img src="assets/rmrc-robot.jpg" width="18%" alt="MakerLab Elite robot on the wooden test course">
  <img src="assets/rmrc-webots.png" width="77%" alt="Simulated robot on the Crossover Slope course in Webots">
</p>

*Left: MakerLab Elite robot (Fig. 41). Right: Crossover Slope in Webots (Fig. 40).*

[Team Description Manual — RoboCup 2026 (PDF)](https://drive.google.com/file/d/12TDU5ZbUeWVWsbHJtmzGaUkbtrPap9pn/view?usp=sharing)

## Other projects

- **Control** — I co-developed a [Webots lab on pendulum swing-up and stabilization](https://github.com/orion-3464/CartPoleControl) for NTUA’s Control Systems Design course.
- **Robotics** — We used a [seven-joint arm in Gazebo](https://github.com/orion-3464/Dexterity-Arm) to study how a robot can adjust its posture while its tool follows a straight line.
- **Systems programming** — I built a [PCL compiler in C++](https://github.com/orion-3464/PCL-compiler) that generates native executables using LLVM.
