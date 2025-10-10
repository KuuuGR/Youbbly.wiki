# 🎛️ Mixer — `mix_two_mp3.py`

The **Youbbly Mixer** is the heart of the project.  
It blends two MP3 tracks (for example, a dubbed Polish and an English version of the same video)  
into one synchronized **stereo** mix — using smooth, sinusoidal crossfades that alternate focus between the languages.

This produces an immersive effect — as if two narrators are circling around you, trading the stage of attention.

---

## ⚙️ Core Concept

Youbbly doesn’t just merge two tracks; it modulates them over time.  
Each ear receives a controlled mix of both languages that slowly oscillates —  
creating **alternating dominance** between your native and target language.

---

## 🎚️ Mix Modes

| Mode | Description | Listening Experience |
|------|--------------|----------------------|
| `split-ear` | Each language locked to one ear (L/R) | Classic stereo split |
| `dual-combo` | Both languages audible in both ears with opposite weights | Dynamic “around your head” feeling |
| `mono-combo` | Both merged into a centered mono sound | Passive, relaxed blend |

Example visualization for **dual-combo**:

| Phase | Left Ear | Right Ear |
|-------|-----------|-----------|
| 0°    | 🇵🇱 max, 🇬🇧 min | 🇵🇱 min, 🇬🇧 max |
| 45°   | 🇵🇱 ↘, 🇬🇧 ↗ | 🇵🇱 ↗, 🇬🇧 ↘ |
| 90°   | 🇵🇱 min, 🇬🇧 max | 🇵🇱 max, 🇬🇧 min |
| 135°  | 🇵🇱 ↗, 🇬🇧 ↘ | 🇵🇱 ↘, 🇬🇧 ↗ |
| 180°  | cycle repeats | cycle repeats |

---

## 🔄 Fade Shapes

| Shape | Description |
|--------|-------------|
| `equal-power` | Natural loudness curve; ensures constant perceived volume |
| `linear` | Simpler fade with sharper transitions |
| `contrast` | Multiplier (>1.0) that exaggerates differences between languages |

---

## 🔧 Example Usage

```bash
python3 mix_two_mp3.py \
  --left dub_pl.mp3 \
  --right dub_en.mp3 \
  --out mix_pl_en.mp3 \
  --mix-mode dual-combo \
  --fade-shape equal-power \
  --contrast 2.5 \
  --t-slow 60
```

## ✅ Output:
```
Saved: mix_pl_en.mp3 | mode=dual-combo, shape=equal-power, contrast=2.5, T=60s
```
---

## 🎚️ Key Parameters

|Flag|Description|
|---|---|
|`--left`, `--right`|Input MP3s (mono recommended)|
|`--out`|Output filename|
|`--mix-mode`|Select `split-ear`, `dual-combo`, or `mono-combo`|
|`--fade-shape`|Crossfade type (`equal-power`, `linear`)|
|`--t-slow`|Duration of a full fade cycle (seconds)|
|`--contrast`|Emphasizes one language per phase (1.0 = neutral)|
|`--auto-align`|Optional synchronization using waveform correlation|
|`--f-micro`|Adds subtle “breathing” modulation for realism|
|`--depth`|Micro-modulation intensity (0–1)|

---

## 🧠 Listening Notes

- 🎧 **Use headphones** for full stereo immersion.
- 🧘 The dual-combo mode works best for long-form content like podcasts, interviews, and films.
- 🏃 Try listening during walks or runs — rhythm supports linguistic retention.
- 📚 Over time, your brain learns to anticipate meaning in both languages naturally.
    
---

> ▶️ Next: Extract multilingual audio from YouTube → [[Extractor]]
