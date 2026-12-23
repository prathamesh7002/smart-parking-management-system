# Smart Parking Space Management System

A desktop parking-management demonstration built with a Python/Tkinter interface and a C++17 engine. The engine owns all parking state and implements the core data structures; the GUI sends commands, receives a complete state snapshot, and draws the result.

## Contents

- [Project at a glance](#project-at-a-glance)
- [Repository layout](#repository-layout)
- [Requirements and launch](#requirements-and-launch)
- [Using the application](#using-the-application)
- [Architecture and engine protocol](#architecture-and-engine-protocol)
- [Data structures and algorithms](#data-structures-and-algorithms)
- [Command behavior](#command-behavior)
- [State and lifecycle](#state-and-lifecycle)
- [Limitations and possible extensions](#limitations-and-possible-extensions)

## Project at a glance

The application manages a fixed parking area of **20 slots**, named `P01` through `P20`. It can park vehicles, keep overflow vehicles in a waiting list, release vehicles, automatically assign a freed slot to the next waiting vehicle, search by registration number, and show the internal state of its data structures.

| Part | File | Responsibility |
|---|---|---|
| Desktop interface | `main.py` | Creates the Tkinter dashboard, gathers input, communicates with the engine, displays messages and redraws state snapshots. |
| Parking engine | `parking.cpp` | Implements vehicle operations, owns all state and emits snapshots over standard output. |

There is no database or external Python package. The engine appends vehicle arrival and departure events to `vehicle_log.txt` in the project directory.

## Repository layout

```text
.
├── README.md       # Project and usage documentation
├── main.py         # Tkinter GUI and C++ process wrapper
├── parking.cpp     # C++17 parking engine and data structures
└── vehicle_log.txt # Created on first vehicle arrival; append-only event history
```

## Requirements and launch

- Python 3 with Tkinter available.
- `g++` on `PATH`, with C++17 support.
- A graphical desktop session for the Tkinter window.

From the project directory, start the application with:

```bash
python3 main.py
```

On Windows, `python main.py` is also commonly used. On Linux, install the distribution's Tkinter package if Python reports that the `tkinter` module is missing (for example, `python3-tk` on Debian/Ubuntu).

On startup, `main.py` hashes the contents of `parking.cpp` and uses that digest in the executable name under the operating system's temporary directory. If that executable is absent, it runs:

```bash
g++ -std=c++17 parking.cpp -o <temporary-engine-path>
```

The source-specific filename makes a changed C++ source use a different engine executable. To build and run the engine manually, use:

```bash
g++ -std=c++17 parking.cpp -o parking
./parking
```

The standalone engine reads commands from standard input and prints responses to standard output. It does not provide an interactive text menu; its command format is described below.

## Using the application

### Vehicle controls

- **Vehicle number** and **Owner name** are text fields. The vehicle number is converted to uppercase in the engine. The GUI uses Enter in either field to submit an add operation.
- **Vehicle type** is selected from `Car`, `Bike`, `Truck`, or `Other`; the GUI defaults to `Car`.
- **Add Vehicle (Allocate Parking)** parks the vehicle if a slot is available; otherwise, it appends the vehicle to the waiting queue.
- **Vehicle Exit** looks up the entered number and removes that parked vehicle. If vehicles are waiting, the first one is automatically moved into the released slot.
- **Search Vehicle (Hash Table)** looks in the parked-vehicle hash table and then checks the waiting queue.
- **Load Demo Data** resets the system, fills all 20 slots, and adds two waiting vehicles. It selects `MH12BB2222` in the number field so an exit can demonstrate queue promotion.
- **Reset System** asks for confirmation and clears parked vehicles, waiting vehicles, vacated slots, and hash records.

### Dashboard

- **Counters** show total slots, occupied slots, free slots, and waiting vehicles.
- **Array panel** draws all 20 slots. Green indicates free; red indicates occupied. The vehicle number is shown in an occupied slot, along with its array index. Clicking an occupied slot copies its number into the input field.
- **Queue panel** shows vehicles in FIFO order, with the front at the left. It displays up to four entries and summarizes any additional entries.
- **Stack panel** shows recently vacated slots with the top first. It displays up to six entries and summarizes any additional entries.
- **Hash table panel** draws all 11 buckets and their linked-list chains. The bucket touched by a recent operation is highlighted.
- A successful or failed operation displays a status message beneath the controls. Slot and bucket highlights clear after about 2.5 seconds.

The interface displays a snapshot returned by the C++ engine; it does not maintain a second authoritative copy of the parking state.

## Architecture and engine protocol

The Python process starts one long-running C++ subprocess. For each operation, the GUI writes one command line to the engine's standard input and reads response lines until `END`. The engine then waits for the next command. The GUI sends `quit` when the window closes.

The protocol is plain text, with fields separated by `|` (not JSON):

| Command | Input line | Meaning |
|---|---|---|
| Add | `add|<number>|<owner>|<type>` | Validate and park or enqueue a vehicle. |
| Exit | `exit|<number>` | Remove a parked vehicle and promote the queue front if present. |
| Search | `search|<number>` | Find a parked record or report that it is waiting. |
| Reset | `reset` | Clear all in-memory structures. |
| Quit | `quit` | Stop the engine process. |

After each non-quit command, the engine emits the following record types and then `END`:

| Output line | Contents |
|---|---|
| `OK|...` / `ERR|...` | Operation result and status text. |
| `HIGHLIGHT|<slot>|<bucket>` | Slot and hash bucket to highlight; either may be empty or `-1`. |
| `SLOT|<slot-id>|<number>` | One line for every slot; an empty number means the slot is free. |
| `QUEUE|<number>|<owner>|<type>` | One line for each waiting vehicle, front to rear. |
| `STACK|<slot-id>` | One line for each vacated slot, top to bottom. |
| `BUCKET|<index>|<number>,<slot-id>|...` | One line for each bucket, including empty buckets. Entries follow the linked-list order. |
| `END` | End of the response snapshot. |

Because `|` separates fields, the GUI replaces it with a space in the number and owner inputs before sending them. The direct engine protocol expects callers to avoid `|` in values. The current protocol does not escape arbitrary field contents.

## Data structures and algorithms

### Slot array

The engine declares `string slots[MAX_SLOTS]`, where `MAX_SLOTS` is 20. Index 0 is `P01`, index 19 is `P20`; an empty string marks a free slot, and a registration number marks an occupied one. Reading or updating a known index takes **O(1)** time. If no recently freed slot is available from the stack, locating a free slot scans the array in **O(n)** time.

### Waiting queue: linked FIFO

`WatingQueue` (the class name as written in the source) is a singly linked queue of `Vehicle` records, with `front`, `rear`, and `size` fields. Enqueue appends at the rear and dequeue removes from the front, both in **O(1)** time. `contains` traverses the queue in **O(q)** time, where `q` is the number of waiting vehicles. The first vehicle that had to wait is therefore the first one considered for promotion.

### Vacated-slot stack: array-backed LIFO

`VacatedStack` stores slot indices in a fixed array with a `top` index. Exiting a vehicle pushes its slot; allocation pops the most recently vacated slot before scanning the slot array. Push and pop take **O(1)** time. The engine pushes at most one entry per slot becoming free, and removes a stack entry when that slot is reused.

When an exit is followed by a queue promotion, the just-freed slot is pushed and then immediately popped to assign it to the waiting vehicle. In that case, it generally does not remain visible in the stack after the operation completes.

### Vehicle hash table: separate chaining

`HashTable` has 11 buckets (`TABLE_SIZE = 11`). The key is the uppercase vehicle number. The hash function processes each byte as an unsigned character:

```text
h = 0
for each character c in key:
    h = (h * 31 + c) % 11
```

Each bucket is the head of a singly linked list. Insertion prepends a record; search walks the selected chain; removal unlinks and deletes a matching node. These operations are **O(1) average** under a reasonable distribution and **O(r)** in the worst case, where `r` is the number of records in the chain (up to all parked vehicles). The number of buckets is fixed and the table does not resize.

The table contains parked vehicles only. Waiting vehicles remain in the queue, and duplicate prevention checks both structures. A search checks the table first and then scans the queue.

### Vehicle record

Each `Vehicle` stores a registration number, owner name, vehicle type, and integer slot index. The default slot value is `-1`, used for a vehicle that is not currently assigned a slot (such as a waiting vehicle).

### Complexity overview

Here `n` is the slot count (20), `q` the waiting-queue length, and `r` a hash-chain length.

| Operation | Cost | Notes |
|---|---:|---|
| Read/update known slot | O(1) | Direct array index. |
| Find a slot for a new vehicle | O(1) or O(n) | Stack pop if available; otherwise array scan. |
| Queue enqueue/dequeue | O(1) | Rear/front pointers. |
| Check duplicate in waiting queue | O(q) | Linear traversal. |
| Hash insert/search/delete | O(1) average, O(r) worst | Separate chaining; fixed 11 buckets. |
| Search a waiting vehicle | O(q) | Used when it is not found in the hash table. |
| Emit a complete snapshot | O(n + q + 11 + p) | `p` is the number of parked hash records traversed. |

## Command behavior

### Adding a vehicle

The engine uppercases the registration number, requires both number and owner, checks for duplicates among parked and waiting vehicles, and tries to obtain a slot. A slot is taken from the vacated-slot stack first; otherwise the slot array is scanned from `P01` upward. A parked record is written into the slot array and inserted into the hash table. If no slot is free, the vehicle is appended to the waiting queue.

The GUI's type selector supplies one of its four listed types. At the engine-protocol level, an empty type defaults to `Car`; other non-empty values are stored without validation.

### Exiting a vehicle

The engine uppercases the number and searches the hash table. If absent, it reports not found (even if the number is in the waiting queue; waiting vehicles cannot be exited through this operation). If present, the hash record is removed, its slot is cleared, and that slot is pushed onto the stack. If the queue is non-empty, its front vehicle is dequeued and assigned a slot immediately, normally the just-freed slot.

### Searching

Search is case-insensitive for ASCII registration letters because the engine uppercases the query. A parked match reports owner, type, and slot and highlights the slot and bucket. A waiting match reports that the vehicle is in the queue. A missing number produces an error status.

### Resetting

Reset clears all 20 slot strings, deletes all waiting-queue nodes and hash-table nodes, and empties the vacated-slot stack. It does not restart the subprocess; subsequent operations continue in the same engine process.

### Vehicle event log

Every accepted vehicle arrival appends an `IN` record, including arrivals placed in the waiting queue. A successful exit appends an `OUT` record. Rejected duplicate/invalid arrivals, unsuccessful exits, searches, and system resets do not add log records. Each plain text line contains the UTC timestamp, event, vehicle number, owner, type, and slot (or `WAITING` for an arrival queued at capacity). The log is kept when the application is reset or closed; remove `vehicle_log.txt` manually if you want to clear its history. If the file cannot be written, the parking operation still completes and the status message includes a warning.

## State and lifecycle

Parking state lives only in process memory. Closing the application ends the engine process and discards current parking state; the separate `vehicle_log.txt` event history remains on disk. The GUI sends a `quit` command on normal window close. The C++ source uses raw pointers for linked queue and hash nodes and explicitly deletes nodes on dequeue, reset, and hash removal/clear.

## Limitations and possible extensions

- The capacity and hash bucket count are compile-time constants (20 and 11).
- Current parking state is not persisted across application runs; vehicle arrival/departure events are retained in `vehicle_log.txt`.
- There are no fees, timestamps, reservations, authentication, sensor integration, or reporting features.
- Owner/type values are not escaped by the line protocol; the GUI protects its separator by replacing `|`, while direct protocol users must do the same.
- The GUI presents the slot, queue, stack, and hash structures, but does not show an operation-by-operation algorithm trace.

Possible extensions include configurable capacity, persistence (for example SQLite), parking-duration and fee calculations, richer validation, a history view, and protocol escaping or a structured serialization format.
