# Build plan

Each stage ends with something you can open and try.

## Stage 1: Cards that play

React app with the card grid, one shared player, and the six visualizers from
the mockup, using a few sample beats.

- **Done when:** pressing play moves that card and stops any other, on desktop and phone.
- **You learn:** components, props, state, TypeScript types, canvas, Web Audio.

## Stage 2: Private upload

Worker, database, file storage, sign-in and the upload page.

1. You sign in with one long passphrase. There is no sign-up, so nobody else can get an account.
2. You drop in an MP3. The browser reads its length and takes the title from the file name.
3. The Worker checks it is you, checks the file really is an MP3, and stores it.
4. The beat gets the next visualizer in rotation and appears first on the site.

- **Done when:** an upload shows at the top, and signed-out upload and remove requests are refused by tests.
- **You learn:** APIs, databases, file storage, sessions, why security lives on the server.

## Stage 3: Online

Deploy to Cloudflare from your account.

- **Done when:** the link works on someone else's phone and an upload from yours appears on it.
- **You learn:** builds, deploys, environment secrets.

## Stage 4: MP4 export

An Export button beside each beat on the private page. It analyses the MP3,
draws every frame with the same visualizer code, and saves an MP4 with sound.
Desktop Chrome first.

- **Done when:** a full-length beat exports at 1920x1080 with sound in sync and is accepted by YouTube.
- **You learn:** how video files work, and running heavy work without freezing the page.

## Data

One table, `beats`: `id`, `title`, `file_key`, `duration_seconds`,
`visualizer`, `created_at`. The site sorts by `created_at`, newest first.

## Known limits

- Anyone who can play a beat can also save it with some effort, as on any site.
  A voice tag in the MP3 is the practical protection.
- Uploads are limited to 100 MB on Cloudflare's free plan.
- Browser support for writing MP4 sound varies, which is why export starts with Chrome.

## Open

- Producer name
- Cloudflare account, needed at stage 3
