<div align="center">

# 🛡️ HumanVerify™ Enterprise

**Securing dark mode since 2026.**

*Thirteen human-verification checks stand between you and dark mode. You will not get dark mode.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black)
![No dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Works offline](https://img.shields.io/badge/works-offline-blue)
![SOC 2](https://img.shields.io/badge/SOC_2_Type_II-Pending-orange)

</div>

---

## What is this?

HumanVerify Enterprise is a deliberately inconvenient web app with exactly one job: a **Toggle Dark Mode** button.

Before your preference can be applied, you must prove you are human. A Security Operations Center watches you. A sports commentator narrates your failures. Kevin from Compliance offers support but cannot help you, legally. The audience has to clap you through one of the checks.

After thirteen checks and three confirmations, the app tells you dark mode is unavailable and to try again tomorrow. It then announces how human you are, game-show style, plays a highlight reel of your worst moments, and prints you a **Certificate of Humanity** with your mugshot on it.

Built for the **Inconvenient** hackathon track.

## ✨ Highlights

| | |
| --- | --- |
| 🎥 **Your face on the big screen** | The webcam fills the screen with drifting "AI" labels like `NERVOUS 94%` and `AURA: −400`. |
| 👏 **Applause Verification** | The microphone measures the audience's clapping. The first try is never loud enough. |
| 🎙️ **Two narrators** | A flat robotic voice reads rejections and a high-energy sports commentator covers the action. They share one speech queue, so they never talk over each other. |
| 💬 **Kevin from Compliance** | A support chat that types for a few seconds and then says something useless. |
| 🔴 **Giant REJECTED stamp** | Each failure slams a stamp across the screen, shakes the page and plays a buzzer. |
| 📉 **Live Humanity Score** | Goes down when you hesitate or sit idle, and up when you rage-click ("Robots don't rage."). |
| 📡 **SOC ticker** | A live surveillance feed that gets faster and redder as you progress. |
| 🏆 **Game-show finale** | A drumroll and spotlight, then "YOU ARE 41% HUMAN", with the rest made up of anxiety, chai and pending assignments. |
| 📜 **Certificate of Humanity** | Printable, landscape, with a gold seal, a fake QR code, Kevin's signature and a red PROVISIONALLY HUMAN stamp. |
| 🤖 **Autopilot demo** | Press `A` and a fake cursor plays the whole flow in about 90 seconds. Handy for live demos. |

## 🚀 Quick start

No install, no build step, no npm. You only need a local web server, because browsers block the camera and microphone on `file://` pages.

**Python**

```bash
git clone https://github.com/EimanZahra1472/humanverify-enterprise.git
cd humanverify-enterprise/you-are-human
python -m http.server 8000
```

Then open **http://localhost:8000** in Chrome.

**VS Code**

Open the `you-are-human` folder, right-click `index.html` and choose **Open with Live Server**.

> 🔊 Sound starts after your first click, because of browser autoplay rules. Use the speaker button in the header to mute.

## 🧪 The thirteen checks

| # | Check | What happens |
| --- | --- | --- |
| 1 | Hold up your phone | Camera check |
| 2 | Smile sincerely | Your smile is rated as fake |
| 3 | CAPTCHA | "Select all images containing mess food." Any selection was the table. |
| 4 | Applause Verification | The audience claps; the first round is "unenthusiastic" |
| 5 | Tongue twister | Microphone and speech recognition |
| 6 | Precision slider | Comes with a Premium upsell ($49.99/month, available Q3 2031) |
| 7 | Attendance check | 74% is rejected. 75.0001% is "barely human". |
| 8 | Type "I am not a robot" | Without using the letter R |
| 9 | Cookie banners | All 47 of them |
| 10 | Enter your CGPA | First answer: too high, suspicious |
| 11 | Riddle | Your answer is roasted |
| 12 | Terms of Service | Accept them |
| 13 | Final confirmation | Confirm three times |

Then "Applying dark mode…" stalls at 99%, and you know the rest.

## ⌨️ Hidden hotkeys

| Key | Action |
| --- | --- |
| `A` | Start or stop the autopilot demo |
| `F` | Force-pass the current step |
| `E` | Jump to the final screen |
| `R` | Reset everything |
| `P` | Toggle presentation mode (bigger UI for projectors, on by default) |
| `L` | Clear the leaderboard |
| `↑ ↑ ↓ ↓ ← → ← → B A` | Unauthorized dark mode, briefly |

Hotkeys are ignored while you are typing in a text field. Press `Esc` first.

## ⚙️ Configuration

Everything lives in the `CONFIG` object at the top of [`you-are-human/script.js`](you-are-human/script.js). Each feature can be turned off with a single flag:

```js
features: {
  kevinChat: true,
  commentator: true,
  applauseStep: true,
  gameShowFinale: true,
  // ...set any of them to false and reload
}
```

Every flag is documented in the [detailed README](you-are-human/README.md#features-and-their-switches).

### Optional Gemini integration

By default the app runs completely offline with hand-written lines. If you add a Google Gemini API key to `CONFIG.GEMINI_API_KEY`, the riddle roast and the "Compliance notes" are generated live. If the key is missing, the network is down or the request takes more than 4 seconds, the app falls back to the built-in lines.

> ⚠️ **Never commit a real API key.** The key would sit in client-side JavaScript where anyone can read it. This repository ships with the key empty.

## 🔒 Privacy

- Camera and microphone are optional. If you deny permission, every check falls back to a convincing fake.
- Webcam snapshots for the highlight reel and mugshot are kept in memory only and cleared on reset. Nothing is uploaded.
- The leaderboard is stored in your browser's `localStorage`.
- Chrome's speech recognition (step 5) uses Google's cloud service. Without it, the step fakes a listening animation.

## 📁 Project structure

```
humanverify-enterprise/
├── README.md                ← you are here
└── you-are-human/
    ├── index.html           page shell: header, score meter, SOC ticker, stage
    ├── style.css            enterprise styling, animations, certificate print layout
    ├── script.js            CONFIG, step engine, all 13 steps and every feature
    └── README.md            full technical documentation
```

Want to add or reorder a check? Edit the `steps` array in `script.js`. The [detailed README](you-are-human/README.md#files) explains the step API (`pass()`, `reject()`, `later()`, `every()` and `dur()`).

## 🛠️ Built with

- Plain **HTML, CSS and vanilla JavaScript**. No frameworks, libraries or external assets.
- **Web Audio API** for every sound effect, synthesized at runtime with no audio files
- **Speech Synthesis API** for the robot and the commentator
- **MediaDevices API** for the camera and microphone
- **Web Speech API** for the tongue twister

## 🎤 The pitch

> Every day, millions of people toggle dark mode without proving they are human.
>
> We think that is unacceptable.
>
> We don't toggle dark mode. We protect it.

The full 60-second pitch is in the [detailed README](you-are-human/README.md#60-second-pitch-deadpan).

---

<div align="center">

**HumanVerify™ Enterprise** · SOC 2 Type II Pending · ISO 27001-ish

*Please do not toggle anything on your way out.*

</div>
