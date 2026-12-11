# AI Translator

**Live speech translation in a browser, on a phone, for five languages — built to say "I am not
sure" instead of inventing a sentence.**

This page describes a working system. The source is not published; see [License](#license).

---

## The problem

Five languages matter in this part of the world: English, Vietnamese, Thai, Simplified Chinese and
Indonesian. The phone apps do the job for a sentence typed by hand. They do less well when somebody
is talking at you and you are standing up, one-handed, in a market.

I wanted one page, one button, and English text appearing while the other person speaks.

## What it does

- One Start button, one language selector, one scrolling column of translated text. Nothing else on
  the screen. No source text — reading it costs attention you do not have while someone is talking.
- **Drafts while they speak.** A provisional line appears about once a second, so the page is never
  blank and you can follow the shape of the sentence.
- **A settled caption when they pause.** Rewritten in full, with the previous sentence as context, so
  it reads as English rather than as a word-for-word substitution.
- **"Unclear" instead of a guess.** If the recognition is doubtful — low confidence, too much
  compression, probably not speech — the app says so in muted italics rather than showing you a
  fluent, confident, wrong sentence. Nothing is spoken for an unclear passage.

That last point is the whole design. A translator that is wrong and certain is worse than no
translator at all.

## How it is put together

No source here, but the shape is not a secret and it explains the numbers below.

```
microphone -> voice activity detection -> recognition (GPU) -> translation model -> text on screen
                                              |                    |
                                        drafts: small model   settled: large model
                                        its own server        its own server
```

- **Two translation models, on separate servers.** The drafts run on a small fast model, the settled
  captions on a large one. They were once one model, and the results explain why they are now two: the
  drafts queued in front of the settled caption on a single-slot server, which pushed the slowest
  captions to seven seconds while the median looked fine. Latency that hides in the tail is queueing
  until proven otherwise.
- **Recognition specialists.** A general speech model handles four languages competently and one of
  them badly. Thai audio came out of the general model as mixed-script nonsense; a Thai-tuned model
  transcribed the same clip cleanly and halved the settled latency. So the specialist owns its
  language, and the generalist decides *which* language is being spoken — a specialist cannot tell you
  that it is the wrong language.
- **The language is pinned for drafts and never for the settled pass.** A pinned settled pass cannot
  notice that the speaker changed language, and a confidently wrong transcript is not flagged as
  doubtful, so the pin would never release itself. The settled pass re-detects every time.
- **The caption streams.** The first words appear about 2.3 seconds before the sentence finishes, so a
  long sentence does not mean a long blank screen.
- **Warm before serving.** The models are loaded and warmed with a phrase in each direction's own
  language before the socket accepts anyone. Two sessions once paid 23 seconds for their first caption
  because the loading happened on the reader's time.

## Measured, not claimed

From a real 11-minute phone session (Vietnamese speech, English output), read from the service's own
journal:

| measurement | value |
|---|---|
| drafts | 14, all from the language model |
| settled captions | 11 |
| draft cadence | ~1.0 s median |
| settled latency | 2.45 s median, 3.31 s p90, 3.98 s worst |
| language-gate refusals on real speech | 0 false "unclear" |

Recogniser accuracy on 80 seconds of real Vietnamese street audio, against a 290-word reference:

| recogniser | WER | time |
|---|---|---|
| large-v3 | **16.6 %** | 4.79 s |
| medium | 18.6 % | 2.93 s |
| turbo | 21.4 % | 1.66 s |
| small | 22.1 % | 1.61 s |

The instinct "add a small model for speed" is wrong here: the small model was no faster than the
distilled turbo model and slightly worse. Accuracy needed a bigger model, and the card had the room.

Latency budget for one settled caption, measured live: ~0.35 s deliberate pause for the speaker to
finish, ~0.52 s recognition, 1.5–2.6 s for the large model to write the sentence. The model is the
floor, not the plumbing — so the plumbing is not where the next gain lives.

## Things that cost real time

Kept here because they are the useful part, and because each one looked like "the app is broken":

- A reconnect must evict the stale socket, or the phone is locked out by its own previous session.
- The WebSocket port closes for about 650 ms between sessions; a client with no retry ladder tells the
  user the app is broken.
- Audio captured while nobody was attached was settled as an overdue backlog on the next connection —
  13.9-second captions on speech that had already finished, which read exactly like a slow model.
- A background browser tab throttles its timers to roughly one tick per second, so feeding audio in
  pieces makes the voice detector see a trickle and never fire.
- Whisper invents stock phrases out of noise. One appeared mid-conversation and was translated and
  shown as speech, so there is now a list of known ghosts.
- One utterance in five repeated the previous draft word for word: a full recognition and a model call
  to redraw text already on screen.

## Where it runs

A small container on a home server for the web app, plus model servers on a pair of consumer GPUs.
No cloud, no per-minute API bill, no audio leaving the house.

## Status

Running for real use, in-house. Vietnamese is measured; Thai is measured and now served by its
specialist; Chinese and Indonesian work but their recognition has not been measured against a real
recording yet. The honest state of the project is that recognition quality on accented, street-level
speech is the limit, and no amount of translation-model work fixes a wrong transcript.

## License

Text and diagrams on this page: © 2026 VCloud Casa Consulting. All rights reserved.

**The application source code is not published and is not licensed.** This page is a description of a
system we run, not a release of it. See `NOTICE`.
