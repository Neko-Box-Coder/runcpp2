# Basics

This page describes how to specify the most common options for the build info.

## Build Type

The `BuildType` setting specifies what type of output to build. Here are the supported types:

- **Executable** (default)
- **Static**
- **Shared**

```yaml
BuildType: Static
```

!!! note
    If not specified, the default build type is Executable.

---

## Required Profiles

A profile represents a compiler/linker toolchain. You can set what profiles are allowed to 
compile/link this project. For example

```yaml
RequiredProfiles: 
    Windows: ["g++", "msvc"]
    Linux: ["g++"]
    MacOS: ["g++"]
```

---

## Compile And Link Flags

You can modify compile and link flags using `CompileFlags` and `LinkFlags`. 
Each setting supports two operations:

- `Append`: Add additional flags in addition to the profile default flags
- `Remove`: Remove flags from the profile default flags

```yaml
CompileFlags:
    Windows:
        "msvc":
            Remove: "/W3"        # Remove default warning level
            Append: "/W4 /WX"    # Use W4 and treat warnings as errors
    DefaultPlatform:
        "g++":
            Append: "-Wall -Wextra -Werror"

LinkFlags:
    Linux:
        "g++":
            Append: "-Wl,-rpath,\\$ORIGIN"    # Add rpath for shared libraries
```

!!! warning
    Flag modifications are passed directly to the shell. Be cautious when using variables or 
    user-provided input in your build commands.

!!! note
    The default flags for each profile can be found in your user config file. 
    Run `runcpp2 show-config-path` to locate it.

---

## Source Files And Include Paths

You can specify source files and include paths using `SourceFiles` and `IncludePaths`. If you main 
file is a source file (i.e. .cpp or .c), then it is included as a source file implicitly.

All paths are relative to main file's location, for example

???+ example
    ```text title="Project Structure"
    project/
    ├── main.cpp
    ├── main.yaml
    ├── src/
    │   └── utils.cpp
    │   └── helper.cpp
    └── include/
        └── utils.hpp
        └── helper.hpp
    ```

    ```yaml title="main.yaml"
    SourceFiles: ["./src/utils.cpp", "./src/helper.cpp"]
    IncludePaths: ["./include"]
    ```

!!! note
    You can specify different source files for different platforms/profiles:
    ```yaml
    SourceFiles:
        Windows:
            "msvc": ["./src/windows_impl.cpp"]
        Unix:
            "g++": ["./src/unix_impl.cpp"]
    IncludePaths:
        Windows:
            "msvc": ["./include/win/msvc"]
        Unix:
            "g++": ["./include/unix/gcc"]
    ```

---

## Defines

You can add preprocessor definitions using the `Defines` field. Defines can be specified with or 
without values, for different platforms/profiles:

???+ example
    ```yaml
    # For DefaultPlatform & DefaultProfile
    Defines:
    -   "DEBUG"                    # Define without value (#define DEBUG)
    -   "VERSION_MAJOR=1"          # Define with value (#define VERSION_MAJOR 1)
    -   "APP_NAME=\"MyApp\""       # Define with string value (#define APP_NAME "MyApp")
    ```

---

## Adding Command Hooks

runcpp2 provides four types of command hooks that run at different stages of the build, all of which 
can be configured per platform/profile:

Description: Setup commands are run once before the project is first built. These commands are run at the main file's location when no build directory exists.
Description: PreBuild commands are run before each build. These commands are run in the build directory before compilation starts.
Description: PostBuild commands are run after each successful build. These commands are run in the output directory where binaries are located.
Description: The cleanup commands used for cleaning up for each platform and profile. This runs when `runcpp2 reset ...` is used. These commands are run at the main file's location when no build directory exists.

1. **Setup**: Run once before the script is first built
2. **PreBuild**: Run before each build
3. **PostBuild**: Run after each successful build
4. **Cleanup**: Run when `runcpp2 reset ...` is used

!!! warning
    All commands are passed directly to the shell. Be cautious when using variables or user-provided 
    input in your commands.

???+ example
    ```yaml
    Setup: ["echo Running Setup commands..."]
    PreBuild: ["echo Running PreBuild commands..."]
    PostBuild: ["echo Running PostBuild commands..."]
    Cleanup: ["echo Running Cleanup commands..."]
    ```

---

## Importing Fields

Common values that are shared between multiple build info files can be reused by being imported to 
the current build info.

This can be done by specifying a path to the target yaml as a string or as an array of strings.

???+ example
    ```yaml title="OtherDefines.yaml"
    Defines: ["MyDefine1", "MyDefine2", ...]
    ```

    ```yaml
    ...
    Import: "./OtherDefines.yaml"
    ...
    ```

---

## Parameters & Variables

Build info can be changed dynamically using parameters and variables. 

Parameters and Variables are parsed first before parsing the rest of the fields, and they act like 
macros in C where it just performs text replacements (in the YAML nodes level) to the user supplied 
or default values.

The user input values or default values are first applied to parameters, with or without constraints 
optionally. Then a variable can "aggregate" one or more parameters values into a single variable 
which can be used for text replacement.

To escape the '{' or '}' characters, simply repeat the same character again.

???+ example
    ```yaml
    Parameters:
        Param1:
            Constraint: None
        Param2:
            Default: "UserDefine1,UserDefine2"
            Array: true
            Constraint: None

    Variables:
        VarName1: "Some string {Param1} substitution"

    Defines: ["ExampleDefine=\"{VarName1}\"", "{Param2}"]
    ```

The value of the parameter can be changed dynamically with the following syntax for different main 
actions.

`--parameters <name1=val1;name2=val2;...>`

???+ example
    ```shell
    runcpp2 run --parameters 'Param1=parameter;Param2=UserDefineA,UserDefineB' ./main.cpp
    ```

where the value of `ExampleDefine` would be `"Some string parameter substitution"`, also 
`UserDefineA` and `UserDefineB` would be defined too in this instance.

A constraint can be added to confine the possible input values. For example, if a parameter is only 
valid for a certain inputs, it can be specified like so.

???+ example
    ```yaml
    Parameters:
        LogLevel:
            Constraint: ["Debug", "Info", "Warning"]
    Defines: ["LOG_LEVEL=\"{LogLevel}\""]
    ```

You can also transform the constrainted input to another value by separating them with `:`, with 
format of `<input value>:<transformed value>`

???+ example
    ```yaml
    Parameters:
        LogLevelInt:
            Constraint: ["Debug:5", "Info:4", "Warning:3"]
    Defines: ["LOG_LEVEL={LogLevelInt}]
    ```

See [ParametersInfo](../build_settings.md#parametersinfo){:target="_blank"} and 
[VariablesInfo](../build_settings.md#variablesinfo) for details on all possible child fields.

### Profile Specific Parameters

All the default profiles come with the following parameters:

- `Profile.CompileMode`: `Release` or `Debug` can be used. Defaults to `Debug`.
- `Profile.OutputPreprocess` (Experimental): Outputs the preprocessed files instead of compiling & 
linking. 
    - Can be `true` or `false`. Defaults to `false`. 
    - Should be used like so `runcpp2 build -l ...` where you can find the preprocessed files 
    under `.runcpp2` folder.

Additionally, some profiles come with the following parameters

- `Profile.LinkMode`: `Release` or `Debug` can be used. Defaults to `Debug`.


