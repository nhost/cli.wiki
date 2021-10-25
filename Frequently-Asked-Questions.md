1. **I changed something in `nhost/config.yaml`, but those changes are not reflected inside my containers.**

    This is completely normal behaviour. If you do Ctrl+C in a running environment (from `nhost dev`), it will only stop your containers. Not delete them. Same containers will be restarted next time you start your app. This is done to improve the start-up time for your app.

    If you change anything inside your `nhost/config.yaml`, those settings won't automatically change inside your containers. You have to delete your containers using `nhost pruge`. And they will be recreated with new configuration (from your `config.yaml`) automatically the next time you run `nhost dev`.

    And `nhost purge --data` will delete your containers, as well as your "dot nhost" directory (`.nhost/{current_branch}`) which contains your local DB data. 

1. **Will I have to redesign my app from scratch after `nhost purge --data`?**

    No. `nhost purge` will only delete your containers. Nothing else. And `nhost purge --data` will delete your `.nhost/{current_branch}` which contains your local DB data. It will NOT delete your `nhost/` directory, which contains your entire app's state in form of migrations, metadata and seeds.

    Next time you run `nhost dev`, it will simply re-create the containers, and your data stored in rows of tables inside Hasura/DB, will be gone, but not the GraphQL Schema or any seeds.

1. **I accidentally broke/interrupted the CLI while it was making changes after git checkout/pull. What should I do?**

    No worries. Simply stop your running environment using Ctrl+C, then do `nhost purge --data`, and restart your app using `nhost dev`.

1. **I've cloned an app locally which has enum tables. CLI can't start my app because I don't have any local data, or seeds, for those enum tables. How do I solve this?**

    The CLI will only try to apply your seeds on the first run. And it will fail because of your enum tables. Solution is to simply start the app again using `nhost dev`, and it will start the environment this time without applying seeds.

    Once the app has started, and Hasura console is launched, you can add new rows in your enum tables.