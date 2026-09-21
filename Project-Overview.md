# Overview
This project implements a high-performance Edge Data Logging System designed to ingest, process, and persist vehicle telemetry data (attitude, speed, and position) arriving via USB in JSON format at a high frequency of 100 Hz (every 10ms). 

To ensure system stability, protect the storage media, and fulfill advanced embedded design principles, the software architecture operates entirely in User Space and is structured around three core pillars:

* High-Speed Asynchronous Ingestion: A dedicated thread continuously reads the raw JSON streams from the USB serial interface, decoupling the hardware I/O from the rest of the application.
* Volatile Memory Buffering (RAM): To prevent CPU bottlenecks and protect the Raspberry Pi's SD card from excessive write wear, incoming data is temporarily buffered in RAM. Data is committed to the local disk in optimized, grouped batches rather than individual writes.
* IPC-Driven State Machine: The application implements a lightweight runtime control system. By leveraging native Linux Signals (SIGUSR1 / SIGUSR2) or Named Pipes (FIFOs) as an Inter-Process Communication (IPC) mechanism, the user can dynamically trigger START, STOP, and RESTART commands from the terminal to control the data logging states.

Data Persistence

When the system is in the active logging state, the buffered telemetry is written efficiently into an embedded SQLite database. When a STOP command is received, the system safely flushes all volatile memory caches to the storage disk and transitions into a low-overhead idle state, discarding further hardware inputs until a new session is initialized.

While the system is logging, telemetry data is temporarily held in RAM and written to the SQLite database on the SD card in periodic batches using SQL transactions. When you trigger the STOP command, the program immediately forces a final flush of any leftover data from RAM to the disk, closes the database safely, and enters an idle state. This batched approach drastically reduces disk writes, preventing performance bottlenecks and protecting the SD card from wear.

<img width="751" height="352" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/e40d1224-59bc-4ea8-84dd-4f7a8da6146a" />

# Hardware Platform

The system is deployed on a **Raspberry Pi 4 Model B**, leveraging its quad-core ARM Cortex-A72 processor and native USB controllers to handle high-frequency, 100 Hz data streams without performance degradation. All processing, RAM buffering, and database persistence occur locally on the single-board computer using a high-endurance MicroSD card for the embedded SQLite database. All deployment hardware is sourced independently, requiring zero external dependencies or university department equipment.

# Target Build System

The target build system for the project is Yocto. https://www.yoctoproject.org/

# Open Source Projects Used

* SQLite Embedded Database Engine (libsqlite3):The core data persistence engine utilized in this project is the open-source SQLite library. This project integrates the native C interface development package (libsqlite3-dev) directly into the Raspberry Pi application runtime. SQLite provides a self-contained, serverless, and transactional SQL database engine that manages data directly inside a unified binary file on the target file system. This allows the system to remain self-contained without requiring heavy external DBMS server installations. For cross-compilation or package automation details, technical references are sourced from the official [SQLite Documentation Portal](https://www.sqlite.org/docs.html).

* cJSON / json-c Parsing Library:To efficiently ingest and parse the high-frequency telemetry structures arriving from the USB host interface, the lightweight cJSON library is integrated into the workspace. This library provides a minimal footprint, fast ANSI-C compliant string parser perfectly suited for embedded platforms running constraints-sensitive I/O. It abstracts string slicing tasks into structured object lookups, ensuring that incoming payload extractions complete safely within the strict 10ms deadline. https://github.com/DaveGamble/cJSON

* libserialport (Cross-Platform Serial Communication Library): To interface with the hardware endpoint delivering telemetry data, this project integrates the open-source libserialport. libserialport provides a portable C interface for configuring baud rates, data bits, parity, and stop bits, and supports blocking reads with configurable timeouts to reliably capture continuous 10ms hardware bursts. This abstraction simplifies serial port management while remaining suitable for embedded, resource-constrained platforms. Reference: [libserialport Documentation](https://sigrok.org/wiki/Libserialport).

# Previously Discussed Content

* Multithreaded Server Architectural Framework (aesdsocket):This project heavily leverages the core software paradigms and concurrent execution models developed during the aesdsocket implementation assignments. The architectural partitioning of multi-threading tasks via POSIX Threads (pthreads), absolute thread synchronization using Mutexes (pthread_mutex_t), and orderly process termination handling via POSIX signals (SIGINT and SIGTERM) serve as the direct foundation for this system's runtime engine.

* Daemonization and Logging Frameworks:The project structural layout and build pipeline inherit the standard build automation conventions established in previous course modules. This includes cross-compiling via dedicated custom Makefiles, integrating runtime logging diagnostics using the Linux syslog() utility, and setting up automation script patterns matching the aesdsocket-start-stop.sh structure to manage the target service initialization routines cleanly at boot time.

# New Content

## Items Discussed in Class but Not Included in Previous Assignments:

* Advanced IPC via Custom POSIX Signals: While standard system signals (SIGINT, SIGTERM) were utilized for graceful daemon termination in previous assignments, this project implements user-driven asynchronous state management. By mapping SIGUSR1 and SIGUSR2 to custom signal handlers, the application dynamically toggles the logging state machine between active processing and low-overhead idle states without stopping the background process.

## Items Not Yet Discussed in Class:

* Embedded Relational Data Persistence (SQLite C API): Integrating an embedded relational database engine onto a single-board computer is an entirely new architectural concept. This requires utilizing low-level database APIs (sqlite3_open, sqlite3_prepare_v2, sqlite3_step, and sqlite3_finalize) within an independent software thread to manage persistent data structures.

* Atomicity and Flash Memory Write Optimization: Implementing explicit memory transaction batching (BEGIN TRANSACTION and COMMIT) to prevent physical storage wear is a specialized concept not explored in the standard coursework. This requires engineering a volatile memory buffer in C to pool multiple records, safely minimizing disk I/O bottlenecks and write amplification artifacts on the Raspberry Pi’s MicroSD card.

# Shared Material
This section does not apply to this project.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted **here**

Applications code will be hosted **here**

# Schedule Page
[schedule](https://github.com/users/ibrahimjaime/projects/4)
