Some of the CUInSpace projects are built in Rust, and target the QNX pi. Currently, these are the projects in that list:

- https://github.com/CarletonURocketry/monitor

To compile these Rust binary/library projects for QNX, you need to follow some special steps to get the compiler toolchain set up. A guide for the QNX Rust target [can be found here](https://doc.rust-lang.org/rustc/platform-support/nto-qnx.html), but this wiki will detail the process more.

# Easy method (pre-built compiler)

***Note: This section isn't complete yet***

A compiler has been built already.

*TODO: @AngelOnFira needs to [follow these instructions to bundle the compiler](https://rust-lang.zulipchat.com/#narrow/stream/122651-general/topic/Distributing.20a.20custom.20compiler.20build/near/429717791)*

- Download the compiler files
- Link your current `rustup` to this compiler with `rustup link ...` (TODO)
- Source qcc

# Hard method (build the compiler)

***Note: This section isn't complete yet***