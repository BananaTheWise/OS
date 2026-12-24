# CPU Scheduling Simulator (OS Phase 1)

<p align="center">
  <strong>Interactive PySide6 desktop simulator for 6 classic Operating System CPU scheduling algorithms</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/GUI-PySide6%20(Qt6)-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PySide6">
  <img src="https://img.shields.io/badge/Course-Operating%20Systems-orange?style=flat-square" alt="OS">
</p>

A university Operating Systems project that simulates six CPU scheduling algorithms, computes turnaround and waiting times per process, averages key performance metrics, and prints an execution **Gantt chart** inside a customizable dark-mode **PySide6** interface.

## Team Members

*   Ahmed Badr 20235622
*   Nader Sherif 20231538
*   Mohamed Amr 20234888
*   Abdelrahman Mahmoud 20240068
*   Youssef Ahmed 20230172

## Screenshots

| Algorithm Selector | Process Input | Round Robin Output & Gantt Chart |
| :---: | :---: | :---: |
| ![Algorithm Selector](docs/screenshots/os-algorithms.png) | ![Round Robin Input](docs/screenshots/os-rr-input.png) | ![Round Robin Output](docs/screenshots/os-rr-output.png) |

## Supported Scheduling Algorithms

| Algorithm | Type | Function |
|-----------|------|----------|
| **First Come First Serve (FCFS)** | Non-preemptive | `FCFS` |
| **Shortest Job First (SJF)** | Non-preemptive | `SJF` |
| **Shortest Remaining Time First (SRTF)** | Preemptive | `SRT` |
| **Priority Scheduling** | Non-preemptive | `Priority_NP` |
| **Priority Scheduling (Preemptive)** | Preemptive | `Priority_P` |
| **Round Robin (RR)** | Preemptive (time quantum) | `Round_Robin` |

## Features

- **Customizable Theme:** Pick from multiple accent colors on startup.
- **Keyboard-Friendly Navigation:** Cycle through algorithms and navigate screens smoothly.
- **Dynamic Process Table:** Add/remove processes with Arrival Time, Burst Time, Priority, or Time Quantum depending on the selected algorithm.
- **Detailed Results View:** Displays per-process Completion, Turnaround, and Waiting times, average metrics, and a timeline Gantt chart.

## Project Structure

```text
OS/
├── Main.py                 # Application entry point, theme styling & page navigation
├── Choose.py               # Algorithm selector page
├── Input.py                # Input forms for all 6 scheduling algorithms
├── Output.py               # Result tables, Gantt chart & averages display
├── Algorithm_Phase1.py     # Core CPU scheduling algorithm implementations
└── docs/
    └── screenshots/        # Captured GUI previews
```

## Getting Started

```bash
pip install PySide6
python Main.py
```
