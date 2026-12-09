# Yubi for Claude

Yubi is a small assistant that lives on your Mac and operates the app in front of you. This plugin lets Claude use her: Claude reads the window you are looking at, then clicks, types, scrolls, opens apps and pages, and merges PDFs in Finder.

Claude does the thinking on your own Claude plan. Yubi does the hands, on your Mac.

## What you need

1. A Mac on macOS 26 or later.
2. Yubi (`0.9.3` or later), free from [yubichan.ai](https://yubichan.ai). Install it in `/Applications/Yubi.app` (or `~/Applications/Yubi.app` if installed per-user), open it once, and grant Accessibility when she asks.

## Install

### Claude Code

```
/plugin marketplace add AnimaEcho/yubi-plugin
/plugin install yubi@yubi
```

The Claude Code plugin points at `/Applications/Yubi.app/Contents/MacOS/yubi-mcp`. If you installed Yubi in `~/Applications/Yubi.app` instead, configure the MCP server manually with `~/Applications/Yubi.app/Contents/MacOS/yubi-mcp`.

### Codex

```
codex mcp add yubi -- /Applications/Yubi.app/Contents/MacOS/yubi-mcp
```

*(If installed per-user, use `~/Applications/Yubi.app/Contents/MacOS/yubi-mcp`.)*

### Claude Desktop, Cursor and other MCP apps

Add a local MCP server with this command (or replace `/Applications` with `~/Applications` if installed per-user):

```json
{
  "mcpServers": {
    "yubi": { "command": "/Applications/Yubi.app/Contents/MacOS/yubi-mcp" }
  }
}
```

The first time an app connects, Yubi verifies the caller's and host app's code signatures, displays the verified bundle name or code-signing identifier (showing any self-reported MCP `clientInfo.name` only as unverified, and warning clearly if the caller is unsigned or a generic shell/interpreter), and asks whether it may use her. The answer is kept in memory only until Yubi quits, and you can revoke it sooner in her Settings.

## What Claude can do through Yubi

| Tool | What it does |
|---|---|
| `read_screen` | Reads the window in front as a numbered outline of its controls |
| `click` | Presses a button, link, tab or menu item |
| `type_text` | Types into a field |
| `press_key` | Presses Return, Tab, Escape, the arrows and a few more |
| `scroll` | Scrolls the window or brings an element into view |
| `open_app` | Brings an app to the front, launching it if needed |
| `open_url` | Opens a web page in your default browser |
| `wait` | Waits for a page to load, then reads again |
| `merge_pdfs` | Merges the PDFs selected in Finder into one new file |

## You stay in charge

- Every click, every bit of typing, every Return, Enter, Space or Delete, and every web address waits for your own yes on Yubi's card, which shows the real resolved control, text, or URL. Claude cannot say yes for you, and confirmation buttons do not bind the Enter key.
- If you have not let Yubi click for you, she points at the control and waits for you to click it yourself.
- Text with line breaks is never typed through Yubi, since a line break can send.
- What Yubi reads goes to the AI app you connected and its provider. It never passes through Yubi's server, and Yubi keeps only a note that a read happened, not the text.
- Yubi reads the accessibility text of the window, never a screenshot.
- Password managers and System Settings are never read.
- Only Yubi's own signed connector (`jp.intdesign.yubi-mcp`) can connect to her `0600` local socket, the connector verifies the socket peer is the signed Yubi app (`jp.intdesign.yubi`) and fails fast otherwise, and every caller is authorized per launch using its verified code signature (with explicit warnings for unsigned programs and generic shells/interpreters).
- Press Stop on her card and the AI app's session ends at once.

Privacy policy: [yubichan.ai/en/privacy](https://yubichan.ai/en/privacy/)

## License

The plugin files in this repository are MIT licensed. The Yubi app is a separate product of International Design LLC.
