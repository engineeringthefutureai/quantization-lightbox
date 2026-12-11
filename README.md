# Quantization Lightbox

> **Weight quantization, shown on pixels.**

An interactive, client-side visualizer that treats an image's RGB color channels like an LLM weight tensor and compresses them to low bit-widths (1 to 8 bits), using schemes that parallel real LLM quantization formats (such as GGUF's `Q4_0`, `Q4_1`, `Q4_K_M`, `GPTQ`, and `EXL2`).

---

## Live Demo & GitHub Pages

- **Live Demo:** [https://quantization-lightbox.engineeringthefuture.ai/](https://quantization-lightbox.engineeringthefuture.ai/)

This repository is deployed to **GitHub Pages** with a custom domain configured in [`CNAME`](CNAME) and an automated workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) that publishes on pushes to `main` (or manual `workflow_dispatch`).

### Deploying a Fork on GitHub Pages

1. Remove or update [`CNAME`](CNAME) if you are deploying to your own domain or default `github.io` URL.
2. In your repository settings, open **Settings** &rarr; **Pages**.
3. Under **Build and deployment** &rarr; **Source**, choose **GitHub Actions** (uses [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)) or **Deploy from a branch** (`main`, `/ (root)`).

---

## Features

- **Airy Daylight Gallery Workspace (4 Tabs) & Theme Toggle**:
  - **Lightbox**: Side-by-side comparison of all six specimens with live Bits/value, RMSE, and PSNR metrics, plus a 3× magnified 64×64 inspection patch. Click any specimen to move the inspection window.
  - **Block Math**: Inside-one-block walkthrough showing IEEE 754 fp16 minimum (`m`) and step (`s`), integer codes (`q`), reconstructed values (`m + q × s`), packed bitstream layout, and arithmetic cards for the red channel.
  - **Microscope**: Magnified context window around the focused block with per-channel (Red, Green, Blue) selection, per-scheme code/decoded/error matrices, bit-by-bit fp16 metadata breakdown, mixed-precision bit-width map, and click-to-inspect pixel equations.
  - **Cost & Notes**: Full-image payload vs. metadata bit-cost table, compression ratios against raw 8-bit RGB and FP16, and notes mapping 2D tiles to GGUF (`Q4_0`, `Q4_K`), GPTQ, and `imatrix`.
  - **Light & Dark Themes**: Defaults to the Airy Daylight light gallery theme with a header toggle for dark mode, persisted in `localStorage` without flash on reload.
- **Interactive Controls & Sources**:
  - **Precision**: 1 to 8 bits per value (default: 2-bit).
  - **Block Size**: `4×4`, `8×8` (default), or `16×16` tiles.
  - **View Mode**: Switch between decoded **Image** output and a **MAE Error map** (saturated at `0.15+`).
  - **Built-in Samples & Local Images**:
    - **Wizard** *(default)* — opens pre-focused on the wizard's right eye.
    - **Nebula** — built-in high-contrast astronomical sample.
    - **Local Upload & Drag-and-Drop** — load any PNG, JPG, WebP, or AVIF directly in the browser (processed locally and scaled to at most 900 px wide).
  - **URL Parameter**: Append `?frame=0` (e.g., `https://quantization-lightbox.engineeringthefuture.ai/?frame=0`) to hide the orange 64×64 focus frame on the specimen grid for clean captures.
- **Quantization Schemes Implemented**:
  1. **Original (`8-bit source`)**: Full-precision 8-bit RGB reference standing in for FP16/BF16 weights.
  2. **Naive Uniform Grid (`per-tensor INTb`)**: Single global 0–255 range with zero metadata overhead.
  3. **Block-Wise Scale (`≈ Q2_K / Q3_K / Q4_1 / Q5_1 / Q6_K / Q8_0`)**: Per-block fp16 minimum and step size.
  4. **Block + Error Diffusion (`≈ GPTQ`)**: Block grid combined with Floyd–Steinberg error diffusion onto unquantized neighbors.
  5. **Mixed Precision (`≈ Q4_K_M / UD-IQ1 dynamic`)**: Variance-based bit allocation (+1 bit for the busiest quarter of blocks, −1 bit for the flattest quarter) at the same average bit budget.
  6. **Mixed + Diffusion (`≈ EXL2`)**: Combines mixed bit-widths with error diffusion.

---

## Local Development

Zero build steps or dependencies—serve the directory with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or use `npx serve .`).

---

## Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml            # Automated GitHub Actions deployment to GitHub Pages
├── .nojekyll                     # Disables Jekyll processing on GitHub Pages
├── CNAME                         # Custom domain configuration (quantization-lightbox.engineeringthefuture.ai)
├── index.html                    # Main HTML5 entry point, SEO metadata, and 4-tab workspace markup
├── style.css                     # Airy Daylight Gallery & dark theme stylesheet
├── app.js                        # Client-side quantization engine, canvas renderer, and inspector UI
├── wizard.png                    # Default built-in Wizard sample image
├── sample.png                    # Built-in Nebula sample image
├── og-image.png                  # Open Graph / social preview image (1200×630)
├── llms.txt                      # Machine-readable project summary for LLMs
├── robots.txt                    # Search engine crawler rules
├── sitemap.xml                   # XML sitemap for search engines
└── README.md                     # Project documentation
```

---

## License

MIT / Open Source — feel free to explore, fork, and use for learning and demonstrating quantization concepts.
