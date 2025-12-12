# Getting Started

This quick guide walks you through installing Grok Auto Retry, loading it in Chrome, and confirming the control panel is ready to use.

## 1. Download the Extension

### Option A – Use the ready-made ZIP (recommended)

1. Visit the repository releases page and download the latest `grok-auto-retry-extension.zip` file.
2. Unzip the file. You should see a `dist` folder containing the extension files.

### Option B – Build it yourself

1. Install Node.js 18+ and npm 9+ if you have not already.
2. In a terminal, run:

   ```sh
   cd extension
   npm install
   npm run build
   ```

3. When the build finishes, the compiled extension will be in `extension/dist`.

## 2. Load the Extension in Chrome

1. Open `chrome://extensions` in Chrome or another Chromium-based browser.
2. Toggle **Developer mode** on (top-right corner).
3. Click **Load unpacked**.
4. Select the folder that contains the manifest:
   - Option A: choose the unzipped `dist` folder.
   - Option B: choose `extension/dist` created by your local build.
5. Confirm the Grok Auto Retry tile appears in the extension list.

## 3. Verify the Panel Appears

1. Visit [grok.com/imagine](https://grok.com/imagine).
2. Sign in to your Grok account if prompted.
3. A Grok Auto Retry panel should slide in from the right side of the page.
4. If you do not see it, click the puzzle icon in Chrome’s toolbar, pin the extension, and press the extension icon to inject it manually.

## 4. Updating to a New Version

1. Repeat the download or build steps above whenever a new release is published.
2. In `chrome://extensions`, toggle **Developer mode** on and click the **Reload** button on the Grok Auto Retry tile.
3. Revisit [grok.com/imagine](https://grok.com/imagine) and confirm the panel loads.
4. Your saved prompts and settings stay intact; exporting them is not required for regular updates.

## 5. Optional: Enable Debug Logs When Reporting Issues

1. Open the panel and click **Global Settings**.
2. Enable the **Debug logging** toggle.
3. Reproduce the issue and copy the debug output shown in the panel before filing a report.

Next, read [Using the Extension](Using-the-Extension.md) to learn how each control works.
