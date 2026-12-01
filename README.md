# Odin email signatures

The chosen design is **slither**, dark version only, in dark or white. The builder only offers slither; the frost and branding-iron logos stay in `assets/logo/` for reference.

Image hosting for the Odin email signatures, plus the signature builder.

- **Signature builder:** https://nathanmhc.github.io/odinsignature/
- **Images (fastest, via the jsDelivr CDN):** https://cdn.jsdelivr.net/gh/NathanMHC/odinsignature@6dedbdc68cd990cf1f1197f71816e75232240e39/assets/
- **Images (GitHub Pages):** https://nathanmhc.github.io/odinsignature/assets/

## Folders

| Folder | Contents |
|---|---|
| `assets/logo/` | The six shortlist logos: `slither`, `frost` and `brand` (branding iron), each in `dark` and `light` (white). Each comes as `-3plays.gif` (plays 3 times, then rests on the logo), `-loop.gif` (loops forever) and `-static.png` (still). |
| `assets/icons/dark/` | Odin Blue icons for dark signatures: phone, mobile, pin, web, instagram, facebook, linkedin, tiktok. |
| `assets/icons/light/` | Odin Grey versions of the same icons for white signatures. |

Every animated logo opens and ends on the finished logo, so email apps that don't play GIFs (such as Outlook for Windows) show the finished logo.

## Why jsDelivr

The builder links images through jsDelivr by default. It's a free global CDN that serves public GitHub repositories from servers close to each reader. Because the links are pinned to a fixed commit (`6dedbdc68cd990cf1f1197f71816e75232240e39`), they never change, so the CDN and email providers can cache them for a long time. That keeps load delay to a minimum.

**If you change an image:** commit it under a new file name or as a new commit, then update the commit ID in the builder's CDN address (`HOSTS.cdn` in `index.html`). Existing signatures keep loading the old commit's images, so they don't break.

## Using it

1. Open the builder link above.
2. Pick the animation, colour and playback, then type your name, job title and (optionally) mobile.
3. Click **Copy signature for Gmail**.
4. In Gmail: Settings → See all settings → General → Signature → Create new, paste, set it as the default for new emails and replies, then Save changes.

Don't rename or move files under `assets/`: signatures in use link to them by name.
