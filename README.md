# Zoli Tools

**Smart Tools. Simple Solutions.**

Zoli Tools is a free, privacy-first, 100% browser-based SaaS tools platform featuring **85 functional tools** across 5 categories:

- **PDF Tools (20):** Merge, Split, Compress, PDF to JPG/PNG, JPG/PNG/Images to PDF, Rotate, Delete Pages, Extract Pages, Organize Pages, Add Page Numbers, Add Watermark, AES-256-GCM Encrypted PDF Vault, Unlock PDF (with password), Metadata Editor, PDF to Text, Resize Pages, and Page Preview.
- **Image Tools (10):** Image Compressor, Resizer, Cropper, Format Converter, JPG ↔ PNG, WebP ↔ JPG, Rotator/Flipper, and Color Adjuster.
- **Text Tools (10):** Word Counter, Character Counter, Case Converter, Remove Extra Spaces, Text to Slug, Text Reverser, Duplicate Line Remover, Find & Replace (Plain + RegEx), Text Diff Checker, and Lorem Ipsum Generator.
- **Utility Tools (10):** QR Code Generator (PNG & SVG), QR Code Reader, Cryptographic Password Generator, UTF-8 Base64 Encoder/Decoder, JSON Formatter, JSON Validator, URL Encoder/Decoder, and HTML Entity Encoder/Decoder.
- **Social Media & Video SEO (35):** Dedicated Creator SEO Studio for YouTube, YouTube Shorts, TikTok, Facebook, Facebook Reels, Instagram, Instagram Reels, plus Multi-Platform Video SEO Pack (11 platforms), Editable Keyword Cluster Tool, and Customizable Checklists.

---

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

### Run Unit Tests

```bash
npx --yes tsx --test src/data/tools.test.ts src/utils/textEngine.test.ts src/utils/utilityEngine.test.ts src/utils/seoEngine.test.ts
```

### Production Build

```bash
npm run build
npm run lint
```

Static production assets are written to `dist/`.

---

## Free GitHub Pages Deployment

Zoli Tools uses relative Vite paths (`base: './'`) and hash routing (`#/tools/...`), so it works out of the box on both root custom domains and repository subpath URLs (`https://<username>.github.io/<repo-name>/`) with zero backend servers or API keys.

### Option 1: Automatic Deployment via GitHub Actions (Recommended)

1. Push this repository to GitHub on the `main` branch.
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. The included `.github/workflows/deploy.yml` workflow will build `dist/` and publish automatically on every push to `main`.

### Option 2: Manual `dist/` Publish

1. Run `npm run build`.
2. Deploy the contents of `dist/` to your `gh-pages` branch or static host.
