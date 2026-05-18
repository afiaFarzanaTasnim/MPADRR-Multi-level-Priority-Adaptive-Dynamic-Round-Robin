# MPADRR — Multi-level Priority-Adaptive Dynamic Round Robin

A CPU scheduling algorithm proposed and benchmarked as part of an Operating Systems research project. MPADRR extends classic Round Robin with six targeted improvements to reduce waiting time, turnaround time, and unnecessary context switches across mixed-priority workloads.

---

## What is MPADRR?

Standard Round Robin treats every task the same — fixed time slice, no priority awareness, no starvation prevention. MPADRR fixes that with:

1. **Percentile-based per-class quantum** — Class 1 uses P25, Class 2 uses P50, Class 3 uses P75 of remaining burst times. Responsive for high-priority, efficient for low-priority.
2. **Priority preemption** — if Class-1 tasks pile up while a Class-3 task is running, the Class-3 task is immediately paused.
3. **Multi-level aging** — Class-3 tasks waiting ≥ T_age get promoted to Class-2. Class-2 tasks waiting ≥ 2.5×T_age get promoted to Class-1. Eliminates starvation.
4. **Pressure-aware dynamic quotas** — each cycle, slots are distributed as `weight × √(queue_size + 1)`. Busy high-priority queues get more turns without starving others.
5. **Near-done burst acceleration** — if a task has ≤ 35% of its original burst remaining, it completes immediately instead of being interrupted.
6. **Adaptive quantum feedback** — every 200 dispatches, the scheduler checks its preemption rate and scales quanta up or down automatically.

---

## Algorithms Compared

| Algorithm | Description |
|-----------|-------------|
| **RR-10** | Baseline Round Robin, fixed quantum of 10 |
| **MPADRR** | Our proposed algorithm |
| **ERRDTQ** | Enhanced RR with Dynamic Time Quantum (P80 global) |
| **RRAPS** | RR with Adaptive Priority Scheduling (per-class quartiles) |

---

## Dataset

Benchmarked on [Google Borg Cluster Traces](https://github.com/google/cluster-data) at four scales:

- 20,000 tasks
- 40,000 tasks
- 60,000 tasks
- 80,000 tasks

Burst times scaled to [5, 60] units. Arrivals distributed to achieve ~2.5× system load. Priority classes mapped from Borg scheduling_class and priority fields.

---

## Metrics

| Metric | Description |
|--------|-------------|
| AWT | Average Waiting Time = finish_time − arrival − burst |
| ATAT | Average Turnaround Time = finish_time − arrival |
| NCS | Number of Context Switches |

Lower is better for all three.

---

## Results Summary

MPADRR consistently outperformed all three comparison algorithms on AWT and ATAT at larger dataset sizes (40K–80K), where its adaptive features have the most impact. RR-10 degrades fastest at scale. ERRDTQ performs well at small sizes but lacks priority awareness. RRAPS is competitive at small sizes but suffers at scale due to strict priority ordering causing lower-class starvation.

---

## Repository Structure
├── finalShown.ipynb                  # Main notebook with all algorithms and results
├── Images/                           # Flowchart and diagrams
├── Attempts that didnt cut it/       # Earlier iterations and experiments
├── borg_sample.csv                   # Sample of the Borg dataset used
└── README.md

---

## How to Run

1. Clone the repo
2. Upload `raw_borg_clusters.csv` from [Kaggle](https://www.kaggle.com/datasets/ericgitonga/borg-traces) or use `borg_sample.csv`
3. Open `finalShown.ipynb` in Jupyter or Kaggle
4. Update `CSV_PATH` to point to your dataset
5. Run all cells in order

---

## Authors

Developed as part of an Operating Systems course research project.

---