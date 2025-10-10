---
# ⚙️ Setup

## 1️⃣ Requirements

To use **Youbbly**, make sure you have the following installed:

- macOS / Linux / Windows  
- Python ≥ **3.8**  
- `ffmpeg` in your system PATH  
- Python packages: `yt-dlp`, `numpy`, `pydub`

---

## 🧩 Install Dependencies

### 🖥️ macOS (Homebrew)
```bash
brew install ffmpeg
pip install yt-dlp pydub numpy
````

### 🪟 Windows (PowerShell)

```bash
choco install ffmpeg
pip install yt-dlp pydub numpy
```

### 🐧 Linux (Debian/Ubuntu)

```bash
sudo apt install ffmpeg python3-pip -y
pip3 install yt-dlp pydub numpy
```

---

## 2️⃣ Clone the Project

```bash
git clone https://github.com/KuuuGR/Youbbly.git
cd Youbbly
```

---

## 3️⃣ Quick Test

Once inside the project folder, try running the basic bilingual mix:

```bash
python3 mix_two_mp3.py --left pl.mp3 --right en.mp3 --out test_mix.mp3
```

If the command finishes successfully and you see:

```
✅ Saved: test_mix.mp3
```

then Youbbly is ready to use.

---

## 4️⃣ Update Tools (optional but recommended)

Keep your tools up to date for best results:

```bash
pip install --upgrade yt-dlp pydub numpy
brew upgrade ffmpeg  # or your system equivalent
```

---

## 5️⃣ Verify ffmpeg Availability

Check that `ffmpeg` is accessible to Python:

```bash
ffmpeg -version
```

If this prints version info, Youbbly can process audio correctly.

---

> 🧠 *Next: Learn how the bilingual mixer works → [Mixer](Mixer)*


---

