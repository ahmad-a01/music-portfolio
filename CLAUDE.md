# Music portfolio

A one-page site where a music producer shows their beats. Visitors press play
and watch a visualizer. Only the owner can upload.

**Status: planning done, build not started.** The plan is in `docs/PLAN.md`.
The agreed look and behaviour is `docs/mockup.html` (open it in a browser).

## Scope: keep it as simple as possible

The site has:

- the producer's name and a grid of beat cards, newest first
- a music visualizer in every card, moving only while that beat plays
- a private page where the owner uploads an MP3 (it goes to the top) or removes one
- MP4 export of a beat with its visualizer, on the private page only

It does not have a hero, call-to-action buttons, an about or contact section,
visitor accounts, comments, or a shop. Do not add these unless the owner asks.

## Planned stack

| Part | Choice |
|---|---|
| Frontend | React, TypeScript (strict), Vite, Tailwind CSS |
| Visualizers | Canvas 2D and the Web Audio API |
| Server | Cloudflare Worker with Hono |
| MP3 files | Cloudflare R2 |
| Beat list | Cloudflare D1 (SQLite), one `beats` table |
| MP4 export | WebCodecs through Mediabunny, in the owner's browser |
| Tests | Vitest, and Playwright for playing and uploading |

Commands go here once the project is scaffolded.

## Rules for the code

- **Security is on the server.** Every route that changes data checks the
  owner's session in the Worker. Hiding a button is not protection. Each of
  these routes has a test proving that a signed-out request gets a 401.
- **Visualizers are pure drawing functions** of `(ctx, size, levels, time)`.
  They never read the audio player or the clock. The same function then draws
  both the live card and each frame of the MP4.
- One beat plays at a time, through one shared audio element.
- Only the playing card animates. Nothing autoplays.
- Works at 360px wide and with a keyboard. Respects reduced motion.
- Never commit secrets. Local ones go in `.dev.vars`, which is git-ignored.
- Prefer less code and fewer dependencies. Explain any new dependency in
  `docs/DECISIONS.md`.

## Look

Night-drive cyberpunk. Ground `#07130f`, text `#e4fff2`, hot pink `#ff4b86`,
mint `#7dffd6`, pale pink `#ffd0de`, deep green `#0f4a3c`. Unbounded for names,
Sora for everything else. The newest beat gets the wide card.

## Documentation is part of the work

The owner is building this to learn how modern frontend tools work. From the
first build commit, update these in the same commit as the code:

- `docs/PROGRESS.md`: what was done, what works, what is next
- `docs/DECISIONS.md`: each choice, the alternatives, and why
- `docs/LEARNING.md`: the concept behind each stage in plain English, pointing
  at real files in this repo, with one small thing to try changing

Pause at the end of each stage so the owner can try it before the next begins.
