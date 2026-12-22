# Spot Me a Coin

**The donation prompt that meets your users at the download.**

Spot Me a Coin is a tiny, dependency-free script for free-software download
pages. When a visitor clicks a download, a polished prompt appears first —
your Bitcoin, Ethereum and XRP addresses, a QR code for each, and a
copy-address button — with a **Continue to download** button that is always
visible. If the visitor closes the prompt, it politely shows once more
(configurable, see below), and the final close lets the download through.
Nobody is ever trapped, and nobody has to donate to get the file.

- One `<script>` tag. No server, no account, no sign-up.
- No tracking, no analytics, no network calls. The script never phones home.
- QR codes are generated in the visitor's browser from *your* addresses.
  The QR payload is exactly the address, character for character.
- Works on static pages, GitHub Pages, Vercel, Netlify, WordPress — anywhere
  you can add a script tag.

By [PeachTree Apps](https://peachtreeapps.dev) · Live at
[spotmeacoin.com](https://spotmeacoin.com) · MIT licence

## Install

Download `spotmeacoin.js` (or `spotmeacoin.min.js`), put it on your site,
and add two script tags before `</body>`:

```html
<script>
  window.SpotMeACoinConfig = {
    projectName: 'MyApp',
    coins: {
      btc: 'bc1qyourbitcoinaddress',
      eth: '0xYourEthereumAddress',
      xrp: 'rYourXrpAddress'
    },
    shows: 2
  };
</script>
<script src="/spotmeacoin.js"></script>
```

That's it. Download links on the page are now intercepted. By default the
prompt triggers on links that look like downloads: URLs containing
`releases/download/`, links with a `download` attribute, and links ending in
`.zip`, `.exe`, `.dmg`, `.pkg`, `.msi`, `.deb`, `.rpm`, `.AppImage`,
`.tar.gz`, `.tgz`, `.7z`, `.rar`, `.jar`, `.apk` or `.ipa`.

You can also call `SpotMeACoin.init({ ... })` yourself instead of setting
`window.SpotMeACoinConfig`.

## Why the prompt shows more than once

The first close is almost never a decision. People close pop-ups on reflex —
in under a second, before they've read a word. A prompt that vanishes on the
first reflex click was never really seen.

So Spot Me a Coin shows the prompt again after the first close. The second
showing is, for most visitors, the first one they actually *look* at. That's
the moment someone thinks "oh — sure, I can spare a little" instead of
clicking through on autopilot.

Two things never change, no matter how you configure it:

1. **Continue to download is always visible**, on every showing. One click
   and the file starts, donation or not.
2. **The final close always releases the download.** The prompt can ask,
   but it can never block.

## Choosing a show count

`shows` accepts 1–10. The default is **2**, and it's the setting we use on
our own products.

A word of guidance: past 2–3 showings you stop gaining donations and start
spending goodwill. Every extra showing is another moment your user has to
dismiss you before they can get the thing they came for — set it to 6, 7,
8, 9 or 10 and some of them will simply leave, and they'll remember your
download page as the annoying one. Two is the sweet spot: one reflex close,
one real look. It's your page and your call — just make it with open eyes.

## Configuration

| Option | Default | What it does |
| --- | --- | --- |
| `projectName` | `'this project'` | Your project's name, used in the prompt's title and text. |
| `coins` | `{}` | Your addresses. Keys `btc`, `eth`, `xrp` (others work too). Only the coins you configure are shown. |
| `shows` | `2` | How many times the prompt shows per download click, 1–10. |
| `byline` | `''` | Optional small line under the title, e.g. `'by PeachTree Apps'`. |
| `message` | built-in | Optional replacement for the prompt's main paragraph. |
| `accent` | `'#a3e635'` | Accent colour for the active tab, copy button and Continue button. |
| `selector` | `''` | CSS selector: only elements matching it are intercepted (links or buttons). |
| `match` | built-in | RegExp (or function `(href, el) => bool`) deciding which link URLs count as downloads. |

A coin can be a plain address string, or an object with a note:

```js
coins: {
  xrp: { address: 'rYourXrpAddress', note: 'No destination tag needed.' }
}
```

You can also mark any element explicitly with `data-spotmeacoin` — clicks on
it will show the prompt, and the element's own click action proceeds when
the prompt is done.

## How it behaves

- A download click is held (its default action and handlers are paused),
  the prompt appears, and on Continue — or on the final close — the original
  click is replayed exactly as if the prompt had never been there. The
  element's own `href`, `download` attribute, `target` and click handlers
  are all honoured.
- The × button, a click on the dimmed backdrop, and the Esc key all count
  as a close.
- Modifier clicks (Ctrl/Cmd/Shift/Alt) and non-left clicks are never
  intercepted, so "open in new tab" keeps working.
- All state is in memory for the current page view only. Nothing is stored,
  nothing is sent anywhere.

## Demo

Open `example.html` from this repo in a browser to see the prompt working
on a sample download page (swap the placeholder addresses for your own).

## Credits

Spot Me a Coin is built and maintained by
[PeachTree Apps](https://peachtreeapps.dev). It generalises the donation
prompt running on our own products — ProxyForge, Convergence, Blacklight
and EA2Py.

QR generation is bundled from
[QR Code Generator for JavaScript](https://github.com/kazuhikoarase/qrcode-generator)
by Kazuhiko Arase (MIT). "QR Code" is a registered trademark of DENSO WAVE
INCORPORATED.

## Licence

MIT — see [LICENSE](LICENSE). Use it anywhere, including commercially.
If it helps your project earn donations, a mention is appreciated but not
required.
