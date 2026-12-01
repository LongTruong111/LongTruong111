<a name="profile-top"></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;section=header&amp;height=230&amp;color=0:0f172a,50:4338ca,100:0ea5e9&amp;text=Long%20Truong&amp;fontSize=64&amp;fontColor=ffffff&amp;fontAlignY=41&amp;desc=Digital%20Design%20and%20Design%20Verification&amp;descSize=18&amp;descAlignY=60&amp;animation=fadeIn" width="100%" alt="Long Truong · Digital Design and Design Verification" />

*Always learning, always improving · Small steps toward bigger goals*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/longtruongducduy)
[![Repositories](https://img.shields.io/badge/Repositories-312E81?style=for-the-badge&logo=github&logoColor=white)](https://github.com/LongTruong111?tab=repositories)

[About Me](#about-me) · [Technical Skills](#technical-skills) · [Research](#research) · [Projects](#projects)

</div>

---

## About Me

Hi! I'm Long, a Computer Engineering student with a strong interest in **Digital Design and Design Verification**.

I believe engineering involves making designs work and understanding how they work, why they work, and how to verify them.

My approach to learning and engineering is guided by three core principles.

| Principle | Mindset |
| :--- | :--- |
| **First Principles** | Build an understanding from fundamentals and check the assumptions behind a design. |
| **Learn by Doing** | Bridge the gap between theory and practice through experimentation, problem-solving, and continuous improvement. |
| **Question and Verify** | Think critically, challenge assumptions, and draw conclusions based on evidence. |

## Technical Skills

### Hardware & Programming Languages

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-5C2D91?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

### Digital Design

![RTL Design](https://img.shields.io/badge/RTL_Design-0EA5E9?style=flat-square)
![FSM](https://img.shields.io/badge/FSM-0EA5E9?style=flat-square)
![UART](https://img.shields.io/badge/UART-0EA5E9?style=flat-square)
![FIFO](https://img.shields.io/badge/FIFO-0EA5E9?style=flat-square)

### Verification Methodologies

![Layered Testbench Architecture](https://img.shields.io/badge/Layered_Testbench_Architecture-0EA5E9?style=flat-square)
![OOP](https://img.shields.io/badge/OOP-0EA5E9?style=flat-square)
![Directed Testing](https://img.shields.io/badge/Directed_Testing-2563EB?style=flat-square)
![Constrained-Random Verification](https://img.shields.io/badge/Constrained--Random_Verification-2563EB?style=flat-square)
![SVA](https://img.shields.io/badge/SVA-8B5CF6?style=flat-square)
![Functional Coverage](https://img.shields.io/badge/Functional_Coverage-16A34A?style=flat-square)
![Scoreboarding](https://img.shields.io/badge/Scoreboarding-475569?style=flat-square)
![Mutation Testing](https://img.shields.io/badge/Mutation_Testing-EC4899?style=flat-square)

### Tools & Frameworks

![Verilator](https://img.shields.io/badge/Verilator-00599C?style=flat-square)
![Icarus Verilog](https://img.shields.io/badge/Icarus_Verilog-475569?style=flat-square)
![GTKWave](https://img.shields.io/badge/GTKWave-475569?style=flat-square)
![cocotb](https://img.shields.io/badge/cocotb-FFB000?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git/GitHub](https://img.shields.io/static/v1?message=Git%2FGitHub&color=F05032&style=flat-square&logo=git&logoColor=white)

---

## Research

### RV32I Data Hazard Verification

**Test Instruction Sequence Generation Strategies for Data Hazard Verification of a Five-Stage RV32I Pipelined Processor**

[**View research repository →**](https://github.com/LongTruong111/riscv-pipeline-research)

> **Research Objective**  
> Investigate coverage saturation and the long tail of coverage closure in data hazard verification for a five-stage RV32I RISC-V processor.

#### Research & Implementation

- **Adaptive Stimulus Generation** - Develop a template-based Adaptive Coverage-Guided Stimulus (CGS) framework using an **epsilon-greedy multi-armed bandit**. Update template utility (Q-values) with the number of newly covered, attributable **L2 Intent bins per 1,000 accepted instructions** to guide stimulus allocation.
- **Self-Checking Verification** - Integrate a golden-reference architectural scoreboard with microarchitectural timing checkers to verify functional correctness, forwarding behavior, and pipeline stalls.
- **Experimental Evaluation** - Compare five stimulus-generation approaches.
  - Directed Testing
  - Pure Random
  - Static Weighted Random
  - Non-Adaptive CGS
  - Adaptive CGS
- **Evaluation Methodology** - Use Python, cocotb, and Verilator to evaluate coverage efficiency, saturation behavior, computational overhead, and fault-detection capability through independent-seed experiments, statistical analysis, fault injection, and mutation testing.

`Coverage Saturation` · `Adaptive Test Generation` · `Data Hazards` · `Checker Fidelity` · `Statistical Evaluation`

---

## Projects

### UART LED Controller

**Design and Verification of a UART-Based LED Controller**  
SystemVerilog RTL · Self-Checking Testbench

[**View project repository →**](https://github.com/LongTruong111/uart-led-controller)

A SystemVerilog controller receives ASCII commands over a 9,600-baud, 8N1 UART link to turn an LED off, turn it on, or start blinking.

#### Design & Verification

- **UART Receiver RTL** - A two-flip-flop synchronizer samples the incoming serial signal into the clock domain. The receiver qualifies the Start bit at its midpoint and checks the Stop bit before a valid byte reaches the LED controller.
- **LED Control RTL** - ASCII `0`, `1`, and `2` select OFF, ON, and BLINK. Repeating `2` restarts the blink sequence from the OFF phase. Unsupported commands and frames with an invalid Stop bit preserve the current mode and blink timing.
- **Self-Checking Testbench** - Checks received bytes, framing-error flags, and one-cycle receive-completion pulses. A cycle-based reference model predicts LED timing independently of the DUT blink counter and checks the output on each falling clock edge. Directed cases exercise command decoding, blink timing, framing-error rejection, and reset recovery.

#### Verification Results

| Metric | Result |
| :--- | :--- |
| Directed RTL Simulation | **10/10 PASS** |
| Simulator | Icarus Verilog 12.0 |

`RTL Design` · `UART RX` · `Finite State Machines` · `Self-Checking Verification` · `Cycle-Based Checking`

---

<div align="center">

[Connect on LinkedIn](https://www.linkedin.com/in/longtruongducduy) · [↑ Back to top](#profile-top)

<img src="https://capsule-render.vercel.app/api?type=waving&amp;section=footer&amp;height=84&amp;color=0:0b1026,50:312e81,100:0e7490" width="100%" alt="" />

</div>
