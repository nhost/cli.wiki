## Seeds Behaviour

1. The Nhost CLI only applies your seeds stored in `nhost/seeds` directory, the first time your app's environment is started, with either `nhost` or `nhost dev`. From next run onward, since the DB data already exists in `.nhost/{branch}` directory, it will NOT apply your seeds again.
1. If you wish to apply your seeds again, even after the first run, you will have to either delete your local DB data using `nhost purge --data`, or manually apply those seeds by running their SQL queries inside Hasura Console.
1. If you run `git checkout {new_branch}`, while your app is already running, the CLI will automatically detect that checkout and re-start your environment with new database data location in `.nhost/{new_branch}`. Now, since this location is being created for the first time, the seeds inside your `nhost/seeds` directory (after the checkout), will be applied as well.

### Git Operations

A lot of times our users/developers happen to checkout to a new branch, or pull new code in from remote, while they are developing their Nhost apps, and their app environment are actively running. This causes enormous problems, because they now have their local DB data and metadata are incosistent, and they have to manually reset their data to continue developing the app. Knowing how frequently developers checkout their branches, is enough to understand how frustrating this situation is. Even for our own team members inside Nhost.

To remedy this situation, we've built watchers inside our new CLI (>= v0.5.0), which constantly monitor your local git repository for any changes in references and HEADs. Like `git checkout` or `git pull/merge/fetch`, etc.

The HEAD selection logic that our watchers use to monitoring are documented over [here inside the code](https://github.com/nhost/cli/blob/5e3597fbbd1b2edb0e0303f307c27b0c8600e4fb/environment/git.go#L16).

**Remember**: These procedures are only carried out, when the user runs any of the following git operations, simultaneously while their app environment is already running. You can always simply shutdown your app, perform your git operations, and restart the app with `nhost dev`, and it will take care of creating the correct environment.

Once the CLI detects these operations, it notifies the user about detection, and performs the following changes automatically:

1. `git checkout {new_branch}`

    - Shuts down the running environment, and deletes it's containers.
    - Changes the loaded "dot nhost" directory from `.nhost/{old_branch}` to `.nhost/{new_branch}`. And if this location doesn't exist, implying that this is the first time the user has checked out to this branch, it creates this location.
    - Checks whether the docker images are available, and downloads them if they aren't. This won't change anything if the user is not using any custom images inside their `nhost/config.yaml`, in different branches. To understand how to use custom images, [read this]("/Configuration-Design#Custom-Images-and-Versions").
    - Initializes the configuration for all the services (hasura/auth/postgres/etc) from scratch. This includes mounting their required volumes, generating and saving their environment variables, etc.
    - Prepares the docker network for all services. Generally, won't creat new one at this stage.
    - Creates and starts the new containers.
    - Runs the health-check on new containers. And waits for them to become active.
    - Applies migrations and metadata from `nhost/` directory.
    - Applies seeds, if any exist AND if it's the first time, the user has checked out to this branch.
    - Informs the user that the changes have been applied, environment is active, and they can continue with your work/development.

1. `git pull/merge/fetch`

    - Re-applies the migrations and metadata.
    - Informs the user that the changes have been applied, environment is active, and they can continue with your work/development.

**Important**: DO NOT perform any other actions, git operations, or disturb the on-going environment in any way, while the CLI is re-creating your environment.

If you accidentially broke the environment while it was performing changes, simply stop your running environment using Ctrl+C, then do `nhost purge --data`, and restart your app using `nhost dev`.

#### Race Conditions

While the CLI is making changes to the environment, after detecting a git operation, you are required to let it complete it's procedure, and NOT perform any new actions, until the CLI has informed you of completion.

Similarly, if you happen to perform multiple git operations too fast, even before the CLI has completed it's procedure, you will definitely break the environment, due to an induced race condition, because the CLI can no longer maintain the record of changes to carry out, since it has lost the files from your file system.

Examples of some of these race conditions include:

1. `git checkout {new_branch} && git pull` done in a single attempt, or done incrementally but too fast.
1. `git checkout {new_branch} && git checkout {another_branch}` done in a single attempt, or done incrementally but too fast.

If this is what you want to achieve, then it's recommened to simply shut down your running app using `Ctrl+C`. Perform whatever actions you want to perform, and simply restart your app.