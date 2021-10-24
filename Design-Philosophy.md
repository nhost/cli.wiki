The inspirational doctrine for this command line interface was  [clig.dev](https://clig.dev/).

# Philosophy

## 1. Intuitive & Guess-able

Commonly used commands and flags must be consistent.
Not just in their names and shorthands, but also in their behaviour.

Be obvious, not clever.


# Fundamental Principles

## 1. KISS (Keep It Short and Simple)

## 1. Ease of Use

Don't compromise ease of use for consistency and existing conventions.

## 1. Robust `--help` flag

## 1. Sophisticated Debugging

If you wish to trace the output and check debug logs for any command, use the global flag `--debug` or `-d`

Example:

    nhost dev -d

This will print the debug logs along with the standard information, warning and error logs while the `dev` command is under execution.

## 1. Unambigous Outputs

Be blunt. Not rude.

Don't leave the user handing just because the command has hanged. Give them continuous updates of what is happening,
or where has the command hanged. Don't leave the user in the dark.

## 1. Human Readable Errors

## 1. Auto-generate Command Documentation

## 1. Advise Next Steps

## 1. Prompt After Incomplete Inputs

## 1. Easy Exit & Cleanup

## 1. Flags, Not Args

This principle majorly relieves the user from remembering the order in which arguments have to be passed, and makes it flexible to activate/deactive custom inputs by ommitting then through flags.

## 1. Suggestions on Unknown Inputs

CLI will print automatic suggestions when "unknown command" errors take place. This allows the CLI to behave similarly to the `git` command when a typo occurs. For example:

```
$ nhost vresion
Error: unknown command "vresion" for "nhost"

Did you mean this?
        version

Run 'nhost --help' for usage.
```

Suggestions are automatic based on every subcommand registered and use an implementation of [Levenshtein distance](http://en.wikipedia.org/wiki/Levenshtein_distance). Every registered command that matches a minimum distance of 2 (ignoring case) will be displayed as a suggestion.


# Salient Concepts

Nhost's CLI is built on a structure of commands, arguments & flags.

**Commands** represent actions, **Args** are things and **Flags** are inputs for those actions.

## All-powerful `nhost` command

CLI `v0.5.0` automates everything and launches the entire development environment locally using just a single command:

    nhost

This will do the following in specific order:

1. Intialize the current working directory as an Nhost app.
2. Offer you the option of cloning pre-configured Nhost compatible frontend templates for the framework of your choice in the `web/` directory of your app root.
3. Launch the local development environment.

If you use just the `nhost` command in an already initialized app directory, then it will directly launch the development environment for that app. Same as `nhost dev` command.

## Frontend Support

The all-powerful single `nhost` command will offer you the option of cloning frontend templates for framework of your choice (NuxtJs, NextJs, ReactJs, etc.) in the `web/` directory of your app root which will be preinstalled with all the Nhost libraries and plugins required to allow you to immediately start developing your frontend app with the Nhost stack to be launched in your development environment. 

This is an **optional** choice, and you can refuse to clone these frontend templates if you wish to manually install the required Nhost plugins and libraries for your frontend app.

Should you choose to skip this prompt, and wish to clone these templates afterwards manually in your app, you can use the following command:

    nhost templates

Example with flag:

    nhost templates --framework nuxt

This will clone the Nhost compatible template for NuxtJs framework in the `web/` directory of your app root.

## apps

apps are the central point of the Nhost CLI. Entire utility only revolves around performing operations either directly on your apps or the environments they are contained in.

You can create blank local apps from scratch, or create apps directly on [Nhost console](https://console.nhost.io), both directly from the CLI or by manually visting the console in your browser, and then link them your local environments.

## Level Based Logging

## Live Reloading for API

It's obvious that users would need to reload their containers upon changing data. This isn't something we need to brainstorm about.

Don't necessarily surprise people.


## Direct Upgrade from CLI