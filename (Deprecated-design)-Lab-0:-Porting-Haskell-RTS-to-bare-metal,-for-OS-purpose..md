Introduction
========
(Design Doc.)
1. Porting Haskell RTS to bare metal.
2. For OS purpose.
(What should RTS Provide for an OS written in Haskell?)
We should allow implementing most thing in Haskell, unlike HalVM which even implemented its own OSThread scheduler in C.
This is a bit like nachos-java(https://inst.eecs.berkeley.edu/~cs162/sp07/Nachos/), but we have to run it on bare-metal, too.

Minikernel & newlib
========
We first launch a bare-metal x86_64 environment that can start a free-standing ELF application, called Minikernel.
We modify and compile newlib as a bare-metal libc that will be used by RTS.

https://wiki.osdev.org/Porting_Newlib

Haskell on baremetal
========
https://github.com/GaloisInc/HaLVM/wiki/What-is-the-Difference-Between-GHC-and-the-HaLVM%3F

The SMP environment
========
Multiple Haskell threads may be on single core... but only one thread on each core is alive.

Thread model
--------
```	
The binding:
Haskell thread ~ OS thread = CPU core
Context          Kernelstack CPU State

The OS thread is bounded to CPU core, so that we don't need to write yet another CPU scheduler.
However on safe FFI calls the RTS will try to create another OS thread.
We should prevent safe FFI calls.
```

Kernel thread
--------
We need "kernel" thread on each core that does:
	1. Interrupt handling
	2. Thread scheduling
	3. Syscalls
        4. IPC
... and so on.
		

Interrupt/Syscall handling
--------
If there's an interrupt/syscall, first imagine how we step forward the user program:
```
	stepUserProgram :: UserState->IO Interrupt -- (can be seen as an unsafe ffi call)
```
We make it return when there's an interrupt/syscall or something. We use unsafe ffi call (indeed all syscalls should be unsafe one, since we can't create OS thread in bare metal.)
	1. User program will never touch haskell stuff.
	2. User program will always return since we have timer.
So Haskell thread should sleep on something.
Haskell scheduler schedules to our scheduler thread.
Wakeup scheduler thread.
If the thread found itself killed, terminate.

(Since we handle interrupts on our own, we can even use Haskell scheduler as a FIFO: no timer, only preemption points for GC.)

How does our scheduler work:
	1. Just wake up the target thread. Dirty hack required to bind thread to same OS-thread (core).
	2. go to sleep.
	3. if the scheduler wakes up, rescheduling is required.
	
This allows us to implement our own scheduler in Haskell.

Appendix: Current Memory Mapping
========
```
0xffff888000000000 - 0xffffc87fffffffff // 64TB direct mapping
0xffffc90000000000 - 0xffffe8ffffffffff // 32TB kernel memory space
0xffffffff80000000 - 0xffffffff9fffffff // 512MB kernel image
```