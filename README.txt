TOOL MEDIA DOWNLOADER - website files

UPLOAD
Upload everything in this folder to your hosting, keeping the "assets" folder next to the HTML files.
To preview on a computer, unzip first, then open index.html. (Test the tools on the live https site too.)

BEFORE GOING LIVE
1. Open assets/config.js and put your support email: supportEmail: "you@yourdomain.com"
2. Read privacy.html, terms.html and disclaimer.html and adapt them to you and your country.
3. If you add ads or analytics, update the Privacy Policy.
4. Test AI background removal and MP3 export on the live site (they download code from the internet).

WHAT'S NEW
- 11 colour themes + a custom colour picker (palette button in the header).
- Emoji-style rotating globe in the hero (assets/globe.js).
- New logo and favicon.
- Every tool page now has: intro, steps, features, supported formats, example, FAQ, related tools and privacy info.
- Image Compressor: Auto format, target size in KB, safe handling of huge phone photos.
- Background Remover: AI mode falls back automatically to a better built-in remover (tap the photo to pick the background colour).

NEW TOOLS (5)
- Image Resizer, Image to PDF, QR Code Generator, Password Generator, Word Counter.
- Each has its own page (with intro, steps, features, formats, example, FAQ, related tools, privacy), a cover image,
  a card on the home page ("Trending tools") and on All Tools (new "Utilities" tab), and an entry in site search.
- QR and Password/Word tools need no downloads. Image to PDF loads pdf-lib from jsDelivr on first use.

UPDATE (round 3)
- Original logo and favicon restored; full favicon set added (favicon.ico, PNG sizes, apple-touch-icon, site.webmanifest).
- Hero background (aurora + moving network) now sits behind every page. Dark is the default; the toggle still switches to light.
- Tools are shown in one single list (no category tabs) on the home page and All Tools page.
- Tool cover pictures are animated (floating card, orbiting balls, twinkling dots, pulsing glow).

UPDATE (round 4)
- Realistic WebGL Earth in the hero (assets/globe.js). Devices without WebGL automatically get a simple flat globe.
- All 11 tools orbit the globe on 3 separate rings (assets/orbit.js; set data-ring 0-2 on each .otool): they pass behind and in front of the Earth, front tools show their names,
  and the orbit pauses while you point at a tool so it is easy to click.
- To add a tool to the orbit, add another <a class="otool"> inside <nav class="orbit"> in index.html.

LICENCE NOTE
AI background removal uses @imgly/background-removal, which is AGPL licensed. For a commercial or closed
website, read its licence or contact img.ly. "Plain colour" mode does not use it.
MP3 export uses lamejs (LGPL).
