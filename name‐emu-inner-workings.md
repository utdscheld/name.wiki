## Overview

name-emu is a MIPS emulator written in Rust and compliant with the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol/), a general-purpose API originally designed for VS Code which defines how to interact with a debugger.

The goal of name-emu is to provide a reasonable degree of speed for interpreting programs for the NAME project. Like the rest of the project, it aims to be fully independent and able to be operated separately from its sibling components.


## Structure
The bulk of name-emu is split into two parts:

- ``mips.rs``, and assorted smaller files, are the core of the project, implementing the MIPS CPU architecture. It intends to be fully compatible with the MARS emulator that NAME aims to replace. Actual current compatibility is discussed below.
- ``main.rs`` is responsible for booting up the emulator core and interfacing between it and the outside world via the Debug Adapter Protocol.

## The Emulator Core
name-emu is a fairly straightfoward interpreting emulator. It executes instructions by decoding them one at a time and executing each one, then doing it over again.

The ``step_one`` function is the top-level function for where all the actual emulation happens. Delve through there and you should be able to see how cleanly we can express a lot of emulation semantics using Rust. (Then there are quite a few semantics that get messy... Bit arithmetic and casting gets messy fast.)

One thing you should take note of is our ELF parser and how it interacts with our memory manager. We use ELF files to determine the memory segments that exist in the emulator, and what the start address of execution is. You can see how we use the ELF file in ``reset_mips()``. We have a fairly nice memory manager that creates those memory segments with the correct virtual addresses, and then a translation function (``map_memory()``) to read/write those vaddrs out.

## The DAP Frontend
The Debug Adapter Protocol is simple in description, but complex to use in practice, and was the source of many tears early on in the project. Make sure you've [familiarized yourself](https://microsoft.github.io/debug-adapter-protocol/overview) and then read on.

It's possible to see what DAP commands are being received by checking ``name_log.txt`` in your computers temporary directory (grabbed by Rusts ``env::temp_dir()``).

The series of initial commands looks like this:
- Launch: Starts up the emulator.
- SetFunctionBreakpointsArguments: We don't implement breakpoints right now, so we just acknowledge it. But if you don't correctly acknowledge any command VS Code sends at the initialization stage, it will silently refuse to proceed!
- Threads: This asks NAME what threads are running. We are a single-threaded process, so we just report the one thread "MIPS".
- StackTrace/Scopes/Variables: These are the *really* tricky ones to get right, and in fact we tore our hair out trying to figure out why they were broken until we figured out that [a bug in our DAP library](https://github.com/sztomi/dap-rs/pull/21#issuecomment-1743963638) was causing VS Code to not see our acknowledgement and silently drop the process. These ask VS Code about the state of our various threads, the scopes of the stack traces of those threads, and the variables within them. Correctly responding to them is simple, since we just report back one stack frame, one scope, and one variables context, which contains the MIPS registers.

Correctly responding to all of these allows our debugging session to start. From there, implementing more commands is usually easy enough, and this is something that future teams will be doing extensively.

## Code Smell
This section describes a couple parts of the codebase that I'm personally dissatisfied with and future teams should take notice of.

### Cannot pause after a continue
As a single-threaded process, when a Continue command is received NAME just executes instructions in a loop until the emulator core reports an event. There's no way to have NAME respond to the DAP Pause command as it stands, which means that if you wrote code that enters an infinite loop or have a very long-running process you're out of luck for debugging it.

name-emu should decouple the emulator core and receiving DAP Commands into separate threads. 

### Branch Delay Slots
name-emu implements branch delay slots, as per the MIPS architecture it emulates. But the MARS emulator we want to replace does NOT implement delay slots. We need to make this configurable, but name-emu makes a couple assumptions (most of which, hopefully, I've provided comments at) about delay slots being present.

### Stop point
name-emu has a "stop point" address where execution is expected to terminate. This is to support the MARS semantic wherein execution can end by "falling off the bottom". During the refactor where we added ELF support it became clear that the way we calculate that stop point for ELF files is completely broken. A future team will need to fix this.

### General bugginess
I've found a *lot* of bugs in various instructions with name-emu. I've squashed quite a few but if your program is misbehaving you should probably assume the emulator is bugged first.