# Lettership Playbooks: notes for Claude

Short guides for Lettership writers, written by Ernst-Jan Pfauth in the first person. Dutch is the root locale (`src/content/docs/`), English lives in `src/content/docs/en/` under the same file names. See `README.md` for the build.

## Structure of a playbook

- Open with an "In het kort" / "In short" callout (`> [!tip]`): four to six lines with the gist.
- Ernst-Jan's own experience goes in `> [!example] Zo doe ik het` / `How I do it` callouts. Another writer is only named as an example with their permission.
- Link to the existing guides with relative links and anchors (`../instellingen/mail/#welkomstmail`, `../instellingen/mail/#welcome-email`) rather than explaining again what they cover.
- Every new page needs an entry in the sidebar in `astro.config.mjs`, or nobody finds it.
- Build (`npm run build`) and check the links and anchors in both languages before opening a pull request. Merging to `main` deploys straight to playbooks.lettership.com, so changes go through a branch and a pull request that Ernst-Jan merges.

## Words: letter and publication

Since 11 November 2026, one piece on Lettership is a **brief** / **letter** and a writer's whole is a **publicatie** / **publication**, as in the writer dashboard. The playbooks are about the product, so they follow the same words; otherwise it reads as if they describe something different.

- Use **"nieuwsbrief" / "newsletter"** only for the medium, set against something else: "moving followers from social media to your newsletter", "my newsletter *Intentioneel Leven*". When the sentence is about what someone does on Lettership, write publication or letter: "subscribe to your publication", "your letters land in their inbox", "mention it in every regular letter".
- No "editie" / "edition", "artikel" / "article" or "post" for one piece. "Mail" / "email" only for the carrier and system emails (welcome email, test email).
- Decide per sentence what is meant, and rewrite the sentence if the new word doesn't fit ("als een gewone brief", not "als gewone brief").

## Screenshots

The pages are mostly read on retina screens, and images are stretched to the column width (about 720 points, so about 1,440 pixels on retina). Images that are too small or too tall look soft and restless.

- **Always 2x (retina).** The existing screenshots are 2,940 pixels wide; a crop should be at least about 1,200 pixels wide. If the screen captures at 1x, set the page to 2x with CSS first (`document.documentElement.style.zoom = 2`, or `zoom` on the element holding the email) and then crop.
- **Crop to what the text shows, not the whole screen.** Show a letter from its beginning (wordmark, title, first lines), not in full.
- **Landscape over portrait.** A portrait crop of a letter quickly becomes more than a screen tall on the page. Keep the height about equal to the width or lower.
- **No mouse pointer, floating buttons or mail client chrome**, unless they explain something (such as the link icon next to a heading).
- **Number new images on** in `src/assets/playbooks/` (the latest series starts at 60). Language-neutral images serve both languages; images of the interface get an English version in `src/assets/playbooks/en/`.
