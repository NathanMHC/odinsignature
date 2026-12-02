# Odin email signature

The official Odin email signature: the dark **Slither** design, where two dragons slither into the Odin logo. This repository hosts the signature builder and every image the signature uses.

- **Signature builder:** https://nathanmhc.github.io/odinsignature/
- **Images (what signatures link to):** https://cdn.jsdelivr.net/gh/NathanMHC/odinsignature@584e71dc434c605881dc805958c7e738df97ec4a/assets/

## For staff: set up your signature (2 minutes)

1. Open the builder link above.
2. Type your **full name** and **job title**. Add a **mobile** only if you have a work mobile.
3. Check the preview, then click **Copy signature for Gmail**.
4. In Gmail, open **Settings → See all settings → General → Signature**, click **Create new**, name it "Odin" and paste.
5. Under **Signature defaults**, choose "Odin" for new emails and for replies, then click **Save changes** at the bottom of the page.
6. Send yourself a test email.

Everything else (main number, address, website, social links, logo playback) is already set up. It sits in the closed sections of the builder and doesn't need changing.

## Final spec

**Logo animation**

| | |
|---|---|
| File | `assets/logo/slither-dark-3plays.gif` |
| Pixel size | 328 × 408 px (double resolution), displayed at 164 × 204 px so it stays sharp on phones, tablets and retina screens |
| File size | 99,715 bytes (just under 100 KB) |
| Length | 6 seconds a play, at 16.7 frames a second |
| Plays | 3 times (about 18 seconds), then stops on the finished logo |
| Sequence | Emblem clears, dragons slither into shape behind a crisp icy-steel band with a glow at their heads (about 0.3–3.4 s), finished logo holds (about 3.4–6 s) |
| First and last frame | The finished logo, so apps that don't animate (Outlook for Windows) show it |
| Colours | 20, hand-built: Odin Grey #333332, logo cream #f4f3ea (matches the master logo), 12 evenly spaced edge shades for crisp anti-aliasing, 3 icy-steel tones, 3 glow tones |
| Compression | Custom lossy GIF encoder: mid-animation pixels may use a near-identical shade; first and final frames are exact |
| Other versions | `slither-dark-loop.gif` loops forever; `slither-dark-static.png` (23 KB, 328 × 408, pixel-exact) is a still logo |

**Icons:** `assets/icons/dark/`, 44 × 44 px transparent PNGs in Odin Blue #b0d1e3, shown at 16 px (contact) and 22 px (social). Each icon also carries a dark Odin Grey background drawn as a CSS gradient. That keeps the icons on dark tiles if the Gmail iPhone app flips the card light in dark mode, and the transparent file stops the Gmail Android app turning small solid icons into white boxes. About 0.4–1 KB each.

**Signature:** a table layout with inline styles in Arial. It's about 441 × 244 px with typical details, about 4,800 characters (Gmail's limit is 10,000), and about 103 KB to download in total.

| Element | Colour |
|---|---|
| Background | #333332 |
| Name and contact text | #f4f3ea (same as the logo) |
| Job title | #bdbcb6 |
| Divider lines | #565553 |
| Icons | #b0d1e3 |
| Logo | #f4f3ea |

## Compatibility (tested)

- **Animates:** Gmail (web, iPhone, Android), Apple Mail (Mac, iPhone, iPad), Outlook for Mac, Outlook mobile, Outlook on the web and the new Outlook for Windows, Yahoo, Samsung Email.
- **Classic Outlook for Windows:** shows the finished logo and square corners. Everything else is the same.
- **Phones and tablets:** checked from iPhone SE to iPad Pro. Mail apps shrink the signature to fit narrow screens. The address stays on one line, and icon spacing can't collapse.
- **Dark mode:** stays dark in system dark mode, Android auto-dark and Outlook dark mode. The Gmail iPhone app's full colour flip turns the card light grey, but it stays readable, with the logo and icons as matching dark tiles.
- **Accessibility:** text contrast is 11.2:1 and 6.6:1 (WCAG AA is 4.5:1). Screen readers read the name, title, numbers and link names, and treat the layout tables as layout. The layout holds with Windows high contrast and larger minimum font sizes.
- **Images blocked:** text and links still work; "Odin" shows in place of the logo.
- **Special characters:** names and titles can include &, apostrophes, quotes, accents, dashes, ©, ™ and < >.

## For admins

**Adding LinkedIn or TikTok:** in the builder, open *Company details and social links* and fill in the LinkedIn page address or TikTok handle. The icon appears automatically, and blank fields stay hidden. thisisodin.com links to `tiktok.com/@odinicebaths`. To turn either on for everyone, set its default value in `index.html` (the `li` and `tiktok` inputs).

**Changing the number, address or links for everyone:** edit the default `value` of the matching input in `index.html`, commit and push to `main` and `gh-pages`. Staff then re-copy their signature.

**Changing an image:** commit the new file (keep the same name), then replace the commit ID in `HOSTS` in `index.html` (it appears in both the `cdn` and `github` addresses) with that commit, and push. The builder never remembers image addresses between visits (only a custom one), so everyone picks up the new version straight away. The preview uses the same addresses as the copied signature, and the line under it shows the logo version, so what staff see is what they get.

**Image hosting options:** jsDelivr (default, fastest) or GitHub direct (backup). Both are pinned to the same commit, so neither can ever serve an outdated logo.

**Why links are pinned to a commit:** jsDelivr serves the repository from servers worldwide. A commit-pinned address never changes, so it can be cached for a long time, which means near-instant loading. Signatures already sent keep working after any change, because they keep pointing at the commit they were made with. Never force-push or rewrite history, as that would break those links.

**Publishing:** GitHub Pages serves the builder from the `gh-pages` branch. Push every change to both branches:

```
git push origin main
git push origin main:gh-pages
```

## Files

| Path | What it is |
|---|---|
| `index.html` | The signature builder (one self-contained page) |
| `assets/logo/` | The Slither logo: `-3plays.gif` (used), `-loop.gif`, `-static.png` |
| `assets/icons/dark/` | phone, mobile, pin, web, instagram, facebook, linkedin, tiktok |
