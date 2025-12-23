# Using the Extension

This guide walks through the Grok Auto Retry control panel so everyday creators can launch sessions, survive moderation blocks, and keep prompts organized.

## Know the Panel Layout

- **Header bar** – drag the handle to resize, collapse with the chevron, or pop out to fullscreen. Status badges surface retry count, cooldown timers, and active-state pulses.
- **Prompt Workspace** – compose prompts, import from Grok, export back, save favorites, and browse hover previews for prompt history. Autosave protects in-progress text during refreshes.
- **Retry Controls** – toggle auto-retry, set the max retries, and choose a video goal. Retry stats highlight remaining attempts and cooldown windows.
- **Action area** – use **Start Session** to begin retries and **Stop Session** to cancel. Buttons stay visible even when the panel is minimized.
- **Moderation Diagnostics** – shows which layer blocked the run, offers mitigation tips, and lets you copy the full moderation report for support.
- **Debug and Results tabs** – switch between live session logs, last session summary charts, and the Global Settings sheet.

## Launch Your First Run

1. Open [grok.com/imagine](https://grok.com/imagine) (image route) or [grok.com/imagine/post](https://grok.com/imagine/post) (video route) and sign in.
2. If the panel does not appear, click the Grok Auto Retry toolbar icon to inject it, then pin the icon for faster access next time.
3. Paste or type your prompt inside Prompt Workspace and optionally add partials for styles, lighting, or tone.
4. Toggle **Auto-Retry** on if you want the extension to press Grok’s button automatically after a block.
5. Set **Max Retries** (common starting point: 5) and a **Video Goal** (number of videos to produce from the same prompt).
6. Press **Start Session**. Watch the session tracker badge or the tab title to see progress. Grok Auto Retry clicks the site button, restores your prompt, and continues until the goal succeeds or all retries are used.

## Generate Multiple Videos From One Prompt

1. Use the **Video Goal** control to choose how many videos you want (1–50).
2. Grok Auto Retry spaces attempts by eight seconds to respect site cooldowns.
3. The panel shows progress, for example 2/5 videos generated, and stops automatically when the goal is met or retries run out.
4. You can lower or raise the goal mid-session; reducing it to the number already created ends the run gracefully.

## Handle Moderation Blocks

- Review the highlighted moderation layer inside Diagnostics to understand whether content, length, or rate limiting triggered the block.
- Use the suggested wording tweaks or remove high-risk phrases before the next attempt.
- Increase the retry delay or lower the retry limit if Grok signals rate limiting.
- Click **Copy details** when reporting issues; the bundle includes moderation text, retry history, and timing data for support teams.

## Save, Reuse, and Share Prompts

- Select **Save prompt** to store reusable copy. Rename or delete items from the Saved list without leaving the page.
- Hover history entries to preview text and inject with one click. Use the search bar to filter by keyword when the list gets long.
- Maintain a library of partials (stylistic intros, camera moves, etc.) for quick composition. Partials are categorized so you can blend multiple modifiers safely.
- Export your prompt set when collaborating; teammates can import the file through the Prompt Workspace menu.

## Global Settings Essentials

- **Retry defaults** – choose how many retries and what delay new sessions start with.
- **Cooldown behavior** – enable Respect cooldowns to let Grok recover before another attempt; ideal for bursty workloads.
- **Sync and storage** – keep Local Storage for isolated sessions or enable Chrome Sync to mirror prompts and settings across profiles.
- **Debug logging** – switch on ahead of reproducing bugs; switch off when you are finished to minimize noise.

## Stay Efficient

- Press Esc to close modal dialogs quickly inside the panel.
- Use arrow controls in history to cycle through recent prompts without touching your mouse.
- Collapse the panel when screen space is tight; retries continue in the background.
- Clear sensitive prompts from History or Saved lists after sessions to keep your workspace tidy.

Need more help? Visit [Troubleshooting & FAQ](Troubleshooting-and-FAQ.md) for targeted fixes and diagnostic steps.
