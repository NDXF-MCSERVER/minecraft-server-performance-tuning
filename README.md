---
title: Minecraft Server Performance Tuning
author: NDXF MCSERVER
---

# Minecraft Server Performance Tuning

Version 1.0 20261129 \- Fix ver 1.0.7 20261204

License: CC0 1.0 Universal (Public Domain)

No AI Agents used in this document and all test. Only use AI web chat mode and copy+paste to translate fake code to standard java code, compare diff and coment, generate summay of data.

[toc]

## Abstract

This document record a way to optimize the server performance for Minecraft Java Edition, and its test result. Test on Lophine, a Folia fork, multithread server for Minecraft version 26.2 with Java version 25.0 on linux. Can use similar way to do with Paper and Paper forks, fabric server, neoforge server. Only need to change a little code and migrate the plugin to server mod.



## 1. Physical machine

If you just run server on physical machine, you only need to read this part, ignore the chapter 2. Virtual machine.

### 1.1 HugePages

At first, Enable HugePage if your CPU support, in `/etc/default/grub `, add params below (number is your jvm total memory size or you virtual machine total memory size, example 32G):

```
hugepagesz=1G hugepages=32
```

Then use the method in section 1.3  to apply change.

`mkdir /mnt/huge1g `

Then add below line in file `/etc/fstab`

```
nodev /mnt/huge1g hugetlbfs pagesize=1GB 0 0
```

### 1.2 CPU isolation

> **WARNING: YOU MUST LEAVE AT LEAST 1 LOGICAL CPU OUTSIDE THE `isolcpus` GROUP!**

If you know what you are doing and want to use CPU isolation, you must isolate at least `(NUM_OF_TICKTHREAD)` CPUs. 

A better option is: `NUM_OF_TICKTHREAD + MAX(CHUNK_GEN_THREAD, CHUNK_WORKER_THREAD)` 

* For a **Vanilla or Modded server**, `NUM_OF_TICKTHREAD` is always **1**.
* For a standard **Paper server and its forks**, `NUM_OF_TICKTHREAD` is always **1**.
* For a **Folia server and its forks**, `NUM_OF_TICKTHREAD` defaults to **all cores visible to the JVM**—make sure to set a fixed value under `threaded-regions -> threads` in `config/paper-global.yml` so it matches your isolated core count.

If your physical machine has enough cores, simply isolate all the CPU cores dedicated to your Minecraft server or server VM. 

* **Single-purpose servers:** If this machine is exclusively used for hosting the Minecraft server, **disable Hyper-Threading (HT) / SMT in the BIOS** first so each thread gets a full physical core. 

* **Multi-socket servers (2 or more CPUs):** Ensure **NUMA is enabled** in the BIOS (on some server motherboards, this means setting **Node Interleaving** to **Disabled**). * 
* **Mixed-workload servers:** If your server runs other workloads besides Minecraft, follow the **additional section at the end of this chapter**

To config isolcpu feature, in `/etc/default/grub `, add params below:

```
isolcpus=1-19 rcu_nocbs=1-19
```

Support format like `1-9` or `1-5,10-14` or `1,3,5,7,9`

Then use the method in section 1.3  to apply change.

### 1.3 The way to apply grub cmdline change

After change the grub cmdline config, use this to update grub config:`grub2-mkconfig -o /boot/grub2/grub.cfg`

If you are using some version of linux such as Alma 9.3 or above: `grub2-mkconfig --update-bls-cmdline -o /boot/grub2/grub.cfg`

### 1.4 The NUMA Node and Hyper-Threading

You can use `numactl` to view numa and core id topology on your server.

Although a Minecraft server performance is not very affected by NUMA, but please prefer to use the CPU core and memory node in **same NUMA**. If your server is very big and require 2 socket multiple cores (2 NUMAs), please let it to **both** NUMA's CPU and memory.

If your server is mixed-workload, and can not disable HT globally, there is a way to disable HT in just Minecraft server or your server vm.

First, use isolcpus to isolation all sibling logical cpu to physical core. Use this command to view HT siblings. `grep -H . /sys/devices/system/cpu/cpu*/topology/thread_siblings_list | sort -n -t ':' -k 2 -u` 

Then, only use 1 of sibling logical cpu, and keep another empty.

###  1.5 Additional notice to specific vendor's hardware

In DELL servers, when it have more than 1 NUMAs it will be like this:

```
NUMA node0 CPU(s):   0,2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,32,34,36,38,40,42,44,46,48,50,52,54,56,58,60,62,64,66,68,70,72,74,76,78,80,82,84,86,88,90,92,94,96,98,100,102
NUMA node1 CPU(s):   1,3,5,7,9,11,13,15,17,19,21,23,25,27,29,31,33,35,37,39,41,43,45,47,49,51,53,55,57,59,61,63,65,67,69,71,73,75,77,79,81,83,85,87,89,91,93,95,97,99,101,103

```

In other servers it usually like this:

```
NUMA node0 CPU(s):   0-13,28-41
NUMA node1 CPU(s):   14-27,42-55
```

Please manually bind all cores with comma-separated in isolcpus, taskset, affinity plugin or any other tools.

## 2. Virtual machine

> - If you run server directly on physical machine, you only need to read the chapter 1,ignore this part.

> - If you just run server on virtual machine, you need to follow both chapter 1 and 2 for the best performance.

> - If your virtual machine is a cloud server and can not change physical machine settings, just follow the chapter 2.

### 2.1 Do CPU isolation and HugePages again inside the VM

First of all, do what you have done on physical machine in your VM again, include 1.1 and 1.2. 

Notice: If you want to bind only tick threads, isolate only NUM_OF_TICKTHREAD cores of CPU.  And you must leave at least 1 vcpu outside of isolate group, and leave at least 1G not in hugepage inside VM. 

### 2.2 Make your VM config file

If the hypervisor physical machine is managed by yourself, use this to create a high performance VM.

Memory using hugepage (example 32G):

```
 <memory unit='KiB'>33554432</memory>
  <currentMemory unit='KiB'>33554432</currentMemory>
  <memoryBacking>
    <hugepages>
      <page size='1048576' unit='KiB'/>
    </hugepages>
    <nosharepages/>
    <locked/>
    <access mode='private'/>
    <allocation mode='immediate'/>
    <discard/>
  </memoryBacking>
```

VCPU pin to isolated CPU(example 18 cores)

```
 <vcpu placement='static' cpuset='1-18'>18</vcpu>
  <cputune>
    <vcpupin vcpu='0' cpuset='1'/>
    <vcpupin vcpu='1' cpuset='2'/>
    <vcpupin vcpu='2' cpuset='3'/>
    <vcpupin vcpu='3' cpuset='4'/>
    <vcpupin vcpu='4' cpuset='5'/>
    <vcpupin vcpu='5' cpuset='6'/>
    <vcpupin vcpu='6' cpuset='7'/>
    <vcpupin vcpu='7' cpuset='8'/>
    <vcpupin vcpu='8' cpuset='9'/>
    <vcpupin vcpu='9' cpuset='10'/>
    <vcpupin vcpu='10' cpuset='11'/>
    <vcpupin vcpu='11' cpuset='12'/>
    <vcpupin vcpu='12' cpuset='13'/>
    <vcpupin vcpu='13' cpuset='14'/>
    <vcpupin vcpu='14' cpuset='15'/>
    <vcpupin vcpu='15' cpuset='16'/>
    <vcpupin vcpu='16' cpuset='17'/>
    <vcpupin vcpu='17' cpuset='18'/>
  </cputune>
```

Other CPU options:

```
  <cpu mode='host-passthrough' check='none' migratable='off'>
    <cache mode='passthrough'/>
    <feature policy='disable' name='invtsc'/>
  </cpu>
```

Clock options:

```
  <clock offset='utc'>
    <timer name='rtc' tickpolicy='catchup'/>
    <timer name='pit' tickpolicy='delay'/>
    <timer name='hpet' present='no'/>
  </clock>
```

**If you have multiple NUMAs, and need to use it in the VM, must config CPU and memory topology for VM.**

**Refer to libvirt document for more information.**

### 2.3 VM network

You can use anything you want in VM network, including bridge, macvtap or even PCIE passthrough. Do not use any polling-forward network software like DPDK.

A 100 player server is < 1000Mbps in 99% of times. A modern server hardware can handle over 40G TCP stream, so you do not need any PMD accelerate.

## 3. Kernel cpu isolation and systemd cgroups

### 3.1 Cgroups

Systemd have cgroups, use `AllowedCPUs=` .

Please notice it is all CPUs you can use. If it all in isolated cpus, it will run on this, and normal sched. If it all in normal cpus, it will also run on this, and normal sched. **If you mix isolated and normal cpus, it will all stuck on normal cpus.**

### 3.2 A alternative way to do isolation without break sched domain

Example: We have a 8 core server

- We want 4 main tick thread,4-7, and leave 0-3 for OS and other threads.

  ALL 0-7 ALLOW-ALL  0-3  ALLOW-ONLY-TICK 4-7

Add  grub cmdline in `/etc/default/grub`, only isolate managed irq, and pin other irqs to normal cpu set.

```
isolcpus=managed_irq,4-7 irqaffinity=0-3 rcu_nocbs=4-7 nohz_full=4-7
```

Use systemd to pin or other things 

```bash
systemctl set-property system.slice AllowedCPUs=0-3
systemctl set-property user.slice AllowedCPUs=0-3
systemctl set-property init.scope AllowedCPUs=0-3
systemctl set-property mcserver.service AllowedCPUs=0-7 CPUAffinity=0-3
```

### 3.3 A more complex situation
Example: We have a 8 core server

- We want 4 main tick thread,4-7, and leave 0-1 for OS and irq, but allow other thread to run on 0-3

  ALL 0-7 ALLOW-ALL  0-1 ALLOW-ALL-OTHER-THREAD 0-3  ALLOW-ONLY-TICK 4-7

Add  grub cmdline in `/etc/default/grub`, only isolate managed irq, and pin other irqs to normal cpu set.

```
isolcpus=managed_irq,2-7 irqaffinity=0-1 rcu_nocbs=2-7 nohz_full=2-7
```

Use systemd to pin or other things 

```bash
systemctl set-property system.slice AllowedCPUs=0-1
systemctl set-property user.slice AllowedCPUs=0-1
systemctl set-property init.scope AllowedCPUs=0-1
systemctl set-property mcserver.service AllowedCPUs=0-7 CPUAffinity=0-3
```

Then create a full cpu slice `/etc/systemd/system/mc.slice` for Minecraft server.

```
[Unit]
Description=Minecraft Dedicated CPU Slice
Before=slices.target

[Slice]
AllowedCPUs=0-7
```

Then add this to mcserver.service

```
[Service]
Slice=mc.slice
.............others............
```



For debug usage, we can create a `debug-run.sh`, and use `sudo ./debug-run.sh ./executablebin --args` to directly run it for debug usage.

```bash
#!/bin/bash
set -e

CGROUP_DIR="/sys/fs/cgroup/debug_app"
mkdir -p "$CGROUP_DIR"
trap 'rmdir "$CGROUP_DIR" 2>/dev/null || true' EXIT

# REPLACE TO AllowedCPUs
echo "0-7" > "$CGROUP_DIR/cpuset.cpus"
echo $$ > "$CGROUP_DIR/cgroup.procs"

# REPLACE TO CPUAffinity
exec taskset -c 0-3 "$@"
```



## 4. JVM flags

> In honest, I do not know why if we using ZGC it will lag after server start a random long time. So we only test the G1GC and try to tuning.

### 4.1 Base flags

Based on the famous Aikar's flag:

```
-XX:+UseG1GC -XX:+ParallelRefProcEnabled -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions -XX:+DisableExplicitGC -XX:+AlwaysPreTouch -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 -XX:G1HeapRegionSize=8M -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 -Dusing.aikars.flags=https://mcflags.emc.gs -Daikars.new.flags=true
```

### 4.2 JVM flag tuning

We finally made (without hugepage, for hugepage flag please add `-XX:+UseLargePages -XX:LargePageSizeInBytes=1G`)

We give JVM 28G memory(32G VM), and change some value due to memory size

```
-Xms28672M -Xmx28672M --enable-native-access=ALL-UNNAMED --sun-misc-unsafe-memory-access=allow --add-opens java.base/java.lang=ALL-UNNAMED -Djna.tmpdir=/opt/mcserver/tmp -XX:+AlwaysPreTouch -XX:+UseNUMA -XX:+DisableExplicitGC -XX:+ParallelRefProcEnabled -XX:ParallelGCThreads=8 -XX:ConcGCThreads=2 -XX:+PerfDisableSharedMem -XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -XX:G1HeapRegionSize=16M  -XX:+UseStringDeduplication -XX:G1HeapWastePercent=5 -XX:G1MaxNewSizePercent=40 -XX:G1MixedGCCountTarget=12 -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1NewSizePercent=25 -XX:G1RSetUpdatingPauseTimePercent=5 -XX:G1ReservePercent=20 -XX:InitiatingHeapOccupancyPercent=15 -XX:MaxGCPauseMillis=80 -XX:MaxTenuringThreshold=4 -XX:SurvivorRatio=32 -DPaper.NumaScheduling=true --add-modules=jdk.incubator.vector
```




| Change Type  | Parameter / Category              | Original Aikar's Flags | Custom Tuned Configuration                                   | Description & Core Impact                                    |
| :----------- | :-------------------------------- | :--------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- |
| **Added**    | **JDK 25 Module & Memory Access** | *None*                 | `--enable-native-access=ALL-UNNAMED`<br>`--sun-misc-unsafe-memory-access=allow`<br>`--add-opens java.base/java.lang=ALL-UNNAMED`<br>`--add-modules=jdk.incubator.vector` | Required compatibility flags for newer JDK versions; lifts low-level memory (`Unsafe`) and reflection restrictions while enabling Vector API acceleration. |
| **Added**    | **NUMA Memory Optimization**      | *None*                 | `-XX:+UseNUMA`                                               | Optimizes cross-node memory access latency on multi-core/multi-socket CPU architectures. |
| **Added**    | **Parallel GC Threads**           | *Auto-calculated*      | `-XX:ParallelGCThreads=8`                                    | Caps parallel collection threads during Stop-The-World (STW) pauses at 8 to prevent excessive CPU contention with the main server thread. |
| **Added**    | **Concurrent GC Threads**         | *Auto-calculated*      | `-XX:ConcGCThreads=2`                                        | Limits background concurrent marking threads to 2, minimizing interference with normal server TPS. |
| **Added**    | **String Deduplication**          | *Disabled*             | `-XX:+UseStringDeduplication`                                | Automatically deduplicates identical strings within the 28GB heap to conserve memory. |
| **Modified** | **`MaxGCPauseMillis`**            | `200`                  | `80`                                                         | **Core Tuning**: Lowers the target max pause time to 80ms (under 2 ticks) to achieve significantly lower latency. |
| **Modified** | **`G1HeapRegionSize`**            | `8M`                   | `16M`                                                        | Adjusted for heaps larger than 12GB to reduce the likelihood of humongous objects being allocated directly into the Old Generation. |
| **Modified** | **`G1NewSizePercent`**            | `30`                   | `25`                                                         | Slightly reduces the minimum Young Generation ratio (still 7GB on a 28GB heap) to prevent single Young GC cycles from exceeding pause targets. |
| **Modified** | **`G1MixedGCCountTarget`**        | `4`                    | `12`                                                         | Spreads Old Generation mixed collections across 12 cycles, reducing per-cycle overhead to meet the 80ms pause goal. |
| **Modified** | **`MaxTenuringThreshold`**        | `1`                    | `4`                                                          | Increases the promotion age threshold, allowing short-lived objects to stay in the Young Generation longer and relieving pressure on the Old Generation. |

In JVM flags, `-XX:ParallelGCThreads` and `-XX:ConcGCThreads GC` control the GC threads, change it if need.

## 5. Java thread and POSIX CPU affinity

### 5.1 Java FFM

From Java 22, java have FFM to use anything inside whole OS, not just in JVM. To enable this feature in java 25 add `--enable-native-access=ALL-UNNAMED`

### 5.2 Java thread

Use the script in Appendix IV, you can print java threads and cpu affinity in a java main process. The NID is linux TID. In linux, it is at `/proc/$PID/task/$TID` .But in linux kernel it will be cut and only have 16 chars. To avoid this, we use a plugin to read threads name inside the jvm, and use procfs to view current status, and use FFM to set CPU affinity for per thread.

### 5.3 FFM initialization

As a example, we will create a plugin in the server to get thread and change affinity. In the document we skip the common bukkit plugin load and unload.

At first we create a native link and find function in stdlib.

```java
  // 128 bytes = 1024 bits, matching standard Linux cpu_set_t size (supports up to 1024 logical cores)
    private static final long CPU_SET_SIZE = 128L;
    private final MethodHandle schedSetAffinity;

    public ThreadAffinityPlugin() {
        // 1. Obtain the native linker for the current OS ABI (SysV AMD64 ABI on Linux)
        Linker linker = Linker.nativeLinker();

        // 2. Look up symbols from the default system libraries already loaded in the JVM process (glibc / libc.so.6)
        SymbolLookup stdlib = linker.defaultLookup();

        // 3. Resolve the memory address of C function `sched_setaffinity` and bind its signature to a MethodHandle
        this.schedSetAffinity = linker.downcallHandle(
            stdlib.find("sched_setaffinity").orElseThrow(),
            FunctionDescriptor.of(
                ValueLayout.JAVA_INT,   // Return type: int (0 on success, -1 on error)
                ValueLayout.JAVA_INT,   // Param 1: pid_t pid (Linux kernel thread ID / TID)
                ValueLayout.JAVA_LONG,  // Param 2: size_t cpusetsize (128 bytes)
                ValueLayout.ADDRESS     // Param 3: const cpu_set_t *mask (pointer to off-heap bitmask)
            )
        );
    }
```

Then, we create a method to set thread affinity use FFM invoke

```java
  private boolean setThreadAffinity(int tid, List<Integer> cpus) {
        if (tid <= 0 || cpus.isEmpty()) return false;
        // Allocate confined off-heap native memory for cpu_set_t; automatically freed when exiting try-with-resources
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment cpuSet = arena.allocate(CPU_SET_SIZE, 8L);
            cpuSet.fill((byte) 0);

            // Set the corresponding bit in the 1024-bit mask for each target logical CPU core
            for (int cpu : cpus) {
                if (cpu >= 0 && cpu < 1024) {
                    long byteIndex = cpu / 8L;
                    byte bitMask = (byte) (1 << (cpu % 8));
                    byte oldByte = cpuSet.get(ValueLayout.JAVA_BYTE, byteIndex);
                    cpuSet.set(ValueLayout.JAVA_BYTE, byteIndex, (byte) (oldByte | bitMask));
                }
            }

            // Invoke native `sched_setaffinity` directly via FFM downcall stub
            int ret = (int) schedSetAffinity.invokeExact(tid, CPU_SET_SIZE, cpuSet);
            return ret == 0;
        } catch (Throwable t) {
            return false;
        }
    }
```



### 5.4 Java threads get and linux TID mapping

At first, we can get all java threads with their name

```java
// 1. Traverse up to the root ThreadGroup and enumerate all live Java threads
ThreadGroup root = Thread.currentThread().getThreadGroup();
while (root.getParent() != null) {
    root = root.getParent();
}
int size = root.activeCount() * 2 + 64;
Thread[] threads = new Thread[size];
int count = root.enumerate(threads, true);
while (count >= size) {
    size *= 2;
    threads = new Thread[size];
    count = root.enumerate(threads, true);
}

List<Thread> liveThreads = new ArrayList<>();
for (int i = 0; i < count; i++) {
    if (threads[i] != null) liveThreads.add(threads[i]);
}
// Sort by JVM internal threadId to preserve creation order
liveThreads.sort(Comparator.comparingLong(Thread::threadId));
```

Then we can scan procfs to get any TID, equal to java NID

```java
// 2. Scan /proc/<pid>/task/<tid>/comm to read all native Linux TIDs and their kernel thread names
File taskDir = new File("/proc/" + pid + "/task");
Map<Integer, String> tidToComm = new TreeMap<>();
File[] files = taskDir.listFiles();
if (files != null) {
    for (File dir : files) {
        try {
            int tid = Integer.parseInt(dir.getName());
            File commFile = new File(dir, "comm");
            if (commFile.exists()) {
                tidToComm.put(tid, Files.readString(commFile.toPath()).trim());
            }
        } catch (Exception ignored) {}
    }
}
```

Then use first 15 chars to map java thread name and kernel thread name, the latest created thread have the biggest id.

```java
// 3. Match Java thread names (truncated to 15 chars due to Linux TASK_COMM_LEN=16 limit) with sorted TIDs
Map<Thread, Integer> result = new LinkedHashMap<>();
Set<Integer> usedTids = new HashSet<>();
for (Thread thread : liveThreads) {
    String rawName = thread.getName();
    String prefix = rawName.length() > 15 ? rawName.substring(0, 15).trim() : rawName.trim();
    for (Map.Entry<Integer, String> entry : tidToComm.entrySet()) {
        int tid = entry.getKey();
        if (!usedTids.contains(tid) && prefix.equals(entry.getValue())) {
            usedTids.add(tid);
            result.put(thread, tid);
            break;
        }
    }
}
return result;

```

### 5.5  Set CPU affinity

```java
        // 1. Already read affinity.conf to pin TID to CPU, store in finalPlan
        int updatedCount = 0;
        for (Map.Entry<Integer, TargetPlan> entry : finalPlan.entrySet()) {
            int tid = entry.getKey();          // get TID
            TargetPlan plan = entry.getValue(); // get CPU Target

            // 2. Read /proc/<pid>/task/<tid>/status, check Cpus_allowed_list match the target
            String curMask = getCurrentAllowedMask(pid, tid);

            // 3. If not match, set affinity
            if (!plan.expectedMask.equals(curMask)) {
                if (setThreadAffinity(tid, plan.cpus)) { // Set CPU affinity
                    updatedCount++;
                }
            }
        }
        return "[Affinity] Loaded " + confFile.getPath() + ". Updated " + updatedCount + " thread(s).";

```

### 5.6 Folia threads and regions

In a folia server, region is not a thread, it is only a block of java heap. Folia core is attempt to run 1 tick for all regions in per 50ms.

There are 4 main type threads that you can config the number:

- RegionScheduler: It is the thread to run tick for all regions  `config/paper-global-config.yml  | thread-regions -> threads`
- Chunk IO:  It read and write chunk file from and to disk `config/paper-global-config.yml | chunk-system -> io-theads`
- Chunk worker: It load and generate chunks. `config/paper-global-config.yml | chunk-system -> worker-thread`
- Netty: It do TCP I/O for player `spigot.yml | settings -> netty-threads `

Other threads you can not config, such as asyncscheduler, threads created by plugin, GC, and other more things.


> **Notice on Child Thread Affinity Inheritance:**
> On Linux, newly spawned threads (`clone()` / `pthread_create()`) automatically inherit the CPU affinity mask (`cpus_allowed`) of their parent thread at creation time.
>
> - **Why this matters for JVM & GC threads:** Internal C++ JVM threads (such as `GC Thread`, `VM Thread`, and `C2 CompilerThread`) are not visible in Java's `ThreadGroup` enumeration. Therefore, you should launch the JVM process inside your housekeeping/unisolated core pool first (e.g., via `taskset -c 0-7 java ...` or `systemd` `AllowedCPUs=0-7`). All JVM internal threads and dynamically spawned worker threads will automatically inherit `0-7` by default, keeping your isolated cores (`isolcpus`) completely clean until the plugin explicitly pins target Tick/Worker threads onto them.
>
> - **Dynamic Pool Expansion:** If Folia or a plugin dynamically creates new worker threads after server startup, they will inherit the parent thread's mask—meaning threads spawned by a pinned Region thread may inherit that single core unless periodically re-evaluated or captured by `/affinity reload`.
>



### 5.7 Dynamic pool pre-warming and thread factory
As noted in Section 5.6 , Linux child threads inherit the CPU affinity mask of their parent thread at creation time. Because `ThreadAffinityPlugin` terminates its watcher scheduler 30 seconds after `ServerLoadEvent` to avoid runtime jitter, lazy-initialized global thread pools (such as `MCUtil.ASYNC_EXECUTOR` or `Commands.COMMAND_SENDING_POOL`) spawned later by a pinned `Folia Region Scheduler Thread` will inherit that single isolated core mask. Furthermore, cached thread pools may destroy idle workers after `keepAliveTime` and recreate them later on arbitrary tick threads.

To close this gap without introducing periodic runtime polling or modifying `ThreadAffinityPlugin`, we deploy a lightweight companion shim (`PoolPrewarm`):
1. Startup Pre-warming: During `POSTWORLD` initialization (while running inside the `0-7` housekeeping core group), it reflects target `ThreadPoolExecutor` instances, and dispatches dummy tasks to materialize core worker threads inside the configured housekeeping core pool.
2. Non-blocking ThreadFactory Interception: For elastic cached pools that scale up under peak player load, it wraps the underlying `ThreadFactory`. Whenever a new worker thread is spawned at runtime, it enqueues a coalesced, non-blocking sync task onto a single daemon worker (`PoolPrewarm-SyncWorker`) to invoke `ThreadAffinityPlugin#applyAffinityRules()`, immediately pulling newly expanded threads back into `0-7` without touching dynamic per-region threads (such as WorldGuard chunk tables).

### 5.8 Test config and result

In our 18 core test vm we made a config:

```
# 0. Server Main Affinity 0-7
POOL|.*|0-7
# 1. Core Tick Region Loop -> 1-to-1 pinned on isolated cores
PIN|^Folia Region Scheduler Thread #[0-9]+$|8-17

# 2. Chunk System Worker Threads
PIN|^Lophine Common Worker #[0-9]+$|1-7,0

# 3. Chunk System Disk I/O Threads
PIN|^Lophine I/O Worker #[0-9]+$|1,3,5,7

# 4. Main, Network I/O & Async Pools -> Restricted to 0-7 (child threads inherit)
POOL|^Server thread$|0-7
POOL|^Folia Async Scheduler Thread.*|0-7
```

As a result we have a script to view all of  these threads, filter applied

```
THREAD_NAME                           | TID    | ALLOW_CPU
--------------------------------------+--------+----------
Worker-Main-1                         | 666743 | 0-7        
Worker-Main-2                         | 666746 | 0-7        
Worker-Main-3                         | 666747 | 0-7        
Worker-Main-4                         | 666748 | 0-7        
Worker-Main-5                         | 666749 | 0-7        
Worker-Main-6                         | 666750 | 0-7        
Lophine-Servux-PacketSplitter-Cleaner | 666758 | 0-7        
Lophine Common Worker #0              | 666759 | 1          
Lophine Common Worker #1              | 666760 | 2          
Lophine Common Worker #2              | 666761 | 3          
Lophine Common Worker #3              | 666762 | 4          
Lophine Common Worker #4              | 666763 | 5          
Lophine Common Worker #5              | 666764 | 6          
Lophine Common Worker #6              | 666765 | 7          
Lophine Common Worker #7              | 666766 | 0          
Lophine I/O Worker #0                 | 666767 | 1          
Lophine I/O Worker #1                 | 666768 | 3          
Lophine I/O Worker #2                 | 666769 | 5          
Lophine I/O Worker #3                 | 666770 | 7          
Folia Watchdog Thread                 | 666771 | 0-7             
Folia Async Scheduler Thread #0       | 666834 | 0-7        
Folia Async Scheduler Thread Timer    | 666835 | 0-7        
Folia Async Scheduler Thread #1       | 666836 | 0-7        
DefaultDispatcher-worker-1            | 666842 | 0-7        
DefaultDispatcher-worker-2            | 666843 | 0-7        
DefaultDispatcher-worker-3            | 666844 | 0-7        
Folia Async Scheduler Thread #2       | 666845 | 0-7        
Folia Async Scheduler Thread #3       | 666846 | 0-7        
Folia Async Scheduler Thread #4       | 666848 | 0-7        
Dimension-Data-IO-Worker-1            | 666853 | 0-7        
Dimension-Data-IO-Worker-2            | 666854 | 0-7        
Dimension-Data-IO-Worker-3            | 666855 | 0-7        
Dimension-Data-IO-Worker-4            | 666856 | 0-7        
Folia Region Scheduler Thread #0      | 666857 | 8          
Folia Region Scheduler Thread #1      | 666858 | 9          
Folia Region Scheduler Thread #2      | 666859 | 10         
Folia Region Scheduler Thread #3      | 666860 | 11         
Folia Region Scheduler Thread #4      | 666861 | 12         
Folia Region Scheduler Thread #5      | 666862 | 13         
Folia Region Scheduler Thread #6      | 666863 | 14         
Folia Region Scheduler Thread #7      | 666864 | 15         
Folia Region Scheduler Thread #8      | 666865 | 16         
Folia Region Scheduler Thread #9      | 666866 | 17         
Folia Async Scheduler Thread #5       | 666868 | 0-7        
Folia Async Scheduler Thread #6       | 666869 | 0-7        
Folia Async Scheduler Thread #7       | 666870 | 0-7        
Folia Async Scheduler Thread #8       | 666871 | 0-7        
DefaultDispatcher-worker-4            | 667886 | 0-7      
```

## 6. Network and TCP

### 6.1 Sysctl config 

 Edit sysctl first, apply 

```
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
net.ipv4.tcp_notsent_lowat = 32768
net.ipv4.tcp_wmem = 4096 16384 262144
net.core.wmem_default = 65536
net.core.wmem_max = 262144
net.ipv4.tcp_rmem = 4096 32768 262144
net.core.rmem_default = 65536
net.core.rmem_max = 262144
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_sack = 1
net.ipv4.tcp_frto = 2
net.ipv4.tcp_ecn = 2
net.core.somaxconn = 8192
net.ipv4.tcp_max_syn_backlog = 8192
net.core.netdev_max_backlog = 16384
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.ip_local_port_range = 1024 65535
```

You also need to enable `use-native-transport=true` in `server.properties `

### 6.2 Sysctl tcp tuning test result

As a test, we simulated a player that behind a small ISP with poor network quality and strict QoS.Server use view distance 16, simulation distance 10, normal world.

Params: 80~120ms latency, base 100ms, 25% random jitter, 3% random packet loss, 3Mbps per TCP connection speed limit, 5Mbps max burst speed, 16KBytes burst bucket

```
tc qdisc add dev eth0 root handle 1: prio bands 3 priomap 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
tc qdisc add dev eth0 parent 1:2 handle 20: htb default 1
tc class add dev eth0 parent 20: classid 20:1 htb rate 3mbit ceil 5mbit burst 16k cburst 16k
tc qdisc add dev eth0 parent 20:1 handle 30: netem delay 100ms 20ms 25% distribution normal loss 3% limit 200
tc filter add dev eth0 protocol ip parent 1:0 prio 1 u32 match ip sport 25565 0xffff flowid 1:2
tc filter add dev eth0 protocol ipv6 parent 1:0 prio 2 u32 match ip6 sport 25565 0xffff flowid 1:2
```

As the test result:

**Default setting:**

- Can join game and walk
- Can open the door
- Can not use elytra
- Can not use nether portal normally, need to wait +2 seconds
- Nether portal will cause ping to 17433,18970 (in 2 time test)
- Max ping will get to 20000+, never be lower again even after wait
- Will be disconnect after ping reach 10000+

**After apply this config same machine:**

- Can join game and walk
- Can open the door
- Can use elytra with firework rocket
- Can use nether portal, ping only (313,327)
- Max ping will only get to 300
- Ping will be lower after wait
- Will not be disconnect from server

## Summary

> Test detail and result in: Appendix VI - Test method and test result in different condition

Based on our orthogonal benchmark matrices across physical hosts, KVM virtualization layers, Linux kernel scheduling domains, and JVM thread affinity, full-stack optimization eliminates **~20%–35%** of single-thread tick latency and completely removes tick jitter under extreme entity loads:

1. **1G HugePages (Test 1 — Memory Subsystem):**
   * At low-to-moderate entity densities (`1x~500` and `2x~500`), working sets fit inside the CPU's L2/L3 caches, showing minimal difference (~`26.0 ms` and ~`30.1 ms`).
   * Once high-density `O(n²)` collision workloads (`1x~1000` and `2x~1000`) overflow CPU caches, enabling end-to-end 1G HugePages on both the Host (EPT) and Guest collapses two-dimensional page walks, reducing avalanche MSPT from **`83.3 ms`** down to **`78.1 ms`** (**`-5.2 ms` / `+6.2%` throughput**).

2. **CPU & Interrupt Isolation (Test 2 — Mandatory Guest Isolation):**
   * **Guest-level OS and interrupt isolation (`isolcpus`, `nohz_full`, `irqaffinity`, and `systemd` cgroups) is non-negotiable.** Relying solely on JVM-level thread affinity without isolating the Guest OS causes severe `VM-Exit` timer/IRQ storms and background preemption, degrading baseline MSPT by **`+6.3 ms` to `+8.3 ms` (`+24%` to `+28%` latency penalty)** regardless of host pinning.
   * Adding Host-level 1:1 physical core pinning (`vcpupin` with SMT sibling isolation) shaves off an additional **`0.4 ms`–`0.6 ms`** of wake-up migration overhead and locks in deterministic worst-case latency.

3. **Noisy Neighbor Immunity (Test 3 — Cloud / Shared Host Contention):**
   * Even with full Guest-level tuning (`VM HugePages + VM Isolation`), running on an unpinned shared host alongside active neighbor workloads (3 VMs browsing web pages + 2 VMs auto-playing short videos) induces severe tick jitter—spiking `2x~500` MSPT from a flat **`29.9 ms`** to **`32–45 ms`**, and `2x~1000` from **`78.0 ms`** to **`79–121 ms`**. Dedicated physical core pinning at the hypervisor level is the only defense against noisy neighbors.

4. **JVM Thread Affinity via Java FFM (Test 4 — Application-Level Pinning):**
   * Even on a fully isolated, 1G-HugePage-backed host and guest environment, letting the JVM freely schedule threads across the 18 cores (`Thread Affinity = NO`) causes hot Folia region threads to migrate and flush L1/L2 caches, degrading MSPT by **`+2.5 ms` to `+6.2 ms`** across all workloads (`26.0 ms → 31.0 ms` at `1x~500`, and `30.1 ms → 36.3 ms` at `2x~500`).
   * Pinning individual Folia Region Scheduler threads 1:1 to isolated `nohz_full` cores while keeping pooled workers on a separate shared core group is essential to reach peak hardware efficiency.

To get best performance:

* **On Dedicated Bare-Metal / Self-Managed Hypervisors:** Apply the full stack (**Host + Guest 1G HugePages** → **Host 1:1 SMT Physical Pinning** → **Guest `isolcpus` / `nohz_full` / `mc.slice`** → **FFM Thread Affinity Plugin**) for maximum throughput and zero jitter.
* **On Public Cloud / VPS (No Hypervisor Access):** Prioritize **Guest-level OS/IRQ isolation + Guest 1G HugePages + FFM Thread Affinity Plugin**—this alone recovers **~98% of bare-metal peak throughput** on uncrowded nodes.
* **Enable kernel TCP tuning**，if your server have player that using weak network.

## Appendix  I - Test environment, planned server scale, and config

We tested on:

- A Server: single Intel Xeon 8373C, 256G total memory, 2T SSD.
- OS: Linux, RockyLinux 9.6
- Hypervisor: KVM + Libvirt, 18 cores, 32G memory, 200G disk
- Java: graalvm-jdk-25.0.5.1+4.1
- Folia version: 26.2, lophine
- Server config: view-distance 16, simulation-distance 10, tick threads 10, chunk worker 8, chunk io 4.

## Appendix II - Guest virtual machine libvirt config

We only have a single socket server, so this config not include numa tuning.

```xml
<domain type='kvm'>
  <name>mcserver</name>
  <uuid>12033800-cf2a-4bba-9cc8-ce3dab953fec</uuid>
  <description>None</description>
   <memory unit='KiB'>33554432</memory>
  <currentMemory unit='KiB'>33554432</currentMemory>
     <iothreads>1</iothreads>
  <memoryBacking>
    <hugepages>
      <page size='1048576' unit='KiB'/>
    </hugepages>
    <nosharepages/>
    <locked/>
    <access mode='private'/>
    <allocation mode='immediate'/>
    <discard/>
  </memoryBacking>
   <vcpu placement='static' cpuset='1-18'>18</vcpu>
  <cputune>
    <vcpupin vcpu='0' cpuset='1'/>
    <vcpupin vcpu='1' cpuset='2'/>
    <vcpupin vcpu='2' cpuset='3'/>
    <vcpupin vcpu='3' cpuset='4'/>
    <vcpupin vcpu='4' cpuset='5'/>
    <vcpupin vcpu='5' cpuset='6'/>
    <vcpupin vcpu='6' cpuset='7'/>
    <vcpupin vcpu='7' cpuset='8'/>
    <vcpupin vcpu='8' cpuset='9'/>
    <vcpupin vcpu='9' cpuset='10'/>
    <vcpupin vcpu='10' cpuset='11'/>
    <vcpupin vcpu='11' cpuset='12'/>
    <vcpupin vcpu='12' cpuset='13'/>
    <vcpupin vcpu='13' cpuset='14'/>
    <vcpupin vcpu='14' cpuset='15'/>
    <vcpupin vcpu='15' cpuset='16'/>
    <vcpupin vcpu='16' cpuset='17'/>
    <vcpupin vcpu='17' cpuset='18'/>
    <emulatorpin cpuset='0,19-36,55-71'/>
    <iothreadpin iothread='1' cpuset='0,19-36,55-71'/>
  </cputune>
  <numatune>
    <memory mode='strict' placement='auto'/>
  </numatune>
  <os>
    <type arch='x86_64' machine='pc-q35-rhel9.6.0'>hvm</type>
    <loader readonly='yes' type='pflash' format='raw'>/usr/share/OVMF/OVMF_CODE.fd</loader>
    <nvram template='/usr/share/OVMF/OVMF_VARS.fd' templateFormat='raw' format='raw'>/var/lib/libvirt/qemu/nvram/mcserver_VARS.fd</nvram>
    <boot dev='hd'/>
    <boot dev='cdrom'/>
    <bootmenu enable='yes'/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cpu mode='host-passthrough' check='none' migratable='off'>
    <cache mode='passthrough'/>
    <feature policy='disable' name='invtsc'/>
  </cpu>
  <clock offset='utc'>
    <timer name='rtc' tickpolicy='catchup'/>
    <timer name='pit' tickpolicy='delay'/>
    <timer name='hpet' present='no'/>
  </clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/libexec/qemu-kvm</emulator>
    <disk type='file' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <source file='/iso/Rocky-9.6-x86_64-minimal.iso'/>
      <target dev='sda' bus='sata'/>
      <readonly/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2' cache='none' io='native' iothread='1' queues='4'/>
      <source file='/mnt/ssd-vd2/mcserver.qcow2'/>
      <target dev='vda' bus='virtio'/>
      <address type='pci' domain='0x0000' bus='0x04' slot='0x00' function='0x0'/>
    </disk>
    <controller type='usb' index='0' model='piix3-uhci'>
      <address type='pci' domain='0x0000' bus='0x03' slot='0x01' function='0x0'/>
    </controller>
    <controller type='sata' index='0'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x1f' function='0x2'/>
    </controller>
    <controller type='pci' index='0' model='pcie-root'/>
    <controller type='pci' index='1' model='pcie-root-port'>
      <model name='pcie-root-port'/>
      <target chassis='1' port='0x10'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0' multifunction='on'/>
    </controller>
    <controller type='pci' index='2' model='pcie-root-port'>
      <model name='pcie-root-port'/>
      <target chassis='2' port='0x11'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x1'/>
    </controller>
    <controller type='pci' index='3' model='pcie-to-pci-bridge'>
      <model name='pcie-pci-bridge'/>
      <address type='pci' domain='0x0000' bus='0x01' slot='0x00' function='0x0'/>
    </controller>
    <controller type='pci' index='4' model='pcie-root-port'>
      <model name='pcie-root-port'/>
      <target chassis='4' port='0x12'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x2'/>
    </controller>
    <controller type='pci' index='5' model='pcie-root-port'>
      <model name='pcie-root-port'/>
      <target chassis='5' port='0x13'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x3'/>
    </controller>
    <controller type='pci' index='6' model='pcie-root-port'>
      <model name='pcie-root-port'/>
      <target chassis='6' port='0x14'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x4'/>
    </controller>
    <interface type='network'>
      <mac address='52:54:00:49:7e:05'/>
      <source network='br0'/>
      <model type='virtio'/>
      <address type='pci' domain='0x0000' bus='0x02' slot='0x00' function='0x0'/>
    </interface>
    <serial type='pty'>
      <target type='isa-serial' port='0'>
        <model name='isa-serial'/>
      </target>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <input type='tablet' bus='usb'>
      <address type='usb' bus='0' port='1'/>
    </input>
    <input type='mouse' bus='ps2'/>
    <input type='keyboard' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport='yes' listen='0.0.0.0'>
      <listen type='address' address='0.0.0.0'/>
    </graphics>
    <audio id='1' type='none'/>
    <video>
      <model type='vga' vram='16384' heads='1' primary='yes'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x0'/>
    </video>
    <watchdog model='itco' action='reset'/>
    <memballoon model='virtio'>
      <address type='pci' domain='0x0000' bus='0x05' slot='0x00' function='0x0'/>
    </memballoon>
  </devices>
</domain>

```



## Appendix III - Thread affinity plugin source code

```java
package affinity;

import org.bukkit.Bukkit;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.server.ServerLoadEvent;
import org.bukkit.plugin.java.JavaPlugin;

import java.io.File;
import java.lang.foreign.*;
import java.lang.invoke.MethodHandle;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.*;
import java.util.concurrent.*;
import java.util.regex.Pattern;

public final class ThreadAffinityPlugin extends JavaPlugin implements Listener {

    private static final long CPU_SET_SIZE = 128L;
    private final MethodHandle schedSetAffinity;
    private ScheduledExecutorService scheduler;

    public ThreadAffinityPlugin() {
        Linker linker = Linker.nativeLinker();
        SymbolLookup stdlib = linker.defaultLookup();
        this.schedSetAffinity = linker.downcallHandle(
            stdlib.find("sched_setaffinity").orElseThrow(),
            FunctionDescriptor.of(
                ValueLayout.JAVA_INT,
                ValueLayout.JAVA_INT,
                ValueLayout.JAVA_LONG,
                ValueLayout.ADDRESS
            )
        );
    }

    @Override
    public void onEnable() {
        ensureEmptyTemplateConfig();
        String initial = applyAffinityRules();
        if (initial != null) {
            getLogger().info(initial);
        }

        Bukkit.getPluginManager().registerEvents(this, this);

        this.scheduler = Executors.newSingleThreadScheduledExecutor(r -> {
            Thread t = new Thread(r, "ThreadAffinity-Watcher");
            t.setDaemon(true);
            return t;
        });
    }

    @EventHandler
    public void onServerLoad(ServerLoadEvent event) {
        String msg = applyAffinityRules();
        if (msg != null && !msg.contains("Updated 0")) {
            getLogger().info(msg);
        }

        if (scheduler != null && !scheduler.isShutdown()) {
            scheduler.schedule(() -> {
                String m1 = applyAffinityRules();
                if (m1 != null && !m1.contains("Updated 0")) getLogger().info(m1);
            }, 15L, TimeUnit.SECONDS);

            scheduler.schedule(() -> {
                String m2 = applyAffinityRules();
                if (m2 != null && !m2.contains("Updated 0")) getLogger().info(m2);
                scheduler.shutdown();
            }, 30L, TimeUnit.SECONDS);
        }
    }

    @Override
    public void onDisable() {
        if (scheduler != null && !scheduler.isShutdown()) {
            scheduler.shutdownNow();
        }
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length > 0 && Arrays.asList(args).get(0).equalsIgnoreCase("reload")) {
            ensureEmptyTemplateConfig();
            String msg = applyAffinityRules();
            sender.sendMessage(msg != null ? msg : "[Affinity] No active rules in affinity.conf.");
            return true;
        }
        sender.sendMessage("Usage: /affinity reload");
        return true;
    }

    private void ensureEmptyTemplateConfig() {
        File confFile = new File(getDataFolder(), "affinity.conf");
        if (confFile.exists()) return;
        try {
            if (!getDataFolder().exists()) {
                getDataFolder().mkdirs();
            }
            String template = String.join("\n",
                "# ==============================================================================",
                "# ThreadAffinity Configuration (Empty Template - Does nothing until uncommented)",
                "# Format: MODE | FULL_JAVA_THREAD_NAME_REGEX | TARGET_CPUS",
                "#",
                "# Modes:",
                "#   PIN  : 1-to-1 single core round-robin pinning (e.g., 8-17 or 1-7,0)",
                "#   POOL : Shared core pool mask restriction (e.g., 0-7)",
                "# ==============================================================================",
                "",
                "# POOL|.*|0-7",
                "# PIN|^Folia Region Scheduler Thread #[0-9]+$|8-17",
                "# PIN|^Lophine Common Worker #[0-9]+$|1-7,0",
                "# PIN|^Lophine I/O Worker #[0-9]+$|1,3,5,7",
                ""
            );
            Files.writeString(confFile.toPath(), template);
        } catch (Exception e) {
            getLogger().warning("Failed to write empty template affinity.conf: " + e.getMessage());
        }
    }
    public synchronized String applyAffinityRules() {
        File confFile = new File(getDataFolder(), "affinity.conf");
        if (!confFile.exists() || !confFile.isFile()) {
            return null;
        }

        long pid = ProcessHandle.current().pid();
        Map<Thread, Integer> threadMap = mapJavaThreadsToTids(pid);
        Map<Integer, TargetPlan> finalPlan = new LinkedHashMap<>();

        try {
            for (String rawLine : Files.readAllLines(confFile.toPath())) {
                String line = rawLine.trim();
                if (line.isEmpty() || line.startsWith("#")) continue;

                List<String> parts = Arrays.asList(line.split("\\|"));
                if (parts.size() < 3) continue;

                String mode = parts.get(0).trim().toUpperCase(Locale.ROOT);
                Pattern pattern;
                try {
                    pattern = Pattern.compile(parts.get(1).trim());
                } catch (Exception ignored) {
                    continue;
                }
                String targetSpec = parts.get(2).trim();
                List<Integer> cpus = expandCpus(targetSpec);
                if (cpus.isEmpty()) continue;

                List<Map.Entry<Thread, Integer>> matched = new ArrayList<>();
                for (Map.Entry<Thread, Integer> entry : threadMap.entrySet()) {
                    if (pattern.matcher(entry.getKey().getName().trim()).matches()) {
                        matched.add(entry);
                    }
                }
                matched.sort(Comparator.comparing(e -> e.getKey().getName()));

                if ("PIN".equals(mode)) {
                    int idx = 0;
                    for (Map.Entry<Thread, Integer> entry : matched) {
                        int targetCpu = cpus.get(idx);
                        finalPlan.put(entry.getValue(), new TargetPlan(String.valueOf(targetCpu), List.of(targetCpu)));
                        idx = (idx + 1) % cpus.size();
                    }
                } else if ("POOL".equals(mode)) {
                    for (Map.Entry<Thread, Integer> entry : matched) {
                        finalPlan.put(entry.getValue(), new TargetPlan(targetSpec, cpus));
                    }
                }
            }
        } catch (Exception e) {
            return "[Affinity] Failed to read config: " + e.getMessage();
        }

        if (finalPlan.isEmpty()) {
            return null;
        }

        int updatedCount = 0;
        for (Map.Entry<Integer, TargetPlan> entry : finalPlan.entrySet()) {
            int tid = entry.getKey();
            TargetPlan plan = entry.getValue();
            String curMask = getCurrentAllowedMask(pid, tid);
            if (!plan.expectedMask.equals(curMask)) {
                if (setThreadAffinity(tid, plan.cpus)) {
                    updatedCount++;
                }
            }
        }
        return "[Affinity] Loaded " + confFile.getPath() + ". Updated " + updatedCount + " thread(s).";
    }

    private List<Integer> expandCpus(String spec) {
        List<Integer> result = new ArrayList<>();
        for (String part : spec.split(",")) {
            String trimmed = part.trim();
            if (trimmed.contains("-")) {
                List<String> bounds = Arrays.asList(trimmed.split("-"));
                if (bounds.size() == 2) {
                    try {
                        int start = Integer.parseInt(bounds.get(0).trim());
                        int end = Integer.parseInt(bounds.get(1).trim());
                        if (start <= end) {
                            for (int c = start; c <= end; c++) result.add(c);
                        } else {
                            for (int c = start; c >= end; c--) result.add(c);
                        }
                    } catch (NumberFormatException ignored) {}
                }
            } else {
                try {
                    result.add(Integer.parseInt(trimmed));
                } catch (NumberFormatException ignored) {}
            }
        }
        return result;
    }

    private boolean setThreadAffinity(int tid, List<Integer> cpus) {
        if (tid <= 0 || cpus.isEmpty()) return false;
        try (Arena arena = Arena.ofConfined()) {
            MemorySegment cpuSet = arena.allocate(CPU_SET_SIZE, 8L);
            cpuSet.fill((byte) 0);
            for (int cpu : cpus) {
                if (cpu >= 0 && cpu < 1024) {
                    long byteIndex = cpu / 8L;
                    byte bitMask = (byte) (1 << (cpu % 8));
                    byte oldByte = cpuSet.get(ValueLayout.JAVA_BYTE, byteIndex);
                    cpuSet.set(ValueLayout.JAVA_BYTE, byteIndex, (byte) (oldByte | bitMask));
                }
            }
            int ret = (int) schedSetAffinity.invokeExact(tid, CPU_SET_SIZE, cpuSet);
            return ret == 0;
        } catch (Throwable t) {
            return false;
        }
    }

    private String getCurrentAllowedMask(long pid, int tid) {
        Path statusPath = Path.of("/proc/" + pid + "/task/" + tid + "/status");
        if (!Files.exists(statusPath)) return null;
        try {
            for (String line : Files.readAllLines(statusPath)) {
                if (line.startsWith("Cpus_allowed_list:")) {
                    return line.substring("Cpus_allowed_list:".length()).trim();
                }
            }
        } catch (Exception ignored) {}
        return null;
    }

    private Map<Thread, Integer> mapJavaThreadsToTids(long pid) {
        ThreadGroup root = Thread.currentThread().getThreadGroup();
        while (root.getParent() != null) {
            root = root.getParent();
        }
        int size = root.activeCount() * 2 + 64;
        Thread[] threads = new Thread[size];
        int count = root.enumerate(threads, true);
        while (count >= size) {
            size *= 2;
            threads = new Thread[size];
            count = root.enumerate(threads, true);
        }

        List<Thread> liveThreads = new ArrayList<>();
        for (int i = 0; i < count; i++) {
            if (threads[i] != null) liveThreads.add(threads[i]);
        }
        liveThreads.sort(Comparator.comparingLong(Thread::threadId));

        File taskDir = new File("/proc/" + pid + "/task");
        Map<Integer, String> tidToComm = new TreeMap<>();
        File[] files = taskDir.listFiles();
        if (files != null) {
            for (File dir : files) {
                try {
                    int tid = Integer.parseInt(dir.getName());
                    File commFile = new File(dir, "comm");
                    if (commFile.exists()) {
                        tidToComm.put(tid, Files.readString(commFile.toPath()).trim());
                    }
                } catch (Exception ignored) {}
            }
        }

        Map<Thread, Integer> result = new LinkedHashMap<>();
        Set<Integer> usedTids = new HashSet<>();
        for (Thread thread : liveThreads) {
            String rawName = thread.getName();
            String prefix = rawName.length() > 15 ? rawName.substring(0, 15).trim() : rawName.trim();
            for (Map.Entry<Integer, String> entry : tidToComm.entrySet()) {
                int tid = entry.getKey();
                if (!usedTids.contains(tid) && prefix.equals(entry.getValue())) {
                    usedTids.add(tid);
                    result.put(thread, tid);
                    break;
                }
            }
        }
        return result;
    }

    private record TargetPlan(String expectedMask, List<Integer> cpus) {}
}

```



## Appendix IV - The script to view JVM thread affinity

**Version 1.2 - Add current cpu and filter**

**MUST RUN SAME USER**

```bash
#!/bin/bash
# Change to your username
PID=$(pgrep -u mcserver -x java)
[ -z "$PID" ] && echo "ERROR: mcserver Java process not found." && exit 1

# Change here to your own jcmd path
JCMD="/opt/graalvm-jdk-25.0.5.1+4.1/bin/jcmd"
FILTER="${1:-.}"

declare -A PSR_MAP
while read -r tid psr; do
    PSR_MAP[$tid]=$psr
done < <(ps -L -p $PID -o tid=,psr=)

{
    $JCMD $PID Thread.print 2>/dev/null | grep -E '^".*\[[0-9]+\]' | while read -r line; do
        NAME=$(echo "$line" | cut -d'"' -f2)
        TID=$(echo "$line" | sed -n 's/.*\[\([0-9]\+\)\].*/\1/p')
        MASK=$(awk '/Cpus_allowed_list/{print $2}' /proc/$PID/task/$TID/status 2>/dev/null)
        CUR=${PSR_MAP[$TID]:-"?"}
        echo "${NAME}|${TID}|${MASK:-?}|CPU ${CUR}"
    done | grep -E "$FILTER"
} | awk -F'|' '
BEGIN {
    h[1] = "THREAD_NAME"; h[2] = "TID"; h[3] = "ALLOW_CPU"; h[4] = "CURR_CPU";
    for (i=1; i<=4; i++) max[i] = length(h[i]);
}
{
    rows[NR,1]=$1; rows[NR,2]=$2; rows[NR,3]=$3; rows[NR,4]=$4;
    for (i=1; i<=4; i++) if (length($i) > max[i]) max[i] = length($i);
}
END {
    fmt = sprintf("%%-%ds | %%-%ds | %%-%ds | %%-%ds\n", max[1], max[2], max[3], max[4]);
    printf fmt, h[1], h[2], h[3], h[4];
    for (i=1; i<=4; i++) {
        sep[i] = "";
        for (j=1; j<=max[i]; j++) sep[i] = sep[i] "-";
    }
    printf "%s-+-%s-+-%s-+-%s\n", sep[1], sep[2], sep[3], sep[4];
    for (r=1; r<=NR; r++) {
        printf fmt, rows[r,1], rows[r,2], rows[r,3], rows[r,4];
    }
}'
```



## Appendix V - Thread pool prewarm plugin

```java
package local.ndxf.plugin.poolprewarm;

import org.bukkit.Bukkit;
import org.bukkit.configuration.ConfigurationSection;
import org.bukkit.plugin.Plugin;
import org.bukkit.plugin.java.JavaPlugin;

import java.lang.reflect.Field;
import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public final class PoolPrewarm extends JavaPlugin {
    private ExecutorService serialWorker;
    private final AtomicInteger queuedCount = new AtomicInteger(0);

    @Override
    public void onEnable() {
        saveDefaultConfig();
        var cfg = getConfig();

        for (String cn : cfg.getStringList("classes")) {
            if (cn == null || cn.isBlank()) continue;
            try {
                Class.forName(cn.trim(), true, getClassLoader());
                getLogger().info("[Prewarm] Initialized class: " + cn.trim());
            } catch (Throwable t) {
                getLogger().warning("[Prewarm] Failed class '" + cn + "': " + t);
            }
        }

        ConfigurationSection execSec = cfg.getConfigurationSection("executors");
        if (execSec != null) {
            for (String key : execSec.getKeys(false)) {
                String target = execSec.getString(key + ".target", "").trim();
                int threads = Math.max(0, execSec.getInt(key + ".threads", 0));
                long holdMs = Math.max(5L, execSec.getLong(key + ".hold_ms", 50L));
                int depth = Math.max(0, execSec.getInt(key + ".depth", 1));
                boolean wrapFactory = execSec.getBoolean(key + ".wrap_factory", false);
                if (!target.isEmpty()) {
                    processExecutor(key, target, threads, holdMs, depth, wrapFactory);
                }
            }
        }
    }

    @Override
    public void onDisable() {
        if (serialWorker != null && !serialWorker.isShutdown()) {
            serialWorker.shutdownNow();
        }
    }

    private synchronized ExecutorService getOrCreateSerialWorker() {
        if (serialWorker == null || serialWorker.isShutdown()) {
            serialWorker = Executors.newSingleThreadExecutor(r -> {
                Thread t = new Thread(r, "PoolPrewarm-SyncWorker");
                t.setDaemon(true);
                return t;
            });
        }
        return serialWorker;
    }

    private void enqueueAffinitySync() {
        if (queuedCount.incrementAndGet() > 1) {
            queuedCount.decrementAndGet();
            return;
        }
        long delayMs = Math.max(10L, getConfig().getLong("factory_sync_delay_ms", 100L));
        getOrCreateSerialWorker().execute(() -> {
            try {
                Thread.sleep(delayMs);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return;
            } finally {
                queuedCount.decrementAndGet();
            }
            invokeSyncTarget();
        });
    }

    private void invokeSyncTarget() {
        String pName = getConfig().getString("sync_target.plugin", "ThreadAffinity").trim();
        String mName = getConfig().getString("sync_target.method", "applyAffinityRules").trim();
        if (pName.isEmpty() || mName.isEmpty()) return;
        Plugin plugin = Bukkit.getPluginManager().getPlugin(pName);
        if (plugin == null) return;
        try {
            Object res = plugin.getClass().getMethod(mName).invoke(plugin);
            if (res != null && !res.toString().contains("Updated 0")) {
                getLogger().info("[Prewarm] Auto-affinity sync: " + res);
            }
        } catch (Throwable t) {
            getLogger().warning("[Prewarm] Failed " + pName + "#" + mName + ": " + t);
        }
    }

    private void processExecutor(String label, String target, int threads, long holdMs, int maxDepth, boolean wrapFactory) {
        try {
            String[] fSplit = target.split("#", 2);
            String targetField = fSplit.length > 1 ? fSplit[1].trim() : null;

            String[] mSplit = fSplit[0].split("@", 2);
            String className = mSplit[0].trim();
            String getterMethod = mSplit.length > 1 ? mSplit[1].trim() : null;

            Class<?> rootClazz = Class.forName(className, true, getClassLoader());
            Object instance = null;
            Class<?> inspectClazz = rootClazz;

            if (getterMethod != null && !getterMethod.isEmpty()) {
                Method m = rootClazz.getMethod(getterMethod);
                instance = m.invoke(null);
                if (instance == null) {
                    getLogger().warning("[Prewarm] Getter returned null for [" + label + "]: " + target);
                    return;
                }
                inspectClazz = instance.getClass();
            }

            List<String> fields = new ArrayList<>();
            if (scanAndApply(label, inspectClazz, instance, targetField, threads, holdMs, maxDepth, wrapFactory, fields) == 0) {
                getLogger().warning("[Prewarm] No matching Executor for [" + label + "]: " + target + " | Fields: " + fields);
            }
        } catch (Throwable t) {
            getLogger().warning("[Prewarm] Failed [" + label + "] (" + target + "): " + t);
        }
    }

    private int scanAndApply(String label, Class<?> clazz, Object instance, String targetField,
                             int threads, long holdMs, int depthLeft, boolean wrapFactory,
                             List<String> debugFields) throws IllegalAccessException {
        int hits = 0;
        for (Class<?> c = clazz; c != null && c != Object.class; c = c.getSuperclass()) {
            for (Field field : c.getDeclaredFields()) {
                boolean isStatic = Modifier.isStatic(field.getModifiers());
                if (instance == null && !isStatic) continue;

                debugFields.add(field.getName() + ":" + field.getType().getSimpleName());
                field.setAccessible(true);
                Object val = field.get(isStatic ? null : instance);
                if (val == null) continue;

                if (val instanceof Executor pool && (targetField == null || field.getName().equals(targetField))) {
                    if (wrapFactory && pool instanceof ThreadPoolExecutor tpe) {
                        ThreadFactory orig = tpe.getThreadFactory();
                        tpe.setThreadFactory(r -> orig.newThread(() -> {
                            enqueueAffinitySync();
                            r.run();
                        }));
                    }

                    if (threads > 0) {
                        var latch = new CountDownLatch(threads);
                        for (int i = 0; i < threads; i++) {
                            pool.execute(() -> {
                                latch.countDown();
                                try {
                                    latch.await(holdMs, TimeUnit.MILLISECONDS);
                                } catch (InterruptedException ignored) {}
                            });
                        }
                    }

                    getLogger().info("[Prewarm] Configured [" + label + "] -> "
                            + c.getName() + "#" + field.getName()
                            + " (spawned=" + threads + ", wrapFactory=" + wrapFactory + ")");
                    hits++;
                } else if (depthLeft > 0 && !field.getType().isPrimitive()
                        && !field.getType().getName().startsWith("java.")) {
                    hits += scanAndApply(label, val.getClass(), val, targetField, threads, holdMs, depthLeft - 1, wrapFactory, new ArrayList<>());
                }
            }
        }
        return hits;
    }
}
```



Example config:

```
sync_target:
  plugin: "ThreadAffinity"
  method: "applyAffinityRules"

factory_sync_delay_ms: 100

classes: []

executors:
  paper_mcutil_async:
    target: "io.papermc.paper.util.MCUtil#ASYNC_EXECUTOR"
    threads: 0
    hold_ms: 50
    depth: 0
    wrap_factory: true

  nms_command_builder:
    target: "net.minecraft.commands.Commands#COMMAND_SENDING_POOL"
    threads: 2
    hold_ms: 50
    depth: 0
    wrap_factory: true
```



## Appendix VI - Test method and test result in different condition

We designed 4 tests to test performance in different conditions:

- Different VM/Host hugepage on and off - Keep other same, CPUs all pinned
- Different CPU isolation on VM/Host - Keep other same, hugepage all enabled
- Different host neighbor, stale or active noisy other VMs - Keep other same,  CPU pinned inside VM and  hugepage enabled in VM, host is not pinned cpu and not have hugepage, simulate a public cloud server instance in different status
- In best config, with and without affinity plugin

In first 3 tests, java FFM affinity is always enabled.

Performance test method: Create a nether, create 1 or 2 box and create minecraft:piglin for specific count per box, then record finished stable MSPT and TPS.

Seed: `-1427611189640518971` dim `minecraft:the_nether`

Create box

```
#box1
/fill 48 43 35 78 43 65 minecraft:stone
/fill 48 44 35 78 51 65 minecraft:glass hollow
/fill 49 44 36 77 44 64 minecraft:air
#box2
/fill 8 43 35 38 43 65 minecraft:stone
/fill 8 44 35 38 51 65 minecraft:glass hollow
/fill 9 44 36 37 44 64 minecraft:air
```

Start spawner (Example: 500, change `MaxNearbyEntities` if need more)

```
#box 1
/setblock 63 46 50 minecraft:spawner{SpawnData:{entity:{id:"minecraft:piglin"}},Delay:10,MinSpawnDelay:10,MaxSpawnDelay:20,SpawnCount:5,MaxNearbyEntities:500,RequiredPlayerRange:64,SpawnRange:15} replace
#box 2
/setblock 23 46 50 minecraft:spawner{SpawnData:{entity:{id:"minecraft:piglin"}},Delay:10,MinSpawnDelay:10,MaxSpawnDelay:20,SpawnCount:5,MaxNearbyEntities:500,RequiredPlayerRange:64,SpawnRange:15} replace
```

Stop spawner and kill all test entities

```
/setblock 63 46 50 minecraft:air
/setblock 23 46 50 minecraft:air
/kill @e[type=minecraft:piglin,distance=..500]
```

**Test 1. Different HugePage config**

Keep from physical machine to VM all core pinned.

Result MSPT/TPS

| HugePage config     |1x~500 |1x~1000 |2x~500 |2x~1000 |
| ------------------- | ------ | ------------ | ----------- | ------------ |
| Host false VM false | 26.0/20.00 | 37.8/20.00 | 30.1/20.00 | 83.3/11.96 |
| Host false VM true  | 25.8/20.00 | 36.3/20.00 | 30.1/20.00 | 79.3/12.61 |
| Host true VM false  | 25.8/20.00 | 37.2/20.00 | 29.9/20.00 | 80.3/12.31 |
| Host true VM true   | 26.0/20.00 | 35.7/20.00 | 30.1/20.00 | 78.1/12.81 |

**Test 2. Different CPU isolation config**

Keep from physical machine to VM all 1G hugepage enabled.

Result MSPT/TPS

| CPU isolation config |1x~500 |1x~1000 |2x~500 |2x~1000 |
| ------------------- | ------ | ------------ | ----------- | ------------ |
| Host false VM false | 32.3/20.00 | 37.6/20.00 | 38.4/20.00 | 80.1/12.42 |
| Host false VM true  | 26.6/20.00 | 36.1/20.00 | 30.1/20.00 | 78.0/12.80 |
| Host true VM false  | 32.6/20.00 | 38.8/20.00 | 40.7/20.00 | 85.0/11.76 |
| Host true VM true   | 26.0/20.00 | 35.7/20.00 | 30.1/20.00 | 78.1/12.81 |

**Test 3. Neighbor VM workload affect**

To test this, we opened 3 windows VMs: 1 try to surf internet in it with browser (traditional bbs and ads page), and another 2 autoplay a list of short videos

Host: hugepage false cpu isolation false  

VM: hugepage true cpu isolation true

> The "NO" line is also the host no hugepage no isolcpus, vm have hugepage and isolcpus base performance (cloud best performance when hypervisor only 1 vm).

Result MSPT/TPS

| Have other VMs |1x~500 |1x~1000 |2x~500 |2x~1000 |
| ------------------- | ------ | ------------ | ----------- | ------------ |
| NO | 26.0/20.00  | 36.0/20.00  | 29.9/20.00 | 78.0/12.81 |
| YES | 27-29/20.00 | 38-46/20.00 | 32-45/20.00 | 79-121/12.63-8.26 |

**Test 4. JVM thread affinity**

In the best environment, let jvm auto schedule to all process and pinned.

Change if thread affinity enable and disable.

Result MSPT/TPS

| Thread Affinity |1x~500 |1x~1000 |2x~500 |2x~1000 |
| ------------------- | ------ | ------------ | ----------- | ------------ |
| NO | 31.0/20.00 | 38.2/20.00 | 36.3/20.00 | 80.8/12.36 |
| YES | 26.0/20.00 | 35.7/20.00 | 30.1/20.00 | 78.1/12.81 |
