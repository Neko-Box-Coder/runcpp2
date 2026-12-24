# runcpp2

![](./Runcpp2Logo.png)

runcpp2 is a simple, easy-to-read, scriptable, cross-platform build system for C or C++ which itself 
is bootstrappable to any platform.

- 🚀 **Simple**: `runcpp2 run main.cpp`, this is all you need to get started
- 📝 **Easy-to-read**: YAML can be used for describing trivial builds
- 🔧 **Scriptable**: Use C/C++ to build C/C++. No longer need to juggle between CMake, Python, Bash, 
                     Batch, Lua, etc...
- 🪜 **Flexible**: Similar to Make, the whole eco-system evolves around running different commands 
                   compiling. Different toolchains can be added by just adding a new profile with 
                   different commands.

For more information, see [Full Documentation](https://neko-box-coder.github.io/runcpp2/latest/)

## 🛠️ Prerequisites
Any C or C++ compiler. The default user config supports most of the major compilers, such as gcc, 
clang and msvc. However, it is easy to add and support to other compilers.

## 📥️ Installation
You can either build from source or use the binary release

Binary Release (Only Linux and Windows for now): 
[https://github.com/Neko-Box-Coder/runcpp2/releases](https://github.com/Neko-Box-Coder/runcpp2/releases)

Nightly Release:
[https://github.com/Neko-Box-Coder/runcpp2/releases/tag/nightly](https://github.com/Neko-Box-Coder/runcpp2/releases/tag/nightly)

Build From Source:
See docs (WIP)

Finally, you just need to add runcpp2 binary location to the `PATH` environment variable and 
you can run C++ files anywhere you want.

## ⚡️ Getting Started

### User Guide

You can also follow the documentation guide on 
[https://neko-box-coder.github.io/runcpp2/latest/guides/basics/](https://neko-box-coder.github.io/runcpp2/latest/guides/basics/)

### Examples

You can find all the examples you can run out of the box in [https://github.com/Neko-Box-Coder/runcpp2/tree/master/Examples](https://github.com/Neko-Box-Coder/runcpp2/tree/master/Examples)

### Interactive Tutorial

You can get started by running the tutorial with `runcpp2 tutorial` and follow the instructions. 

_Please note this is not updated regularly._
