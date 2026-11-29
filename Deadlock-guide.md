# Deadlock: The Complete Beginner's Guide

**Interview question:** "What is a deadlock? How can you prevent it?"

> A study note from the reel by [@talhasepooch](https://instagram.com/talhasepooch). It does not replace your course textbook. All code below was run and tested with Python 3.

## Contents

1. [What is a deadlock?](#1-what-is-a-deadlock)
2. [The bridge picture](#2-the-bridge-picture)
3. [The 4 conditions (Coffman conditions)](#3-the-4-conditions-coffman-conditions)
4. [See a deadlock in code](#4-see-a-deadlock-in-code)
5. [How to break each condition (with tested code)](#5-how-to-break-each-condition-with-tested-code)
6. [Handling deadlocks: prevention, avoidance, detection, recovery](#6-handling-deadlocks-prevention-avoidance-detection-recovery)
7. [Deadlock vs starvation vs livelock](#7-deadlock-vs-starvation-vs-livelock)
8. [Interview questions and answers](#8-interview-questions-and-answers)
9. [Cheat sheet](#9-cheat-sheet)
10. [Practice](#10-practice)
11. [Sources](#11-sources)

---

## 1. What is a deadlock?

A **deadlock** is a situation where two or more processes (or threads) are each waiting for a resource that another one in the group is holding. Because everyone is waiting, nobody can continue, and the wait never ends.

A **resource** is anything a process must have to continue: a file, a printer, a lock, a database row, memory, a network connection.

A process normally uses a resource in three steps: **request**, **use**, **release**. Deadlock happens when the request step never succeeds.

---

## 2. The bridge picture

A narrow bridge fits one car. Two cars enter from opposite ends and meet in the middle. Neither can pass, and neither is willing (or able) to reverse.

The same thing happens inside a computer:

- **Program A** holds the **file** and needs the **printer**.
- **Program B** holds the **printer** and needs the **file**.

A waits for B. B waits for A. Nobody finishes.

```
Program A  --holds-->  FILE     <--wants--  Program B
Program A  --wants-->  PRINTER  <--holds--  Program B
```

---

## 3. The 4 conditions (Coffman conditions)

A deadlock can happen only if **all four** conditions are true at the same time. They were described by Coffman, Elphick and Shoshani in 1971 and appear in standard operating systems textbooks.

### 1. Mutual exclusion
**Meaning:** a resource can be used by only one process at a time.

| | Example |
| --- | --- |
| Real life | One book in the library. While Ali has it, Sara must wait. |
| Computer | A file opened with an exclusive lock. Program B must wait until A releases it. |

### 2. Hold and wait
**Meaning:** a process holds at least one resource while waiting for another.

| | Example |
| --- | --- |
| Real life | You hold the pen and wait for the notebook, which someone else is holding. You do not put the pen down. |
| Computer | Program A holds the file and waits for the printer. |

### 3. No preemption
**Meaning:** a resource cannot be forcibly taken away. Only the holder can release it, when it chooses to.

| | Example |
| --- | --- |
| Real life | Ali refuses to return the book and the librarian cannot make him. |
| Computer | The system cannot take a lock from a thread that is still holding it. |

### 4. Circular wait
**Meaning:** there is a cycle of processes where each one waits for a resource held by the next one, and the last waits for the first.

| | Example |
| --- | --- |
| Real life | Ali waits for Sara, Sara waits for Hamza, Hamza waits for Ali. |
| Computer | Program A waits for B, and B waits for A. |

### The key idea

**All four must hold. Break any one and a deadlock cannot happen.** This is the basis of deadlock prevention (section 5).

> Fine print (from the Wikipedia article below): when every resource has only a single instance, these four conditions together mean a deadlock exists. When resources have multiple instances, the conditions only show that a deadlock is possible.

> Note: the first three conditions describe the system rules. The fourth (circular wait) describes what is actually happening at a moment in time.

---

## 4. See a deadlock in code

This program hangs forever. Run it with a timeout so your terminal does not get stuck: `timeout 5 python3 bad.py`

```python
import threading, time

file_lock = threading.Lock()
printer_lock = threading.Lock()

def program_a():
    with file_lock:              # A holds the file
        time.sleep(0.1)
        with printer_lock:       # ...and waits for the printer
            print("A finished")

def program_b():
    with printer_lock:           # B holds the printer
        time.sleep(0.1)
        with file_lock:          # ...and waits for the file
            print("B finished")

a = threading.Thread(target=program_a)
b = threading.Thread(target=program_b)
a.start(); b.start()
a.join(); b.join()
print("done")
```

**What happens:**

1. A takes `file_lock`. B takes `printer_lock`.
2. After 0.1 s, A asks for `printer_lock` (held by B) and B asks for `file_lock` (held by A).
3. Both wait forever. `done` is never printed.

The four conditions are all there: locks are exclusive (1), each thread holds one lock while waiting for another (2), Python will not take a lock from a thread (3), and A and B wait for each other (4).

---

## 5. How to break each condition (with tested code)

Each approach below was run and finishes normally.

### Break circular wait: lock in the same order everywhere (the most common fix)

Give every lock a fixed rank, such as `file_lock` first, then `printer_lock`. Every thread must take them in that order.

```python
import threading, time

file_lock = threading.Lock()
printer_lock = threading.Lock()

def program_a():
    with file_lock:              # A holds the file
        time.sleep(0.1)
        with printer_lock:       # ...and waits for the printer
            print("A finished")

def program_b():
    with file_lock:              # B takes the file first (same order as A)
        time.sleep(0.1)
        with printer_lock:       # then the printer
            print("B finished")

a = threading.Thread(target=program_a)
b = threading.Thread(target=program_b)
a.start(); b.start()
a.join(); b.join()
print("done")
```

Now nobody can hold the printer while waiting for the file, so a cycle cannot form. Both programs finish.

### Break hold and wait: ask for everything at once

Take all the resources you need together, or take none and try again. Never sit holding one while waiting for another.

```python
import threading, time

file_lock = threading.Lock()
printer_lock = threading.Lock()
both = threading.Lock()          # guards "ask for everything at once"

def grab_both():
    """Take file + printer together, or nothing (breaks hold and wait)."""
    while True:
        with both:
            if file_lock.acquire(blocking=False):
                if printer_lock.acquire(blocking=False):
                    return
                file_lock.release()      # could not get both: give back what we hold
        time.sleep(0.01)

def worker(name):
    grab_both()
    try:
        time.sleep(0.1)
        print(name, "finished")
    finally:
        printer_lock.release(); file_lock.release()

ts = [threading.Thread(target=worker, args=(n,)) for n in "AB"]
[t.start() for t in ts]; [t.join() for t in ts]
print("done")
```

Trade-off: a process may hold resources it does not need yet, and a busy resource can make others wait a long time.

### Break no preemption: give up and retry

If you cannot get the next resource in a short time, release what you hold and try again later. This is not the operating system forcibly taking the lock. The thread gives it up on its own, which has the same effect. (Operating systems can also truly preempt some resources, such as CPU time or memory pages.)

```python
import threading, time, random

file_lock = threading.Lock()
printer_lock = threading.Lock()

def worker(name, first, second):
    while True:
        first.acquire()
        if second.acquire(timeout=0.2):      # wait only a little
            try:
                print(name, "finished"); return
            finally:
                second.release(); first.release()
        first.release()                      # give up what we hold, then retry
        time.sleep(random.uniform(0.01, 0.1))  # random back-off so they don't clash again

a = threading.Thread(target=worker, args=("A", file_lock, printer_lock))
b = threading.Thread(target=worker, args=("B", printer_lock, file_lock))   # opposite order on purpose
a.start(); b.start(); a.join(); b.join()
print("done")
```

Here A and B take the locks in opposite order on purpose, so you can see that the timeout rescues them. The random back-off matters: without it, both threads could keep giving up at the same moment and retrying forever (see livelock in section 7).

### Break mutual exclusion: share where you can

If a resource can safely be shared, do not lock it exclusively. Read-only data is the classic case.

```python
import threading, time

data = "report.txt contents"            # read-only data needs no lock

def reader(name):
    time.sleep(0.1)
    print(name, "read:", data)

ts = [threading.Thread(target=reader, args=(n,)) for n in "AB"]
[t.start() for t in ts]; [t.join() for t in ts]
print("done")
```

Trade-off: this works only for resources that are safe to share. A printer or a file being written cannot be shared this way.

### Summary

| Condition broken | Technique | Trade-off |
| --- | --- | --- |
| Mutual exclusion | Make the resource shareable (read-only) | Not possible for every resource |
| Hold and wait | Request all resources at once, or release before asking again | Low resource use, possible long waits |
| No preemption | Timeout, release and retry, or let the system take the resource back | Work may be repeated, risk of livelock |
| Circular wait | Fixed global order of resources | Needs discipline across the whole codebase |

---

## 6. Handling deadlocks: prevention, avoidance, detection, recovery

Operating systems textbooks describe a few overall strategies.

| Strategy | Idea | Example |
| --- | --- | --- |
| **Prevention** | Design the system so at least one of the 4 conditions can never hold. | Lock ordering, request-everything-at-once |
| **Avoidance** | Before granting a request, check if the system would still be in a **safe state** (a state where all processes can still finish in some order). Needs to know the maximum each process may need. | Banker's algorithm |
| **Detection and recovery** | Allow deadlocks, check for them (look for a cycle in the wait-for graph), then recover. | Terminate a process, or take a resource back |
| **Ignore it** | Assume deadlocks are rare and let the user restart. Many general-purpose systems do this because the other methods cost performance. | Sometimes called the "ostrich algorithm" |

### Detecting a cycle (wait-for graph)

If each process waits for at most one other process, finding a deadlock means finding a cycle. Tested code:

```python
# Find a cycle in a wait-for graph: {process: process it waits for}
def find_cycle(waits_for):
    for start in waits_for:
        seen, cur = [], start
        while cur in waits_for and cur not in seen:
            seen.append(cur)
            cur = waits_for[cur]
        if cur in seen:
            return seen[seen.index(cur):]
    return None

print(find_cycle({"A": "B", "B": "A"}))            # deadlock
print(find_cycle({"A": "B", "B": "C"}))            # no deadlock
print(find_cycle({"A": "B", "B": "C", "C": "A"}))  # 3-way deadlock
```

Output:

```
['A', 'B']
None
['A', 'B', 'C']
```

### Recovery options

- Terminate one or all of the deadlocked processes.
- Preempt a resource from one process and give it to another (and roll that process back).

Real systems also use timeouts and watchdogs. Databases, for example, usually detect deadlocks and abort one transaction (the "victim") so the others can continue.

---

## 7. Deadlock vs starvation vs livelock

| | What happens | Is anyone making progress? |
| --- | --- | --- |
| **Deadlock** | Processes wait for each other forever. | No. Everyone in the cycle is blocked. |
| **Starvation** | One process keeps waiting because others always get the resource first. | Yes, others do. Only the starved process does not. |
| **Livelock** | Processes keep changing state in response to each other but get nothing done. Like two people stepping the same way in a corridor, again and again. | They are running, but no useful work is done. |

---

## 8. Interview questions and answers

**Q: What is a deadlock?**
A: A situation where a set of processes are each waiting for a resource held by another process in the set, so none of them can ever continue.

**Q: What are the necessary conditions for deadlock?**
A: Mutual exclusion, hold and wait, no preemption, and circular wait. All four must hold together.

**Q: How do you prevent a deadlock?**
A: Make sure at least one of the four conditions cannot occur. The most common method is to impose a fixed order on locks so circular wait is impossible.

**Q: Difference between deadlock prevention and avoidance?**
A: Prevention changes the rules so a condition can never hold. Avoidance allows all conditions in principle but checks each request and only grants it if the system stays in a safe state (for example, Banker's algorithm).

**Q: Is an unsafe state the same as a deadlock?**
A: No. An unsafe state means a deadlock is possible, not that it has happened. A deadlocked state is always unsafe.

**Q: Deadlock vs starvation?**
A: In deadlock, nobody in the group can progress. In starvation, the system progresses but one process waits indefinitely.

**Q: Give a real-life example.**
A: Two cars on a one-lane bridge meeting from opposite ends.

**30-second answer:**

> A deadlock is when processes wait for each other in a cycle, so none can continue. It needs four conditions together: mutual exclusion, hold and wait, no preemption, and circular wait. If you break any one of them, deadlock cannot occur. For example, always taking locks in the same order breaks circular wait.

---

## 9. Cheat sheet

| # | Condition | One-line fix |
| --- | --- | --- |
| 1 | Mutual exclusion | Share where possible |
| 2 | Hold and wait | Ask for everything at once |
| 3 | No preemption | Take it back (or give up and retry) |
| 4 | Circular wait | Fix the lock order |

Memory trick: **M-H-N-C** → "My Honest Neighbour Cooperates".

---

## 10. Practice

1. Change `good.py` so that Program A takes the locks in the order file, printer, and Program B in the order printer, file. Run it with `timeout 5`. What happens?
2. Add a third lock (`scanner_lock`) and three threads. Write the lock order that makes deadlock impossible.
3. In `fix_preempt.py`, remove the random sleep and the timeout. Does it still work? Why or why not?
4. Draw the wait-for graph for: A waits for B, B waits for C, C waits for A. Use `detect.py` to confirm the cycle.

---

## 11. Sources

- [UIC course notes: Deadlocks](https://www.cs.uic.edu/~jbell/CourseNotes/OperatingSystems/7_Deadlocks) (based on Silberschatz, Galvin and Gagne, *Operating System Concepts*, Chapter 7)
- [Wikipedia: Deadlock (computer science)](https://en.wikipedia.org/wiki/Deadlock_(computer_science))
- Coffman, E. G., Elphick, M. J., Shoshani, A. "System Deadlocks", *ACM Computing Surveys*, 3(2), 67-78, 1971. [doi:10.1145/356586.356588](https://doi.org/10.1145/356586.356588)
- Silberschatz, A., Galvin, P. B., Gagne, G. *Operating System Concepts*.

The code examples in sections 4 to 6 are my own and were run to confirm the behaviour described. The strategy tables, interview answers and trade-offs are standard operating systems textbook knowledge, summarised here.

Found a mistake? Message [@talhasepooch](https://instagram.com/talhasepooch).
