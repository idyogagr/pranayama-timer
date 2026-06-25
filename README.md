# 🧘 Pranayama Breathing Timer

A free, open-source **pranayama (yogic breathing) timer** with visual and audio guidance. Single-file, zero dependencies, fully responsive. Drop it into any website or use it standalone.

**▶️ [Live demo](https://idyogagr.github.io/pranayama-timer/)** · Built by [IDYoga](https://idyoga.gr/), a Yoga Alliance certified school in Athens, Greece.

---

## ✨ Features

- **5 breathing techniques** — Box breathing (4-4-4-4), 4-7-8 relaxation, Coherent breathing (5-5), Extended exhale (4-8), Nadi Shodhana (alternate nostril)
- **Visual guidance** — an animated circle expands on inhale, holds, and contracts on exhale
- **Audio cues** — gentle tones mark each phase (Web Audio API, no audio files needed). Toggle on/off.
- **Phase + countdown display** and a cycle counter
- **Zero dependencies** — pure HTML/CSS/JS in a single file
- **Responsive** — works on mobile and desktop
- **Scoped CSS** — everything is namespaced under `#idy-pranayama`, so it won't clash with your site's styles
- **Accessible** — keyboard-operable controls, ARIA labels
- **Schema.org markup** — `WebApplication` JSON-LD included

## 🚀 Usage

### Standalone
Open `index.html` in any browser. That's it.

### Embed in your site
Copy the `<div id="idy-pranayama">...</div>` block (including its inline `<style>` and `<script>`) from `index.html` and paste it into any page — a CMS "custom HTML" block, a WordPress block, a static site, anywhere. No build step, no dependencies.

```html
<!-- paste the #idy-pranayama widget block here -->
```

### Customize
Everything is in one file and easy to tweak:
- **Techniques** — edit the `TECH` object in the script (label, title, description, and `phases` as `[name, seconds, scale]`)
- **Colors** — edit the CSS variables at the top of `#idy-pranayama` (`--idy-teal`, `--idy-purple`, etc.)
- **Call-to-action** — edit the `.idy-cta` block

## 🧘 The techniques

| Technique | Pattern | Best for |
|---|---|---|
| Box breathing (Sama Vritti) | Inhale 4 · Hold 4 · Exhale 4 · Hold 4 | Focus, calm before meditation |
| 4-7-8 | Inhale 4 · Hold 7 · Exhale 8 | Sleep, anxiety relief |
| Coherent breathing | Inhale 5 · Exhale 5 | Heart-rate / breath coherence |
| Extended exhale | Inhale 4 · Exhale 8 | Deep relaxation |
| Nadi Shodhana | Alternate-nostril cycle | Balancing both hemispheres |

> Pranayama should ideally be learned with a qualified teacher. This tool is a practice aid, not a substitute for instruction. If you have a respiratory or cardiovascular condition, consult a professional before breath retention practices.

## 🙏 About

Made by **[IDYoga](https://idyoga.gr/)** — a Yoga Alliance Registered Yoga School (RYS 200 & RYS 300) in Elliniko, Athens, led by Yannis Chrysoulakis (E-RYT 500, 30 years of teaching). We offer [teacher trainings](https://idyoga.gr/modular-ytt200/), [pranayama workshops](https://idyoga.gr/pranayama-meditation-workshop/), and private meditation sessions.

If this tool is useful to you, a link back to [idyoga.gr](https://idyoga.gr/) is always appreciated. 🌿

## 📄 License

MIT — free to use, modify, and embed, including commercially. See [LICENSE](LICENSE).

---

*Keywords: pranayama timer, breathing timer, breathwork app, box breathing, 4-7-8 breathing, nadi shodhana, meditation timer, yoga breathing exercise, embeddable breathing widget, free breathing app.*
