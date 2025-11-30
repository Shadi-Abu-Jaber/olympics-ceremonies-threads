## Olympics Medal Ceremonies (Threads & Synchronization)

This repository contains my solution to HW3 from the **OOP in Java** course.  
The exercise was to simulate **Olympic medal ceremonies** using Java threads, with nations, athletes and events all competing for limited shared resources (like anthem recordings).

### What this project does
- Reads input files describing:
  - Events and their medal results.
  - Nations and their anthems.
  - Athletes and which nation/event they belong to.
  - The sequence of ceremonies to run.
- Creates one thread per ceremony.
- Coordinates ceremonies so they:
  - Wait for the anthems/resources they need.
  - Run without conflicting over shared resources.
- Prints out the flow of ceremonies so you can see the concurrency in action.

### Design highlights
- **Language**: Java
- **Key ideas**:
  - Using `Thread` (or `Runnable`) to model concurrent ceremonies.
  - `synchronized` / locking to protect shared data (e.g. anthem availability).
  - Simple domain model around `Athlete`, `Nation`, `Event`, and `Ceremony`.
- **Main components**:
  - `Event`, `Nation`, `Athlete` – core domain classes.
  - `Ceremony` – typically implemented as a thread for a single medal ceremony.
  - `CeremonyData` – holds collections of all domain objects.
  - `Main` – parses the input files, constructs the model, starts and joins all ceremonies.

### How to build & run
From this directory:

```bash
javac src/*.java
java -cp src Main <events-file> <nations-file> <athletes-file> <ceremonies-file>
```

You can plug in your own input files as long as they follow the formats described in the assignment PDF.
