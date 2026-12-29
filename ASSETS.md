# Hosting and image guide

## Put it online with GitHub Pages
GitHub's website takes up to 100 files at a time, so the site goes up in three drags.

1. Create a public repository. Name it `<your-username>.github.io` for a root address, or anything else for a sub-address.
2. Unzip the download and open the folder. In GitHub choose Add file, then Upload files.
   - First drag: `index.html`, `ASSETS.md` and the `assets` folder. Wait for the list to finish, then commit.
   - Second drag: the `assets-2` folder. Commit.
   - Third drag: the `assets-3` folder. Commit.
3. Open Settings, then Pages. Set Source to "Deploy from a branch", Branch to `main` and folder to `/ (root)`, then save.
4. The site is live in a minute or two. Every path is relative, so both kinds of address work.

If images are missing online, check that the repository shows `index.html`, `assets`, `assets-2` and `assets-3` side by side at the top level.

To preview on your computer, open the folder in VS Code and use Live Server.

## What is in place
| Folder | Contents | Size on file |
|---|---|---|
| `assets/bop` | 29 screens, 10 slides, 23 boards | 780, 2160 and 1440 px wide |
| `assets-2/polycare` | The walk-in film with a lighter `-small` copy for phones, the farm photo, and ten seconds of the prototype | 1280 x 720, 854 x 480, 1920 x 842 |
| `assets/polycare` | 12 desktop, 6 mobile, 2 research images | 848 to 2429 px wide |
| `assets/index` | Covers for the project list | 1200 x 900 |
| `assets-2/tuborg` | 4 renders, captured from your Framer page | 1342 and 2338 px wide |
| `assets-2/teenage-engineering` | 20 pages from the PDF, 6 mockups captured from Behance | 1131 and about 1260 px wide |
| `assets-2/formade` | 10 boards you attached, 1 captured from Behance (`tagline`) | 2200 and 1452 px wide |
| `assets-2/google-pay` | 19 slides from the PDF | 1760 px wide |
| `scene-*` files in `formade` and `google-pay` | Lighter copies used inside the 3D scenes | 1200 px wide |
| `assets-3/nom-now` | 40 pages, 5 boxes, the logo, 1 preview sheet | 1700 and 1000 px wide |
| `assets-3/indian-royal-cheese` | 13 pages, crest, can, banner | 1700 and up to 1273 px wide |
| `assets-3/bombers` | 18 pages, 8 posts, old and new logo | 1700, 700 and 1000 px wide |

To replace an image, keep the same file name and shape. A missing file shows a labelled slot in the page instead of breaking it.

## The 3D scenes
Each project has one `<section class="s3">`. In that tag, `--len` sets how much scrolling the scene takes (2.5 means two and a half screens), `--bg` and `--fg` set its colours, and `data-names` holds the captions. The movement for each scene is in the `KIND` list in the script at the end of `index.html`.
Visitors can scroll, drag, swipe, use the arrow buttons or press the left and right arrow keys. Anyone with "reduce motion" turned on gets plain image grids instead.

## Worth replacing when you have the originals
- [ ] **Polycare prototype clip.** To swap it, save a new recording over `assets-2/polycare/prototype-10s.mp4`: MP4 (H.264), 1920 px wide, no sound needed.
- [ ] **Tuborg renders.** At least 2400 px wide.
- [ ] **Teenage Engineering mockups.** The six Behance images, 2400 px wide.
- [ ] **Bombers posts.** 1080 px wide or more.

## Export settings
| Source | Setting |
|---|---|
| Figma screens | PNG at 2x. Use 3x for small details such as icons or a single component |
| Figma long boards | PNG at 2x if you want sharper text when zoomed. Stay under 16,383 px tall, the WebP limit |
| Polycare screens | The images on the FigJam board are only 1536 px wide. Export from the original file if you have a larger one |
| InDesign | JPG, maximum quality, 200 to 300 ppi, sRGB |
| Photos and mockups | 2400 px on the long side, sRGB |
| Web format | WebP at quality 85 to 90 (squoosh.app). Aim for under 400 KB per image |

## If you only have a small image
1. Look for the original first. Enlarging never brings back lost detail.
2. Enlarge at most 2x with Photoshop (Preserve Details 2.0), Topaz Gigapixel or Upscayl, which is free.
3. Never enlarge screenshots with small text. Export them again.
4. Check the result with "Actual size" in the site's image viewer.
