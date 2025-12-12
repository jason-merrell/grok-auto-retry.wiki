# Troubleshooting & FAQ

Use this page whenever something does not look right. Start with the quick checks, then move into detailed fixes and common questions.

## Quick Checks

1. Confirm the extension tile is present in `chrome://extensions` and Developer mode is enabled.
2. Click **Reload** on the tile to ensure the latest files are loaded.
3. Refresh [grok.com/imagine](https://grok.com/imagine) after making changes.
4. Open **Global Settings** and verify Debug logging is off unless you are actively capturing logs.

## Common Issues

### The panel never appears

- Ensure the extension is toggled **On** in `chrome://extensions`.
- Click the puzzle icon, pin Grok Auto Retry, then click the pinned icon on the Imagine page.
- Some content blockers prevent injection. Temporarily disable blockers or allow grok.com.
- If you built from source, confirm `extension/dist/manifest.json` exists and reload the extension.

### Runs stop after one retry

- Check the **Retry limit** value; the default may be set to one.
- If **Respect cooldowns** is enabled in Settings, long cooldowns can make it seem paused. Watch the session tracker timer.
- Moderation may require larger delays. Increase the delay to 10–12 seconds and try again.

### Prompts or history are missing

- History is stored in browser storage. Confirm you are using the same Chrome profile.
- In **Prompt Workspace → History**, click **Sync status** to confirm sync is active.
- Chrome may clear storage in Incognito. Use a regular window for persistent history.

### Moderation keeps blocking every attempt

- Review the **Moderation Diagnostics** suggestions and adjust highlighted phrases.
- Lower the retry limit to avoid rapid-fire attempts that can trigger stricter moderation.
- Space out runs by increasing the delay to reduce rate-limit triggers.
- If ideas keep failing, pivot to a fresh concept and save the original prompt for later.

## Collecting Debug Information

1. Open the panel and choose **Global Settings**.
2. Enable **Debug logging**.
3. Reproduce the issue until you see the log output in the panel.
4. Click **Copy details** to capture moderation messages and retry history.
5. Turn Debug logging off to reduce noise during normal sessions.

## Frequently Asked Questions

**Does this extension bypass moderation?**
No. It waits for Grok’s moderation response and respectfully retries within the limits you set.

**Will my prompts sync across devices?**
Prompts, history, and settings sync across Chrome profiles when you are signed into Chrome Sync and have not disabled synchronization in Global Settings.

**Can I use this with other AI sites?**
Not yet. The extension is focused on [grok.com/imagine](https://grok.com/imagine). Community feedback will guide future integrations.

**Do I need to rebuild after changing settings?**
No. Settings updates apply immediately. Only code changes require rerunning the build (for developers).

**Where do I report bugs?**
Open an issue in the main repository. Include your browser version, extension version, steps to reproduce, and Debug log output.

## Still Stuck?

- Visit the project [README](../README.md) for a broader overview.
- Check [`docs/INSTALL.md`](../docs/INSTALL.md) for deeper install details.
- Share your findings in GitHub discussions or issues so others benefit from the fix.
