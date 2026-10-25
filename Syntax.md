Syntax
============

Each "word" on a command line is a token. The rules of a specific command line application determine whether these tokens are parsed as verbs, options, values, etc. This library follow [getopt](https://man7.org/linux/man-pages/man3/getopt.3.html) syntax with addition of `verbs` preceding options and values.

```console
myapp <VERBS> <OPTIONS> <VALUES>

myapp <VERB> [<VERB> ...] [--|-<OPTION> [<OPTION_VALUE>] ...] [--] [<VALUE> ...]
```

# Verbs

A verb is a token that corresponds to an action that the app will perform. The simplest command line applications have only a one command. In this case verb token could be omitted by specifying a `CommandLineConfiguration.DefaultVerbName` when configuring the `CommandLine`. 

Verb or verbs must come before options and values like this:
```console
> myapp compress -f -x c:/myfile.txt
        ^------^
          VERB
```

# Sub-verbs

Several verbs can follow each other to achieve more complex APIs:
```console
> myapp disk scan --disk 1
        ^--^
        VERB ^--^
           SUB-VERB

```
[More about sub-verbs](Sub_Verbs)

# Options

An option is a named parameter that can be passed to a verb. In POSIX command lines, you'll often see options represented like this:

```console
> myapp --int-option 123
        ^---------------^
              OPTION
```

In Windows command lines, you'll often see options represented like this:

```console
> myapp /int-option 123
        ^-------------^
            OPTION
```
Both syntaxes are valid for this library.

## Aliases

In both POSIX and Windows command lines, it's common for some options to have short names (aka aliases). In the following help example, `-v` and `--verbose` are aliases for the same option:

```console
> myapp --verbose
> myapp -v
```

Short named options could be composed together without delimiter. The last one could also have a value like this:

```console
> myapp /?
    -v, --verbose          Show verbose output 
    -d, --debug            Enable debug mode
    -w, --warning-level    Set warning level

> myapp -dvw
> myapp -dvw=123
```

Use `AliasAttribute` on method's parameter to declare alias. Short names are case-sensitive by default, see `ShortOptionNameMatchingMode` in [Configuration](Configuration#Settings-reference).

## Delimiters

In addition to a space delimiting an option from its argument, `=` is also could be used. The following command lines are equivalent:

```console
> myapp --integer-option 123
> myapp --integer-option=123
> myapp -i=123
```

# Values

Values are additional tokens after options. They can be any arbitrary string:

```console
> myapp --integer-option 123 c:/myfile.txt d:/myfile.txt
                             ^---------VALUES----------^
```

There is special option ending token `--` which is used to delimit options from values:

```console
> myapp -- -cmd /? this is value
           ^------VALUES-------^
```
