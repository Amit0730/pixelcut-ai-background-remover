# PixelCut AI

Removes the background of a photo in your browser. The photo is never uploaded to a server.

![A ball before and after its background was removed](docs/screenshot.png)

## Features

- Drop or choose a PNG, JPG or WEBP image of up to 15 MB
- Compare before and after with a slider
- Keep the background transparent, or make it white, black or your own image
- Download the result as a PNG

## How it works

The work is done by [`@imgly/background-removal`](https://github.com/imgly/background-removal-js), which runs an AI model inside the browser. The first time, the browser downloads the model from IMG.LY's server, so the first image takes longer. After that, the time depends on your device.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/Amit0730/pixelcut-ai-background-remover.git
cd pixelcut-ai-background-remover
npm install
npm run dev
```

Open http://localhost:3000.
No API key is needed.

## Known issue

- The GitHub link at the top of the page points to the wrong account.

## Where to find things

| File | Contents |
| --- | --- |
| `src/components/ImageEditor.tsx` | Upload, background removal, colours and download |
| `src/components/BeforeAfterSlider.tsx` | The before and after slider |

## Licence of the background remover

`@imgly/background-removal` is licensed under the AGPL-3.0. Read its terms before you use this project in a product.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS, @imgly/background-removal
