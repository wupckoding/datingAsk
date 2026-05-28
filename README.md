# 💕 datingAsk — Date Invite for Isa

A charming single-page web app to ask someone out in the most creative way possible. Built with pure HTML, CSS, and vanilla JS — no frameworks, no dependencies, just vibes.

## ✨ What it does

1. **Lock screen** — an animated intro with a lock emoji. She taps to unlock.
2. **The Question** — "¿Quieres salir conmigo esta semana?" with a 2-minute countdown.
3. **The "No" button** — runs away, shrinks, and eventually disappears every time she tries to click it. 😂
4. **Fake loading screen** — because anticipation matters.
5. **Mystery flip cards** — three hidden hints about the date (food, something special, a unique night).
6. **Date & time picker** — she picks when she's free.
7. **Food preference** — Pizza, Sushi, Burger, Pasta, Tacos, or Ramen.
8. **Vibe selector** — Romantic, Chill, Adventurous, or Surprise me.
9. **Personal message** — optional field for allergies, secret cravings, etc.
10. **Confirmation screen** — confetti explosion + countdown to the date.
11. **Discord webhook** — you get notified the moment she says yes and when she confirms all the details. 🔔

## 🛠 Tech Stack

- Pure HTML5 / CSS3 / Vanilla JS
- Google Fonts (Pacifico + Nunito)
- Web Audio API (sound effects)
- Vibration API (haptic feedback on mobile)
- Discord Webhooks (notifications)

## 🚀 How to use

1. Clone the repo
2. Open `index.html` in any browser — no build step, no server needed
3. Or deploy to GitHub Pages / Netlify / Vercel with one click

### Deploy to GitHub Pages

```bash
# In repo Settings → Pages → Source: main branch / root
# Your site will be live at: https://<your-user>.github.io/datingAsk
```

## ⚙️ Configuration

Inside `index.html`, find the config block at the top of the `<script>` tag:

```js
const WEBHOOK = 'YOUR_DISCORD_WEBHOOK_URL';
```

Replace with your own Discord webhook to receive notifications when she responds.

> **Note:** Keep your webhook URL private — do not commit it to a public repo.

## 📱 Mobile-first

Fully responsive and optimized for phones — smooth animations, haptic feedback, and touch-friendly tap targets.

## 🎨 Preview

| Intro Lock | The Question | No Button Escaping |
|---|---|---|
| 🔒 Animated gradient + lock | Countdown timer + cat photo | Button runs away, shrinks, disappears |

---

Made with 💕 for Isa.
