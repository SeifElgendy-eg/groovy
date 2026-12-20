# Groovy

An AI face and body retouch kiosk that runs fully offline in the browser. A visitor stands in front of the camera and sees live previews of treatments such as acne clearing, wrinkle smoothing, lip shaping and body slimming. Every frame is processed on the device, with no internet connection.

Built for a client's booth and used there in production.

![Groovy running at the booth](docs/screenshot.png)
<!-- Add a screenshot or GIF at docs/screenshot.png -->

## What it does

- **Face:** acne removal, wrinkle and botox-line smoothing, skin healing, lip shape, lip colour and shading
- **Body:** slimming, posture and silhouette, with an automatic green-screen swap onto a branded background
- **Kiosk flow:** a capture countdown, head-pose and alignment checks, and exposure calibration for the booth's lighting

## How it works

1. The camera frame goes to **MediaPipe Face Landmarker** and **Image Segmenter** for face points and masks, and to a **BodyPix** model running in **ONNX Runtime Web** (WebAssembly) for the body.
2. Each effect in `src/effects` (acne, wrinkles, skin, lips, body) works from those landmarks and masks. Shared filters and mask operations live in `src/imaging`.
3. The result is drawn back to the screen in real time. The page's Content Security Policy blocks every external request, so nothing leaves the laptop.

## Tech

TypeScript · Vite · MediaPipe Tasks Vision · ONNX Runtime Web · Vitest · Playwright · GitHub Actions

## Run it

```bash
npm ci
npm run dev                # local development
npm test                   # unit tests
npm run package:windows    # builds release/Groovy-Windows.zip
```

## Shipping to the kiosk

The Windows package needs no Node, Python or internet on the laptop. A small PowerShell server serves the app on 127.0.0.1 only, and staff change settings (lip style, green screen, background) in `kiosk.json`. Full steps are in [docs/DEPLOY.md](docs/DEPLOY.md).

## Testing

- 29 unit test files (Vitest), one per effect or helper
- Golden image A/B checks and a smoke test
- CI builds the Windows package on every push and test-starts it on Windows

## Model notices

See [public/models/BODYPIX_NOTICE.txt](public/models/BODYPIX_NOTICE.txt).
