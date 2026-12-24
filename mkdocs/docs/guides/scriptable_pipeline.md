# Scriptable Build

There's no offcial scriptable API support for runcpp2 yet, which is on the roadmap.

However, scriptable build can be achieved by having a "build" cpp script file which invokes runcpp2 
with the arguments you want. This is how runcpp2 is being built at the moment.

Here's a simplified example. Say you want to embed a git tag to your build, this can be achieved with 
the following files:

```yaml title="Project.yaml"
Parameters:
    GIT_TAG:
        Optional: false
Defines: ["GIT_TAG=\\\"{GIT_TAG}\\\""]
SourceFiles: [...]
```

```cpp title="Build.cpp"
std::string RunAndGetOutput(const std::string& command)
{
    //Code for running a command and returning output...
}

void RunCommand(const std::string& command) { ... }

int main(int, char**)
{
    std::string gitTag = RunAndGetOutput("git describe --tags --abbrev=0");
    if(gitTag.back() == '\n')
        gitTag.erase(gitTag.end() - 1);
    
    RunCommand( std::string("runcpp2 build --output-dir ./Build --parameters \"GIT_TAG=") +
                gitTag + "\"");
    return 0;
}
```

This can extends to other use cases such as the need of generating files that is needed for building, 
or dynamic defines, etc. 
