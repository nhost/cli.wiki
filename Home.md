## Quick Start

Standard pipeline to launch a new app with Nhost:

1. Download and install the CLI from [here](https://github.com/nhost/cli#installation).
1. Open your terminal and create a new directory with `mkdir test`.
1. Change directory with `cd test`.
1. Run `nhost`.
    - Choose your preferred front-end template.
    - Choose your preferred functions template.
1. Once the Nhost back-end is launched, start your front-end app.
    - Open a new terminal window in your app's root directory.
    - Run `cd web`, to change to web directory where your front-end template has been cloned.
    - Run `npm i --save-dev && npm run dev`
1. Design your GraphQL schema in Hasura Console.
1. Develop your front-end, and write your API in functions.
1. Once your development is complete, setup your git repository. 
    - Initialize a git repo using `git init`.
    - Create a new git repository on GitHub.
    - Connect your local repository using `git remote add origin {repository_url}`.
1. Create a new remote app on Nhost console for your local app.
    - Run `nhost link` in `{app_root}`.
    - Choose "new app" and complete the procedure.
    - Go to Nhost Console, and your new app should be visible there.
1. Deploy your app.
    - Connect your git repository with your Nhost app by going to [Nhost Console](https://console.nhost.io).
    - Push your local changes to your respository.
    - Your push will be automatically detected in Nhost console, and it will start building your app in production.
    - While your back-end is being deployed by Nhost, you can deploy your front-end app to Vercel.
    - In your front-end app's terminal, run `vercel prod`
1. Add production environment variables inside your Vercel project, for your back-end, from Nhost console.
1. Add your custom domain to, both your back-end (on Nhost) and front-end (on Vercel), from your DNS provider.
    - On Nhost Console, go to app settings -> DNS -> Custom Domain
    - On Vercel, go to your project -> settings -> Domains
1. Share your app's domain to the world and showcase your work! :)

## Migrating to Nhost v2

CLI (>= v0.5.0) produces the `nhost/config.yaml` file in your app root in a different format than the legacy CLI, and not to mention reads the same during `nhost dev` command.

Now, if you already have existing Nhost apps initialized in multiple directories, and you upgrade to CLI `v0.5.0` globally, the new CLI may not be able to read the `nhost/config.yaml` files saved in older formats, hence breaking your local development environment.