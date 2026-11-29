# CMake Presets

Docs: https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html

CMake allows users to specify presets via JSON files. There are two types of
CMake preset files. The first file, `CMakePresets.json`, stores
project-wide build configurations. It is intended to be version-controlled,
allowing all developers to have the same basic configuration. The second file,
`CMakeUserPresets.json` is a user-specific preset file that stores configuration
data specific to a given user's machine. As such, it is *not* to be
version-controlled.

Here are some example files:


```jsonc
// `CMakePresets.json`
{
  "version": 10,
  "configurePresets": [
    {
      "name": "default",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_EXPORT_COMPILE_COMMANDS": {
          "type": "BOOL",
          "value": "ON"
        }
      }
    },
    {
      "$comment": "A vcpkg-specific preset.",
      "name": "vcpkg",
      "inherits": "default",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": {
          "type": "PATH",
          "value": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
        }
      }
    }
  ]
}
//-----------------------------------------------------------------------------
// CMakeUserPresets.json
// Specify specific user configurations
{
  "version": 10,
  "configurePresets": [
    {
      "name": "debug",
      "inherits": "default",
      "binaryDir": "${sourceDir}/build_Debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": {
          "type": "STRING",
          "value": "Debug"
        },
        "CMAKE_CXX_COMPILER": "clang++-20"
      },
      "environment":
      {
        "LOCAL_INCLUDES": "$env{HOME}/.local/include",
        "CMAKE_PREFIX_PATH": "$env{LOCAL_INCLUDES}/bde${pathListSep}$env{LOCAL_INCLUDES}/Qt/6.5.2/gcc_64${pathListSep}$penv{CMAKE_PREFIX_PATH}"
      }
    },
    {
      "name": "release",
      "inherits": "debug",
      "binaryDir": "${sourceDir}/build_Release",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Release"
      }
    }
  ]
}
```

One thing I had to learn was that `CMAKE_PREFIX_PATH` is to be specified as an
environment variable instead of a cache variable. Otherwise, CMake won't be able
to find the necessary CMake command files associated with packages loaded via
`find_package()`.

## Inheritance

I recently learned that a preset can inherit from multiple other presets. This
allows us to compose presets, building the project configuration from
primitives. For example, you can have hidden presets that each define a specific
aspect of a CMake configuration (generator, compiler, unity/non-unity build,
etc.) as well as a configuration that has basic cacheVariablse defined for your
project. Then, those presets can be composed by passing an array as the value to
the `inherits` key.

Note that if you inherit from multiple presets that define the same variable
with conflicting values, CMake will prefer the earliest value. This means, you
need to list the preset with the desired value *before* the conflicting presets (or overwrite the value in the relevant area like the cacheVariables object).

### Tip: Using Variables in Presets

Being a JSON file, CMake Presets don't natively support arbitrary variables to be used to define other objects. However, CMake does support the use of environment variables in the definition of other values (ex. in a cache variable's value), and we can use this fact to our advantage.

First, let's discuss namespacing. variables in CMake presets are lik variables and function names in the C programming language: there is only one global namespace, so care must be taken to prevent hard-to-debug naming collisions. One way to do this is, again, C-style in that we can prefix the variable's the name with the preset's name. This assumes the preset name is distinct, which should be the case for a JSON infrastructure anyway.

So, let's say your project used some CMake variable, Foo, whose value is a semi-colon-separated list of values. Your final preset is composed of other constituent presets, each with its own value of Foo. How do we combine all of the values such that the final preset's Foo is the union of its constituents?

**Solution**: We use environment variables through the `$ENV{name}` syntax. Each preset defines a name-prefixed version of the variable to define in its `environment` section. Then, the collating preset defines the ctual cache variable by dereferencing all of the constitutent environment variables. Here's an example:


```json
{
    "version": 10,
    "configurePresets": [
        {
            "name": "base_preset_1",
            "cacheVariables": {
                "Foo": "$env{base_preset_1_Foo}"
            },
            "environment": {
                "base_preset_1_Foo": "1"
            }
        },
        {
            "name": "base_preset_2",
            "cacheVariables": {
                "Foo": "$env{base_preset_2_Foo}"
            },
            "environment": {
                "base_preset_2_Foo": "2"
            }
        },
        {
            "name": "my_custom_preset",
            "inherits": [
                "base_preset_1",
                "base_preset_2"
            ],
            "cacheVariables": {
                "Foo": "$env{base_preset_1_Foo};$env{base_preset_2_Foo}"
            }
        }
    ]
}
```

Based on the above definition, `my_custom_preset` would have a `Foo` value of "1;2", combining the values defined in its constituent presets.

### Tip: Defining the MSVC Version to use

Prerequisites:

1. Using VSCode + the CMake Tools extension
0. On Windows using MSVC
0. Using a non-VS generator (ex. Ninja)

This tip is Windows-specific. Sometimes, a given project may warrant the specification of a specific toolset verison (*Note that toolset/Visual C++ version is a different concept than compiler version for `cl.exe`*) This can happen if using, say, the CMake Tools extension in VSCode that autoamtically discovers the developer envrionment to invoke, possibly choosing incorrectly when multiple versions are installed to the user's system.

The solution to this problem is to use the `toolset` sub-field of a `configurePresets` array element object. This field specifies information that is ultimately passed to the `cmake` program via its `-T` argument, defining the [CMAKE_GENERATOR_TOOLSET](https://cmake.org/cmake/help/latest/variable/CMAKE_GENERATOR_TOOLSET.html#variable:CMAKE_GENERATOR_TOOLSET) variable. As an example, let's specify that we are using the Visual C++ 14.44 toolset, the final version released for Visual Studio 2022:

```jsonc
{
    // ...
    "configurePresets": [
        {
           // ...
            "toolset": {
                "value": "14.44",
                "stategy": "external"
            }
        }
    ]
}
```

In this case, we simply want our IDE to know what version to use, so we use the "external" strategy, read more about it on the cmake-presets documentation page. The result is that CMake Tools will be able to determine the correct compiler, linker, dev environment, etc. to use in order to compile the project.


For more information on Microsoft's (admittedly confusing) versioning system, [see the following](https://en.wikipedia.org/w/index.php?title=Microsoft_Visual_C%2B%2B&oldid=1106470713#Internal_version_numbering).
