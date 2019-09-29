

# Char vs. String

A directory separator is actually a just a single character, but it's frequently easier to work with directory separators as strings (albeit strings of length one).

To ease working with directory separators, methods for both char and string directory separators are provided.

# Windows vs. Non-Windows

The fundamental division in directory separators is Windows ('\\', back-slash) vs. Non-Windows ('/', slash). Windows, by virtue of being difficult by using the opposite directory separator, makes it easy to be the fundamental against which all others are the non-fundamental: there's Windows, and non-Windows (everyone else).

# Types of Directory Separator Values

There are several directory separator values:

- Invalid: A value indicating that a value that should be a directory separator is not a directory separator.
- Windows: The Windows ('\\', back-slash) value.
- NonWindows: The Non-Windows ('/', slash value.
- Excuting Machine Default: The directory separator value for the machine on which code is executing. Windows on Windows, Non-Windows on non-Windows.
- Platform Default: The directory separator value for the platform specified by the platform value (either Windows or non-Windows). The platform value is supplied by [R5T.Rugia](https://github.com/MinexAutomation/R5T.Rugia), and by indirection, the platform can be the default platform for the machine or can set to allow behavior on a different platform to be simulated on the executing machine platform.
- Default: The directory separator to use when no directory separator is specified. The value provided is the platform default value, unless explicitly set otherwise.

The interplay between the executing machine default, platform, platform default, and default directory separators is as follows:

- Executing machine default: The executing machine default is *always* the default value for the executing machine. This is determined from the result of (System.Runtime.InteropServices) RuntimeInformation.IsOSPlatform(OSPlatform.Windows), and is thus directly linked to the executing machine.
- Platform: Unless set otherwise, the platform value is the executing machine's platform. But this can be explicitly set to the other platform value, or reset to the executing machine's platform.
- Platform default: The platform default directory separator is value corresponding to the current value of the platform.
- Default: Unless set otherwise, the default directory separator value is the default for the current platform value. But this can be explicitly set to the other directory separator, or reset to the default for the current platform value.