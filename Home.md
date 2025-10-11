# 🎧 Youbbly

**Youbbly** is an open-source experimental toolkit for immersive bilingual and multilingual audio learning.

It automatically downloads dubbed audio tracks from YouTube and mixes them into synchronized stereo experiences.  
By slowly crossfading between two languages, Youbbly creates a natural, rhythmic language immersion — as if both versions were *talking around you*.

---

## ✨ Highlights

- 🎙️ **Extract multilingual YouTube dubs** automatically (`yt-dlp`)
- 🎚️ **Smart stereo mixer** with sinusoidal crossfades
- 🧩 **Mix modes**: split-ear, dual-combo, mono-combo
- ⚙️ **Fully configurable** fade shape, phase, and modulation
- 🧠 **Language-learning optimized** — train your ear across real speech

---

## 🚀 Example Command

```bash
python3 yt_dub_extractor_auto_mix.py \
  --url "https://www.youtube.com/watch?v=hAMa1nWM49A" \
  --langs en ja es \
  --native pl \
  --auto-mix \
  --mode dual-combo --fade-shape equal-power --t-slow 60
```

🎵 Output:
``` bash
dub_pl.mp3
dub_en.mp3
dub_ja.mp3
dub_es.mp3
mix_pl_en.mp3
mix_pl_ja.mp3
mix_pl_es.mp3
```

📚 Learn More

[[Setup]](Setup)
[[Extractor]](Extractor)
[[Mixer Details]](Mixer Details)
[[Extractor Guide]](Extractor Guide)
[[Learning Concept]](Learning Concept)
[[Mixer]](Mixer)

- [Learning Theory](Learning-Theory)
- [Advanced Usage](Advanced-Usage)
- [Contributing](Contributing)

- [GitHub Repository](https://github.com/KuuuGR/Youbbly)
- [Discussions](https://github.com/KuuuGR/Youbbly/discussions)
- [Issues](https://github.com/KuuuGR/Youbbly/issues)