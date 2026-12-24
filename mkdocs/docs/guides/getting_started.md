# Getting Started

## Main File & Build Info

The main file is the file you pass to runcpp2. runcpp2 uses the main file to find the relative 
build info which is declared in YAML format.

If you use a source file as the main file, it will try to find any build info embedded as comment or 
a yaml file with the same name. The source file will be added to `SourceFiles` (Translation units) 
implicitly.

To embed build info as an inline comment, simply put `runcpp2` in the first line, whether it is 
a block comment or line comment (with or without space).
This is great when the build info is fairly short.

If you pass a yaml file as the main file, then that yaml file will be interpreted as the build info.
This is great for a more detailed, long build info.

Alias, anchor and merge keys are allowed as well for the build info (and profiles too).

???+ example
    ```cpp
    /*runcpp2
    RequiredProfiles:
        Windows: ["msvc"]
        Unix: ["g++"]
    */
    int main() { return 0; }
    ```

A single main file can only produce a single binary output, which will have the same name as the 
main file.

Suppose you have a C++ file called `main.cpp`, you can run it immediately by doing 

```shell
runcpp2 run ./main.cpp <Arguments to your main.cpp>
```

??? tip
    On Unix, if you have added runcpp2 to your PATH, you can add this line 
    `//bin/true;runcpp2 run "$0" "$@"; exit $?;` 
    to the top of your cpp file, you can run it directly by `./main.cpp <arguments>`
    
    ???+ example
        ```cpp title="main.cpp"
        //bin/true;runcpp2 run "$0" "$@"; exit $?;
        #include <iostream>
        int main(int, char**) { std::cout << "Hello World" << std::endl; }
        ```
        ```shell
        ./main.cpp
        ```

For full reference on all the available build info options, see 
[Build Info Reference](../build_settings.md){:target="_blank"}

A build info template can also be generated with the following command
```shell
runcpp2 template ./main.cpp   # Embeds the build settings template as comment
```
```shell
runcpp2 template ./main.yaml  # Creates the build settings template as dedicated yaml file
```

---

## Error Feedback

If you want a live error feedback, you can use "watch" mode.

```shell
runcpp2 watch ./main.cpp
```

---

## Platforms And Profiles

A platform represents a single host operating system (not the target platform).

A profile represents a single configuration of compiler/linker toolchain.

### List Of Platforms

runcpp2 supports the following platforms:

- Windows
- Linux
- MacOS
- Unix (Linux and MacOS)

??? TODO
    Custom platforms

### Default Profiles

Below are the built-in profiles:

- **g++**: GNU C++ compiler (with alias "mingw")
- **gcc**: GNU C compiler
- **vs2022_v17+**: Visual Studio 2022 compiler (with aliases "msvc1930+")
- **vs2026_v18+**: Visual Studio 2026 compiler (with aliases "msvc1950+", "msvc")
- **clang++**: Clang C++ compiler
- **clang**; Clang C compiler

Custom profiles can be added by editing the user config file. For full reference, see 
[User Config Reference](../user_config.md){:target="_blank"}

You can find all the profiles in the directory returned by `runcpp2 show-config-path`

### Specifying Build Info Values

When a field in build info (that supports platform/profile specialization) is specified with no 
explicit platform/profile, it will be applied to all platforms/profiles.

???+ example
    ```yaml
    Defines: ["MyDefine=1"] # MyDefine=1 is defined regardless of platforms or profiles
    ```

You can also specify a value per platform/profile with the following syntax

```yaml
<Field Name>:
    <Platform A>:
        <Profile A>:
            <Field Values>
            ...
    <Platform B>:
        <Profile B>:
            <Field Values>
            ...
```

???+ example
    ```yaml
    Defines:
        Windows:
            "g++": ["OS=Windows", "Compiler=g++"]
            "msvc": ["OS=Windows", "Compiler=msvc"]
        Linux:
            "g++": ["OS=Linux", "Compiler=g++"]
    ```

You can also specify values that apply to all platforms or profiles with the following keywords

- **DefaultPlatform**: Settings that apply to any platform that doesn't have explicit settings
- **DefaultProfile**: Settings that apply to any profile that doesn't have explicit settings

???+ example
    ```yaml
    Defines:
        DefaultPlatform:
            "g++": ["Compiler=g++"]
            "msvc": ["Compiler=msvc"]
            DefaultProfile: ["Compiler=other"]
    ```
    
    in this case `Compiler` is defined to the name of the profile regardless of which platform you 
    are on, unless you are using a profile that is not `g++` or `msvc` in which case it will be 
    defined as `other` instead.


!!! important
    DefaultPlatform and DefaultProfile settings are not additive. For example:
    ```yaml
    Defines:
        DefaultPlatform:
            DefaultProfile: ["A=1"]
            "g++": ["B=1"]
    ```
    When using g++, only `A` is defined (Not both `A` and `B`).
    When using any other profile, only `B` is defined.

## Examples

You can find all the examples in the runcpp2 repository 
([https://github.com/Neko-Box-Coder/runcpp2/tree/master/Examples](https://github.com/Neko-Box-Coder/runcpp2/tree/master/Examples))

