# ⚙️ Advanced Usage — Power Tools & Automation

Youbbly is modular — every component (extractor, mixer, and batch processor) can be used independently or combined into automated pipelines.

This page describes how to **fine-tune**, **batch-process**, and **experiment** with your bilingual/multilingual mixes.

---

## 🎚️ Fine-Tuning the Mixer

### 🌀 Sinusoidal Fade Period (`--t-slow`)
Defines how long it takes for one language to fade completely into the other.

| Setting | Recommended For | Effect |
|----------|-----------------|--------|
| `30s` | Fast, dialog-rich clips | Rapid alternation, attention training |
| `60–120s` | Medium-length talks or podcasts | Balanced focus shift |
| `180s+` | Relaxed or long sessions | Gentle oscillations, ideal for walking |

---

### 🎧 Micro Modulation (`--f-micro`, `--depth`)
Adds subtle variations (“breathing” in the mix) to prevent mechanical repetition.

| Parameter | Typical Value | Description |
|------------|----------------|--------------|
| `--f-micro` | `0.3` Hz | Frequency of tiny volume fluctuation |
| `--depth` | `0.04` | Amplitude of that fluctuation (0–1 range) |

---

### 🎨 Fade Shape & Contrast

| Flag | Description |
|------|--------------|
| `--fade-shape equal-power` | Smooth perceived volume (recommended) |
| `--fade-shape linear` | Simpler but less natural fade |
| `--contrast 2.0` | Sharper distinction between languages |
| `--contrast 1.0` | Balanced, neutral blend |

Example:
```bash
python3 mix_two_mp3.py \
  --left dub_pl.mp3 --right dub_es.mp3 \
  --mix-mode dual-combo \
  --fade-shape equal-power \
  --contrast 2.5 \
  --t-slow 90
````

---

## 🧩 Batch Processing Multiple Languages

Youbbly can automatically mix your **native language** with several targets.

Example:

```bash
python3 yt_dub_extractor_auto_mix.py \
  --url "https://www.youtube.com/watch?v=hAMa1nWM49A" \
  --langs en ja es \
  --native pl \
  --auto-mix \
  --mode dual-combo --fade-shape equal-power --t-slow 60
```

Output:

```
dub_pl.mp3
dub_en.mp3
dub_ja.mp3
dub_es.mp3
mix_pl_en.mp3
mix_pl_ja.mp3
mix_pl_es.mp3
```

---

## ⚙️ Auto Alignment (`--auto-align`)

Automatically detects slight timing differences between dubbed versions using waveform correlation.

Example:

```bash
python3 mix_two_mp3.py \
  --left dub_pl.mp3 \
  --right dub_en.mp3 \
  --out mix_aligned.mp3 \
  --auto-align
```

Output:

```
[auto-align] Estimated offset (RIGHT relative to LEFT): +0.384 s
Saved: mix_aligned.mp3
```

---

## 🔁 Automation & Scripting

### Batch script for multiple videos:

```bash
for url in \
  "https://www.youtube.com/watch?v=abc123" \
  "https://www.youtube.com/watch?v=xyz789"
do
  python3 yt_dub_extractor_auto_mix.py --url "$url" \
    --langs en ja es --native pl --auto-mix \
    --mode dual-combo --fade-shape equal-power --t-slow 90
done
```

### Scheduled Learning Sessions

Combine with system tools like `cron` or macOS Automator to prepare daily bilingual audio sessions automatically.

---

## 🧠 Experimental Ideas

| Concept                     | Description                                                              |
| --------------------------- | ------------------------------------------------------------------------ |
| **Tempo-Synced Fade**       | Match `--t-slow` to your walking/running cadence (approx. 120–160 BPM).  |
| **Multi-Language Fusion**   | Extend mixer to 3+ languages (tri-channel stereo mapping).               |
| **Adaptive Crossfade**      | Use AI to detect speech vs. silence and modulate fade speed accordingly. |
| **Real-Time Stream Mixing** | Stream directly from YouTube without downloading files.                  |

---

## 🪄 Pro Tips

* Always test new settings with short clips before long sessions.
* Use **mono sources** — stereo inputs can break phase consistency.
* Normalize all inputs to a similar loudness before mixing (`--normalize -1.0` default is fine).
* Don’t overdo contrast; `1.5–2.5` usually gives the most natural transitions.

---

> 🎓 Next: Learn how to contribute or extend Youbbly → [Contributing](Contributing)