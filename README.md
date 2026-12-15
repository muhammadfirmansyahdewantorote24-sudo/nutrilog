# NutriLog — Browser AI Edition

NutriLog is a static personal food journal PWA. Food image classification runs locally in the browser with Transformers.js and the public `onnx-community/swin-finetuned-food101-ONNX` model.

## No AI API key / no per-scan API charge

- No OpenAI API key is used.
- No NutriLog backend or serverless function is needed.
- The photo is passed to the model in the browser, not uploaded to a NutriLog server.
- The browser downloads the model (about 89 MB) on first use. Later use may reuse the browser cache.
- The model and Transformers.js library are downloaded from Hugging Face / jsDelivr, so the first use needs an internet connection and uses data.

## Run locally

Because browser module imports and service workers require a local web server, open the folder using a static server, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy free as a website

This is a static website. Publish the contents of this folder to GitHub Pages or another static host. No environment variables or backend deployment are required. Use HTTPS for camera access and PWA installation.

## Important limitations

- The model is Food-101: it recognizes 101 food categories, mostly international dishes. It may not recognize Indonesian dishes such as nasi uduk, nasi goreng, rendang, or pecel reliably.
- The classifier identifies a likely category; it does not measure food weight or portion size.
- NutriLog starts with an editable 200 g portion estimate and approximate nutrition values per 100 g. Check and correct the food name, portion, calories, protein, carbs, and fat before saving.
- Nutrition values are rough reference estimates, not laboratory measurements or medical advice.
- The first model download is about 89 MB. Performance depends on the phone/browser. WebGPU is attempted first; WebAssembly is used as a fallback.

## Main files

- `index.html` — app UI, journal, browser-side AI inference
- `manifest.webmanifest` — PWA metadata
- `sw.js` — offline shell cache
