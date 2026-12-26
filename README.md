# Start Link

**One calm place for LinkedIn, email and WhatsApp outreach.**

Start Link is a Chrome extension that keeps your prospect list, your sequences and every reply in one workspace. It is open source. Read it, run it, change it, sell your own version.

[Website](https://startlink.co) · [Pricing](https://startlink.co/pricing) · [Install](docs/INSTALL.md) · [Contributing](CONTRIBUTING.md)

---

## Why this exists

Outreach tools are closed boxes. You cannot see what they do with your data, you cannot fix them, and you cannot make them fit your work.

Start Link is the other way:

- **You can read every line.** Nothing is hidden or minified.
- **Your data stays with you.** People, lists and campaigns live in your browser, or in your own cloud.
- **You can build on it.** Add a channel, change the look, make it your product. The licence allows it.

## What it does

| | |
| --- | --- |
| **Audience** | Save people from LinkedIn, or import a CSV or Excel file. Group them with lists and tags. |
| **Sequences** | View profile → connect → message → follow up. Different paths for people who accept and people who do not. |
| **Channels** | LinkedIn, email (Gmail and Outlook) and WhatsApp in one flow. |
| **Inbox** | Replies are sorted into Interested, Meeting booked, Not now and Not interested. A sequence stops by itself when someone answers. |
| **Writing** | Write it yourself, or connect your own AI key (Claude, OpenAI or Gemini). |
| **Reports** | Acceptance rate, reply rate, meetings, and custom reports you can export to CSV. |
| **Safety** | Daily limits, working hours, a delay between actions, and a warning when you go too fast. |

## Try it

You need Chrome or Edge.

```bash
git clone https://github.com/giftedsonbagh/startlink.git
```

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Press **Load unpacked** and pick the `startlink` folder.
4. Open the extension. Sign in for a free trial, or press **skip** to keep all data on this computer.

Full steps, including how to use your own cloud, are in [docs/INSTALL.md](docs/INSTALL.md).

## How the code is organised

No build step. The files you see are the files that run.

```
manifest.json        what Chrome loads, and every permission it asks for
background.js        the service worker: alarms, tabs, message routing
dashboard.html/.js   the app you see: people, campaigns, inbox, reports
content.js           the panel that runs on LinkedIn pages
cloud-*.js           sign-in, backup and the shared workspace
campaign-*.js        sequences, steps and the rules for who gets what
linkedin-*.js        reading profiles, sending, safety checks
gmail-*.js, outlook-connection.js, whatsapp-*.js   email and WhatsApp
ask-*.js             "Ask Start Link": answers from your own data
team-*.js, teams.js  shared workspaces and billing
help.js              the built-in guide (plain English, edit it freely)
brand/, icons/       logos and app icons
lib/, vendor/        third-party code (Apache-2.0, see NOTICE)
```

## Build on it

Good first jobs:

- [ ] A Firefox version (Manifest V3 mostly works; the gaps are tabs and cookies).
- [ ] A second template for the LinkedIn panel: smaller, or dark only.
- [ ] More report types: by week, by hour, by source.
- [ ] A Hindi or Odia translation of `help.js`. The text is plain HTML, so it is a good first pull request.
- [ ] A self-host guide for the cloud (Supabase) with SQL included.
- [ ] A demo video for the README.

Open an issue to claim one. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Honest limits

- LinkedIn does not allow automation. Start Link paces its actions and keeps limits low, but **LinkedIn can still warn or limit an account that looks automated**. Use low limits, and send the first messages yourself. You keep the risk.
- WhatsApp automation can break when WhatsApp changes its web page. The code for it lives in `whatsapp-*.js`, and it needs care.
- The cloud is closed. This repository is the extension. The trial and the optional backup run on `startlink.co`. Point `cloud-config.js` at your own server to use your own.

## Name and logo

The code is open. The **Start Link name and logo are not**. If you fork this and publish your own version, give it another name and another icon. The licence (AGPL-3.0) also asks you to publish your changes if you run a modified version as a service.

## Credits

Built by [Giftedson Bagh](https://github.com/giftedsonbagh). Third-party licences are in [NOTICE](NOTICE).

## Licence

[AGPL-3.0](LICENSE). Free to use, change and share. If you run a changed version for other people, share the change too.
