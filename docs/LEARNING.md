# Learning notes: gantt-trampoline

Built in 2020 next to the Centrale Nantes scheduling labs for [Trampoline](https://github.com/TrampolineRTOS/trampoline), an OSEK/AUTOSAR RTOS (the README's setup walks through those labs): turn Trampoline's execution traces into Gantt charts, then compare them with Rate Monotonic and Deadline Monotonic schedules computed from a task set.
After reading this you can read a Gantt chart, check a task set with the Liu & Layland bound, explain why that bound says nothing once deadlines are shorter than periods, and run a response-time analysis by hand.

## What it draws

Every chart below comes from running this repo's `main.py` on its bundled data (`python main.py 2` and `python main.py 1`, answers `1` and `2`), with figures saved instead of shown.

| Trampoline trace (`data/trace.json`) |
| :---: |
| ![Gantt chart of the bundled Trampoline trace: task1 runs, is preempted by task3, resumes, then task2 runs and the CPU goes idle](learning/trace-gantt.png) |

Task set used by mode 1 ([`main.py` L34-36](../main.py#L34-L36)): `t1 (C=2, T=6, D=6)`, `t2 (C=2, T=8, D=8)`, `t3 (C=1, T=8, D=2)`.

| Rate Monotonic | Deadline Monotonic |
| :---: | :---: |
| ![RM schedule: t3 has the lowest priority and first runs at t=4, after its deadline at t=2](learning/rm-gantt.png) | ![DM schedule: t3 has the highest priority and runs at t=0, meeting its deadline](learning/dm-gantt.png) |

Up arrows are releases, down arrows are the deadlines as the code computes them (see card 9).
Same tasks, same CPU: RM misses `t3`'s deadline, DM meets it.

## Concept map

```mermaid
flowchart LR
  T["Task model<br/>offset, C, T, D"] --> U["Utilisation U = Σ C/T"]
  U --> F{"U ≤ 1 ?<br/>feasible"}
  U --> LL{"U ≤ n·(2^(1/n) − 1) ?<br/>Liu & Layland, RM"}
  T --> P["Fixed priorities<br/>RM by T · DM by D"]
  P --> S["Schedule over the hyperperiod<br/>lcm of periods"]
  S --> G["Gantt chart"]
  TR["Trampoline trace<br/>READY · RUNNING · SUSPENDED"] --> G
  P --> R["Response-time analysis<br/>work in progress"]
```

- **Task model** (offset, computation `C`, period `T`, deadline `D`): `AutomaticTask`, [`lib/Tasks.py` L189-214](../lib/Tasks.py#L189-L214).
- **Utilisation and feasibility**: `check_feasibility`, [L236-249](../lib/Tasks.py#L236-L249).
- **RM / DM priority order and tests**: `schedRateMonotonic`, `schedDeadlineMonotonic`, `__checkRM`, `__checkDM`, [L285-472](../lib/Tasks.py#L285-L472).
- **Hyperperiod**: `__calcLCM`, [L474-479](../lib/Tasks.py#L474-L479).
- **Gantt drawing** with matplotlib `broken_barh` and arrows: [`lib/GanttPlot.py`](../lib/GanttPlot.py).
- **Trace reading** through Trampoline's own trace tools: [`lib/Trace.py`](../lib/Trace.py) and `generate_gantt_from_trace`, [L113-171](../lib/Tasks.py#L113-L171).
- **Response-time analysis** (unfinished): `response_time_analysis`, [L251-283](../lib/Tasks.py#L251-L283), and [`scripts/rta.py`](../scripts/rta.py).

## Flashcards

<details>
<summary><b>Q:</b> Define utilisation, hyperperiod, and "feasible" for a periodic task set.</summary>

**A:** Utilisation `U = Σ Cᵢ/Tᵢ`, the share of the CPU the tasks need. The hyperperiod is `lcm(Tᵢ)`: after it, the release pattern repeats.
`U ≤ 1` is necessary on one CPU. It is what `check_feasibility` tests ([L236-249](../lib/Tasks.py#L236-L249)).
For the mode-1 set: `U = 2/6 + 2/8 + 1/8 ≈ 0.708`, hyperperiod `lcm(6, 8, 8) = 24`.
</details>

<details>
<summary><b>Q:</b> What does the Liu & Layland bound say, and what does it assume?</summary>

**A:** With fixed RM priorities, `n` independent periodic tasks with `D = T` and preemption always meet their deadlines if `U ≤ n(2^(1/n) − 1)` (→ ln 2 ≈ 0.693 as n grows).
It is sufficient, not necessary: a set above the bound can still be schedulable.
The code computes it as `ll73` ([L409](../lib/Tasks.py#L409)).
</details>

<details>
<summary><b>Q:</b> The mode-1 set has U ≈ 0.708, under the 3-task bound of 0.780. Why does RM still miss <code>t3</code>'s deadline in the chart?</summary>

**A:** The bound assumes `D = T`. Here `t3` has `D = 2` but `T = 8`.
RM ranks by period, so `t3` (T=8) gets the lowest priority and first runs at t=4, two units late.
The code does notice `D ≠ T` and prints "Rate Monotonic not optimal", then plots anyway.
</details>

<details>
<summary><b>Q:</b> RM vs DM: when do they differ, and which is optimal?</summary>

**A:** RM orders by period, DM by relative deadline. They are the same when `D = T`.
For constrained deadlines (`D ≤ T`), DM is the optimal fixed-priority order (Leung & Whitehead, 1982): if any fixed priority order works, DM does.
The two charts above are that theorem on one task set.
</details>

<details>
<summary><b>Q:</b> Work it by hand: response-time analysis for <code>t3</code> under RM.</summary>

**A:** `Rᵢ = Cᵢ + Σ_{j ∈ hp(i)} ⌈Rᵢ/Tⱼ⌉ Cⱼ`, iterated to a fixed point.
Under RM, `t1` and `t2` are above `t3`: R = 1 → 1 + ⌈1/6⌉·2 + ⌈1/8⌉·2 = 5 → 1 + 2 + 2 = 5. Stable at **5 > D = 2**: miss.
Under DM `t3` is on top, so R = 1. RTA is exact for this model, unlike the utilisation bounds.
</details>

<details>
<summary><b>Q:</b> Spot the bug: why does <code>scripts/rta.py</code> crash with <code>'>' not supported between 'int' and 'NoneType'</code>?</summary>

**A:** `__compute_priorities` ([L481-491](../lib/Tasks.py#L481-L491)) takes `min` over **all** tasks on every pass and never removes the winner.
The same task gets every priority value and the others keep `None`, so the comparison in `__get_subset` fails.
Two more bugs wait behind it: `__get_subset` appends `self.tasks[t]` instead of the higher-priority task, and the recurrence divides `Rᵢ/Tⱼ` without the ceiling.
</details>

<details>
<summary><b>Q:</b> What does the line <code>if sum(uis) + 1 &lt;= 2</code> look like it wants to be?</summary>

**A:** Probably the hyperbolic bound (Bini & Buttazzo): RM is schedulable if `∏ (Uᵢ + 1) ≤ 2`. It is tighter than Liu & Layland.
With a sum instead of a product the test is just `U ≤ 1` ([L413](../lib/Tasks.py#L413)).
`rm_schedulable` also starts `True` and nothing sets it `False`, so `__checkRM` can never reject a set. The open question is whether that was a placeholder.
</details>

<details>
<summary><b>Q:</b> Is the RM/DM chart a true preemptive simulation?</summary>

**A:** Not quite. `__plotRM` places tasks in priority order and gives each job the first free run of `C` consecutive slots after its release ([L330-351](../lib/Tasks.py#L330-L351)). A job is never split.
Also, `ok` only remembers the **last** slot it checked, so a busy slot in the middle can be double-booked.
A real preemptive simulator advances time one tick at a time and always runs the highest-priority ready job (see `realtime-scheduler`).
</details>

<details>
<summary><b>Q:</b> Spot the bug in where the deadline arrows are drawn.</summary>

**A:** Deadlines are drawn at `i * D` ([L326](../lib/Tasks.py#L326)). The absolute deadline of job `k` is `k·T + D`.
For `t3` (T=8, D=2) the chart shows deadlines at 2, 4, 6 instead of 2, 10, 18. Look at the down arrows in the charts above.
</details>

<details>
<summary><b>Q:</b> In the trace chart, where do the block lengths come from?</summary>

**A:** Not from time. Every event in `data/trace.json` has `ts = 0`, and the code gives each `RUNNING` event a fixed 5-unit block (`DEFAULT_TASK_DURATION`, [L18](../lib/Tasks.py#L18)) placed after the previous one.
So the x-axis is event order. With a real timed trace you would draw from `ts` to the next state change.
</details>

<details>
<summary><b>Q:</b> Read the trace: what happens between <code>task1</code> and <code>task3</code>?</summary>

**A:** The events are: `task1 RUNNING`, then `task3 READY_AND_NEW`, `task1 READY`, `task3 RUNNING`.
`task3` has the highest static priority (3 in `data/tpl_static_info.json`), so it **preempts** `task1`, which drops back to READY and resumes after `task3` terminates.
`SUSPENDED`, `READY`, `RUNNING` and `WAITING` are the OSEK task states. `AUTOSTART` and `READY_AND_NEW` are extra states listed by Trampoline's trace tools.
</details>

<details>
<summary><b>Q:</b> What is priority inversion, and does this project model it?</summary>

**A:** A high-priority task blocks on a resource held by a low-priority task, while a medium-priority task runs and delays both. That is the 1997 Mars Pathfinder bug.
Fixes: priority inheritance, or a priority ceiling (OSEK resources use the ceiling protocol).
This repo does not model it: tasks are independent and the sample config has `"resource": []`. Exercise 5 adds it.
</details>

<details>
<summary><b>Q:</b> Interview: "Given n periodic tasks (C, T), is the set schedulable by RM?" What do you answer, in order?</summary>

**A:** 1) `U > 1` → no. 2) `U ≤ n(2^(1/n) − 1)` → yes. 3) Otherwise run response-time analysis per task (exact, pseudo-polynomial), or simulate one hyperperiod from a synchronous release.
Mention the assumptions: one CPU, preemptive, independent tasks, `D = T`, zero overhead.
</details>

<details>
<summary><b>Q:</b> Interview: EDF vs fixed priority in one breath.</summary>

**A:** EDF (earliest absolute deadline first) is optimal on one preemptive CPU, and with `D = T` it schedules any set with `U ≤ 1`.
Fixed priority is easier to certify and degrades predictably under overload: the lowest-priority tasks miss first. EDF can cascade misses.
The `AutomaticTask` docstring lists EDF as a TO DO.
</details>

## Try it yourself

1. **Fix the deadline arrows** so job `k` shows its deadline at `offset + k·T + D`.
   <details><summary>Hint</summary>Build the list from the same <code>i</code> as the release arrows: <code>[i*t.period + t.deadline for i in ...]</code>.</details>
2. **Make `__compute_priorities` correct**, then get `scripts/rta.py` to print 1, 3 and 5 for the mode-1 set under DM.
   <details><summary>Hint</summary>Sort once (<code>sorted(self.tasks.values(), key=...)</code>) and assign priorities from the sorted list. Use <code>math.ceil</code> in the recurrence and stop at a fixed point or when <code>R &gt; D</code>.</details>
3. **Use real time in the trace chart**: draw each RUNNING interval from its `ts` to the next state change.
   <details><summary>Hint</summary>Keep a <code>start[proc]</code> dict. Close the interval on READY, SUSPENDED or WAITING.</details>
4. **Write a tick-by-tick preemptive simulator** for RM, DM and EDF over one hyperperiod and compare it with the current plots.
   <details><summary>Hint</summary>At each tick: release jobs, pick the ready job with the best key (period, relative deadline or absolute deadline), run it for one tick, record misses.</details>
5. **Add one shared resource** and show priority inversion, then fix it with the priority ceiling.
   <details><summary>Hint</summary>Give each job a critical section <code>[start, end)</code> inside its C. The ceiling of a resource is the highest priority of any task that uses it.</details>

## Go deeper

- C. L. Liu and J. W. Layland, *Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment*, JACM 20(1), 1973.
- J. Y.-T. Leung and J. Whitehead, *On the Complexity of Fixed-Priority Scheduling of Periodic, Real-Time Tasks*, Performance Evaluation 2(4), 1982 (deadline monotonic).
- M. Joseph and P. Pandya, *Finding Response Times in a Real-Time System*, The Computer Journal 29(5), 1986.
- E. Bini, G. Buttazzo, G. Buttazzo, *Rate Monotonic Analysis: The Hyperbolic Bound*, IEEE Trans. Computers 52(7), 2003.
- G. Buttazzo, *Hard Real-Time Computing Systems*, Springer, chapters 4 (periodic scheduling) and 7 (resource access protocols).
- [Trampoline RTOS](https://github.com/TrampolineRTOS/trampoline) and its `extra/trace-tools`; the OSEK/VDX OS specification for task states and resources.
