The inspirational doctrine for this command line interface was  [clig.dev](https://clig.dev/).

Nhost's CLI is built on a structure of commands, arguments & flags.

**Commands** represent actions, **Args** are things and **Flags** are inputs for those actions.

# Fundamental Principles

1. Intuitive & Guess-able

    We make sure commonly used commands and flags are consistent. Not just in their names and shorthands, but also in their behaviour.

    For example, `nhost init` is intuitively obvious in the fact that it will initialize the app directory. Or `nhost dev` makes it unambigous that it will start the development environment, akin to `npm run dev`.

    Idea is to be obvious, not clever.

1. Robust `--help` flag

    The `--help` flag cleanly prints an automatically generated list of all the commands, their flags and inputs, along with their usage, descriptions and examples.

    ```
    Available Commands:
    dev         Start local development environment
    env         Manage your Nhost env vars
    help        Help about any command
    init        Initialize current directory as Nhost app
    link        Link local app to a remote one
    list        List remote apps
    login       Log in to your Nhost account
    logs        Read container logs of any service
    purge       Delete all containers created by `nhost dev`
    upgrade     Upgrade this version of Nhost CLI to latest version

    Flags:
    -d, --debug             Show debugging level logs
    -h, --help              help for nhost
    -j, --json              Print JSON formatted logs
    -f, --log-file string   Write logs to given file
    ```

    This flag does it's job recursively. Implying you can run it for both `nhost env --help` and `nhost env pull --help`, and it will display all the relevant information in identical format.

1. Sophisticated Debugging

    If you wish to trace the output and check debug logs for any command, use the global flag `--debug` or `-d`. If your app is breaking, or is not able to start properly, these verbose logs will tell you exactly where your environment is failing. And you can troubleshoot it with much more ease.

    Example:

        nhost dev -d

    This will print the debug logs along with the standard information, warning and error logs while the `dev` command is under execution.

1. Unambigous Outputs

    We wanted to be blunt. Not rude. Our CLI ensures the user is not left hanging just because the command has hanged. It gives the users continuous updates of what is happening, or where has the command hanged. We try our best to not leave the user in the dark.

1. Human Readable Errors

    Code produced errors are for machines, not humans. Nhost CLI keeps it easy by only logging code induced errors with `--debug` flag, and additionally logs a custom human readable error hard-coded inside the CLI for every failure.

    **Example**: Failing to connect to installed docker engine before starting your app using `nhost dev` will only log the output containing default `failed to connect to docker` error if `--debug` flag is enabled, along with the otherwise default human readable error `Please start your docker, and re-run 'nhost dev'`.

1. Auto-generate Command Documentation

    Our entire CLI's command level documentation (available [here]("https://github.com/nhost/cli/tree/main/docs)) is automatically generated in identical format, for all commands and flags. We ensure to update it with every major release. The `spf13/cobra` package does a good job in parsing the commands inside the code and taking care of this part for us. It ensures that our users don't suffer simply because our team didn't otherwise update the manual documentation (README or Wiki).

1. Advise Next Steps

    It's frustrating to be stuck when something is broken inside your environment, and you don't even know how to troubleshoot further. We try our best to advise the most probable steps our users must follow every time a command either returns an error, or even successfully completes it's execution.

    **Example**: After successfully initializing your app using `nhost init`, the CLI will advise you to start your app using `nhost dev`, without having you run `--help` to figure it out.

    **Example**: If you have NodeJS functions in your `functions/` directory, but the CLI can't locate any `package.json`, it will warn/advise you to run `npm init && npm i`, without stopping your CLI.

1. Prompt After Incomplete Inputs

    The Nhost CLI avoids breaking the execution and leaving the user to troubleshoot, should it encounter incomplete/broken inputs. And instead prompts the user for input, in case it is not passed using flags.

    **Example**: If you do not pass your email or password using flags in `nhost login` command, the CLI will simply prompt you to enter your inputs before proceeding forward, instead of breaking the execution and throwing an error.

    It makes the user's experience incrementally smoother, and less frustrating.

1. Easy Exit & Cleanup

    A lot of CLI simply don't bother to cleanup the mess once their execution completes/breaks, and the user is left to manually cleanup the leftover, by deleting or changing files. In order to avoid this frustrating design, our CLI quitely performs the cleanup wherever necessary before exiting.

    **Example**: Once you press Ctrl+C to shotdown your environment, earlier started with `nhsot dev`, the CLI automatically shuts down the docker containers, and all HTTP/TCP servers that were started for your environment. Including functions server, and a reverse proxy which acts as a local API gateway.

    **Example**: Once your functions server is shutdown, either after `nhost dev` or `nhost functions`, the CLI automatically deletes the temporary directories, and other files, it will created to build and host your functions.

1. Flags, Not Args

    This principle majorly relieves the user from remembering the order in which arguments have to be passed, and makes it flexible to activate/deactive custom inputs by ommitting then through flags.

    We avoid using Args, in favour of Flags, almost every time throughout the CLI. To provide greater clearance and lowering the ambiguity of CLIs operations.

1. Suggestions on Unknown Inputs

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

This explains what constitutes the Nhost CLI.

## Apps

Apps are the central point of the Nhost CLI. Entire utility only revolves around performing operations either directly on your apps or the environments they are contained in.

You can create blank local apps from scratch, or create apps directly on [Nhost console](https://console.nhost.io), both directly from the CLI or by manually visting the console in your browser, and then link them your local environments.

## Workspaces

All Nhost apps have to be part of some workspace. A workspace is simply a team/group, where you can collectively store all your apps. It can be your personal workspace, or a team based workspace, where other members of your team have the access too, for both monitoring and development.

This enables a collective multi-member development environment, without replicating same apps in the personal accounts of every single team member.

## All-powerful `nhost` command

CLI `v0.5.0` automates everything and launches the entire development environment locally using just a single command:

    nhost

This will do the following in specific order:

1. Intialize the current working directory as an Nhost app.
1. Offer you the option of cloning pre-configured Nhost compatible web templates for the framework of your choice in the `web/`.
1. Offer you the option of cloning simple hello-world Function/API templates for the runtime of your choice in the `functions/`.
1. Launch the local development environment.

If you use just the `nhost` command in an already initialized app directory, then it will directly launch the development environment for that app. Same as `nhost dev` command.

## Ready-made Web Templates

The all-powerful single `nhost` command will offer you the option of cloning web/frontend templates for framework of your choice (NuxtJs, NextJs, ReactJs, etc.) in the `web/` directory of your app root which will be preinstalled with all the Nhost libraries and plugins required to allow you to immediately start developing your frontend app with the Nhost stack to be launched in your development environment. 

This gives us following benefits:

1. Drastically increases the speed at which a user can launch a new web app, fully compatible with their new Nhost backend. Without having to manually installed nhost plugins and libraries for their web front-end.
1. Allows our team to ensure we have the most up-to-date and compatible nhost plugins and libraries attached to our templates, to ensure our users have latest features and bug-free development experience for their apps.

This is an **optional** choice, and you can refuse to clone these frontend templates if you wish to manually install the required Nhost plugins and libraries for your frontend app.

## Level Based Logging

The Nhost CLI prints logs to Stdout in 4 different levels in decreasing order of criticality.

1. Info - Logs signifying normal state of execution.
1. Debug - Logs signifying verbose format based state of execution. Can be activated with global `--debug` flag. 
1. Warning - Logs signifying abnormal state of execution. These logs won't stop the CLI execution, but store messages that we deem important for the user to read.
1. Error - Logs signifying broken state of execution. They signify when a particular action/step that was intended to be normally completed by the CLI, has failed. Even if it doesn't stop the CLI execution.
1. Fatal - Logs signifying mayhem. Presented at the time when CLI has to mandatorily stop it's execution, and has no way of continuing ahead.

## Dynamic Routes For Functions

1. To prevent the user from restarting their apps repeatedly every time they create a new function, or live edit an existing one, we generate routes for all files inside `{app_root}/functions` directory dynamically for each incoming request.
1. All functions are built from scratch for each request, without any cache, to ensure only latest edited version of those functions are executed. This ensures a smoother and error-free development experience foor our users.

## Direct Upgrade from CLI

Since most of our users have been using the earlier versions of CLI <= v0.5.0, which was originally written in Javascript, they are used to upgrading their CLIs using `npm`.

To replicate that ease of upgrading to latest versions of the new Golang based CLI, and avoid having the user repeatedly download new binaries manually, we created the `nhost upgrade` - which checks the installed binary version against the latest available release on `github.com/nhost/cli` repository, and initiates an upgrade if required.