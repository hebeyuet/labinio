# Labinio · The Film: website

The official site for **Labinio**, an NYU Tisch MPS Virtual Production thesis film by Labinio Production.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole website (layout, styles and animations in one file) |
| `img/` | Logos, paper texture, crew photos and the group photo |
| `.nojekyll` | Tells GitHub to serve the files as they are (hidden on Mac. It's fine if it doesn't upload) |

## Put it online with GitHub Pages (free)

1. **Make a GitHub account** at github.com, or sign in. A clean option is an account named `labinio-production`.
2. **Create a new repository.** Click **+** (top right), then **New repository**.
   - Name it `labinio-production.github.io` (your exact username + `.github.io`). Your site will then live at **https://labinio-production.github.io**.
   - Any other name works too. The address becomes `https://USERNAME.github.io/REPO-NAME/`.
   - Set it to **Public** and click **Create repository**.
3. **Upload the files.** On the new repo page click **uploading an existing file**. Drag in `index.html` and the whole `img` folder. Click **Commit changes**.
4. **Turn on Pages.** Go to **Settings**, then **Pages** (left menu).
   - Under *Build and deployment*, choose Source **Deploy from a branch**.
   - Pick Branch **main** and folder **/ (root)**, then click **Save**.
5. **Wait 1–2 minutes**, then refresh the Pages screen. It will show *"Your site is live at …"*.

## After it's live

- **Live address:** https://hebeyuet.github.io/labinio/ (link previews are already set to this address).
- **Making changes.** Open a file on GitHub, click the pencil icon, edit, then click **Commit changes**. To replace an image, upload a new file with the same name. The site updates in about a minute.
- **Instagram / TikTok bio.** Paste the site address in your bio link.

## Adding the studio tour video later

1. Export the video as an MP4, ideally **under 25 MB** (that's GitHub's limit for drag-and-drop uploads).
2. Upload it to the `img` folder as `tour.mp4`.
3. In `index.html`, search for `TOUR VIDEO`. Follow the note there: replace the placeholder with
   `<video src="img/tour.mp4" controls playsinline poster="img/tour1.jpg"></video>`

## Still to connect

- **Fundraiser:** in `index.html`, search for `fundraiser: ""` and paste the campaign link between the quotes.
- **Mailing list (Kit):** once the Kit form exists, its HTML code can be added to the Get Involved section.

## Optional: your own domain

If you buy a domain (for example `labiniofilm.com`), go to **Settings**, then **Pages**, then **Custom domain**, and follow GitHub's instructions to point the domain at the site.
