# FAQ

## Why not ...?

### Why not CMake?

CMake has been the industry defacto since I started programming in C and C++. While it's great that 
it has a large eco-system where many projects use it, the good pretty much ends there.

There are many things I do not like including:

- Global states
- Pure meta build system where it is impossible to tell what flags are used
- Overly-complicated design with different states for the same function which act differently
- Convoluted documentations
- Hardcoded generators
- DSL which needs to be learnt separately and it's not debuggable
- etc...

### Why not Makefile?

I actually like Makefile. I personally don't like its syntax but the idea is simple (relatively 
speaking, ofc) and intuitive too.

But the nature of minimalistic and shell dependent is where the pain point is. There's quite a bit of 
boilerplate code just for a proper build system using Makefile. It also has a fairly high expectation 
on the OS utils and the toolchain capabilities.

It's highly flexible but not beginner friendly, certainly not "plug and play".

### Why not SCons?

Python uses C and C can use a Python based build system? That is just wrong.

### Why not XXX build system?

Most build systems use DSL which adds another layer of friction to learn (just to build it). Or an 
interpreted language which itself is dependent on C or C++, creating a cyclic dependency which 
seems wrong to me.

## Why...?

### Why can't runcpp2 do X?

This is just a hobby project used by myself, and it is far from feature complete. Feel free to file 
an issue and ask in the repo.

### Why YAML?

I can understand the hate for YAML, and it's justified to certain extent. The 2 spaces indent 
certainly do not help as well IMO. However, it's the only few markup language that allows you reuse 
part of your node tree which I find quite helpful.

You can certainly create a YAML file that looks awful but I think it looks the most concise and 
intuitive when it is small, which is achievable in runcpp2 with the ability to import other files.

### Why only C/C++?

The initial goal was to make C/C++ scriptable, which slow turns into a full-fleged build system. 
Maybe we can extend to cousin languages like ObjC and C# when time comes.

## How...?

### Intellisense/LSP for my Editor?

Working on it. 

### How can I report a bug?

File an issue on the Github repo. You can also email me, under my Github profile.

### How can I ask a question?

Create a discussion on the Github repo. You can also email me, under my Github profile.

### How can I help?

Create a discussion/issue on the Github repo and we can start from there.

## Is...?

### Is AI/LLM used?

I do put effort to __not__ use AI/LLM in this project but there's no guarantee that there's no LLM 
code at all due to the state of the internet as well as the dependencies used.
