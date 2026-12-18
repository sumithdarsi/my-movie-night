# My Movie Night

A personal, dark cinematic movie-night homepage for Sumith, presented by Sweety.

Built as a single self-contained HTML file — no build step, no dependencies. Open `index.html` in any browser.

## What's inside

- A centred hero with a "Surprise me" / "Tonight's pick" randomiser
- A horizontally scrolling top-10 ranked poster row with huge outlined numerals
- Live search as you type, plus genre and mood filters
- Sorting by match, year, or title
- Tap-to-preview panels with artwork, metadata, and synopsis
- A watchlist with its own view, and a recently viewed row (for the current visit)
- A live clock and date in the header

All titles and artwork are original.

## Add your own movie links

1. Open `index.html` and find the clearly marked `MOVIES` list near the top of the script (`EDIT YOUR MOVIES HERE`).
2. For each film, paste your movie or trailer URL into its empty link field, for example:
   `link:"https://example.com/your-movie-link"`
3. Save the file. That film's **Watch** button will now open your link in a new tab. Leave `link:""` empty and the button shows a friendly "Add your link" state instead.

You can also change any title, year, genre, mood, or match score in the same list.

## Put it live with GitHub Pages

Once `index.html` is pushed to this repository:

1. On GitHub, open the repository's **Settings → Pages**.
2. Under "Build and deployment", choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
3. After a minute or two, your site will be live at `https://sumithdarsi.github.io/my-movie-night/`.
