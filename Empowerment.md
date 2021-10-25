It is no hidden truth that the sheer clutter, not complexity, of backend engineering can get genuinely disempowering to a good number of us programmers out there. It is intended not in a spirit of insult, rather that of efficiency and productivity.

When I began my full stack development journey nearly 2 years ago, I couldn't stop but wonder, given the straightforwardness and yet the size of clutter that exists in backend or cloud engineering, why didn't someone simply automate the entire database, authentication and storage backends, leaving us homo sapiens just to design the frontend and pay more focus in selling our products rather than updating endpoints, saving file URIs and validating transactions.

Turns out, not just someone, but lot of them did. Firebase is the most popular name on that front. But.. it was paid.

One of the fundamental salient concepts behind the existence of Nhost is not just blunt automation, but also empowerment through automation.

# Interface Design

From `v0.5.0` onward, the Nhost CLI introduced multiple design features aimed only at decluttering local development with the Nhost stack. This involved capabilities as simple as cloning Nhost compatible pre-configured front-end templates, as well as the all-powerful single `nhost` command.

For an in-depth understanding of the design philosophy curated and adopted for the Nhost CLI, [check this out](https://github.com/mrinalwahal/cli/wiki/Design-Philosophy).

# The No-Code Revolution

The institutional link between achieving a complete *no-code* state of affairs as far as application development is concerned, is the route from design prototyping to programming the backend consisting of at least the essential services required, to utltimately - developing the user interface. Finally, automated monitoring services and capacity that can be hooked to the entire product.

Evidently, a good number of teams seem to be solving the first phase of this pipeline, followed by an equally good number of them solving the final phase of reducing the programming intervention required in realising the intended UI/UX, as well as fairly well designed and automated monitoring tools. Greatest automation hurdle, however, remained the second phase i.e. automating a low cost backend as a single plug-and-play service.

Hinderance in this pipeline is genuinely not just disempowering, but borderline frustrating for many passionate and aspiring developers who just want to deploy their ideas to preview in as short of a time as possible and change lives for good.

But this can't happen if likes of Firebase and AWS Amplify remain costly and private codebases.

Such seemingly fundamental yet frustrating barriers to entry in a field as enabling as engineering handicaps intellectual and convenience oriented evolution of our societies.

Nhost is intended to be the magic link that could trigger the complete No-Code revolution by providing a truly open-source plug-and-play backend as a service solving for database, storage, authentication and serverless functions.

Young or old, newbie or learned, techie or not, Nhost has fundamentally lowered the threshold for entry into full-stack development for every single passionate developer out there with institutionally great ideas which could produce at least the next Facebook or Twitter, if not Amazon or Google.

Nhost is not just a convenient compliment to the stack of such developers, but an ad-hoc requirement.

# CLI-First Development Experience

Let's admit it, we don't like to constantly open browser windows and click around fields and buttons to complete our production environment. Yes, newbies do. But not experienced professionals who intend to first spawn development environments, induce changes and test the outputs locally.

But simply the task of installing, arranging and getting local environments, comprising of 4-5 varied services, up and running is a time consuming task in itself. Not a task that is un-doable, but something that could more natively be taken care of.

It is with this philosophy in mind, the Nhost CLI is designed.

This friction is reduced by adhering to design strategies and principles laid out in detail over [here](https://github.com/nhost/cli/wiki/Design-Philosophy).

# Sharing Environments

The local environment structure is designed in a manner that empowers the users to share their apps with fellow co-developers or co-authors of the app.

**The `{app_root}/nhost` directory is intended to be shareable.**

This implies it is not just pushed to your github repositories for deployment and backup, but can also directly be shared with others who might want to replicate the app environment on their machines. Like other contributors in your app or fellow co-programmers.

***

A typical `/nhost` folder would contain the following contents:

  1. `migrations` directory
  1. `metadata` directory
  1. `seeds` directory
  1. `config.yaml` file

While the `migrations`, `metadata` and `seeds` directories would respectively contain your app's state and data,
it is the `config.yaml` file that would contain the network and host configuration, like compatible container images,
service port numbers, usernames and passwords, environment variables, as well as the authentication
provider endpoints and other data of your local Nhost stack.

If the entire `/nhost` folder is shared and saved in a new Nhost app environment, it would fundamentally
replicate the entire app environment contained inside the `/nhost` folder upon executing `nhost` (or `nhost dev`) command in the app root.

This design fundamentally enables the users to freeze their local environments in snapshots by simply storing the latest changes in their `/nhost` directories. Maybe in their remote repositories or other locations. Eventually just clone these snapshots whenever and wherever they wish to.

# Debugging

Our CLI prevents dumping an ocean of debugging output to Stdout. Should we fail at it, it drowns the user, and disolves the purpose of debugging.

We achive this by:

1. Only showing relevant informational, warning and error logs to the user.
1. Logging the operations being carried out by every important function, or otherwise in-line procedures, which might change
the state of the environment in any manner, under the global `--debug` flag.

Important to note:

1. The `--debug` flag is global and can be used with any command.
1. The verbose logs under `--debug` flag are written in a format to help the user get out of any situation, should their environment breaks somewhere.

# Ease of Support

There are times when all developers feel overwhelmed or frustrated or exasperated, or all of them at once, at an issue we can't get past. It is in these times that developers want to be able to reach out and talk to someone or anyone who may know the way around the issue. What follows are frustrated attempts to frantically search for either an existing issue on CLI's official repository that resembles the problem at hand, in the hope of finding a possible solution, or maintainers slack channels in the hope of reaching out to the community I've had multiple of such days. Fairly good number of times the sole task of finding a way to contact the team itself is an extra, and completely avoidable, exercise.

Yes, a few google searches might fetch the contact for the user, but more often it doesn't.

To properly empower our users in such exasperating (sometimes anxious) situations, we have hard coded the contact and support options in our command line interface - which can be accessed through:

    nhost support

You will always have our support :)

Since this is about empowerment, the `support` command not only contains hardcoded contact links but also the link for this very wiki which contains advanced usage documentation, example applications and standard practices we advise users to employ in their apps for attaining highest efficiency and usability experience.

# Empower Mistakes

1. Developers are humans. They make mistakes. Sometimes unavoidable ones. Don't demean them for screwing up. Advise them humbly for being confident about their actions. This is mostly done through information logs.

1. Nhost CLI predicts most mistakes or non-reversable actions and offer either confirmation prompts or unambigous warnings about potential consequences. 

    **Example**: `nhost link` would log a warning if you are trying to link the local environment to a different already existing app on remote. Should you push your local environment to that incorrect app, it can obviously break your production environment for that app. This warning is followed by a confirmation prompt to ensure user is going to perform the action due to some key-slips or mistyping.

1. Great developers break numerous things in development. It ensures their applications don't do anything unexpected in production. Our CLI ensures there is almost always a failsafe or option to reverse most changes, unless some external dependency disallows reversals. 

    **Example**: Once you have pushed your incorrectly linked local environment, from last example, to production - it would most definitely break your production environment for the incorrectly linked remote app. And this action becomes irreversible.

1. Don't overwhelm developers with complex errors. Code produced errors are for machines, not humans. Nhost CLI keeps it easy by only logging code induced errors with `--debug` flag, and additionally logs a custom human readable error hard-coded inside the CLI for every failure.

    **Example**: Failing to connect to installed docker engine before starting your app using `nhost dev` will only log the output containing default `failed to connect to docker` error if `--debug` flag is enabled, along with the otherwise default human readable error `Please start your docker, and re-run 'nhost dev'`.
