# Contributing

Thanks for looking. This project grows from small, clear changes.

## Before you write code

Open an issue. Say what you want to change and why. Wait for a reply. This stops two people from doing the same work.

## Make the change

1. Fork the repository.
2. Make a branch: `git checkout -b fix-whatsapp-tab`.
3. Load the extension again in `chrome://extensions` after each change. Press the reload arrow on the Start Link card.
4. Test on a real page. For LinkedIn, use a test account if you have one.

## Rules

- **No build step.** The files that ship are the files you edit. Do not add a bundler.
- **No new dependencies** unless the change is impossible without one. Say why in the pull request.
- **Keep the permissions small.** A new host permission needs a good reason.
- **Plain English** in the UI and in comments. Short sentences. Active voice.
- **One thing per pull request.** A fix or a feature, not both.
- **Dark and light.** Check both themes.
- **Small screens.** Check a narrow window.

## Before you push

There is no test suite yet. Do this by hand:

- Load the extension and open the dashboard. No errors in the console.
- Open a LinkedIn profile. The Start Link panel appears.
- Make one campaign step work.

## Pull request

Write one or two sentences that say **why**. Name the issue it closes. Add a screenshot if the look changed.

## Do not commit

- Your API keys, tokens, cookies or passwords.
- Real people's data from your own lists.
- The `brand/` logos under a new name. They are trademarks.
