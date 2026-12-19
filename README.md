# CyBear by Capital Cyber

CyBear is a Chrome extension that blocks fake Microsoft 365 sign in pages before you type your password. It comes from [Capital Cyber](https://capital-cyber.com/).

**CyBear by Capital Cyber is based on [Check by CyberDrain](https://github.com/CyberDrain/Check) (AGPL 3.0).** It keeps Check's detection engine and changes the name, look, wording and defaults. See `NOTICE` for the full credit.

## What it does

- Looks at every page that shows a Microsoft 365 style sign in form.
- If the page is not really Microsoft, CyBear blocks it and explains why.
- On the real Microsoft sign in page, CyBear shows a small "Real Microsoft sign in page" badge.

## Privacy

Detection runs inside your browser. CyBear does not send your browsing history, passwords, or anything you type to anyone. It does not track how you use it; clicks on links to our website are counted.

The only network request it makes on its own is a download of the public detection rules file:
`https://raw.githubusercontent.com/CyberDrain/Check/refs/heads/main/rules/detection-rules.json`.
If that download fails, the copy bundled in `rules/detection-rules.json` is used.

CIPP reporting and webhooks stay off unless the user or an administrator turns them on.

## Install for testing

1. Open `chrome://extensions` and turn on Developer mode.
2. Click Load unpacked and pick this folder.
3. Wait about 10 seconds so the rules can load.
4. Serve `test-pages/` locally (for example `bunx serve test-pages`) and open `phishing-basic.html`. CyBear should block it.
5. Open `https://login.microsoftonline.com`. CyBear should show the green badge and never block it.

Never test against a live phishing site and never type a real password into a test page.

## Package for the Chrome Web Store

```
bun scripts/package.ts
```

This writes `dist/cybear-by-capital-cyber-<version>.zip` with only the files the extension needs.

## License

GNU Affero General Public License 3.0. See `LICENSE` and `NOTICE`. The full source for every published version of CyBear is offered in this repository.
