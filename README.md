# The Last Light: Nuclear Apocalypse by Ear

A self-narrating audiobook web app for Ahsan Ali. About 22,000 words (around 2 hours 10 minutes at normal speed) in 14 chapters, with three voices: Colonel Andrew Fordyce (an invented Edinburgh veteran writing in 1750), the Reader (summaries of real books and films), and Work Mate's commentary.

Live: https://ahsantheman55-blip.github.io/the-last-light/

- One self-contained HTML file plus a small offline service worker (sw.js).
- Speech engine from the Narration App: sentences split into pieces of at most 200 characters, one utterance at a time, strong references, stale callbacks ignored, stall watchdog, first speech inside the Play tap, pause by cancel and resume from the last word.
- Ambient sounds are synthesised with Web Audio (no recordings, no licences needed, no voices), ducked under speech, off by default.
- Source (content, template, build script, tests) is kept outside this repo.

Built by Work Mate, November 2026.
