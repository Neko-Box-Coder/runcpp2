# Intermediates

## Adding Dependencies

runcpp2 supports any dependencies as it is invoking the compiler/linker toolchains directly. So as 
long as you know/can build the dependencies locally or have the prebuilt binaries, you can link 
against or include them fairly trivially.

Unless you are importing a standalone dependency YAML (which will be explained later), a dependency 
must have at least the following fields:

- **Name**: The name of the dependency
- **Platforms**: Supported host platforms that can build the dependency
- **Source**: Where to look for (and copy) the dependency
- **LibraryType**: The type of the library (`Static`, `Object`, `Shared`, `Header`)

So a minimum dependency in a build info could look like this

```yaml
Dependencies:
-   Name: spdlog
    Platforms: [ DefaultPlatorm ]
    Source:
        Git: 
            URL: https://github.com/gabime/spdlog.git
            Branch: "v1.17.0"
    LibraryType: Header
    IncludePaths: ["./include"]
```

There are more fields available for dependency. For more details, see 
[Dependency](../build_settings.md#dependency).

For `Source`, here are the valid values:

- `Git`: Download the source from a git repository
- `Local`: Copy the the source from the local file system
- `Link`: Download a `.zip` or `.tar.*` from an URL. (`unzip` or `tar`, and `curl` are needed)
- `System`: Specifies a system library name to link  which is passed to the linker

???+ note
    It is recommended to use `Git` source for _script like_ files or _small portable_ projects, and 
    `Local` source for anything else where the `Path` just points to the root of the dependency 
    (from a git submodule or similar). 

??? info
    The reason being `Git` source is designed to work with public git repositories, but not as a 
    dependency management alternative. The goal of this is to provide a way of rapid prototyping or 
    script like eco-system, not dependency/package management; Use `Local` source for that instead.


### Linking

When using a non-header dependency, you will need to specify the binary files to link against. This 
can be done by specifying the binary names to search for and the directories to search in.

For example

```yaml
Dependencies:
-   Name: "yaml-cpp (Shared)"
    Platforms: [ DefaultPlatorm ]
    Source:
        Git:
            URL: https://github.com/jbeder/yaml-cpp.git
            Branch: "yaml-cpp-0.9.0"
    LibraryType: Shared
    IncludePaths: ["./include"]
    LinkProperties:
        SearchLibraryNames: ["yaml-cpp"] # Find .lib/.dll/.so that contains the name "yaml-cpp"
        SearchDirectories: ["./build", "./build/Release"]
    Setup: # Build once on setup
        DefaultPlatform:
            DefaultProfile: 
            -   "mkdir build"
            -   "cd build && cmake .. -DYAML_BUILD_SHARED_LIBS=ON -DCMAKE_BUILD_TYPE=Release"
            -   "cd build && cmake --build . -j 4"
        Windows:
            msvc: 
            -   "mkdir build"
            -   "cd build && cmake .. -DYAML_BUILD_SHARED_LIBS=ON" 
            -   "cmake --build . -j 4 --config Release"
```

When linking against a shared library, runcpp2 will automatically copy the corresponding runtime 
library files (i.e. DLL) if they exist. 

### Additional Compile/Link Options

You can specify additional compile/link options when a dependency is used with 
`LinkProperties.AdditionalLinkOptions` and `CompileProperties`. These will be used when 
compiling/linking your project.
```yaml
Dependencies:
-   Name: "MyDependency"
    ...
    LinkProperties:
        ...
        AdditionalLinkOptions: ["-LinkOption1", "-LinkOption2", ...]
    CompileProperties:
        Defines: ["Define1", "Define2"]
        AdditionalCompileOptions: ["-CompileOption1", "-CompileOption2", ...]
```

For more details, see [LinkProperties](../build_settings.md#linkproperties) and 
[CompileProperties](../build_settings.md#compileproperties)

??? info "Getting CMake Target Properties for Dependency"
    Many dependencies are using CMake as their build system. 
    
    To figure out what values go to each field in the dependency info (such as 
    `CompileProperties.Defines`), you can use the given cmake snippet at the end of the dependency's 
    root CMake script on a given target.
    
    ```cmake
    # https://stackoverflow.com/a/56738858
    if(NOT CMAKE_PROPERTY_LIST)
        execute_process(COMMAND cmake --help-property-list OUTPUT_VARIABLE CMAKE_PROPERTY_LIST)
        
        # Convert command output into a CMake list
        string(REGEX REPLACE ";" "\\\\;" CMAKE_PROPERTY_LIST "${CMAKE_PROPERTY_LIST}")
        string(REGEX REPLACE "\n" ";" CMAKE_PROPERTY_LIST "${CMAKE_PROPERTY_LIST}")
        list(REMOVE_DUPLICATES CMAKE_PROPERTY_LIST)
    endif()
        
    function(print_properties)
        message("CMAKE_PROPERTY_LIST = ${CMAKE_PROPERTY_LIST}")
    endfunction()
        
    function(print_target_properties target)
        if(NOT TARGET ${target})
          message(STATUS "There is no target named '${target}'")
          return()
        endif()

        foreach(property ${CMAKE_PROPERTY_LIST})
            string(REPLACE "<CONFIG>" "${CMAKE_BUILD_TYPE}" property ${property})

            # Fix https://stackoverflow.com/questions/32197663/how-can-i-remove-the-the-location-property-may-not-be-read-from-target-error-i
            if(property STREQUAL "LOCATION" OR property MATCHES "^LOCATION_" OR property MATCHES "_LOCATION$")
                continue()
            endif()

            get_property(was_set TARGET ${target} PROPERTY ${property} SET)
            if(was_set)
                get_target_property(value ${target} ${property})
                message("${target} ${property} = ${value}")
            endif()
        endforeach()
    endfunction()

    print_target_properties(<your target>)
    ```
    
    The properties you should be looking for would be ones with `INTERFACE_` prefix. 

### Copying Files

If you need to copy additional files from dependencies to the build folder, you can specify like so

```yaml
Dependencies:
-   Name: MyLibraryA
    FilesToCopy:
        Windows:
            DefaultProfile: ["binaries/Windows/ExternalBinaries.dll"]
        Linux:
            DefaultProfile: ["binaries/Linux/ExternalBinaries.dll"]
```

### Importing

You can separate dependency info into standalone dependency YAML files and import them into your 
project.

The standalone dependency YAML file is the same as a single dependency entry in the `Dependencies` 
section.

To import a standalone dependency YAML, use the `ImportPath` field under the `Source` section. 
Just like previously, you can import the dependency info from a git repository or a local directory.

When using `ImportPath`:

- For Git sources: `ImportPath` is relative to the git repository root
- For Local sources: `ImportPath` is relative to the `Path` specified under `Local`
- For behaviors on other sources, see doc in [Dependency.Source](../build_settings.md#source).

!!! note
    When using `ImportPath`, other fields (except for `Git`, `Local`, `Parameters` and `Variables`) 
    in the dependency entry are not needed and will be ignored.

???+ example
    If you have:
    ```yaml title="main.yaml"
    # ... other fields ...
    Dependencies:
    -   Name: MyLibrary
        Platforms: [Windows, Linux, MacOS]
        Source:
            Git:
                URL: "https://github.com/MyUser/MyLibrary.git"
        LibraryType: Header
    # ... other fields ...
    ```
    Then extracting it out to a standalone dependency YAML file will look like:
    ```yaml title="MyLibrary.yaml"
    Name: MyLibrary
    Platforms: [Windows, Linux, MacOS]
    Source:
        Git:
            URL: "https://github.com/MyUser/MyLibrary.git"
    LibraryType: Header
    ```



???+ example "Importing from a Git Repository"
    ```text title="Remote Git Repository Structure"
    project/
    ├── src/
    │   └── (source files...)
    └── config/
        └── Dep.yaml
    ```

    ```yaml title="Build Settings In Your Project"
    Dependencies:
    -   Source:
            ImportPath: "config/Dep.yaml"
            Git:
                URL: "https://github.com/MyUser/MyLibrary.git"
    ```

???+ example "Importing from a Local Directory"
    ```text title="Local Directory Structure"
    project/
    ├── main.yaml
    ├── main.cpp
    ├── libs/
    │   └── LocalLibrary/
    │       ├── (source files...)
    │       └── config/
    │           └── Dep.yaml
    └── src/
        └── (source files...)
    ```

    ```yaml title="main.yaml"
    Dependencies:
    -   Source:
            ImportPath: "config/Dep.yaml"
            Local:
                Path: "./libs/LocalLibrary" # NOTE: This can be an absolute path
    ```

???+ example "Example of `Dep.yaml` in above cases:"
    ```yaml title="Dep.yaml"
    Name: MyLibrary
    Platforms: [Windows, Linux, MacOS]
    LibraryType: Static
    IncludePaths:
    -   "src/include"
    Build:
        DefaultPlatform:
            "g++":
            -   "cd .. && cmake -B build"
            -   "cd .. && cmake --build build"
    ```
