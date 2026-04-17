# OpenClaw Browser Relay

A Chrome extension that attaches OpenClaw to an existing Chrome tab via a local CDP (Chrome DevTools Protocol) relay server. Lets you drive your own browser session from OpenClaw instead of using a separate headless browser.

## Install

1. Open `chrome://extensions/`
2. Enable **Developer mode** (top right)
3. Click **Load unpacked** and select this folder

## Usage

1. Start the local relay server (default port `18792`)
2. Click the extension icon on the tab you want to attach
   - Icon badge turns **ON** (orange) when attached
   - Click again to detach
3. OpenClaw drives the tab via the relay

## Options

Open the extension's **Options** page to change the relay port if `18792` is in use.

## Permissions

- `debugger` — CDP attach
- `tabs`, `activeTab` — target selection
- `storage` — persist the configured port
- `http://127.0.0.1/*`, `http://localhost/*` — talk to the local relay

Traffic stays on localhost; nothing is sent to third parties.
