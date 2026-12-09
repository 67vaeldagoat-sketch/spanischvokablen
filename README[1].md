# Spanish Quest

Mobile-friendly Spanish vocabulary quiz website.

## Deploy to Vercel
1. Extract this ZIP.
2. Upload the extracted project to a new GitHub repository (keep `index.html`, `vocabulary.json`, `manifest.json`, and `sw.js` in the repository root).
3. In Vercel choose **Add New → Project**, import that GitHub repository, and deploy.
4. Framework preset: **Other**. Build command: leave empty. Output directory: `.`.
5. Vercel will give you a public URL.

You can also use Vercel's drag-and-drop deployment if available in your dashboard.

## Features
- Six original uploaded vocabulary-list images transcribed into `vocabulary.json` (OCR-cleaned where legible).
- Adjustable question count, direction, difficulty, topic, quiz mode and word selection.
- XP, levels, perfect-round streak and local progress storage.
- Custom vocabulary, bulk import and export.
- Mistake review.
- Basic PWA manifest and service worker.

## Notes
Progress is stored in the browser's local storage on the device/browser where you play. It does not automatically sync between devices. The app creates random multiple-choice options from the vocabulary file.
