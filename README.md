# QR-Generator

**A fast, minimal QR code generator with a terminal-inspired look. Built with React and Vite.**

**Live:** [jocke-1994.github.io/QR-Generator](https://jocke-1994.github.io/QR-Generator)

## Features

- **QR codes from any URL or text**, generated as you type.
- **Optional label** shown above or below the code.
- **PNG download**, with the label baked into the image.
- **Terminal-style log** with details about the last generated code.
- **Feedback form** inside the app.
- **Usage events** sent to my own analytics dashboard, so I can see how the tool is used. Nothing is sent unless the tracker is configured.
- **Dark theme** with a green accent and the JetBrains Mono typeface.

## Tech stack

| Part | Technology |
|:---|:---|
| **UI** | React 19 |
| **Build** | Vite 8 |
| **QR codes** | qrcode.react |
| **Font** | @fontsource/jetbrains-mono |
| **Quality** | ESLint, GitHub Actions CI |
| **Hosting** | GitHub Pages |

## Run locally

```bash
npm install
npm run dev
```

To send usage events, set `VITE_TRACKER_URL` and `VITE_TRACKER_API_KEY` in `.env.local`. Without them the app works the same and sends nothing.

## Structure

```
src/
├── components/   form, preview, download button, log and feedback modal
├── hooks/        useQrGenerator: state and generation logic
├── utils/        tracker for usage events
└── App.jsx
```
