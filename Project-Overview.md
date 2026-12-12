# Overview
This project implements a high-performance Edge Data Logging System designed to ingest, process, and persist vehicle telemetry data (attitude, speed, and position) arriving via USB in JSON format, with a design rate of 100 Hz (every 10ms). 
 
To ensure system stability, protect the storage media, and fulfill advanced embedded design principles, the software architecture operates entirely in User Space and is structured around three core pillars:
 
* High-Speed Asynchronous Ingestion: A dedicated thread continuously reads newline-terminated JSON messages from the USB serial interface and reconnects if the device is unplugged, decoupling the hardware I/O from the rest of the application.
* Volatile Memory Buffering (RAM): To prevent CPU bottlenecks and protect the Raspberry Pi's SD card from excessive write wear, incoming data is temporarily buffered in a thread-safe circular buffer of 1000 records. A second thread commits it to disk in grouped batches rather than individual writes. If the buffer fills, the oldest record is overwritten and the ingestion thread is never blocked.
* IPC-Driven State Machine: The application implements a lightweight runtime control system using native Linux Signals as an Inter-Process Communication (IPC) mechanism. The user triggers START (SIGUSR1) and STOP (SIGUSR2) from the terminal to control the data logging states. SIGINT and SIGTERM shut the application down cleanly. A RESTART command is not implemented in the application; the service script provides `restart`, which stops and relaunches the daemon.

## Data Persistence

When the system is in the active logging state, the buffered telemetry is written efficiently into an embedded SQLite database. START deletes the previously stored data and begins a new session. When a STOP command is received, the system writes all pending samples to disk and stops saving new ones until the next START. The daemon keeps running and the database is closed when it exits.
 
While the system is logging, telemetry data is temporarily held in RAM and written to the SQLite database on the SD card using SQL transactions, by default every 900 samples (about 9 seconds at 100 Hz, configurable with `-n`). A STOP command or a clean shutdown forces a final flush of any leftover data. This batched approach drastically reduces disk writes, preventing performance bottlenecks and protecting the SD card from wear. The trade-off is that samples not yet committed are lost if power is cut.

```mermaid
flowchart LR
  DEV["<b>Acquisition device</b><br/>Attitude, speed, position<br/>100 Hz (design rate)"]
  USER["<b>Terminal / init script</b>"]
  subgraph PI["Raspberry Pi 4"]
    subgraph APP["data-logger daemon (user space)"]
      READER["<b>Reader thread</b><br/>reads and parses JSON"]
      RING[("<b>RAM ring buffer</b><br/>1000 records, drops oldest")]
      WRITER["<b>Writer thread</b><br/>batches of 900"]
      MAIN["<b>Main thread</b><br/>signal handling"]
    end
    DB[("<b>SQLite database</b><br/>on MicroSD")]
  end
  DEV -- "USB serial, JSON lines" --> READER
  READER --> RING --> WRITER
  WRITER -- "one transaction per batch" --> DB
  USER -- "SIGUSR1 START<br/>SIGUSR2 STOP<br/>SIGTERM exit" --> MAIN
  MAIN -- "START / STOP / EXIT" --> WRITER
```

# Hardware Platform

The system is deployed on a **Raspberry Pi 4 Model B**, leveraging its quad-core ARM Cortex-A72 processor and native USB controllers to handle high-frequency telemetry streams. All processing, RAM buffering, and database persistence occur locally on the single-board computer using a high-endurance MicroSD card for the embedded SQLite database. The telemetry source connects as a USB serial device (`/dev/ttyACM0` by default, 115200 baud, 8N1). All deployment hardware is sourced independently, requiring zero external dependencies.

## Setup
<img width="960" height="1005" alt="mejor" src="https://github.com/user-attachments/assets/e6a369de-3a0b-4868-8aa7-0e5f00ebfe27" />

# Target Build System

The target build system for the project is Yocto. https://www.yoctoproject.org/
 
The project uses the `kirkstone` release with the `meta-raspberrypi`, `meta-openembedded` and custom `meta-data-logger` layers. The `core-image-data-logger` image (machine `raspberrypi4-64`) includes the daemon, starts it at boot, and provides SSH access.

# Open Source Projects Used

* SQLite Embedded Database Engine (libsqlite3):The core data persistence engine utilized in this project is the open-source SQLite library. The application uses its native C interface (libsqlite3-dev for native builds, the `sqlite3` recipe in Yocto). SQLite provides a self-contained, serverless, and transactional SQL database engine that manages data directly inside a unified binary file on the target file system, without requiring external DBMS server installations. The database uses WAL journal mode. Technical references are sourced from the official [SQLite Documentation Portal](https://www.sqlite.org/docs.html).
 
* cJSON Parsing Library:To efficiently ingest and parse the telemetry structures arriving from the USB host interface, the lightweight cJSON library is included in the application repository. This library provides a minimal footprint ANSI-C parser suited for embedded platforms. It abstracts string slicing tasks into structured object lookups, and messages with missing or non-numeric fields are rejected. https://github.com/DaveGamble/cJSON
 
* libserialport (Cross-Platform Serial Communication Library): To interface with the hardware endpoint delivering telemetry data, this project integrates the open-source libserialport. libserialport provides a portable C interface for configuring baud rates, data bits, parity, and stop bits, and supports blocking reads with configurable timeouts to capture continuous 10ms hardware bursts. This abstraction simplifies serial port management while remaining suitable for embedded, resource-constrained platforms. Reference: [libserialport Documentation](https://sigrok.org/wiki/Libserialport).
 
* Ceedling, Unity and CMock (Testing Tools): Unit and mock tests for the application run on the development computer and in GitHub Actions, with AddressSanitizer and UndefinedBehaviorSanitizer enabled. Reference: [ThrowTheSwitch](https://www.throwtheswitch.org/).

# Previously Discussed Content

* Multithreaded Server Architectural Framework (aesdsocket):This project heavily leverages the core software paradigms and concurrent execution models developed during the aesdsocket implementation assignments. The architectural partitioning of multi-threading tasks via POSIX Threads (pthreads), thread synchronization using Mutexes (pthread_mutex_t) and condition variables, and orderly process termination handling via POSIX signals (SIGINT and SIGTERM) serve as the direct foundation for this system's runtime engine.
 
* Daemonization and Logging Frameworks:The project structural layout and build pipeline inherit the standard build automation conventions established in previous course modules. This includes cross-compiling via a custom Makefile driven by a Yocto recipe, integrating runtime logging diagnostics using the Linux syslog() utility, and setting up automation script patterns matching the aesdsocket-start-stop.sh structure to manage the target service initialization routines cleanly at boot time.

# New Content

## Items Discussed in Class but Not Included in Previous Assignments:
 
* Advanced IPC via Custom POSIX Signals: While standard system signals (SIGINT, SIGTERM) were utilized for graceful daemon termination in previous assignments, this project implements user-driven asynchronous state management. By mapping SIGUSR1 and SIGUSR2 to custom signal handlers, the application toggles the logging state machine between active logging and idle states without stopping the background process.
 
## Items Not Yet Discussed in Class:
 
* Embedded Relational Data Persistence (SQLite C API): Integrating an embedded relational database engine onto a single-board computer is an entirely new architectural concept. This requires utilizing low-level database APIs (sqlite3_open, sqlite3_prepare_v2, sqlite3_step, and sqlite3_finalize) within an independent software thread to manage persistent data structures.
 
* Atomicity and Flash Memory Write Optimization: Implementing explicit transaction batching (BEGIN and COMMIT) to reduce physical storage wear is a specialized concept not explored in the standard coursework. This requires engineering a volatile memory buffer in C to pool multiple records, safely minimizing disk I/O bottlenecks and write amplification artifacts on the Raspberry Pi’s MicroSD card.

# Shared Material
This section does not apply to this project.

# Source Code Organization
 
Yocto Repository is hosted [**here**](https://github.com/ibrahimjaime/final-project-assignment-ibrahimjaime)
 
Applications code is hosted [**here**](https://github.com/ibrahimjaime/final-project-assignment-apps-ibrahimjaime)
 
# Schedule Page
[schedule](https://github.com/users/ibrahimjaime/projects/4)
