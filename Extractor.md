<html><head></head><body><div _ngcontent-ng-c2611607151="" class="markdown markdown-main-panel stronger enable-updated-hr-color" style="--animation-duration: 400ms; --fade-animation-function: linear; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;" id="model-response-message-contentr_2276816c3a564951" aria-live="polite" aria-busy="false" dir="ltr"><p data-path-to-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Here is the updated documentation. I have added a "Check Available Languages" step at the top of the <b data-path-to-node="0" data-index-in-node="101" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Basic Usage</b> section and updated the command examples with double quotes to ensure they work correctly in your <b data-path-to-node="0" data-index-in-node="211" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">zsh</b> terminal.</p><hr data-path-to-node="1" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h1 data-path-to-node="2" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🌍 YouTube Dub Extractor — <code data-path-to-node="2" data-index-in-node="27" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">yt_dub_extractor_auto_mix.py</code></h1><p data-path-to-node="3" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">The <b data-path-to-node="3" data-index-in-node="4" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">YouTube Dub Extractor</b> is Youbbly’s smart downloader.</p><p data-path-to-node="4" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">It automatically detects and downloads <i data-path-to-node="4" data-index-in-node="39" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">localized dubbed audio tracks</i> from YouTube videos</p><p data-path-to-node="5" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">— so you can later mix them with the <!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><a _ngcontent-ng-c2006642325="" target="_blank" rel="noopener" _nghost-ng-c2249870503="" href="https://www.google.com/search?q=Mixer" class="ng-star-inserted" data-hveid="0" data-ved="0CAAQ_4QMahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQgAE" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🎛️ Mixer</a><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----> for bilingual listening.</p><hr data-path-to-node="6" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="7" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🎬 What It Does</h2><p data-path-to-node="8" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">✅ Uses <b data-path-to-node="8" data-index-in-node="7" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code data-path-to-node="8" data-index-in-node="7" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">yt-dlp</code></b> to find all available dubbed audio tracks</p><p data-path-to-node="9" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">✅ Downloads each language version as a separate file (<code data-path-to-node="9" data-index-in-node="54" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">dub_pl.mp3</code>, <code data-path-to-node="9" data-index-in-node="66" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">dub_en.mp3</code>, etc.)</p><p data-path-to-node="10" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">✅ Optionally <b data-path-to-node="10" data-index-in-node="13" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">auto-mixes</b> them into bilingual stereo versions in one go</p><hr data-path-to-node="11" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="12" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🔧 Basic Usage</h2><h3 data-path-to-node="13" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">1. Check available languages</h3><p data-path-to-node="14" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Before running the extractor, use this command to see which dubbed tracks (multi-audio) are actually available for the video:</p><!----><!----><!----><!----><!----><!----><!----><div _ngcontent-ng-c1678449564="" class="code-block ng-tns-c1678449564-43 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" style="display: block; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;" data-hveid="0" data-ved="0CAAQhtANahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQgQE"><div _ngcontent-ng-c1678449564="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1678449564-43 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-43" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Bash</span><div _ngcontent-ng-c1678449564="" class="buttons ng-tns-c1678449564-43 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><button _ngcontent-ng-c1678449564="" aria-label="Kopiuj kod" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1678449564-43 mat-unthemed ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-focus-indicator" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c1678449564="" class="formatted-code-block-internal-container ng-tns-c1678449564-43" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1678449564="" class="animated-opacity ng-tns-c1678449564-43" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-43" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1678449564="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1678449564-43" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">yt-dlp -F <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"https://www.youtube.com/watch?v=hAMa1nWM49A"</span>
</code></pre><!----></div></div></div><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><p data-path-to-node="16" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><i data-path-to-node="16" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Look for entries in the <code data-path-to-node="16" data-index-in-node="24" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">ID</code> column that include language codes like <code data-path-to-node="16" data-index-in-node="67" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">audio only (en)</code>, <code data-path-to-node="16" data-index-in-node="84" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">audio only (es)</code>, etc.</i></p><h3 data-path-to-node="17" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">2. Run the Extractor</h3><p data-path-to-node="18" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Run the script with your desired languages. <b data-path-to-node="18" data-index-in-node="44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Note:</b> Always wrap the URL in double quotes <code data-path-to-node="18" data-index-in-node="87" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">" "</code> to avoid terminal errors.</p><!----><!----><!----><!----><!----><!----><!----><div _ngcontent-ng-c1678449564="" class="code-block ng-tns-c1678449564-44 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" style="display: block; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;" data-hveid="0" data-ved="0CAAQhtANahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQggE"><div _ngcontent-ng-c1678449564="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1678449564-44 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Bash</span><div _ngcontent-ng-c1678449564="" class="buttons ng-tns-c1678449564-44 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><button _ngcontent-ng-c1678449564="" aria-label="Kopiuj kod" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1678449564-44 mat-unthemed ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-focus-indicator" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c1678449564="" class="formatted-code-block-internal-container ng-tns-c1678449564-44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1678449564="" class="animated-opacity ng-tns-c1678449564-44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1678449564="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1678449564-44" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">python3 yt_dub_extractor_auto_mix.py \
  --url <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"https://www.youtube.com/watch?v=hAMa1nWM49A"</span> \
  --langs en ja es \
  --native pl \
  --auto-mix \
  --mode dual-combo \
  --fade-shape equal-power \
  --t-slow 60
</code></pre><!----></div></div></div><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><hr data-path-to-node="20" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="21" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🧩 Example Result</h2><!----><!----><!----><!----><!----><!----><!----><div _ngcontent-ng-c1678449564="" class="code-block ng-tns-c1678449564-45 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" style="display: block; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;" data-hveid="0" data-ved="0CAAQhtANahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQgwE"><!----><div _ngcontent-ng-c1678449564="" class="formatted-code-block-internal-container ng-tns-c1678449564-45" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1678449564="" class="animated-opacity ng-tns-c1678449564-45" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-45" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1678449564="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1678449564-45 no-decoration-radius" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🎬 Downloading multilingual dubs for: https://www.youtube.com/watch?v=hAMa1nWM49A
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
</code></pre><!----></div></div></div><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><hr data-path-to-node="23" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="24" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">⚙️ Options</h2>
Flag | Description
-- | --
--url | YouTube video URL (wrap in "quotes")
--langs | Target dubbed language codes (e.g., en ja es)
--native | Native language to pair each with
--auto-mix | Automatically mixes each dub with the native one
--mode | https://www.google.com/search?q=Mixer mode (split-ear, dual-combo, mono-combo)
--fade-shape | Fade type (equal-power, linear)
--t-slow | Full fade cycle time (seconds)
--contrast | Emphasis strength between language shifts
--bitrate | Output bitrate for MP3 (default: 192k)

<hr data-path-to-node="26" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="27" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🎯 Direct Downloads by Language (Manual Method)</h2><p data-path-to-node="28" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">If you want to manually download a specific dub using <code data-path-to-node="28" data-index-in-node="54" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">yt-dlp</code> directly, use these commands:</p><!----><!----><!----><!----><!----><!----><!----><div _ngcontent-ng-c1678449564="" class="code-block ng-tns-c1678449564-46 ng-animate-disabled ng-trigger ng-trigger-codeBlockRevealAnimation" style="display: block; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;" data-hveid="0" data-ved="0CAAQhtANahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQhwE"><div _ngcontent-ng-c1678449564="" class="code-block-decoration header-formatted gds-title-s ng-tns-c1678449564-46 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Bash</span><div _ngcontent-ng-c1678449564="" class="buttons ng-tns-c1678449564-46 ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><button _ngcontent-ng-c1678449564="" aria-label="Kopiuj kod" class="mdc-icon-button mat-mdc-icon-button mat-mdc-button-base mat-mdc-tooltip-trigger copy-button ng-tns-c1678449564-46 mat-unthemed ng-star-inserted" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="mat-mdc-button-persistent-ripple mdc-icon-button__ripple" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-focus-indicator" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span><span class="mat-mdc-button-touch-target" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"></span></button><!----><!----></div><!----></div><!----><div _ngcontent-ng-c1678449564="" class="formatted-code-block-internal-container ng-tns-c1678449564-46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><div _ngcontent-ng-c1678449564="" class="animated-opacity ng-tns-c1678449564-46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><pre _ngcontent-ng-c1678449564="" class="ng-tns-c1678449564-46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code _ngcontent-ng-c1678449564="" role="text" data-test-id="code-content" class="code-container formatted ng-tns-c1678449564-46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><span class="hljs-comment" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 🇵🇱 Polish</span>
yt-dlp -f <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"bestaudio[language=pl]"</span> -x --audio-format mp3 -o <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"dub_pl.%(ext)s"</span> <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"URL_HERE"</span>

<span class="hljs-comment" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 🇬🇧 English (US)</span>
yt-dlp -f <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"bestaudio[language=en]"</span> -x --audio-format mp3 -o <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"dub_en.%(ext)s"</span> <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"URL_HERE"</span>

<span class="hljs-comment" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 🇯🇵 Japanese</span>
yt-dlp -f <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"bestaudio[language=ja]"</span> -x --audio-format mp3 -o <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"dub_ja.%(ext)s"</span> <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"URL_HERE"</span>

<span class="hljs-comment" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"># 🇪🇸 Spanish</span>
yt-dlp -f <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"bestaudio[language=es]"</span> -x --audio-format mp3 -o <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"dub_es.%(ext)s"</span> <span class="hljs-string" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">"URL_HERE"</span>
</code></pre><!----></div></div></div><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><hr data-path-to-node="30" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><h2 data-path-to-node="31" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">💡 Tips</h2><ul data-path-to-node="32" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="32,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="32,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Terminal Errors:</b> If you see <code data-path-to-node="32,0,0" data-index-in-node="28" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">zsh: no matches found</code>, it's because you forgot the <code data-path-to-node="32,0,0" data-index-in-node="79" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">" "</code> quotes around the URL.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="32,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="32,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Multi-Audio:</b> The <code data-path-to-node="32,1,0" data-index-in-node="17" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">[language=xx]</code> filter only works for videos using <b data-path-to-node="32,1,0" data-index-in-node="66" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">YouTube’s native multi-audio feature</b>.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="32,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><b data-path-to-node="32,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Integration:</b> Combine this extractor with the <b data-path-to-node="32,2,0" data-index-in-node="45" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Youbbly https://www.google.com/search?q=Mixer</b> for automatic stereo creation.</p></li></ul><hr data-path-to-node="33" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><blockquote data-path-to-node="34" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><p data-path-to-node="34,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">🧠 Next: Understand how Youbbly helps your brain learn → <!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><a _ngcontent-ng-c2006642325="" target="_blank" rel="noopener" _nghost-ng-c2249870503="" href="https://www.google.com/search?q=Learning-Theory" class="ng-star-inserted" data-hveid="0" data-ved="0CAAQ_4QMahgKEwin5ca0mPCRAxUAAAAAHQAAAAAQiAE" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Learning-Theory</a><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----><!----></p></blockquote></div><!----></body></html>Here is the updated documentation. I have added a "Check Available Languages" step at the top of the **Basic Usage** section and updated the command examples with double quotes to ensure they work correctly in your **zsh** terminal.

---

# 🌍 YouTube Dub Extractor — `yt_dub_extractor_auto_mix.py`

The **YouTube Dub Extractor** is Youbbly’s smart downloader.

It automatically detects and downloads *localized dubbed audio tracks* from YouTube videos

— so you can later mix them with the [[🎛️ Mixer](https://www.google.com/search?q=Mixer)](https://www.google.com/search?q=Mixer) for bilingual listening.

---

## 🎬 What It Does

✅ Uses **`yt-dlp`** to find all available dubbed audio tracks

✅ Downloads each language version as a separate file (`dub_pl.mp3`, `dub_en.mp3`, etc.)

✅ Optionally **auto-mixes** them into bilingual stereo versions in one go

---

## 🔧 Basic Usage

### 1. Check available languages

Before running the extractor, use this command to see which dubbed tracks (multi-audio) are actually available for the video:

```bash
yt-dlp -F "https://www.youtube.com/watch?v=hAMa1nWM49A"

```

*Look for entries in the `ID` column that include language codes like `audio only (en)`, `audio only (es)`, etc.*

### 2. Run the Extractor

Run the script with your desired languages. **Note:** Always wrap the URL in double quotes `" "` to avoid terminal errors.

```bash
python3 yt_dub_extractor_auto_mix.py \
  --url "https://www.youtube.com/watch?v=hAMa1nWM49A" \
  --langs en ja es \
  --native pl \
  --auto-mix \
  --mode dual-combo \
  --fade-shape equal-power \
  --t-slow 60

```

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

| Flag | Description |
| --- | --- |
| `--url` | YouTube video URL (wrap in "quotes") |
| `--langs` | Target dubbed language codes (e.g., `en ja es`) |
| `--native` | Native language to pair each with |
| `--auto-mix` | Automatically mixes each dub with the native one |
| `--mode` | https://www.google.com/search?q=Mixer mode (`split-ear`, `dual-combo`, `mono-combo`) |
| `--fade-shape` | Fade type (`equal-power`, `linear`) |
| `--t-slow` | Full fade cycle time (seconds) |
| `--contrast` | Emphasis strength between language shifts |
| `--bitrate` | Output bitrate for MP3 (default: 192k) |

---

## 🎯 Direct Downloads by Language (Manual Method)

If you want to manually download a specific dub using `yt-dlp` directly, use these commands:

```bash
# 🇵🇱 Polish
yt-dlp -f "bestaudio[language=pl]" -x --audio-format mp3 -o "dub_pl.%(ext)s" "URL_HERE"

# 🇬🇧 English (US)
yt-dlp -f "bestaudio[language=en]" -x --audio-format mp3 -o "dub_en.%(ext)s" "URL_HERE"

# 🇯🇵 Japanese
yt-dlp -f "bestaudio[language=ja]" -x --audio-format mp3 -o "dub_ja.%(ext)s" "URL_HERE"

# 🇪🇸 Spanish
yt-dlp -f "bestaudio[language=es]" -x --audio-format mp3 -o "dub_es.%(ext)s" "URL_HERE"

```

---

## 💡 Tips

* **Terminal Errors:** If you see `zsh: no matches found`, it's because you forgot the `" "` quotes around the URL.
* **Multi-Audio:** The `[language=xx]` filter only works for videos using **YouTube’s native multi-audio feature**.
* **Integration:** Combine this extractor with the **Youbbly https://www.google.com/search?q=Mixer** for automatic stereo creation.

---

> 🧠 Next: Understand how Youbbly helps your brain learn → [[Learning-Theory](https://www.google.com/search?q=Learning-Theory)](https://www.google.com/search?q=Learning-Theory)