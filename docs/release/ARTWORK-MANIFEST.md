# Hunger, Harvest, & History release artwork

[Repository](https://github.com/InterstellarHarvest/Hunger-Harvest-History)

**Approved selections** — Browser C (Archive seal), promotional A (The Original Poster).

## Sources and production notes

The original game references are UI/taa_insignia.png, UI/hhh_icon.png and UI/title_poster.jpg. The pumpkin boat was recomposed for landscape sharing. The new painted covers and pixel concepts were generated for this project. The 16 px variant was drawn separately. Larger icons use nearest-neighbor scaling.

The original promotional PNG retains the approved native resolution. The 2560 px master is a Lanczos enlargement with no additional native detail. The illustration-only PNG reconstructs the area behind the original type and is provided as an editing aid. The web format extends the lower foreground vertically to preserve the artwork at both sides. The subtitle is part of the image.

## Verification

The three ICO frames match their PNG counterparts. Maskable foreground pixels fit inside the central 40% radius. Light and dark surfaces, circle and rounded masks are simulated in the review sheet. Live browser and device integration is outside this package. Square concepts were declined.

## File inventory

| Path | Pixels | Bytes | Background | Use |
|---|---|---:|---|---|
| `icons/apple-touch-icon.png` | 180×180 | 4215 | Opaque #145053 | Apple home screen, square corners |
| `icons/favicon-16x16.png` | 16×16 | 408 | Transparent | Tab icon |
| `icons/favicon-32x32.png` | 32×32 | 2428 | Transparent | Bookmark icon |
| `icons/favicon-48x48.png` | 48×48 | 4712 | Transparent | Search and high-density icon |
| `icons/favicon.ico` | 16×16, 32×32, 48×48 | 15086 | Transparent | Browser multi-resolution icon |
| `icons/icon-192.png` | 192×192 | 4457 | Transparent | Home screen shortcut |
| `icons/icon-512.png` | 512×512 | 6583 | Transparent | Large application icon |
| `icons/icon-maskable-512.png` | 512×512 | 6178 | Opaque #145053 | Masked home screen shortcut |
| `masters/icon-master.png` | 1440×1440 | 16418 | Transparent | Lossless pixel master enlarged from the approved 36-cell grid |
| `masters/illustration-only.png` | 1774×887 | 2474845 | Opaque | Text-free retouch for future typesetting |
| `masters/promotional-master.png` | 2560×1280 | 4918145 | Opaque | Lossless enlarged landscape master |
| `masters/promotional-original.png` | 1774×887 | 2853754 | Opaque | Native approved landscape artwork |
| `review/icon-comparison.png` | 920×694 | 60579 | Opaque | Tab, bookmark, search and mobile mask proof |
| `review/social-comparison.png` | 836×934 | 1499114 | Opaque | Landscape format comparison |
| `social/github-social-preview.jpg` | 1280×640 | 538744 | Opaque | Repository social preview |
| `social/social-preview.jpg` | 1200×630 | 492727 | Opaque | Web sharing and Open Graph |

## SHA-256 for all artwork and proofs

```text
9827d0ec38e117a0bbd3aa5be8837ac07dd70735647473b2fe934ff39e4b9d7a  icons/apple-touch-icon.png
c8fbc6c25cd9e4ee4926a2013a35e8add2e7cdea27cfde7c5a529bae3fb97d21  icons/favicon-16x16.png
cf6ae9f69e2bfb67051a98f644145fc3174e9e0f06f0afb72a2b9d4428f06962  icons/favicon-32x32.png
c15f02709ef2b1590ed41f3ffd3034ca6fd4de8d7c186795e88eda1a4eda5686  icons/favicon-48x48.png
fa07f6943c011753c2b1397679bb10363f3eecfe1eaa4bc5d713c013ef9ba239  icons/favicon.ico
46537163ed0998464d1e271bd06f81399b9c1d9444d14859b40fe442614fd59f  icons/icon-192.png
9e27aa9861269c02b5c18b5f1fdbd3d9d11c8b83e173ea27c3e8ea217696a64c  icons/icon-512.png
8eb8069984e153bb4c3f2e02020f4b90ba3b8167c1932c83ca7c02bcc9acc875  icons/icon-maskable-512.png
e92e30bc62d49281be683bace970e4d5864d4711d4421625f19264b1d2f8211c  masters/icon-master.png
f1d5eed6a547fcf377d746bcb0f6f7e105fb6ed51eee901aadd982d573588ab3  masters/illustration-only.png
f39acf2d275bc878928f449d6ef4f3043a02484dd26b0d37509291c126bb05ee  masters/promotional-master.png
6ad7afed96707734080b930137207b89e1c97a61e173ebb8325e40f0dd7ba4bd  masters/promotional-original.png
0004f50336f7861957093aafe3c1028a51abb22543129f22ef361743b9bc4ea2  review/icon-comparison.png
970ab89807c4602b2f27d6e19cab453527fd222cb52f75921dcc041a17268f58  review/social-comparison.png
d5202e42b4c4324a5106f5ebe05bdb42629583cc9e68d9a655f2b4c8f8b87f56  social/github-social-preview.jpg
a5df49ce43383ae26a17329ac7f5b4ff04535ec900372d7365599167dd3105d5  social/social-preview.jpg
```

## Repository paths

The inventory and checksums above use the original package paths.

- `icons/*` and `social/social-preview.jpg` live in `site/` at the project root.
- `social/github-social-preview.jpg` is [the README and repository image](github-social-preview.jpg). GitHub requires a separate upload in Settings → Social preview.
- `masters/*` live alongside this record under `masters/`. The games do not load them.
- The review sheets remain in the source package only.
