This is the guide to how to set up a new site based on a zip, fork, or other distribution of the Open Learning Server.

## Core App configuration

* Copy `.env.example` as `.env` and update the `URL` and `ANON` values.
* In your Supabase admin, set the Authentication > Configuration > URL Configuration > `Site URL` to the URL of the environment you are connecting to via the environment. Note that you can add and remove URLs there. Also make sure the URL is in the `Redirect URLs` on the same page.

> **CAUTION**: The `.env` file should never be distributed or shared. Create a custom one for each environment, and keep secure.

## Postman Configuration

* Set up a new postman workspace. ( in the future, use the public API for OLS )
* Create an environment with the following key/values.
  * `SUPABASE_URL`: `https://*your_service_key_value*.supabase.co`
  * `SUPABASE_KEY`: `*your_anon_value*` ( Make a secret type, not a default variable. )
  * `SERVICE_KEY`: `*your_anon_value*` ( Make a secret type, not a default variable. ) 
* Create a collection
  * set the `Authorization` type as `Bearer Token`. (Make sure you have the environment you just set selected.
  * set the token value as `{{SUPABASE_KEY}}`

## Prisma Configuration [Docs](https://supabase.com/docs/guides/integrations/prisma)

* 

## Supabase CLI configuration

* [Install Supabase CLI](https://supabase.com/docs/reference/cli/introduction)
* Use Local Environment ... or
* Use Remote Environment
  * \> `supabase login`
    * manage the token well
  * \> `supabase link --project-ref [ref # for project]`
    * password can be reset if not known at _Project Settings \> Database_ (and press reset before setting the CLI)
    * ** [generating types](https://supabase.com/docs/guides/api/generating-types) or use package.json script `yarn gen:ts`

Notes: 
* [VS Code SQLite Viewer Extension](https://marketplace.visualstudio.com/items?itemName=qwtel.sqlite-viewer)
* [Prisma Accelerate](https://www.prisma.io/data-platform/accelerate)

