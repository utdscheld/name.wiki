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

# How does the Emulator work?

# How does the Extension work?

# How do I update the assembly parser in the Assembler?

# How do I implement a syscall in the Emulator/Extension?

# How do I add a feature to the debugger?

# How do I push to the VSCode Extension store?