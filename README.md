# Luke Lehto — Mechanical Engineering Portfolio

Static portfolio site built for **GitHub Pages** (`https://<your-username>.github.io`).

## Files
- `index.html` — Main portfolio page
- `styles.css` — Styling matching the resume PDF color palette
- `Luke_Lehto_ME_Internship_Resume_2027.pdf` — Resume download linked from the header, hero, and contact section
- `images/` — Folder for real photos of your projects (optional)

## How to Add Real Project Photos
1. Drop your photos into the `images/` folder:
   - `images/bike-computer.jpg`
   - `images/cnc-aluminum.jpg`
   - `images/steel-deck.jpg`
2. In `index.html`, uncomment the `<img ...>` line inside each `.project-media` div and remove the `<svg>...</svg>` schematic + `.media-caption` if you want the photo to fill the card.

## Publishing on GitHub Pages (No Command Line Needed)
1. Create a public GitHub repository named `<your-username>.github.io`.
2. Click **Add file → Upload files** and drag in `index.html`, `styles.css`, `Luke_Lehto_ME_Internship_Resume_2027.pdf`, and the `images/` folder.
3. Click **Commit changes**.
4. Go to **Settings → Pages**, make sure Source is **Deploy from a branch** → **main** / **(root)**, and click **Save**.
5. Wait ~1–2 minutes and visit `https://<your-username>.github.io`.
