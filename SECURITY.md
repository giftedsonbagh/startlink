# Security

## Report a problem

Do **not** open a public issue for a security problem. Email **support@startlink.co** with:

- what you found,
- how to repeat it,
- what it can break.

You will get a reply within a few days. Please give time to fix it before you tell anyone else.

## Keys in this repository

- `cloud-config.js` holds the **publishable** key of the hosted cloud. It is meant to be public. It is safe only while Row Level Security is on for every table. Do not put a service key in this file.
- No AI provider keys, no email passwords and no customer data are in this repository.
- Your AI and integration keys are stored in your own browser. The extension never sends them to Start Link.

## If you self-host

- Turn on Row Level Security on every table, and test it with a second account.
- Set your own Google OAuth client ID in `manifest.json`.
- Rate-limit the sign-up and the functions.

## Scope

The extension code in this repository. The hosted service at `startlink.co` is separate; report problems about it to the same address.
