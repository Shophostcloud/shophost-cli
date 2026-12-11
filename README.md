# ShopHost CLI

Deploys a Shopify app to [ShopHost](https://app.shophost.cloud) hosting. The ShopHost plugin for Claude Code runs it for you; you can also use it by hand.

It has no dependencies. It needs Node 20 or later and `tar`.

## Install

```
npm install -g shophost
```

Check it with `shophost --help`.

## Sign up

```
shophost signup
```

It prints a link. Open it, choose a plan and start the 14-day free trial; payment is handled by Stripe. The command then logs this machine in and saves your key in `~/.config/shophost/config.json`, readable only by you.

Already have a key? Run `shophost login` and paste it when asked. `shophost billing` prints a link to change your plan or card, or to cancel.

## Commands

Run these from your app's folder.

| Command | What it does |
| --- | --- |
| `shophost signup` | Create an account and log in |
| `shophost whoami` | Show the account you are logged in to |
| `shophost billing` | Change plan or card, or cancel |
| `shophost create <name>` | Create hosting for the app in this folder |
| `shophost secrets sync-shopify` | Copy the app's Shopify credentials from the Shopify CLI |
| `shophost secrets set NAME=value` | Set other secrets (values are never printed) |
| `shophost deploy` | Upload this folder, build it and release it |
| `shophost status`, `shophost logs` | Show the app's address, last deploy and logs |
| `shophost jobs`, `shophost jobs run <name>` | List scheduled jobs, or run one now |
| `shophost db pull`, `shophost db push <file> --yes` | Download or replace the app's database |
| `shophost destroy --yes` | Delete the hosted app and its data |

Add `--json` to any command for machine-readable output.

`shophost-gadget-export` exports a Gadget app's records to files, for moving an app from Gadget to ShopHost. It needs `--app <slug>`; the plugin's migration skill runs it for you.

## Source

This repository is the complete source of the `shophost` npm package: two plain JavaScript files in `bin/`, with no dependencies and no build step. What you read here is what runs.

## What it talks to

The CLI talks only to the ShopHost API (`https://api.shophost.cloud`) and runs the Shopify CLI on your machine. Uploads never include `.env` or `node_modules`.

## Help

Open an issue at https://github.com/shophostcloud/shophost/issues or write to support@shophost.cloud.
