# Mihaitzuuu site

Run `npm start` from the repository root, then open http://localhost:3000. No install step is needed. Node.js 18+ is required. Deploy to a Node.js host; GitHub Pages cannot run the server.

## Updating content

- Add `.png` images to `gallery/`. They appear automatically. Descriptive file names become captions.
- Edit `data/warps.json` for warp descriptions, rules, and items. Warp rules, items, and layout reflect information supplied by Mihaitzuuu and marked **Last updated 25 June 2026**. Check current details in game before relying on them. Rental items are grouped by category; `owned: false` is shown red. The item snapshot may change.
- Add guide objects to `data/guides.json`: `{"id":"example","title":"Example guide","summary":"Short summary","body":["Paragraph one","Paragraph two"]}`. IDs should use lowercase letters, digits, and hyphens.
- Add giveaway objects to `data/giveaways.json`: `{"id":"example","title":"Example giveaway","sponsor":"Name","endDate":"2027-01-15T18:00:00Z","server":"Cherry","requirements":["Requirement"],"details":"Other details"}`. `server` is one of Cherry, Spirit, Lotus, Tulip. Only entries with a future `endDate` appear. They are sorted by end date, latest ending first.
- The giveaway Done button saves only in that visitor's browser (localStorage). It does not enter them in a giveaway or report completion to anyone.
- The book-and-quill text on warp pages is a proposed template. Visitors should message Mihaitzuuu in game and sign their own book; he can provide a signed copy on request.
- To use a local skin image, add `skin.png` to this folder. The site otherwise uses a third-party render from mc-heads.net and links to NameMC.

The Discord archive is never loaded by the site.
