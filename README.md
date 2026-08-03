# A Constraint-Aware Many-Objective Path Planning System for Mobile Robots in Dynamic Environments

**Authors:** Muhammad Amjad, Shouwen Yao, Md Faishal Rahaman, Changsong Zheng  
**Affiliation:** School of Mechanical Engineering, Beijing Institute of Technology  
**Submitted to:** *Expert Systems with Applications*

## About the Paper

This repository accompanies the research paper *"A Constraint-Aware Many-Objective Path Planning System for Mobile Robots in Dynamic Environments"*. The paper presents an expert navigation system that performs time-budgeted many-objective path planning for mobile robots, balancing seven conflicting objectives—path length, curvature, obstacle clearance, smoothness, localization uncertainty, energy consumption, and stability—under strict onboard computational constraints. The core contribution is a constraint-aware evolutionary optimization framework that integrates feasibility-first constraint handling, clearance repair and clearance-aware mutation, a hybrid geometric initialization strategy, a validated physics-based energy model, a data-driven learned uncertainty model, and dynamic obstacle tracking. Extensive real-world validation on a Scout Mini UGV across 40 trials in four environments demonstrates robust collision-free navigation and practical onboard performance.

## Code Availability

The source code for the proposed framework will be made publicly available in this repository **upon acceptance/publication** of the paper.  
Currently, the repository contains only this placeholder.

Once the code is released, you will find:
- The full ROS 2 implementation of the many-objective evolutionary planner (extended NSGA‑III with problem-specific operators)
- Dynamic obstacle tracker (ego‑motion compensated candidate promotion, threat‑aware cost prediction)
- Data‑driven localization uncertainty model (Random Forest)
- Physics‑based energy model with hardware validation
- Hybrid initialization cascade (Bézier deviation, turning, corridor following)
- Configuration files and launch scripts for the Scout Mini UGV platform

## Citation

If you use this code in your research, please cite the corresponding paper (full citation will be added upon publication). A preliminary BibTeX entry will be provided here after the paper is accepted.

## Contact

For questions about the code or the paper, please contact Muhammad Amjad at [muhammadamjad@bit.edu.cn](mailto:muhammadamjad@bit.edu.cn).

## License

The code will be released under an open-source license (to be determined) upon publication.
