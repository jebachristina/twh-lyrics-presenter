# Tamil Worship Hub – Free Lyrics Presenter

Static presenter for public Tamil Worship Hub song posts. Lyrics are fetched live from the WordPress.com REST API; no lyric text is duplicated or stored by this app.

## Features
- Song list loaded from public WordPress posts.
- Direct song links by post ID (?post=25) or slug (?slug=anbu-kooruven-innum-adhigamai).
- Extracts stanza paragraphs after a Gutenberg heading containing “Lyrics” or “பாடல் வரிகள்”, stopping at the next heading.
- Full Screen, Presenter View, and Present from Beginning options.
- One stanza per slide, Previous/Next buttons, Left/Right arrow keys, and Esc to exit.
- Presenter View synchronises a separate projection window using BroadcastChannel.

## Deploy with GitHub Pages
1. Open repository Settings → Pages.
2. Select “Deploy from a branch”, branch main, folder /(root), then Save.
3. Wait for GitHub Pages to publish.

Expected URL: https://jebachristina.github.io/twh-lyrics-presenter/

## Direct links
- By ID: https://jebachristina.github.io/twh-lyrics-presenter/?post=25
- By slug: https://jebachristina.github.io/twh-lyrics-presenter/?slug=anbu-kooruven-innum-adhigamai

## WordPress button
In the WordPress editor, add a Gutenberg Buttons block and link it to the matching direct URL. Open in a new tab. This does not require a plugin or custom script on WordPress.com Free.

## Expected post structure
Use a Gutenberg heading such as “Lyrics · பாடல் வரிகள்”. Put each stanza in its own Paragraph block and use line breaks within the paragraph. The next heading (for example, “Keyboard chords”) ends extraction.

Only public published posts can be fetched. The current sample post may contain placeholder lyrics. Presenter View requires a modern browser, pop-ups enabled, and BroadcastChannel support. Full-screen behaviour depends on browser support and user interaction.
