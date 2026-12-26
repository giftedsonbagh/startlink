# Install Start Link

Two ways: use the hosted cloud (fastest) or run it fully on your own.

## A. Load the extension

1. Download this folder, or clone it:

   ```bash
   git clone https://github.com/giftedsonbagh/startlink.git
   ```

2. Open `chrome://extensions` in Chrome or Edge.
3. Turn on **Developer mode** (top right).
4. Press **Load unpacked**.
5. Choose the `startlink` folder — the one that holds `manifest.json`.
6. Pin the extension, then click the icon.

### First run

- To sign in and use the trial, enter your email on the Start Link screen.
- To keep everything on this computer, skip sign-in. People, lists and campaigns stay in the browser.
- Add an AI key only if you want AI writing: **Settings → AI writing**. Claude, OpenAI and Gemini keys all work. Your key stays in the browser.

## B. Use your own cloud (optional)

The extension talks to one server, set in `cloud-config.js`:

```js
self.SL_CLOUD_CONFIG = {
  url: "https://YOUR-PROJECT.supabase.co",
  anonKey: "YOUR-PUBLISHABLE-KEY",
  environment: "production",
  webUrl: "https://app.your-domain.com",
  accountsCandidate: false
};
```

The publishable (`anon`) key is safe to ship in a browser extension **only if** Row Level Security is on for every table. Do not put a service key in this file.

You also need to allow the extension origin in your server settings, and set your own Google OAuth client ID in `manifest.json` if you want Gmail sign-in.

Not included here: the tables, the functions and the email templates. Build them to match what the extension asks for, or keep using the hosted trial.

## C. Permissions, and why each one is asked for

| Permission | Why |
| --- | --- |
| `storage`, `unlimitedStorage` | Keeps your people and campaigns in the browser. |
| `scripting`, `tabs` | Opens and controls the Start Link tabs that do each step. |
| `alarms` | Runs the next step at the right time. |
| `notifications` | Tells you when a step needs you. |
| `identity` | Gmail sign-in. |
| `cookies` (optional) | Only if you turn on Outlook or a second sign-in. |
| `https://www.linkedin.com/*` | Reads the profile you opened and sends the step. |
| `https://web.whatsapp.com/*` | Sends and reads WhatsApp messages you asked for. |
| `https://gmail.googleapis.com/*`, `https://www.googleapis.com/*` | Sends and reads email. |
| AI provider hosts | Only used when you add your own AI key. |

## Problems

- **The panel does not appear on LinkedIn.** Refresh the LinkedIn page once. After an update, reload the extension in `chrome://extensions`.
- **Nothing is due.** Check the campaign is live, a list is chosen, and the time is inside working hours.
- **A field is empty.** Open the profile again and scroll down once.

Still stuck? Open an issue. Say what you did, what you expected and what you got.
