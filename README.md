# Shivkrupa Enterprises website (GitHub Pages)

## Deploy
1. Create a GitHub repository and upload **everything in this folder** (index.html, images, .nojekyll, 404.html) to the repository root.
2. Repository **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, Folder = `/ (root)`.
3. Wait about a minute. Your site appears at `https://<username>.github.io/<repository>/`.

## Replacing images (no code or path edits)
Upload a new image to the repository root with one of these names. Same name replaces the old one. Any of .jpg .jpeg .png .webp .avif works, so keep the name and use any extension, but use **lowercase** names:

| File name | Where it appears |
|---|---|
| `logo` | Hero panel and browser tab icon |
| `about` | About section photo |
| `project-residential` | Projects, large card |
| `project-commercial` | Projects, top card |
| `project-industrial` | Projects, top card |
| `project-array` | Projects, wide card |

If you upload a file with a different extension than the existing one, delete the old file so the browser finds the new one first.

## Business details
Edit the `CONFIG` block near the end of `index.html` (phone, email, address, map links, plans, subsidy note, form endpoint).
