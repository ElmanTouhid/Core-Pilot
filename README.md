<!-- CorePilot README | polished project overview -->

<div align="center">

# ⚡ CorePilot

### An Interactive CPU Process Scheduling Simulator

**See how operating systems choose processes, one scheduling decision at a time.**

<br />

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_CorePilot-274690?style=for-the-badge&logo=vercel&logoColor=white)](https://corepilot-blue.vercel.app/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=222222)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-Structure-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Deploy on Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)

<br />

*Built as a Data Structures and Algorithms course project.*

</div>

---

## 🚀 What is CorePilot?

CorePilot is a browser-based **CPU scheduling simulator** that makes classic operating-system scheduling algorithms easier to understand.

Instead of only showing the final numbers, CorePilot lets you enter processes, select a scheduling algorithm, step through the execution timeline, and inspect how the ready list changes.

The project connects three scheduling strategies with three custom data structures:

| Scheduling algorithm | Data structure | Scheduling idea |
|:---|:---|:---|
| **First Come, First Served (FCFS)** | Queue | The earliest-arriving ready process runs first. |
| **Non-Preemptive Priority** | Min-Heap | The ready process with the highest priority runs first. |
| **Round Robin** | Circular Queue | Each ready process receives a time slice. |

> **The core idea:** learn the algorithm and the data structure together.

## ✨ What you can do

<table>
<tr>
<td width="50%" valign="top">

### 🧩 Build a workload
- Add processes manually.
- Set process ID, arrival time, burst time, and priority.
- Validate process input before running a simulation.

</td>
<td width="50%" valign="top">

### 🎛️ Run a simulation
- Choose FCFS, Priority, or Round Robin.
- Set a time quantum for Round Robin.
- Start, pause, step through, and restart execution.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 Follow CPU execution
- Watch the Gantt chart build as the simulation advances.
- See the current CPU status and simulation time.
- Identify idle periods and process execution intervals.

</td>
<td width="50%" valign="top">

### 📈 Compare results
- View completion time for each process.
- Calculate waiting and turnaround time.
- Compare average waiting and turnaround times.

</td>
</tr>
</table>

## 🧠 The DSA behind the simulator

CorePilot implements the data structures used by its scheduling algorithms in JavaScript rather than relying on built-in queue or priority-queue libraries.

<details open>
<summary><strong>1. Queue — FCFS</strong></summary>

A FIFO (First In, First Out) structure. Processes are added at the rear and selected from the front.

**Implemented operations:** `enqueue`, `dequeue`, `peek`, `isEmpty`, `size`, `clear`, and `toArray`.

</details>

<details open>
<summary><strong>2. Min-Heap — Priority Scheduling</strong></summary>

A custom Min-Heap selects the process with the highest scheduling priority. **A smaller priority number means a higher priority.**

Tie-breaking is deterministic:
1. Smaller priority number first.
2. Earlier arrival time next.
3. Lexicographically smaller process ID if both are equal.

**Implemented operations:** insertion, `extractMin`, `peek`, `heapifyUp`, and `heapifyDown`.

</details>

<details open>
<summary><strong>3. Circular Queue — Round Robin</strong></summary>

A fixed-capacity circular queue tracks the ready processes. Its front and rear positions wrap around using modulo arithmetic. An unfinished process returns to the rear after its time slice.

**Implemented operations:** `enqueue`, `dequeue`, `peek`, `isEmpty`, `isFull`, `size`, `clear`, and `toArray`.

</details>

## ⚙️ How it works

1. Add processes with their arrival time and burst time. Priority is required for Priority Scheduling.
2. Select an algorithm. For Round Robin, provide a positive time quantum.
3. The simulator builds an execution timeline using the selected scheduling algorithm.
4. Use the playback controls to reveal the timeline step by step.
5. Review the per-process metrics and averages.

### Scheduling rules

- The CPU executes one process at a time.
- A process cannot run before its arrival time.
- If no process is ready, the CPU stays idle until the next arrival.
- Priority Scheduling is **non-preemptive**.
- Round Robin runs a process for up to one time quantum before re-queuing it if it is unfinished.
- Equal-priority processes are ordered by arrival time, then process ID.

## 🗺️ Project architecture

The application is organized into separate modules so the data structures, algorithms, simulation engine, and interface remain easy to follow.

```mermaid
flowchart TD
    A[User Interface<br/>index.html + style.css] --> B[main.js]
    B --> C[Simulation Engine]
    C --> D[FCFS]
    C --> E[Priority Scheduling]
    C --> F[Round Robin]
    D --> G[Custom Queue]
    E --> H[Custom Min-Heap]
    F --> I[Custom Circular Queue]
    C --> J[Metrics + Execution Timeline]
    J --> K[Gantt Chart + Results]
```

### Repository structure

```text
Core-Pilot/
├── Algorithms/
│   ├── Comparison.js
│   ├── FCFS.js
│   ├── Priority.js
│   └── RoundRobin.js
├── DS/
│   ├── CircularQueue.js
│   ├── MinHeap.js
│   └── Queue.js
├── Simulation/
│   ├── Metrics.js
│   └── Simulator.js
├── index.html
├── main.js
├── style.css
└── README.md
```

## 📐 Performance metrics

For every process, the simulator calculates:

| Metric | Meaning | Formula |
|:---|:---|:---|
| **Completion Time (CT)** | When the process finishes. | Determined by the execution timeline |
| **Turnaround Time (TAT)** | Total time from arrival to completion. | `CT - AT` |
| **Waiting Time (WT)** | Total time spent waiting. | `TAT - BT` |

- **AT** = Arrival Time
- **BT** = Burst Time

The simulator also calculates average waiting time, average turnaround time, and CPU utilization in its simulation results.

## 🛠️ Built with

| Technology | Role |
|:---|:---|
| **HTML5** | Application structure |
| **CSS3** | Layout, styling, and responsive presentation |
| **JavaScript (ES Modules)** | Data structures, algorithms, simulation, and interface logic |
| **Git & GitHub** | Version control and collaboration |
| **Vercel** | Deployment |

CorePilot runs as a client-side web application. It does not manage real operating-system processes or control the host computer's CPU.

## ▶️ Run locally

You can run the project locally with a simple static development server.

1. Clone the repository:

   ```bash
   git clone https://github.com/ElmanTouhid/Core-Pilot.git
   ```

2. Open the project folder:

   ```bash
   cd Core-Pilot
   ```

3. Start a local server (for example, with the VS Code Live Server extension) and open the served `index.html` page.

> The project uses JavaScript ES modules, so opening the HTML file directly with a `file://` URL may not work in every browser.

## 👥 Team

| Member | GitHub |
|:---|:---|
| **Elman Touhid** | [@ElmanTouhid](https://github.com/ElmanTouhid) |
| **Towsif Mahmood** | [@towsif9o9](https://github.com/towsif9o9) |

**Team:** 101_Forge

## 🎯 Scope

CorePilot is designed for learning and demonstrating CPU scheduling and data structures. The current project focuses on a single simulated CPU and three algorithms: FCFS, non-preemptive Priority Scheduling, and Round Robin.

The DSA visualization in the current interface is a **conceptual ready-process view derived from the execution timeline**. It is not a frame-by-frame animation of every internal queue or heap operation.

---

<div align="center">

### ⚡ CorePilot

**Making CPU scheduling decisions visible, understandable, and measurable.**

[Open the Live Demo](https://corepilot-blue.vercel.app/) · [Explore the Source Code](https://github.com/ElmanTouhid/Core-Pilot)

</div>
