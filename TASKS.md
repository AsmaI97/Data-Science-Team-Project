# Team Tasks — Art Analysis Project (Team Asimov)

Target: **22 artists x 10 paintings = 220 paintings** across 11 art movements.

---

## Important: Data Collection Strategy Change

We initially downloaded painting images manually from Google/WikiArt. We have now switched to **automated scraping** using the `artscraper` Python library, which scrapes directly from WikiArt's API.

Why the switch:
- Manual download doesn't capture metadata (artist, year, style, dimensions, gallery, etc.)
- The scraper saves both the image AND full metadata in a structured format automatically
- Each painting gets its own folder named by its WikiArt ID, containing `artwork.png` + `metadata.json`
- This is reproducible — anyone can re-run the scraper with the same URLs

**If you already collected paintings manually**, they need to be re-scraped using the library so we get the metadata. Your manual images can serve as a reference to pick which WikiArt URLs to scrape.

Library: https://github.com/sodascience/artscraper

---

## Setup (Everyone)

```bash
git pull
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

You'll need the WikiArt API key — ask Eyad for the `.wiki_api` file and place it in the `notebooks/` folder.

---

## Artist Coverage: 11 Movements x 2 Artists

| # | Movement | Artist 1 | Artist 2 |
|---|---|---|---|
| 1 | Renaissance | Leonardo da Vinci (Alaa) | Raphael (Alaa) |
| 2 | Baroque | Caravaggio (Eyad) | Rembrandt (Abdullah) |
| 3 | Romanticism | Eugene Delacroix (Eyad) | Casper David Friedrich (Eyad) |
| 4 | Realism | Gustave Courbet (Abdullah) | Jean-Francois Millet (Abdullah) |
| 5 | Impressionism | Claude Monet (Asma) | Pierre-Auguste Renoir (Asma) |
| 6 | Post-Impressionism | Vincent van Gogh (Eyad) | Paul Cezanne (Eyad) |
| 7 | Expressionism | Edvard Munch (Asma) | Ernst Ludwig Kirchner (Asma) |
| 8 | Cubism | Pablo Picasso (Asma) | Georges Braque (Alaa) |
| 9 | Surrealism | Salvador Dali (Alaa) | Rene Magritte (Alaa) |
| 10 | Abstract Expressionism | Jackson Pollock (Abdullah) | Willem de Kooning (Asma) |
| 11 | Pop Art | Roy Lichtenstein (Abdullah) | David Hockney (Abdullah) |

---

## Collection Status

### Asma (6 artists: 4 done, 2 remaining)

| Artist | Movement | Status |
|---|---|---|
| Claude Monet | Impressionism | Done |
| Pierre-Auguste Renoir | Impressionism | Done |
| Edvard Munch | Expressionism | Done |
| Ernst Ludwig Kirchner | Expressionism | Done |
| Pablo Picasso | Cubism | **TODO** |
| Willem de Kooning | Abstract Expressionism | **TODO** |

### Abdullah (6 artists: 5 done, 1 remaining)

| Artist | Movement | Status |
|---|---|---|
| Gustave Courbet | Realism | Done |
| Jean-Francois Millet | Realism | Done |
| Rembrandt | Baroque | Done |
| Jackson Pollock | Abstract Expressionism | Done |
| Roy Lichtenstein | Pop Art | Done |
| David Hockney | Pop Art | **TODO** |

### Alaa (5 artists: 2 done, 3 remaining)

| Artist | Movement | Status |
|---|---|---|
| Leonardo da Vinci | Renaissance | Done |
| Salvador Dali | Surrealism | Done |
| Raphael | Renaissance | **TODO** |
| Rene Magritte | Surrealism | **TODO** |
| Georges Braque | Cubism | **TODO** |

### Eyad (5 artists: 0 done, 5 remaining — also reviews all PRs)

| Artist | Movement | Status |
|---|---|---|
| Caravaggio | Baroque | **TODO** |
| Eugene Delacroix | Romanticism | **TODO** |
| Casper David Friedrich | Romanticism | **TODO** |
| Vincent van Gogh | Post-Impressionism | **TODO** |
| Paul Cezanne | Post-Impressionism | **TODO** |

---

## Blocked Artists (Replaced)

| Original Artist | Reason | Replacement |
|---|---|---|
| Michelangelo | Inappropriate paintings | Raphael |
| Mark Rothko | No specific artistic style (abstract color fields) | Willem de Kooning |
| Andy Warhol | Commercial/print art, not traditional painting | David Hockney |

---

## Part 1: Data Collection (Individual)

Each person scrapes their own assigned artists. 10 paintings per artist.

### How to Scrape

1. Browse your artist on WikiArt, copy 10 painting page URLs
2. Open `notebooks/01_data_collection.ipynb`, add a new cell:

```python
outputDirectory = "../data/raw"

my_links = [
    "https://www.wikiart.org/en/artist-name/painting-name",
    # ... 10 URLs per artist
]

with WikiArtScraper(output_dir=outputDirectory) as scraper:
    for url in my_links:
        scraper.load_link(url)
        scraper.save_image()
        scraper.save_metadata()
```

3. Verify: each painting gets a folder in `data/raw/{painting_id}/` with `artwork.png` + `metadata.json`
4. Tips: prioritize variety (different years, genres). The scraper has rate limiting built in.

---

## Part 2: Data Cleaning Pipeline — Pair Programming

**We are NOT running pre-written code.** The entire cleaning pipeline (`02_data_cleaning.ipynb`) must be written from scratch by the team, so everyone understands what every line does.

### How Pair Programming Works

We split into **2 pairs**. Each pair writes half of the pipeline cells from scratch:

- **Pair A (Eyad + Asma):** Cells 1–6 (setup through color space conversions)
- **Pair B (Alaa + Abdullah):** Cells 7–12 (varnish correction through save)

**During each cell:**
- One person is the **Driver** (types the code, shares their screen)
- The other is the **Navigator** (reads the spec below, thinks about edge cases, guides the driver)
- **Switch roles** between cells — the driver becomes navigator and vice versa

**After both pairs finish:**
- Each pair **presents** their cells to the other pair (5-10 min each)
- The other pair asks questions, suggests improvements
- Everyone merges into one complete notebook on main

This way all 4 members understand all 12 cells, but nobody has to write everything alone.

---

## Pipeline Specifications (What Each Cell Must Do)

The specs below describe WHAT each cell should accomplish and WHY. Your job is to figure out HOW to code it. Use `cv2`, `numpy`, `pandas`, `matplotlib`, `json`, and `pathlib`.

### Background: How Images Become Math

A digital image is already numbers. `cv2.imread()` returns a 3D numpy array of shape `(height, width, 3)`. Each element is an integer 0-255.

Example — Munch's "Anxiety" (600x461 pixels):

```
img.shape = (600, 461, 3)
```

That's 600 rows x 461 columns, each cell holds 3 values: [Red, Green, Blue]. A painting with 600x461 = 276,600 pixels is really 829,800 numbers. That's the raw mathematical data you'll work with.

**One pixel through all 3 color spaces:**

```
RGB:  [182, 94, 45]   -> "some brown-orange, hard to quantify"
HSV:  [11, 192, 182]  -> Hue=11 (orange-red), Saturation=192 (vivid), Value=182 (medium-bright)
LAB:  [114, 137, 167] -> Lightness=114 (medium), a=137 (slightly red), b=167 (strongly yellow)
```

The full chain:

```
artwork.png -> numpy array (829,800 numbers) -> 3 color spaces -> ~30 features per painting -> DataFrame -> insights
```

> **Learn — OpenCV / cv2:**
> - [OpenCV Course - Full Tutorial with Python (freeCodeCamp, 3h 41m)](https://www.youtube.com/watch?v=oXlwWbU8l2o) — covers reading images, transformations, color spaces, edge detection, and a capstone project. You don't need to watch all of it — skim the first hour for basics.

---

### PAIR A (Eyad + Asma): Cells 1–6

#### Cell 1: Setup and Imports

**What:** Import libraries, define constants and paths.

**Requirements:**
- Import: `cv2`, `numpy`, `pandas`, `matplotlib.pyplot`, `json`, `pathlib.Path`
- Define paths: `RAW_DIR = Path("../data/raw")`, `PROCESSED_DIR = Path("../data/processed")`
- Create processed directory if it doesn't exist
- Define the resize target constant: `TARGET_AREA = 512 * 512` (every painting gets ~262,144 pixels)

#### Cell 2: Load All Raw Data

**What:** Walk `data/raw/`, load every painting's image + metadata into a list of dicts.

**Requirements:**
- Iterate through each subfolder in `data/raw/`
- For each folder:
  - Load `metadata.json` using `json.load()` (NOT `pd.read_json` — it chokes on single-object JSON)
  - Load the image using `cv2.imread()`, then convert BGR to RGB using `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` — OpenCV loads in BGR order by default
  - Store as a dict: `{"id": folder_name, "metadata": {...}, "image": numpy_array, "errors": []}`
- Print a summary: painting ID, title, shape, status

**Known issue:** Files are named `.png` but are actually JPEG. `cv2.imread()` handles this automatically — it reads the file header, not the extension.

#### Cell 3: Validate / Handle Missing and Corrupted Data

**What:** Flag bad entries before processing. Keep them on record but exclude from the pipeline.

**Requirements:**
- If `cv2.imread()` returned `None` → image is corrupted or missing. Add to errors list.
- If `metadata.json` is missing or malformed → add to errors list (use try/except)
- If image is smaller than 100x100 pixels → flag as low resolution
- Split into `valid_paintings` (no errors) and `flagged_paintings` (has errors)
- Print: how many valid, how many flagged, what the issues are

> **Learn — Sanity checks:**
> - [Using Sanity Checks to Find Bad Data](https://www.youtube.com/watch?v=LTEAfPXR87A) — a sanity check is just a quick "does this look right?" test. For example: are there negative pixel values? Is an image 0x0? Is the year 3025? It catches obvious bugs before they snowball.

#### Cell 4: Standardize Image Format

**What:** Ensure every valid painting is 3-channel RGB `uint8`.

**Requirements:**
- If image is grayscale (2D array, `img.ndim == 2`): convert to 3-channel using `cv2.cvtColor(img, cv2.COLOR_GRAY2RGB)`
- If image has 4 channels (RGBA): drop the alpha channel `img[:, :, :3]`
- If dtype is not `uint8`: cast with `np.clip(img, 0, 255).astype(np.uint8)`
- Verify with assertions: shape has 3 dimensions, 3rd dimension is 3, dtype is uint8
- Print confirmation

#### Cell 5: Resize — Fair Pixel Count, No Warping

**What:** Scale every painting so total pixel count is ~262,144 (512x512), preserving aspect ratio exactly.

**Why this matters:** If we keep original sizes, a 2000x3000 painting has 20x more pixels than a 300x400 painting. When we count "how many yellow pixels does Van Gogh use?" the bigger painting dominates unfairly. By normalizing total pixel count, each painting has equal statistical weight.

**Why not just resize to 512x512?** That would WARP the image — a tall portrait would get squished horizontally. We preserve the painting's natural proportions.

**The formula:**

```
scale = sqrt(target_area / current_area)
new_width = int(original_width * scale)
new_height = int(original_height * scale)
```

This works because area scales as the square of linear dimensions. Taking the square root of the area ratio gives us the linear scale factor.

**Requirements:**
- Write a function `resize_by_area(img, target_area)` implementing the formula above
- Use `cv2.resize(img, (new_w, new_h), interpolation=cv2.INTER_AREA)` — `INTER_AREA` is best for downscaling (anti-aliased)
- Store original shape and resized shape in the painting dict
- Print each painting: original shape → new shape, actual area vs target area, % difference
- Verify: all paintings should be within 1% of the target area

> **Learn — Anti-aliasing and downscaling:**
> - [Anti Aliasing And Its Types Explained In Detail](https://www.youtube.com/watch?v=dSEkY58qtNg) — when you shrink an image, you're throwing away pixels. Naive shrinking creates jagged artifacts (aliasing). `INTER_AREA` averages pixel neighborhoods instead, producing smooth results. That's anti-aliasing.

**Example:** A portrait (600x461, area=276,600) becomes ~(584x448, area=261,632). A landscape (459x750, area=344,250) becomes ~(400x654, area=261,600). Both end up at ~262k pixels, neither is warped.

#### Cell 6: Color Space Conversions — RGB to HSV and CIELAB

**What:** Convert every resized image into HSV and CIELAB color spaces and store alongside the RGB array.

**Why we need 3 color spaces:**

- **RGB** — raw pixel values, what the screen displays. Hard to reason about "warm vs cool" because warmth is spread across all 3 channels.
- **HSV** — separates color (Hue), vividness (Saturation), and brightness (Value). Perfect for questions like: "what % of pixels are warm-toned?" → just check if H is in the warm range.
  - H ranges: 0-179 in OpenCV. Red=0, Yellow=30, Green=60, Cyan=90, Blue=120, Purple=150
  - S: 0=gray, 255=pure vivid color
  - V: 0=black, 255=full brightness
- **CIELAB** — perceptually uniform (equal numerical distance = equal perceived difference). L=lightness (0-255), a=green-red axis (128=neutral), b=blue-yellow axis (128=neutral).
  - Essential for varnish correction: yellowing is literally a shift in the `b` channel
  - Essential for Insight 16 (Innovation Curve): Euclidean distance in LAB = perceived color difference

> **Learn — Color spaces (RGB, HSV, CIELAB) and how humans perceive colors:**
> - [Color Spaces in Computer Vision — RGB, HSV and LAB (theory + code)](https://www.youtube.com/watch?v=MmBBVTniWFg) — the most relevant video: covers all 3 color spaces we use, with Python code
> - [What is CIELAB?](https://www.youtube.com/watch?v=BT2MZIccWW8) — short explainer on why LAB is "perceptually uniform" (equal math distance = equal eye distance)
> - [Color Spaces: sRGB, LAB and CIE XYZ — HTTP 203](https://www.youtube.com/watch?v=cGyLHxn16pE) — deeper dive into how human vision maps to math. Explains why RGB is bad for measuring "how different are two colors?"
>
> **Learn — Vividness and brightness:**
> HSV's S channel = vividness (saturation). S=0 is gray, S=255 is pure vivid color. V channel = brightness. These are explained in the first video above.
>
> **Learn — Euclidean distance:**
> - [Understand Euclidean Distance — 2 Minute Tutorial](https://www.youtube.com/watch?v=6N1ZQkndBAY) — it's just the Pythagorean theorem in N dimensions. We use it to measure "how far apart" two paintings are in color space.

**Requirements:**
- For each painting: `image_hsv = cv2.cvtColor(img, cv2.COLOR_RGB2HSV)`
- For each painting: `image_lab = cv2.cvtColor(img, cv2.COLOR_RGB2LAB)`
- Store as `p["image_hsv"]` and `p["image_lab"]`
- Verify shapes match the RGB image
- Print per painting: HSV H range, LAB L/a/b ranges (as a sanity check)

---

### PAIR B (Alaa + Abdullah): Cells 7–12

#### Cell 7: Varnish Correction — Non-Destructive

**What:** Compute correction factors for varnish yellowing in CIELAB space. **Never modify the original arrays.** Store factors in metadata; apply on-demand later.

**The problem:** Old oil paintings have yellowed varnish that shifts all colors toward yellow/brown. This affects our color analysis — a painting might look "warm" simply because of varnish, not because the artist chose warm colors.

> **Learn — Varnish in paintings (why it yellows and how restorers remove it):**
> - [Philip Mould — Removing 400-year-old yellowed varnish from a 1618 painting](https://www.youtube.com/watch?v=H2HR6DTfJWc) — watch the dramatic color reveal as centuries of yellow varnish are wiped away. This is exactly the shift we're correcting mathematically.
> - [Removing varnish and restoring an Old Oil Painting](https://www.youtube.com/watch?v=E8ybUEIRsPg) — longer restoration walkthrough showing the full process

**Method 1 — White Point Correction (for paintings with bright areas):**
- Find the brightest pixels: top 1% by L channel (L > 240)
- These "should" be white/near-white. Measure their average `a` and `b` values.
- The offset from neutral (128) is the varnish shift: `a_shift = mean_a_of_bright - 128`, `b_shift = mean_b_of_bright - 128`
- Works because: if the brightest areas aren't neutral, the whole painting is shifted

**Method 2 — Gray World Assumption (fallback for paintings without white):**
- Assumes the average color across the entire painting should be neutral gray
- Compute: `a_shift = mean_a_of_all_pixels - 128`, `b_shift = mean_b_of_all_pixels - 128`
- Works on any painting regardless of content

**Auto-selection:** If more than 1% of pixels have L > 240, use Method 1. Otherwise, use Method 2.

**Requirements:**
- Write a function `apply_varnish_correction(lab_img, a_shift, b_shift)` that returns a corrected copy:
  - `corrected[:,:,1] = clip(original_a - a_shift, 0, 255)`
  - `corrected[:,:,2] = clip(original_b - b_shift, 0, 255)`
- For each painting, compute and store: `p["varnish"] = {"method": ..., "a_shift": ..., "b_shift": ...}`
- **DO NOT modify** `p["image_lab"]` — the correction function is applied on-demand when needed
- Print per painting: method used, a_shift, b_shift

#### Cell 8: Visual Comparison — Before/After Varnish

**What:** Side-by-side plot for every painting: original vs varnish-corrected. Sanity check, not part of the processing pipeline.

**Requirements:**
- Use `plt.subplots(n_paintings, 2)` — one row per painting, 2 columns (original, corrected)
- For corrected: apply `apply_varnish_correction()` to the LAB image, then convert back to RGB with `cv2.cvtColor(corrected_lab, cv2.COLOR_LAB2RGB)`
- Annotate each corrected image with the correction factors (a_shift, b_shift)
- Title: painting name on each row

#### Cell 9: Normalize Pixel Values

**What:** Convert RGB images from 0-255 `uint8` to 0.0-1.0 `float32`.

**Why both:** Some analyses need integer 0-255 (histograms, color counts). Statistical models need 0-1 floats. We keep both.

**Requirements:**
- `p["image_normalized"] = p["image"].astype(np.float32) / 255.0`
- Quick sanity check: print dtype and min/max for one painting

#### Cell 10: Merge Image Data with Metadata into Master DataFrame

**What:** Build a `paintings_df` DataFrame with one row per painting. Metadata columns + processing info + path to `.npy` files on disk.

**Why not put pixel arrays in the DataFrame?** A single painting's RGB array is ~800KB as numpy. With 220 paintings that's ~170MB in memory. Keep arrays as `.npy` files on disk, reference them by path.

**Required columns:**

- `id` — painting ID (folder name)
- `title`, `artistName` — from metadata
- `completitionYear` — integer, from metadata
- `styles`, `genres`, `media` — lists, from metadata
- `sizeX`, `sizeY` — physical dimensions in cm, from metadata
- `physical_area` — sizeX * sizeY (cm²). Handle None/NaN when dimensions missing.
- `aspect_ratio` — sizeX / sizeY. Handle None/NaN.
- `period` — from metadata `period.title` (it's a nested dict, can be null)
- `galleries` — list, from metadata
- `original_shape` — tuple (H, W) before resize
- `resized_shape` — tuple (H, W) after resize
- `varnish_method` — "white_point" or "gray_world"
- `varnish_a_shift`, `varnish_b_shift` — the correction factors
- `image_path` — string path to the processed folder

#### Cell 11: Save to data/processed/

**What:** Write all processed data to disk.

**Requirements:**
- For each painting, create `data/processed/{id}/` folder
- Save 4 arrays: `image_rgb.npy`, `image_hsv.npy`, `image_lab.npy`, `image_normalized.npy` using `np.save()`
- Save enriched `metadata.json` — original metadata plus new fields: `resized_shape`, `varnish_correction`, `processing_notes`
- Save the master DataFrame: `paintings_df.to_pickle(PROCESSED_DIR / "paintings.pkl")`
- Print summary: how many paintings saved, what files were created

**Note:** Cells 10 and 11 can be combined into one cell if the pair prefers.

#### Cell 12: Verify Outputs

**What:** Reload processed data from disk and confirm everything is correct.

**Requirements:**
- Reload `paintings.pkl` and print shape/columns
- For 2-3 random paintings: load `.npy` files back, print shapes, display the image
- Load a processed `metadata.json` and confirm varnish fields exist
- Print final summary: total paintings processed, any issues

---

## Part 3: Feature Extraction + Insights — Pair Programming (03_insights.ipynb)

After the cleaning pipeline is done and merged, we re-pair for feature extraction and insights. The new pairs are:

**Pair A (Eyad + Abdullah):** Color features + Texture features + Insights 1, 3, 5, 8, 10, 14, 16, 17, 18 (9 insights)

**Pair B (Asma + Alaa):** Composition features + Dominant colors (K-means) + Side-by-side dashboard + Insights 2, 4, 6, 7, 9, 11, 12, 13, 15 (9 insights)

Each pair gets exactly 9 insights. Pair A has heavier feature extraction (color features have ~15 sub-metrics), while Pair B gets the dashboard + K-means clustering, so workload is balanced.

### Feature Functions to Implement

#### Pair A (Eyad + Abdullah): Color + Texture Features

**Color features** (from HSV/LAB arrays):
- Channel means and std (R, G, B, H, S, V, L, a, b)
- Warm pixel % — pixels where HSV H is in warm range (H <= 30 or H >= 150)
- Cool pixel % — the rest
- Warm/cool ratio
- Color entropy — Shannon entropy of the hue histogram (36 bins, range 0-180)

> **Learn — Shannon entropy:**
> - [Information Entropy — Khan Academy (7 min)](https://www.youtube.com/watch?v=2s3aJfRr9gE) — entropy measures "how unpredictable" a distribution is. A painting using every color equally has HIGH entropy (diverse). A painting that's 95% blue has LOW entropy (monotone). We compute it from the hue histogram.
> - [Intuitively Understanding the Shannon Entropy](https://www.youtube.com/watch?v=0GCGaw0QOhA) — builds intuition with physical analogies
>
> **Learn — Hue histogram:**
> - [Understanding Histograms and Hue in OpenCV](https://www.youtube.com/watch?v=l4M8ap-qtrw) — a histogram just counts "how many pixels fall in each color bucket." We split hue (0-180) into 36 bins of 5 degrees each, then feed that distribution to Shannon entropy.

- Color family breakdown — % red, orange, yellow, green, blue, purple by hue ranges
- Saturation profile — mean S, % high sat (S>150), % low sat (S<30)
- Brightness profile — mean V, % bright (V>200), % dark (V<50)
- Dynamic range — 95th percentile of L minus 5th percentile of L

**Texture features** (from grayscale):
- Edge density — Canny edge detector, ratio of edge pixels to total
- Gradient magnitude — Sobel operator, mean and std

> **Learn — Gradient and edge detection (Sobel operator):**
> - [Finding the Edges (Sobel Operator) — Computerphile](https://www.youtube.com/watch?v=uihBwtPIBxM) — a gradient measures how fast pixel brightness changes. The Sobel operator slides a small 3x3 window across the image, computing the rate of change at each pixel. High gradient = edge. We use mean gradient as a proxy for "how detailed/textured is this painting?"

#### Pair B (Asma + Alaa): Composition + Dominant Colors + Dashboard

**Composition features** (from LAB L channel):
- Quadrant brightness — mean L for each of 4 quadrants
- Center vs periphery — mean L of central 50% crop vs full image
- Vertical gradient — mean L of top third minus bottom third
- Horizontal symmetry — correlation between left half and flipped right half

> **Learn — Composition concepts:**
> - **Center vs periphery:** Crop the central 50% of the image and compare its average brightness to the full image. If center is brighter, the composition draws the eye inward (common in portraits). If periphery is brighter, the composition is more spread out (common in landscapes).
> - **Vertical gradient:** Subtract the mean brightness of the bottom third from the top third. Positive = sky-lit top (landscapes). Negative = darker top (interior scenes, dramatic lighting).
> - **Symmetry:** Flip the right half of the image horizontally and correlate it pixel-by-pixel with the left half using `np.corrcoef`. Correlation near 1.0 = highly symmetric (formal portraits, architecture). Near 0 = asymmetric (dynamic scenes).

**Dominant colors:**
- K-means clustering (k=5) on RGB pixels, return cluster centers sorted by size

> **Learn — K-means clustering:**
> - [StatQuest: K-means clustering](https://www.youtube.com/watch?v=4b5d3muPQmA) — K-means groups similar data points into K clusters. We reshape all pixels of a painting into a list of RGB values, then ask K-means to find the 5 most representative colors. The cluster centers ARE the dominant colors, and cluster sizes tell us what % of the painting each color covers.

**Dashboard:**
- Side-by-side painting viewer showing original, varnish-corrected, HSV, and LAB representations for quick visual comparison

---

## Git Workflow

1. Each person works on their own branch:
   - `eyad/baroque-romanticism-post-impressionism`
   - `asma/cubism-abstract-expressionism`
   - `abdullah/pop-art`
   - `alaa/renaissance-surrealism-cubism`

2. Scrape your artists (Part 1), then pair up for pipeline writing (Part 2)

3. Push your branch and open a PR

4. Eyad reviews each PR and merges into main

5. After all PRs merged, run the full pipeline on the combined dataset

---

## Pair Programming Schedule

| Session | Pair A (Eyad + Asma) | Pair B (Alaa + Abdullah) |
|---|---|---|
| **Session 1** | Cell 1 (setup) + Cell 2 (load data) | Cell 7 (varnish correction) + Cell 8 (visual comparison) |
| **Session 2** | Cell 3 (validate) + Cell 4 (standardize) | Cell 9 (normalize) + Cell 10 (merge DataFrame) |
| **Session 3** | Cell 5 (resize formula) + Cell 6 (color spaces) | Cell 11 (save) + Cell 12 (verify) |
| **Session 4** | Both pairs present their cells, review, merge into one notebook |
| **Session 5** | Color features + Texture features (03_insights.ipynb) | Composition features + Dominant colors + Dashboard (03_insights.ipynb) |
| **Session 6** | Insights 1, 3, 5, 8, 10, 14, 16, 17, 18 | Insights 2, 4, 6, 7, 9, 11, 12, 13, 15 |

During each session: **swap driver/navigator between cells.** If Eyad drives Cell 1, Asma drives Cell 2, then Eyad drives Cell 3, etc.

---

## Artist Reference URLs

- Leonardo da Vinci: https://www.wikiart.org/en/leonardo-da-vinci/all-works
- Raphael: https://www.wikiart.org/en/raphael/all-works
- Caravaggio: https://www.wikiart.org/en/caravaggio/all-works
- Rembrandt: https://www.wikiart.org/en/rembrandt/all-works
- Delacroix: https://www.wikiart.org/en/eugene-delacroix/all-works
- Friedrich: https://www.wikiart.org/en/caspar-david-friedrich/all-works
- Courbet: https://www.wikiart.org/en/gustave-courbet/all-works
- Millet: https://www.wikiart.org/en/jean-francois-millet/all-works
- Monet: https://www.wikiart.org/en/claude-monet/all-works
- Renoir: https://www.wikiart.org/en/pierre-auguste-renoir/all-works
- Van Gogh: https://www.wikiart.org/en/vincent-van-gogh/all-works
- Cezanne: https://www.wikiart.org/en/paul-cezanne/all-works
- Munch: https://www.wikiart.org/en/edvard-munch/all-works
- Kirchner: https://www.wikiart.org/en/ernst-ludwig-kirchner/all-works
- Picasso: https://www.wikiart.org/en/pablo-picasso/all-works
- Braque: https://www.wikiart.org/en/georges-braque/all-works
- Dali: https://www.wikiart.org/en/salvador-dali/all-works
- Magritte: https://www.wikiart.org/en/rene-magritte/all-works
- Pollock: https://www.wikiart.org/en/jackson-pollock/all-works
- de Kooning: https://www.wikiart.org/en/willem-de-kooning/all-works
- Lichtenstein: https://www.wikiart.org/en/roy-lichtenstein/all-works
- Hockney: https://www.wikiart.org/en/david-hockney/all-works
