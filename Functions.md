All functions must be stored inside the `{app_root}/functions` directory.

When you launch the development environment using `nhost` or `nhost dev`, it will automatically also start your functions server, and display the URL on your terminal, in the following format:

    http://localhost:1337/v1/functions

## Runtimes

Nhost CLI currently supports functions in following runtimes:

1. NodeJS (Both Javascript and Typescript)
2. Golang

- You need to have the run-time installed for the language in which you are writing functions. For example, if you are writing your functions in Golang, you need to have golang installed in your system to run those functions.

- You can also run functions in multiple runtimes in same app.

## Examples

- You can manually download our hello-world templates for your runtime of choice, [from here](https://github.com/nhost/nhost/templates/functions).

- When you first initialize your app, using `nhost` (not `nhost init`), the CLI will offer to clone ready-made hello-world templates for the functions.

## Route Parsing Logic

Your file names, and file tree structure inside `{app_root}/functions` directory is used to generate dynamic routes for your functions.

Example:

```
functions/

    index.js --> served at /
    hello.go --> served at /hello

    sub/
        hello.go --> served at /sub/hello
        index.js --> served at /sub

        /sub-sub
                hello.js --> served at /sub/sub-sub/hello
                index.go --> served at /sub/sub-sub
```

Therefore, if you want to call your `functions/hello.go` function, you can call the following route:

    http://localhost:1337/v1/functions/hello

Similarly, for `functions/sub/index.js`, you will call:

    http://localhost:1337/v1/functions/sub

## Dynamic Route Generation

1. You can write new functions, or edit them, while keeping your app running.
1. You DO NOT need to restart your environment, if you have edited any function, or created a new one.
1. Your environment will automatically pick up the edited/created function and map it to it's equivalent route dynamically.

## Barebone Functions Server

If you simply want to test a function, that doesn't necessarily need the rest of your Nhost environment/services running, you can serve ONLY your functions using `nhost functions`.

This command is very helpful for quick testing and prototyping.

## Engineering

The magic happening under-the-hood inside the CLI:

1. All functions are built from scratch on every incoming request. Therefore, response time might be slightly higher. But it's still quite fast.
1. NodeJS functions are served by, first being built using `esbuild`, then being served using `express-js`.
1. Golang functions are built as plugins using `go build`, then loaded and served by the CLI.