<h1 align="center">Jetbrains Dotmemory 2026 - .NET Memory Profiler for Windows 10/11</h1>

<p align="center"><i>Jetbrains Dotmemory 2026 is a memory profiling and diagnostics tool for .NET applications. It helps developers see where memory goes, why objects stay alive, and how allocation patterns change over time.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3178c6?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Jetbrains Dotmemory 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://giangtang34.github.io/jetbrains-dotmemory-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Jetbrains Dotmemory 2026

Jetbrains Dotmemory 2026 is a .NET memory profiler from JetBrains, the company behind ReSharper, Rider, and dotTrace. Unlike general-purpose debuggers that only show memory totals, it captures full snapshots of the managed heap and lets you compare them side by side to isolate leaks, retained objects, and allocation hot spots.

It was built for the day-to-day reality of .NET development on Windows, where an application may run fine in a test harness but slowly grow in memory after hours of real use. It works alongside the Visual Studio debugger and the dotnet CLI, attaching to running processes or launching them under the profiler without requiring source changes. Snapshot files are stored as `.dmw` archives, so they can be reopened later or shared with a teammate.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| GPU or network | No dedicated GPU required | Network share for team snapshot storage |
| Storage | 500 MB free for install | SSD with 5 GB free for snapshot archives |
| Product-specific | .NET Framework 4.7.2 or .NET 6 runtime | .NET 8 or .NET 9 runtime for current targets |

## What It Does

* Captures full memory snapshots of a running .NET process, including object graphs and their retention paths.
* Compares two snapshots to show which object types grew, shrank, or were allocated between them.
* Traces the allocation stack for each object so you can see where memory was first committed.
* Identifies retention chains that keep objects alive longer than expected, such as event handler leaks or cached references.
* Runs automatic inspections that flag common issues like duplicate strings, unused collections, and event subscriber growth.
* Monitors memory traffic in real time as the process runs, without pausing it for a snapshot.
* Attaches to processes started outside the tool, including services and IIS worker processes, without restarting them.

## Why It's Useful

A .NET application that leaks memory rarely crashes at the moment of allocation. It grows slowly over hours or days, and by the time a user reports it, the evidence is gone. Dotmemory lets you take a snapshot when memory looks normal and another when it looks bloated, then diff them to see exactly which types grew and who is holding them alive.

Some of the hardest bugs to diagnose are retention bugs rather than allocation bugs. An event handler that was never unsubscribed, a static collection that quietly accumulates entries, a cache without eviction: these all show up in a snapshot diff as objects that should have been collected but were not. Tracing the retention path back to a live root is often the only way to find the culprit, and it is the part of the workflow that dotmemory is designed around.

For teams, the snapshot archive format matters. A developer can reproduce a slow memory climb on a customer's machine, save the snapshot, and send it over for analysis. The recipient can open the same `.dmw` file in dotmemory and walk through the same object graph, which turns a vague "it gets slow after a while" report into a concrete piece of evidence.

## Getting Started

1. Download the Jetbrains Dotmemory 2026 installer from the JetBrains website and run it, accepting the default install path under `C:\Program Files\JetBrains\dotMemory`.
2. Launch dotmemory from the Start menu, then choose the target type on the start screen, either a standalone executable, a .NET process already running, or an IIS application pool.
3. Open Settings > Profiling and confirm the snapshot storage folder points to a drive with at least a few gigabytes free, since `.dmw` archives grow quickly for larger heaps.
4. Press the Run button to launch or attach to your application, exercise the code path you suspect, then click Get Snapshot in the profiler toolbar.
5. Take a second snapshot after repeating the same action several times, then open the Comparison view and sort by "New objects" to see what is accumulating.

## Common Tasks

**Find a memory leak in a long-running service.** Attach dotmemory to the running process, take a baseline snapshot, let the service handle traffic for an hour, then take a second snapshot. Open the Comparison view and check the "Survived objects" column for types that should have been collected.

**Trace who is holding an object alive.** Select an object type in the snapshot, open the Retention Paths panel, and follow the chain from a GC root down to the instance. The shortest path is usually the one that points to the actual bug.

**Measure allocations on a hot code path.** Use the Allocations view to record allocation traffic while a specific button or API endpoint is exercised. Sort by bytes allocated to see which methods contribute the most pressure on the garbage collector.

**Share a snapshot with a teammate.** Save the current snapshot with File > Export Snapshot to produce a `.dmw` file, then hand it off. The recipient opens it in dotmemory through File > Open Snapshot and gets the full object graph, not just a summary.

## FAQ

### Can dotmemory profile a .NET application that is already running in production?

Yes. Use the Attach to Process option on the start screen, pick the target process from the list, and take snapshots without restarting it. The attach itself is brief and the application continues serving traffic during profiling.

### Does dotmemory work with ASP.NET Core applications hosted on IIS?

It does. You can attach to the `w3wp.exe` worker process or to a Kestrel-hosted process directly, and the same snapshot and comparison workflow applies. For IIS, make sure the application pool is running under an account that permits profiling.

### How large do snapshot files typically get?

It depends on heap size, but a snapshot of a 500 MB managed heap usually lands in the 100 to 300 MB range for the `.dmw` archive. Plan on keeping the snapshot folder on an SSD with several gigabytes free if you profile regularly.

### Can I compare snapshots taken on different machines or at different times?

Yes. Snapshots are self-contained archives, so a snapshot from a test machine can be compared against one from a staging server as long as both were captured with dotmemory 2026. The comparison view handles heap differences and highlights only the types that genuinely changed.

## Notes

Jetbrains Dotmemory 2026 is a commercial product from JetBrains s.r.o. JetBrains, dotMemory, ReSharper, and Rider are trademarks of JetBrains s.r.o. Windows is a trademark of Microsoft Corporation.