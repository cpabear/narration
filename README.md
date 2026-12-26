# CPA Bear narration

The voice recordings for the CPA Bear video series, kept so that no session has to pay for them again. The scripts, and the code that makes the videos, are in [cpabear/cpabear](https://github.com/cpabear/cpabear), under `videos/`.

## What is here

- **A folder for each section and video,** with the names they have in `videos/`: `far/10-1-five-steps-of-revenue`.
- **Two files for each passage.** The `.ogg` is the sound (Opus, 48 kHz, one channel). The `.json` beside it has the words the voice was given and the time of each character. ISC has two voices: the recordings with a `rate` of 24000 are Rob's, from Mistral, and the rest are Lauren's, from ElevenLabs, from before the section changed voice.
- **`earlier/`** holds takes that no script uses now, because the words changed or were read again. They have times but no words.

A file's name is a fingerprint of its words, the voice, and the voice's settings. The code looks a passage up by that name, so do not rename anything.

## Bring recordings back to a new machine

Unpacked, a recording is about 30 times larger, and a section can take over 10 GB. So bring back only what you are working on. This downloads one section:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/cpabear/narration ../narration
git -C ../narration sparse-checkout set isc
.venv/bin/python videos/tools/voices.py restore ../narration isc
```

Run it from the root of the book's repository, after the setup in `videos/README.md`.

## Save new recordings

After voicing, and before the session ends:

```bash
.venv/bin/python videos/tools/voices.py save ../narration isc
git -C ../narration add --all
git -C ../narration commit -m "ISC 1.1 to 1.5"
git -C ../narration push
```

`save` adds only what is missing, and it never removes anything. If the push is refused because another session pushed first, run `git -C ../narration pull --rebase`, then push again. Two sessions touch the same file only if both voiced the same passage, and then either one will do.

Keep each push under about 500 MB. GitHub refuses a push over 2 GB.
