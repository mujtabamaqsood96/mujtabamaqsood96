# Robotics and embedded systems

I build robot prototypes that connect camera input, motion planning, and low-level motor control. My final-year project brought those pieces together on a physical two-arm robot.

**[Browse my engineering portfolio](https://mujtabamaqsood96.github.io/portfolio/)** for the Nexus-XLe case study, FPGA lab designs, and other robotics and embedded projects.

## Featured project · Nexus-XLe

What should two robot arms do if they need to pause or change course while passing an object? Nexus-XLe reads printed **PAUSE** and **AVOID** signs and changes the next motor command while preserving the order of the grip exchange. In a separate experiment, the arms learned to move a book together from demonstrations recorded on the physical rig.

**[Watch the demos](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/demos.md)** · [Read the project overview](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/project.md) · [Try the offline examples](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/quick-start.md) · [Download the research snapshot](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/releases/tag/v0.1.0)

<a href="https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/learning-and-vision.md#physical-book-move"><img src="https://raw.githubusercontent.com/mujtabamaqsood96/Nexus-XLe-Public/932c76330dd96f3a37aba354dca90227bcaae47b/docs/media/physical-book-carry.png" alt="Two physical robot arms gripping a book from opposite sides at the start of the carry" width="600"></a>

*The physical arms hold a book at the start of a learned carry.*

### What I worked on

| Area | Contribution |
| --- | --- |
| FPGA and embedded control | Implemented the printed-sign decoder and motor-command arbitration in Verilog. The FPGA also maps one arm’s joint targets to the other for copy and mirror motion. [Architecture](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/architecture.md) · [Verilog and testbenches](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/tree/main/fpga) |
| Robot learning and simulation | Recorded demonstrations in MuJoCo, fine-tuned SmolVLA for taught motion, and compared three ways to train the follower arm. [Learning experiments](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/learning-and-vision.md#learning-and-tracking-in-mujoco) |
| Computer vision | Compared object detectors trained on simulated images and measured how lighting and colour variation affected book localisation on real photos. [Vision experiment](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/learning-and-vision.md#book-detection-and-pickup) |

### Results you can check

- **0.403 ms median** from stored-frame completion to the first changed hold command across nine FPGA bench replays. The bench used simulated servo replies and measured command timing. [Results and trace verifier](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/reproduce-results.md)
- **24 of 24 follower checks passed** in the MuJoCo flow-matching evaluation. The compared methods had different training histories. [Comparison and test setup](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/blob/main/docs/learning-and-vision.md#learning-and-tracking-in-mujoco)

The Python examples and timing checks run without robot hardware. [Windows and Linux check run](https://github.com/mujtabamaqsood96/Nexus-XLe-Public/actions/runs/46658341786)
