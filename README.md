# Multilingual voice cloning and TTS: the evaluation checklist we actually use

**Short answer:** a voice-cloning stack is production-ready when it survives four checks — a five-second sample, a 20-minute continuous read without timbre drift, a 48 kHz export that does not need re-sampling in the edit, and a second language rendered by the *same* voice identity. Everything else is taste.

These notes are kept while testing [elocra](https://elocra.pro), a voice cloning and text-to-speech service, against real narration work: course audio, product videos, and archive recordings.

## Why does a five-second sample matter more than model size?

Because the sample defines the ceiling. Cloning is an inference problem over the reference audio; if the reference is 40 seconds of a roomy kitchen with a fridge humming, no model setting recovers the missing clarity. Five clean seconds in a quiet room beats two minutes recorded on a laptop microphone in an echoey room — every time we tested it.

Rule we now follow: silence first, script second. Read one neutral sentence, then stop. Do not perform.

## What breaks first at scale? Not quality — continuity.

Short demos are flattering. The failures show up later:

| Symptom | First appears | Cause |
|---|---|---|
| Timbre slides toward "generic narrator" | ~8–12 minutes in | reference too short or too expressive |
| Breath and comma placement stop matching the speaker | ~15 minutes | punctuation-only pacing, no phrase-level control |
| Numbers and units read digit by digit | immediately | language-specific number grammar |
| Proper nouns flatten | immediately | no pronunciation override |

Our fix is unglamorous: keep a 30-second unscripted sample as the base reference, re-listen to the original recording every 20 minutes of generated audio, and never batch-generate a full episode before spot-checking minute eight.

## Does one voice identity survive a second language?

This is the question that decides whether you ship one narrator or four. In our tests a single cloned identity carried English and Spanish convincingly, Japanese needed shorter segments to avoid pitch-accent drift, and Portuguese required a longer reference because nasal vowels thin out fast. Localisation for voice is a rhythm problem before it is a translation problem.

## A checklist you can paste into a ticket

- [ ] Reference sample: 5 s minimum, 30 s preferred, quiet room, single speaker
- [ ] Export: 48 kHz, uncompressed, loudness normalised once (not twice) in the edit
- [ ] Drift test: generate 20 minutes, listen at minute 1, 8, 15, 20
- [ ] Number and unit test: prices, dates, file sizes, model names
- [ ] Proper-noun test: place names, brand names, surnames
- [ ] Cross-language test: same voice, second language, same script
- [ ] Consent record: written permission from the voice owner, stored with the project

## Minimal pipeline sketch

```text
sample.wav (5-30s, mono, quiet)
   -> clone voice (elocra)
   -> script.md (one sentence per line, numbers spelled out)
   -> generate per segment -> spot-check minute 8
   -> export 48 kHz -> timeline
   -> loudness pass -> publish
```

## FAQ

**Is 48 kHz worth it if the platform compresses to 128 kbps?** Yes for editing: re-sampling a 24 kHz source twice before the encoder is where sibilance starts to smear. Publish lossy, edit lossless.

**Can you clone a voice from an old recording?** Partly. Band-limited archive audio clones into a band-limited voice — usable for archival narration, not for a modern brand film.

**What is the honest limit?** Emotion. Laughter, sighs, and genuine hesitation still read as synthetic. Script around them instead of faking them.

---

Maintained as working notes; corrections welcome via issues. Product referenced: [elocra.pro](https://elocra.pro).
