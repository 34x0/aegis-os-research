# Authority by Design: An Empirical Evaluation of the AEGIS Operating System

**Dylan · Benchmark report · 23 December 2026**
AEGIS OS prototype (revision 3d82284). Data: `AEGIS-OS-Benchmarks.xlsx` and the files in `data/`. Source code and scripts are private and are not included.

## Abstract

AEGIS OS is a prototype microkernel in which a program may do only what it has been explicitly authorised to do. This report presents its first systematic measurements: start-up, kernel operations, communication between programs, cryptography, encrypted storage and the containment of hostile code. With its keyboard driver and shell, but without the storage server, the system reached a usable prompt in a median of 237 milliseconds, of which about 150 are a deliberate pause in a self-test. A round trip between two programs required 2,550 processor instructions. All 35 hostile or faulty cases examined were contained, as were three controls. The measurements also reveal a structural weakness: the cost of passing a message rises linearly with the number already waiting, from 184 instructions with a single message in the queue to 2,538 at the shipped limit of eight. All timings were obtained in an emulator and do not predict the speed of real hardware. The instruction counts, by contrast, describe the design itself.

## 1. Introduction

Conventional operating systems grant a program the authority of the user who runs it. A document viewer may therefore read every file its user can read, whether or not it has any reason to. A capability system inverts the presumption. Authority is held as explicit, unforgeable tokens, and a program lacking the token lacks the power. The approach has a long history and a formally verified exemplar in seL4 (Klein et al., 2009).

AEGIS OS applies this principle in a small kernel whose policy is written in the AEGIS language. Device drivers, the storage server, the shell and a password locker run as ordinary unprivileged programs. Such a structure stands or falls by the cost of communication, because services that would be function calls in a monolithic kernel become messages between programs. That cost was long considered the decisive objection to microkernels, until Liedtke (1993) showed how greatly it depended on design.

This report addresses three questions:

1. What do the kernel's fundamental operations cost, and how do they scale?
2. Where is time spent in the services built upon them?
3. Do the protections hold when programs actively attack them?

## 2. Method

### 2.1 Platform

The system was run in QEMU 8.2.2, emulating an ARM64 machine with 128 megabytes of memory. The host was a cloud virtual machine with two virtual Intel Xeon processors at 2.10 GHz. No physical ARM computer was used.

This imposes a distinction that governs everything below. *Elapsed times* show how the prototype behaves in the emulator, and support comparison between parts of the same system. They say little about hardware, for the emulator makes some operations disproportionately expensive. *Instruction counts* were obtained by a mode in which the emulated clock advances by exactly one unit for each instruction. They are nearly identical on every repetition, and are the proper basis for claims about design. An instruction count is not a time, however: processors differ in how many instructions they complete per cycle, and memory delays are not represented.

### 2.2 Procedure

Kernel operations were exercised by a dedicated image built from unmodified copies of the kernel's own modules. Programs running without privilege have no access to a clock, by design, so their work was timed from outside: each printed a marker before and after its task, and the host recorded the arrival of each. Timed experiments were repeated over ten to thirty boots. Every task verified its own answer, whether by comparing decrypted data, checking sums, or matching a derived key against an independent cryptographic library. Values are medians.

Before any measurement began, the project's complete suite was run. All 27 test functions passed.

## 3. Starting the system

Thirty boots of an image containing the keyboard driver and the shell reached a prompt in a median of 237 milliseconds, with half of all boots between 226 and 241. The first output appeared after 50 milliseconds, much of which belongs to the emulator's own start-up. The kernel then runs its self-tests at every boot. One of these waits for fifteen ticks of a clock that ticks a hundred times a second, and so consumes 150 milliseconds by construction. The remaining work, including the loading of the driver and the shell, is brief. If start-up time ever becomes a concern, the remedy is evident: the timer test might run on request instead of at every boot.

## 4. Kernel operations

**Table 1. Cost of kernel object operations (instructions include 9 for the measuring loop)**

| Operation | Condition | Instructions | Median time, emulated |
|---|---|---:|---:|
| Capability lookup | 64 slots | 25 | 11 ns |
| Derive and revoke a capability | 1 held | 112 | 71 ns |
| | 63 held | 1,476 | 903 ns |
| | 255 held | 5,700 | 3,379 ns |
| Send and receive a message | queue depth 1 | 184 | 141 ns |
| | queue depth 2 | 522 | 435 ns |
| | queue depth 8 | 2,538 | 2,214 ns |
| | queue depth 256 | 85,866 | 70,487 ns |

The most important result is the first. Every privileged request begins with a capability lookup, and that lookup costs some sixteen instructions beyond the loop that measures it. The security model is, at its foundation, very nearly free.

The operations that manage collections are another matter. Revoking a capability requires a search of the holder's whole table for descendants, so its cost grows with the number held. At present table sizes this is tolerable, and revocation is rare.

Messages are not rare, and here the finding is material. Each additional message in a queue adds about 336 instructions to every send and receive. The cause was established by examining the machine code. When the oldest message is removed, all the others are moved forward by one place, and the kernel's copying routine moves a single byte at a time. Each message occupies 80 bytes. At the shipped limit of eight waiting messages, communication costs nearly fourteen times as much as it does with one.

The remedy is a circular queue, in which the position of the oldest message advances and nothing is moved. Cost would then be independent of depth. The change is confined to one module, alters no interface, and would remove the penalty whenever several messages are waiting. It would not hasten a simple exchange, in which the queue holds only one. A faster copying routine would help throughout the kernel, but would address the symptom alone.

A bitmap allocator for physical memory was also measured, and it too becomes slower as memory fills. That component is used only in the self-tests. The running system allocates pages by another method, and the result has no bearing on its performance.

## 5. Programs in conversation

A complete round trip, in which one program sends a request to another and receives an answer, took 2,550 instructions and a median of 38.4 microseconds in the emulator. A system call that merely yields the processor took 342 instructions and 2.0 microseconds.

The disparity between those two ratios repays attention. The round trip executes about seven times as many instructions as the yield, but takes almost twenty times as long. The emulator's internal counters suggest why: each round trip provoked twelve partial flushes of its address-translation cache, whereas programs that did not switch provoked almost none. Changing address space is expensive in this emulator, and real hardware would distribute the cost differently. The figure of 38 microseconds should accordingly never be quoted as the speed of AEGIS OS. The figure of 2,550 instructions may be, with its definition attached.

It is a respectable starting point for a prototype whose kernel policy is written in a checked language, and one against which later versions can be measured. The project has so far favoured clarity over speed.

## 6. Encryption and storage

Encrypting or decrypting a 4,096-byte block took about 35 microseconds, or 113 mebibytes per second in emulation. Deriving a key from a passphrase took 168 milliseconds, rising to 228 on first use, when memory must also be mapped. The latter expense is intentional: a slow derivation burdens an attacker who must attempt millions of guesses far more than a user who makes one.

**Table 2. Encrypted storage, median times**

| Operation | Default | Without host flushing |
|---|---:|---:|
| Format an 8 MiB disk | 23.7 s | 1.14 s |
| Unlock the disk | 242 ms | 255 ms |
| Write a 100-byte file | 6.04 ms | 0.70 ms |
| Read a 100-byte file | 0.35 ms | 0.36 ms |
| Write a 30,000-byte file | 192 ms | 67.8 ms |
| Read a 30,000-byte file | 95.8 ms | 100 ms |

Encryption is not what limits storage. The cipher sustains 113 mebibytes per second on 4,096-byte blocks, while large files are read at about 306 kibibytes per second, several hundred times slower. Two causes were identified.

The first concerns writing. In its default mode the emulator forced data to the host's physical disk after every 512-byte sector: one run wrote 9,463 sectors and caused exactly 9,463 flushes. The kernel's disk driver does not negotiate the feature by which an operating system states *when* durability is required, so the emulator conservatively assumes it always is. With flushing disabled for the experiment, formatting fell from 23.7 seconds to 1.14. The lesson is not that flushing should be abandoned, since a storage system that promises atomic replacement depends upon it. The driver should instead request it at the moments that matter.

The second concerns reading, which flushing does not affect. Files are delivered to programs sixteen bytes at a time, each portion requiring its own round trip. A file of 30,000 bytes thus entails 1,875 exchanges. That arithmetic, set beside the cost of a round trip, is consistent with the observed times, although the contribution was inferred from the source and not isolated by experiment. Shared memory between a program and the storage server, governed by a capability, would permit a whole sector or file to pass in a single exchange.

## 7. Containment

A security-oriented system must be judged first by what it prevents. The evaluation assembled 38 cases: 35 hostile or faulty, and three controls that should succeed. Twenty-nine were executed afresh for this report, and nine rest upon tests that passed on the same day.

The attacks include reading and writing kernel memory, executing data as code, altering program code, using a device without permission, fabricating capabilities, exhausting memory, overflowing the stack, crashing a driver repeatedly, sending malformed file requests, reading another program's files, imitating the password prompt, and tampering with the encrypted disk while the system is off.

**All 35 were contained, and all three controls behaved correctly.** In the cases that end a program, only the offender was stopped, and its neighbours continued. Four further cases provoke faults inside the kernel itself, where the machine reports the fault and halts, as designed, and one is refused by the compiler. A deliberately defective driver was restarted after each of its first three crashes, the permitted limit, and stopped after the fourth; the rest of the system carried on. Altering a single bit of a stored file caused it to be refused instead of returned in corrupted form, and a search of the raw disk discovered none of six known fragments of text.

The claim must be stated with care. These attacks were written by the project itself, and demonstrate that anticipated threats are met. They cannot demonstrate the absence of threats unanticipated. Nor do they address timing side channels, which the emulator could not faithfully represent.

## 8. The trusted foundation

The kernel's policy comprises 949 lines of AEGIS, excluding comments and blank lines but including its self-tests. Beneath it lie 1,175 lines of C++ and 243 of assembly that manage page tables, interrupts and the disk. The larger part of the trusted code is therefore *not* written in AEGIS, and receives none of its guarantees.

There is nonetheless a clear boundary. The modules implementing capabilities, scheduling and communication contain no unsafe operations whatever. All 34 in the kernel are confined to two files, for process control and the timer. An auditor knows precisely where to look, which is no small virtue.

## 9. Limitations

Emulation precludes any conclusion about speed on physical hardware. The host was shared with other experiments: elapsed times for kernel operations vary considerably, with upper quartiles as much as 1.8 times the median, and one message test took 71.7 seconds instead of about 0.8 when an unrelated process exhausted the host's memory. That observation remains in the raw data. The machine was limited to one processor, and context switching was not measured separately from messaging. Instruction counts for programs required a copy of the kernel with one reporting change; every elapsed time used the original.

## 10. Conclusion

AEGIS OS demonstrates, at prototype scale, that a capability system written largely around a checked language can protect programs from one another at modest fundamental cost. Checking authority takes about sixteen instructions. Every attack attempted was contained.

Its inefficiencies are concentrated and intelligible. Three improvements are recommended: a circular message queue, to make the cost of communication independent of how many messages wait; bulk transfer through shared memory, to relieve file access of its sixteen-byte exchanges; and explicit flushing in the disk driver, to reconcile durability with speed. A fourth undertaking is of a different kind. The system should be run on physical hardware, for only there can its instruction counts become times, and its promise be put to a proper test.

## References

- Klein, G. et al. (2009) 'seL4: Formal verification of an OS kernel', *Proceedings of the 22nd ACM Symposium on Operating Systems Principles (SOSP)*.
- Liedtke, J. (1993) 'Improving IPC by kernel design', *Proceedings of the 14th ACM Symposium on Operating Systems Principles (SOSP)*.
