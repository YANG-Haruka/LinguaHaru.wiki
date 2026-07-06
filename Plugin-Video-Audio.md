# Video & Audio

The **Video/Audio** plugin transcribes speech from video or audio files into subtitles, then translates them — so you get a subtitle file (optionally **bilingual**) for any clip. ffmpeg is bundled (via imageio-ffmpeg); no PATH install needed.

Install from [Plugins](Plugins-Overview) (then restart).

## Translate a video or audio file

1. Add an MP4, MKV, MP3, WAV… on [File Translation](File-Translation).
2. Choose the target language.
3. Optionally toggle **Translate subtitles** (off = transcribe only, no translation).
4. **Start Translation** — you get a subtitle file with the translated (or bilingual) lines.

## Speech-to-text models

Choose the STT model in [Model Management](Model-Management):

* **SenseVoice Small** — default; fast, covers Chinese/English/Japanese/Korean/Cantonese.
* **Faster-Whisper** — tiny / base / small / large-v3-turbo; supports more languages but larger and slower.
* **Qwen3-ASR** and an anime-tuned Whisper are also available.

The first use of a model downloads it automatically. On a supported NVIDIA GPU, transcription runs on the GPU.

## Bilingual subtitles

Enable [bilingual output](Translation-Options) to get original + translation stacked per cue — handy for language learning or dual-language releases.

## Related

* For **live** speech (not a file), use [Real-Time Voice](Real-Time-Voice).
* Subtitle files on their own (SRT/VTT/ASS/SSA/LRC) are translated by the built-in engine without this plugin.
