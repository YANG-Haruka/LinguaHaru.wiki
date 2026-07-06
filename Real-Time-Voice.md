# Real-Time Voice

Translate live speech as it happens — from your **microphone** or your computer's **system audio** — with streaming captions that appear word-by-word and correct themselves into clean sentences. Great for meetings, streams and videos.

<div align="center"><img src="img/screenshots/live-voice.png" width="90%" alt="Real-Time Voice"/></div>

Requires the **Real-Time Voice** plugin ([Plugins](Plugins-Overview)).

## Two modes

* **Local** — client-side voice activity detection → on-device speech recognition (SenseVoice) → translation. Works without a cloud speech service.
* **Google (Gemini Live)** — streaming translation via Google's live model. Needs a Google API key in [Interface Management](Interface-Management).

## Use it

1. Open **Real-Time Voice** and pick a mode.
2. Choose the input: **microphone**, or **system audio** (loopback) to caption whatever is playing on your computer.
3. Choose the target language and press start.
4. Captions stream in: a live partial line while you speak, then a corrected final sentence.

## Streaming captions

* You see text **as you speak** (low latency), and the sentence is **refined** once enough context arrives — no duplicated or jumping lines.
* Sentence boundaries are detected on a stable prefix with punctuation, so captions read naturally.
* A hallucination guard and glossary terms keep the output clean and on-vocabulary.

## Desktop extras

* A movable **floating caption bar** with adjustable font size and display mode.
* Input switching between microphone and system-audio loopback.

## Tips

* For meeting/video captioning, use **system audio** as the input.
* Speaker separation (who's speaking) can be enabled so lines are prefixed by speaker.
