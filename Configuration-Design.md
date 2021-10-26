The utility generates a configuration for your Nhost app in `{app_root}/nhost/config.yaml` file after initialization. 

This configuration is only meant to be used by your local development environment and is not used for your Nhost apps in production.

This configuration is freshly generated for every Nhost app you initialize in your system and contains fundamental host settings for your local Nhost conatiners/services, like environment variables (most importantly), port numbers and container images to be used for your Nhost specific services.

It's format is designed in a human (read: developer) readable manner format, much alike docker-compose, so that developers can easily figure their way around the configuration should they need to modify some basic/fundamental settings for their local environments.

Following is what a sample `{app_root}/nhost/config.yaml` looks like:

```
metadata_directory: metadata
services:
  hasura:
    environment:
      hasura_graphql_enable_remote_schema_permissions: false
auth:
  access_control:
    email:
      allowed_email_domains: ""
      allowed_emails: ""
      blocked_email_domains: ""
      blocked_emails: ""
    url:
      allowed_redirect_urls: ""
  anonymous_users_enabled: false
  client_url: http://localhost:3000
  disable_new_users: false
  email:
    enabled: false
    passwordless:
      enabled: false
    template_fetch_url: ""
  gravatar:
    default: ""
    enabled: true
    rating: ""
  locale:
    allowed: en
    default: en
  password:
    hibp_enabled: false
    min_length: 3
  sms:
    enabled: false
    passwordless:
      enabled: false
    provider:
      twilio:
        account_sid: ""
        auth_token: ""
        from: ""
        messaging_service_id: ""
  smtp:
    host: test_mailhog
    method: ""
    pass: password
    port: 1995
    secure: false
    sender: hasura-auth@example.com
    user: user
  token:
    access:
      expires_in: 900
    refresh:
      expires_in: 43200
  user:
    allowed_roles: user,me
    default_allowed_roles: user,me
    default_role: user
    mfa:
      enabled: false
      issuer: nhost
    signin_email_verified_required: true
storage:
  force_download_for_content_types: text/html,application/javascript
version: 3
```

# Random Ports

Every service is automatically alloted a random port value every single time you start your `nhost dev` environment.

If you want any specific service to run a specific port, and not a random port, on every run, you can simply hard-code that port under `services` section for that particular service.

For example, if you want postgres to always run on port 5000, then simply add the following to your `config.yaml` file under `services` section:

```
services:
  # -- Insert here --
  postgres:
    port: 5000
```

# Custom Images and Versions

Similar to saving the ports, you can also change any specific image or version of that image for any specific service, against the already hard-coded values inside our CLI.

For example, if the Nhost team hasn't already released the new CLI with new `nhost/hasura-auth` version hard-coded inside the binary, you can simply save that new version inside your `config.yaml` to get your environment up and running, by adding the following under `services section`.

```
services:
  # -- Insert here --
  auth:
    version: v-X.X.X.X
```

Similarly, if you want to change the Hasura image, to a custom image, you can add the following:

```
services:
  hasura:
  # -- Insert here --
    image: fedormelexin/graphql-engine-arm64
```

# Defaults

Service specific values and methods we have hard-coded inside the CLI. Some of which can be changed, other cannot be.

## Hasura

Image: `hasura/graphql-engine`

Version: >= 2.0

## Postgres

Image: `nhost/postgres`

Version: Whichever is the latest one, and has been tested internally.

## Auth

Image: `nhost/hasura-auth`

Version: Whichever is the latest one, and has been tested internally.

## Storage

Image: `nhost/hasura-storage`

Version: Whichever is the latest one, and has been tested internally.

## Minio

Image: `minio/minio`

Version: Whichever is the latest one, and has been tested internally.