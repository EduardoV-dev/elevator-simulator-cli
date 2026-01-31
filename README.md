# 🚪 Concurrent Elevator System Simulator (CLI App)

## **Project Overview**

This is a command-line driven simulator of an elevator system for a multi-story building, written in Go and focused on concurrency, channels, mutexes, and advanced Go synchronization. It models a building with `N` floors and `M` elevators, where user ride requests are generated during the simulation and handled in real time by concurrent elevator processes. The program runs for a configurable simulation length and prints out elevator movements, events, and system statistics.

---

## **How it Should Work**

1. **Initialization**
   - On startup, user provides parameters via CLI: number of elevators, floors, simulation duration, and request frequency.
   - Simulation initializes elevators and prepares channels for request/assignment communication.

2. **Simulation Loop**
   - Time is simulated in discrete ticks (e.g., every 100ms or 1s).
   - At each tick:
     - User requests may be generated (randomly or per a rate).
     - Pending requests are dispatched by the controller to elevators via channels.
     - Each elevator decides on movement, picks up or drops off users, and communicates back its state.
     - The main event loop aggregates state and outputs a tick-by-tick record of the system.

3. **Termination**
   - Simulation runs for the configured duration.
   - At the end, a summary is printed: ride statistics, elevator utilization, average wait/travel times, and anomaly counts.

---

## **Use Cases**

### 1. **Simple Simulation**

> User wants to see how the elevator system handles random requests in a 10-floor building with 3 elevators for 5 minutes.

- Configure simulation: `--elevators 3 --floors 10 --duration 300`
- Observe printed events of elevators moving, handling requests, and summary at end.

---

### 2. **Stress Test**

> User simulates a busy time by increasing the ride-request frequency.

- Run with `--request-rate 1s` (one new request per second on average; maybe random)
- Watch for system congestion, request queue buildup, and how efficiently elevators manage loads.

---

### 3. **Low Traffic/Idle Analysis**

> User uses low `--request-rate 15s` (one request every 15 seconds) to see how elevators idle and respond to rare requests.

---

### 4. **Behavior Analysis**

> User tweaks elevator or assignment strategy (future extension via CLI flag) to investigate effects, e.g. using “nearest-car” vs “round-robin” dispatcher.

---

### 5. **Statistics and Debugging**

> At the end, user analyzes summary for:

- Average wait time from request to pickup
- Average travel time
- Elevator utilization (how much time each spent moving/idle)
- Number of requests handled per elevator

---

## **CLI Options (Recommended Flags)**

| Flag             | Shorthand | Default | Description                                                         |
| ---------------- | --------- | ------- | ------------------------------------------------------------------- |
| `--elevators`    | `-e`      | 3       | Number of elevators in the building                                 |
| `--floors`       | `-f`      | 10      | Number of floors in the building                                    |
| `--duration`     | `-d`      | 120     | Simulation duration, in seconds                                     |
| `--request-rate` | `-r`      | 5s      | (Average) interval between new user requests. Accepts e.g. 1s,500ms |
| `--seed`         |           |         | (Optional) Random seed for reproducible simulations                 |
| `--output`       | `-o`      | stdout  | (Optional) Output file for logs/statistics, default: terminal       |
| `--tick`         | `-t`      | 1s      | Simulation tick interval (real time per tick; can be <1s for speed) |
| `--log-events`   |           | false   | Print each event (pickup, move, dropoff) per tick to stdout         |
| `--help`         | `-h`      |         | Show usage help                                                     |

> You can use the [cobra](https://github.com/spf13/cobra) or [flag](https://pkg.go.dev/flag) package in Go for CLI flag parsing.

---

## **Overall Implementation Plan**

### **1. Initialization**

- Parse CLI flags and print configuration.
- Initialize stats, elevator structs, channels, and controller/controller goroutine.

### **2. Main Simulation Loop**

- For each tick:
  - Possibly generate one or more new user requests and send to controller.
  - Controller assigns pending requests to elevators (using assignment algorithm).
  - Each elevator (a goroutine) processes its queue, moves, opens/closes doors, handles pickups/dropoffs.
  - Log events or collect into a log buffer.
  - Sleep for the tick duration (`time.Sleep()`) then proceed.

### **3. Synchronization & Concurrency**

- Use goroutines for each elevator, controller, and possibly request generator or logger.
- Channels for communication:
  - User requests → Controller
  - Controller → Elevator assignment
  - Elevators → Event reporting/logging/statistics
- Mutex or sync.Map for shared stats aggregation (wait/travel times, per-elevator counts, pending queue).

### **4. Termination & Summary**

- After duration ticks elapse: signal all goroutines to finish (use a `done` channel, context, or WaitGroup).
- Collect and print or save statistics.

---

## **(Optional) Advanced Extensions**

- Make elevator assignment strategies pluggable (flag: `--dispatch-strategy [nearest|round-robin|least-used]`).
- Simulate elevator breakdowns/recovery.
- Support for "priority" requests (e.g., for moving cart or VIP).
- Visualization: Output per-tick building state as ASCII art.

---

# 🧩 **Example CLI Usage**

```sh
elevator-sim --elevators 4 --floors 15 --duration 180 --request-rate 2s --tick 500ms --log-events
```

or with short flags:

```sh
elevator-sim -e 4 -f 15 -d 180 -r 2s -t 500ms --log-events
```

---

## **Summary**

This CLI application offers a robust and extensible playground for deepening your Go concurrency knowledge through a realistic, fun, and non-trivial simulation. It’s structured for clean command-line use, easy diagnostics, and future extensibility.

**Would you like a directory/file layout, example structs, or a more step-by-step breakdown of the flow for any subsystem?**
