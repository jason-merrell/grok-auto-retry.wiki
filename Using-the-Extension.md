# Using the Extension

This guide explains the main panels in Grok Auto Retry and shows you how to run smooth sessions from start to finish.

## 1. Open the Panel

1. Visit [grok.com/imagine](https://grok.com/imagine) and sign in.
2. The panel slides in on the right. If it does not appear, click the Grok Auto Retry icon in Chrome’s toolbar to inject it.
3. Drag the edge to resize the panel or use the header toggle to collapse it on smaller screens.

## 2. Prompt Workspace

- Type or paste your full prompt in the **Prompt Workspace** field.
- Use **Saved Partials** to store reusable intro/outro snippets.
- Hover over the **History** list to preview past prompts, then click one to load it instantly.
- The extension autosaves your current prompt so you do not lose work if the page refreshes.

## 3. Retry Controls

- **Retry limit** sets how many times the extension will re-run the goal after a moderation block.
- **Delay between retries** controls the pause (in seconds) before another attempt.
- **Queue next goal** lets you stack additional prompts; they run automatically after the current run finishes.
- Click **Run** to start. The session tracker shows which attempt you are on and the next scheduled retry.

## 4. Moderation Diagnostics

- When a run is blocked, the diagnostics panel highlights the moderation layer that responded.
- Suggestions help you adjust wording without guessing. Try replacing highlighted phrases or lowering intensity.
- The **Copy details** button bundles the moderation message and retry history so you can share it with teammates or reports.

## 5. Global Settings

- Open **Global Settings** to apply defaults across every Imagine session.
- Configure retry caps, default delays, panel open state, and logging preferences.
- Enabling **Sync across Chrome profiles** reuses the same settings anywhere you sign in with Chrome Sync.
- Turn on **Debug logging** before you reproduce an issue you plan to report.

## 6. Keyboard and Layout Tips

- Press `Esc` to dismiss modals inside the panel quickly.
- Use the arrow buttons in the Prompt Workspace history to cycle through recent prompts without touching your mouse.
- On laptops, collapse the panel when you only need the retry engine; the extension keeps running in the background.

## 7. Cleaning Up After a Session

1. Stop the queue with **Cancel run** if you no longer need remaining goals.
2. Clear sensitive prompts by opening **Prompt Workspace → History → Clear history**.
3. Toggle off **Debug logging** once you finish collecting details.

Ready for more? See [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md) for help with edge cases.
