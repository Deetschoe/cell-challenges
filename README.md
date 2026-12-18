# Cell Challenges

The website for **Cell Challenges**, an independent nonprofit project (status in process).

Cell Challenges tests AI predictions about human cells fairly: predictions go in before the experiment runs, real lab results decide, and all the data is made public. Challenge 1 opens in spring 2027 on 3D human organoids (exact first tissue pending final scientific review).

VrtlBio is a separate company. It gets no early or exclusive access to data or results.

Live at [cellchallenges.com](https://cellchallenges.com).

## The site

One static page: plain HTML and CSS, with no build step, no trackers and no cookies.

```
index.html          the page
assets/style.css    styles
assets/img/         photos and the Pineabur drawing
assets/og.html      source for the link-preview image (og.png)
screenshots/        previews, not deployed
```

To preview it locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

Deploys on Vercel from `main`.

## Credits

- Human cells photo: ZEISS Microscopy, CC BY 2.0, cropped.
- Intestinal organoid photo: Meritxell Huch, CC BY 4.0.
- Pineabur drawing: our own, hand-drawn.
- Fonts: Newsreader and IBM Plex Sans, under the SIL Open Font License.
