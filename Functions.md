All functions must be stored inside the `{app_root}/functions` directory.

When you launch the development environment using `nhost` or `nhost dev`, it will also automatically start your functions server, and display the URL on your terminal, in the following format:

    http://localhost:1337/v1/functions

## Templates

- When you first initialize your app, using `nhost` (not `nhost init`), the CLI will offer to clone ready-made hello-world templates for the functions.
- You can also manually download our hello-world templates for your runtime of choice, [from here](https://github.com/nhost/nhost/tree/main/templates/functions).

## Runtimes

Nhost CLI currently supports functions in following runtimes:

1. NodeJS (Both Javascript and Typescript)
2. Golang

Remember the following:

- You need to have the run-time installed for the language in which you are writing functions. For example, if you are writing your functions in Golang, you need to have golang installed in your system to run those functions.

- You can also run functions in multiple runtimes in same app.

### Golang

It just needs to be a very basic `Handler` function.

```
package main

import (
	"fmt"
	"net/http"
)

func Handler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, "Nhost pays it's respects!")
}
```

Remember the following:

1.	The first exported "Handler" function will be attached to the router.
1.	Multiple Handler functions are not allowed.
1.	Handler functions with any other name than "Handler" are also not allowed.
1.	"Handler" function should be exported, it cannot be "handler".

Dependencies:

- Go (>= v1.16) 
    - Installed anywhere in your host machine.
    - Download from [here](https://golang.org/dl/).

### Javscript

```
module.exports = (req, res) => {
  res.status(200).send(`Nhost, from Javascript, pays it's respects to ${req.query.name}!`);
};
```

Similarly, for Typescript:

```
import { Request, Response } from "express";
export default (req: Request, res: Response) => {
  res
    .status(200)
    .send(`Nhost, from Typescript, pays it's respects to ${req.query.name}!`);
};
```

Remember the following:
    
1. The function must always export a handler.

Dependencies:

- Node (>= v14.17)
    - Installed anywhere in your host machine.
    - Download from [here](https://nodejs.org/en/download/).
- NPM (>= v6.14.15) 
    - Installed anywhere in your host machine.
    - Download from [here](https://nodejs.org/en/download/).
- ExpressJS 
    - Installed in either your app's root directory, or `functions/` directory.
    - Download using `npm install express --save`

## Route Parsing Logic

Your file names, and file tree structure inside `{app_root}/functions` directory is used to generate dynamic routes for your functions, in the following format:

    http://localhost:1337/v1/functions/{function_name}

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

Therefore, if you want to run your `functions/hello.go` function, you can call the following route:

    http://localhost:1337/v1/functions/hello

Similarly, for `functions/sub/index.js`, you will call:

    http://localhost:1337/v1/functions/sub

### Files Ignored

Currently following files inside `functions/` directory are avoided/ignored by default, and are NOT mapped to any routes:

- node_modules
- package.json
- package-lock.json
- yarn.lock
- go.mod
- go.sum

Apart from the aforementioned ones, any file that starts with a `.` is also ignored and NOT served on any route. Example: `.env` or `.tmpl` files.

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