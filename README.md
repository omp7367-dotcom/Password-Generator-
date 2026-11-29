# Password Generator

A small, dependency-free password generator that runs entirely in the browser.

## Features

- Length from 4 to 64 characters
- Toggle uppercase, lowercase, numbers, and special characters
- Option to exclude look-alike characters (`0 O l 1 I |`)
- Guarantees at least one character from every selected type
- Strength meter based on estimated entropy
- One-click copy
- Light and dark themes follow your system setting

## Security notes

- Uses `crypto.getRandomValues` (a cryptographically secure source), not `Math.random`.
- Avoids modulo bias when picking characters.
- Everything runs locally. No network requests, no storage, no analytics.

## Run it

Open `index.html` in any modern browser. No build step.

## Host it on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## License

MIT. Add a `LICENSE` file if you want one in the repo.
