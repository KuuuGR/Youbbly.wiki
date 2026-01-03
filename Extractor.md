# 🌍 YouTube Dub Extractor — `yt_dub_extractor_auto_mix.py`

The **YouTube Dub Extractor** is Youbbly’s smart downloader.  
It automatically detects and downloads *localized dubbed audio tracks* from YouTube videos  
— so you can later mix them with the [🎛️ Mixer](Mixer) for bilingual listening.

---

## 🎬 What It Does

✅ Uses **`yt-dlp`** to find all available dubbed audio tracks  
✅ **Bypasses Bot Detection:** Supports browser cookies to avoid "Sign in to confirm you are not a bot" errors.  
✅ Downloads each language version as a separate file (`dub_pl.mp3`, `dub_en.mp3`, etc.)  
✅ Optionally **auto-mixes** them into bilingual stereo versions in one go  

---

## 🔧 Basic Usage

### 1. Check available translations
Use `yt-dlp` with cookies to see what languages are hidden behind the login wall:

```bash
yt-dlp --cookies-from-browser firefox -F "url"

use command
```
2. Run the Extractor

```bash

python3 yt_dub_extractor_auto_mix.py \
  --url "[https://www.youtube.com/watch?v=xldMXTPGMGI](https://www.youtube.com/watch?v=xldMXTPGMGI)" \
  --langs ru uk es pl \
  --native es \
  --cookies-from-browser firefox \
  --auto-mix \
  --mode dual-combo \
  --fade-shape equal-power \
  --t-slow 60

````


---


## 🧩 Example Result


```

🎬 Downloading multilingual dubs for: https://www.youtube.com/watch?v=hAMa1nWM49A

🌍 Languages: pl, en, ja, es

🎧 Extracting and converting to MP3...

✅ Saved: dub_pl.mp3

✅ Saved: dub_en.mp3

✅ Saved: dub_ja.mp3

✅ Saved: dub_es.mp3


🎛️ Mixing pairs:

mix_pl_en.mp3

mix_pl_ja.mp3

mix_pl_es.mp3

```


---


## ⚙️ Options

<html><head></head><body>
Flag | Description
-- | --
--url | YouTube video URL
--langs | Target dubbed language codes (e.g., en ja es)
--native | Native language to pair each with
--cookies-from-browser | NEW: Extract cookies from browser (firefox, chrome) to bypass bot detection.
--auto-mix | Automatically mixes each dub with the native one
--mode | Mixer mode (split-ear, dual-combo, mono-combo)
--fade-shape | Fade type (equal-power, linear)
--t-slow | Full fade cycle time (seconds)
--contrast | Emphasis strength between language shifts
--bitrate | Output bitrate for MP3 (default: 192k)

</body></html>

## 🎯 Direct Downloads by Language (Manual Method)


If you want to manually download a specific dub using format filters:


```bash

# 🇵🇱 Polish

yt-dlp -f "bestaudio[language=pl]" -x --audio-format mp3 -o "dub_pl.%(ext)s" "<url>"


# 🇬🇧 English (US)

yt-dlp -f "bestaudio[language=en]" -x --audio-format mp3 -o "dub_en.%(ext)s" "<url>"


# 🇯🇵 Japanese

yt-dlp -f "bestaudio[language=ja]" -x --audio-format mp3 -o "dub_ja.%(ext)s" "<url>"


# 🇪🇸 Spanish

yt-dlp -f "bestaudio[language=es]" -x --audio-format mp3 -o "dub_es.%(ext)s" "<url>"

```


---


## 💡 Tips


* Use `yt-dlp -F "url"` to list all available languages and formats.

* The `[language=xx]` filter works best for videos with **YouTube’s “multi-audio” dubbing**.

* If the video does **not** have multilingual tracks, Youbbly will simply extract one version.

* Combine this extractor with the **Youbbly Mixer** for automatic stereo creation.


---


> 🧠 Next: Understand how Youbbly helps your brain learn → [Learning-Theory](Learning-Theory) 