# NovaVerse — The Living Encyclopaedia

An original, local-first worldbuilding and life-simulation-inspired archive. No dependencies, build tools, subscriptions, or API keys required.

## Open locally
Download `index.html` and open it in a modern desktop or mobile browser. If your browser does not support storage for local files, use GitHub Pages or another static host and import/export your JSON backups. The page itself works without internet.

## Publish on GitHub Pages
1. Push this repository to GitHub on the `main` branch. Keep private lore out of the source files if publishing publicly.
2. Open **Settings → Pages → Build and deployment** and choose **GitHub Actions** as the source.
3. The included workflow deploys `index.html` automatically whenever `main` changes.
4. Open the Pages URL shown in Settings after the workflow succeeds.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Features
- 25 encyclopaedia departments, 21 starter entries, 10 worlds (new concepts marked Draft).
- Search, category/canon filtering, sorting, editable records, connected entries, favourites.
- World atlas, character studio, timeline, relationship/family records, gallery, random idea generator, creator dashboard.
- Category-specific fields, illustration uploads (up to 1 MB each), JSON import/export.
- Responsive dark purple and gold theme.

## Data and limitations
This is a static browser app. Changes are saved to browser localStorage when supported. Storage is limited, and clearing browser data can erase your edits. Export JSON backups regularly; import replaces the current archive after confirmation. Data does not sync across devices or publish to GitHub automatically. The generator uses local random combinations, not generative AI. Relationships are linked records rather than an interactive family tree, and the atlas is a world collection rather than a geographical map. There is no login or live simulation yet. The starter archive is illustrative; you can change canon status and edit any entry.
