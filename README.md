# 📏 MeasureAI — Mobile Web Measurement Tool

A mobile-first web app that uses your phone camera to measure the height or length of any real-world object — walls, tables, people, materials — without a tape measure.

## 🚀 Live Demo

Open `height_measure.html` in any mobile browser. No installation required.

## ✨ Features

- 📷 **Camera-based measurement** — uses your rear camera and a reference object to calculate real-world distances
- 📐 **Any object** — measure walls, furniture, people, or any material
- 🔄 **Unit toggle** — switch between cm and inches instantly
- 📚 **Measurement history** — saved locally on your device across sessions
- 🔊 **Works offline** — no backend, no account needed

## 🎯 How It Works

MeasureAI uses a **reference object calibration** method:

1. Place a known object (credit card, A4 paper, coin) in the camera frame
2. Tap its two ends — the app learns the pixel-to-cm scale
3. Tap the start and end of what you want to measure
4. The app calculates the real distance using the calibrated scale

## 📱 Usage

1. Open `height_measure.html` on your mobile browser
2. Tap **Open Camera** and allow camera permission
3. Select your reference object from the chips at the bottom
4. Follow the on-screen tapping instructions
5. View, save, or clear your measurements

## 🧰 Reference Objects Supported

| Object | Known size |
|--------|-----------|
| 💳 Credit card | 8.56 cm |
| 📄 A4 paper (long side) | 29.7 cm |
| 🪙 1 shilling coin | 2.4 cm |
| 📱 Average phone | ~15 cm |

## 📊 Output

- Measurement in **cm**, **inches**, and **ft/in**
- History panel with all saved measurements
- Delete individual entries anytime

## ⚠️ Accuracy Notes

- Best accuracy: stand **~2m back**, shoot **straight on**
- Reference object must be on the **same plane** as the target
- Good lighting improves accuracy significantly
- Margin of error: approximately ±2–5%

## 🛠️ Tech Stack

- Plain HTML, CSS, JavaScript — zero dependencies
- Web Camera API (`getUserMedia`)
- Canvas API for drawing measurement lines
- `localStorage` for history persistence

## 🔮 Roadmap

- [ ] ARCore/ARKit integration for true AR measurement
- [ ] Device orientation-assisted calibration
- [ ] Person height detection mode
- [ ] Export measurements as CSV

## 📄 License

MIT License — free to use, modify, and distribute.
