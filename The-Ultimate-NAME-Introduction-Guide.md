Hi! This is a guide to get you up to speed for modifying and updating NAME.

# Why is NAME Modular?

A core design philosophy we chose when planning NAME was modularity - the idea that each core aspect of the program should be a unique subproject. This has a few strenghts:

1. Work parallelism is significantly easier because there are essentially zero shared data structures / routines between modules
2. Each subproject can implement its own design philosophies

# How does the modularity work?

We split NAME into four subprojects:

- The assembler, `name-as`
- The emulator, `name-emu`
- The VSCode extension, `name-ext`
- The VSCode formatter, `name-fmt`

These are the significant connections:

- `as` and `emu` communicate via ELF files emitted by the assembler
- `emu` and `ext` communicate via the VSCode Debug Adapter Protocol

# How does the Assembler work?

The Assembler is split into three major phases:

### Preprocessing

In the preprocessing phase, we directly modify the source code that we receive via the input file. It's important to notice that this happens **before** the program is parsed into an [abstract syntax tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree) and processed that way. Some things the preprocessor does:

- Strip comments
- Filter empty lines
- `.equiv` and `.macro` resolution

In the future, the preprocessor should also convert labels and non-decimal literals to decimal literals so that the parser may be simplified.

### Parsing

Parsing is a fairly complex topic in general, hence our decision to use the [pest parser](https://pest.rs/). This is a program that, given an input stream and a language grammar, will return an "abstract syntax tree" representation of the original program. An AST is a data structure that encodes the meaning of the input program in a way that is easier to deal with than raw text. Pest technically returns a CST (Concrete Syntax Tree), which is a data structure containing exactly what the input program said, but the difference for assembly code is negligible.

Here is pest's [JSON Parsing Example](https://pest.rs/book/examples/json.html), which should help you understand how the system works.

### Generation

Generation is arguably the most complex phase due to how many different things can happen at any point in the program. This section of the assembler is fairly ad-hoc, but we've tried to keep it simple enough for a single maintainer to modify. 

The idea is that we iterate through the CST provided by Pest, where each item in the CST is an instruction to generate code for. Each instruction is matched with either an R-, I-, or J-type instruction and then dispatched to an R-, I-, or J-type code generator. These functions (`assemble_r`, `assemble_i`, `assemble_j`) implement what you likely practiced in Computer Architecture when you were asked to convert an instruction into binary.

Once the instruction has been assembled into a 32-bit number, it is dumped into an ELF file. After all instructions have been processed, the ELF file is closed and can then be passed to the Emulator.

# How does the Emulator work?
Refer [here](https://github.com/utdscheld/name/wiki/name%E2%80%90emu-inner-workings)

# How does the Extension work?

The extension acts as the included user front end for NAME. It should be noted that the Assembler and Emulator are functional without it, but the extension makes it easier to work on assembly programs using them.

### Commands
* Commands can be run by typing in the name of the command in the command pallet
    * This is accessed by pressing `ctrl` + `shift` + `p`
* The extension includes the 'Start Emulator' command to start name-emu. This program contains a DAP server that listens on port 63321 on localhost.
    * This command works by echoing the commands necessary to build and run the assembler and the emulator to the terminal
* More commands can be added to perform other tasks such as opening a bitmap display window when that is created

### Debugging a MIPS program
* After the 'Start Emulator' command has been run, the user can press f5 to start debugging the currently opened MIPS assembly file

The extension uses the DAP ([Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol//)) to speak to the NAME emulator.
When the user presses f5 on a file, it sends information about that file to the name-emulator through the DAP.

### How the DAP client works
* The DAP client connects to the DAP server in name-emu when DebugAdapterServer() is called.
* This function is called within NameDebugAdapterServerDescriptorFactory(), which is a part of extension.ts

### Code Smell
The extension includes a command to start the emulator.
* Ideally, this should be run when f5 is pressed.
    * We had problems getting this to work
        * The time it takes the name emulator to run depends on many factors, therefore adding a hard-coded wait timer that starts the debugging is unreliable
        * If we make the wait too long, we make the extension feel clunky to use, if we make it too short, we run the risk of trying to connect to the emulator before it is ready
            * Because of this, we have left the decision up to the user
    * Our current solution is to include 2 commands
        * The Start Emulator and Begin Debugging command starts the emulator, then waits 6 seconds before then starting debugging
        * The Start Emulator just starts the emulator, debugging still needs to be started manually

# How do I update the assembly parser in the Assembler?

# How do I implement a syscall in the Emulator/Extension?

# How do I add a feature to the debugger?

# How do I push to the VSCode Extension store?
Publishing an extension to the VSCode extension store is simple

* If you want to simply package an extension without publishing it to the store for everyone to see, [follow this guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#packaging-extensions)
* If you want to publish an extension to the store, [follow this guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension)