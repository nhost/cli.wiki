**ProTip**: Our recommended jamstack platform for deploying your front-end is [Vercel]("https://vercel.com).

# Standard Pipeline

To deploy your Nhost (back-end) + Vercel (front-end) app, use the following procedure.

1. Connect your git repository with your Nhost app by going to [Nhost Console](https://console.nhost.io).
1. Push your local changes to your respository.
1. Your push will be automatically detected in Nhost console, and it will start building your app in production.
1. While your back-end is being deployed by Nhost, you can deploy your front-end app to Vercel.
1. In your front-end app's terminal, run `vercel prod`
1. Add production environment variables inside your Vercel project, for your back-end, from Nhost console.
1. Add your custom domain to, both your back-end (on Nhost) and front-end (on Vercel), from your DNS provider.
    1. On Nhost Console, go to app settings -> DNS -> Custom Domain
    1. On Vercel, go to your project -> settings -> Domains

# Best Practices

1. `{app_root}/.nhost` directory (not to be confused with `/nhost`) contains your database data, and other development specific data, that you don't need for production. Therefore, `.nhost` directory should always be kept in `.gitignore`, unless you want to transfer your local `db_data` to production.
1. If you have any enum tables in your GraphQL schema, the seeds of those tables should be appended to migration files. This will prevent your Nhost app from failing it's first production deployment. This is because, enum tables can't be allocated without having at least one row of data. And needless to mention, your `.nhost/{branch}/db_data` (which contains your database data) is not pushed to production.
