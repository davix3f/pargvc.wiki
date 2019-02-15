# Getting started

In this first section of the wiki, I'll explain how to install and use `pargvc`

## Installation
1. Clone the repo
2. Head to the **src** directory
3. Run the following command: `make installib`

This will compile pargvc as a static library, and will put `libpargvc.a` in **/usr/lib/**,
and `pargvc.h` in **/usr/include/**

## Usage
To include pargvc in your C code, add the line `#include <pargvc.h>` where needed. At this point you'll be able
to use every function included with the version you installed.
**When compiling with gcc**, add the `-lpargvc` flag to the command, after the files that use pargvc.
