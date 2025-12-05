# Ship Button

A tiny, playful web app that helps you practice the **habit of shipping**. It doesn’t deploy any real code – it just tracks your personal "ships".

## What this repo is

- Pure **HTML/CSS/JS**, no backend, no build step required.
- Single page app with:
  - A large **Ship** button
  - Random **SUCCESS / FAIL** result on each click
  - Short **"Shipping…"** animation (about 1–2 seconds)
  - A **Shipping Log** (last 10 events, newest first)
  - Stats for **total ships**, **success rate**, and **current daily streak**

## Running the app

You have two simple options.

### Option 1: Open the file directly

1. Open this folder in your file manager.
2. Double-click `index.html` (or open it from your browser’s "Open File" menu).
3. You’re done – no dependencies, no tools required.

### Option 2: Serve it from a tiny dev server

If you prefer a local URL (e.g. `http://localhost:3000`):

```bash
# from the repo root
npx serve .        # or any static file server you like
# or, if you have Python installed
python3 -m http.server 8000
```

Then open the printed URL in your browser.

## Using the Ship Button

Each click on **Ship**:

- Shows `Shipping…` with a brief pulsing animation.
- Randomly returns **SUCCESS** or **FAIL** (50/50 by default).
- Appends the result and timestamp to the **Shipping Log**.
- Keeps only the **last 10 events** in memory.
- Updates stats:
  - **Total ships** – how many times you’ve clicked.
  - **Success rate** – percentage of successes vs all attempts.
  - **Current streak** – how many **consecutive days** (including today) had at least one ship.

Messages:

- On success: `Shipped successfully.`
- On failure: `Ship now… or be shipped.`

Nothing real is deployed – this is about mindset, not CI/CD.

## Treating this like a real repo

Initialize Git in this folder:

```bash
git init
git add index.html README.md
git commit -m "Add Ship Button app"
```

Then create a new repo on GitHub and follow its instructions, for example:

```bash
git remote add origin git@github.com:<your-username>/ship-button.git
git push -u origin main
```

Now you have a "real" repo you can clone, branch from, open pull requests on, etc.

## Where to tweak behavior

Open `index.html` and scroll to the `<script>` near the bottom.

You can change:

- **Animation duration** – via `SHIPPING_DELAY_MS` (milliseconds).
- **Success probability** – the line `Math.random() < 0.5` (e.g. change to `0.7` for 70% success).
- **Max log size** – the `if (events.length > 10)` block.

Everything is intentionally small and easy to modify so you can experiment quickly.
