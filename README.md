# Українські меми — CESP sound pack

Ukrainian internet and political meme sounds for AI coding agents, mapped to
[CESP v1.0](https://openpeon.com/spec) events. Viral catchphrases, television
gaffes and soundboard classics — 74 clips across all seven categories.

The first Ukrainian-language pack in the OpenPeon registry.

## Install

Through any CESP-aware client (peon-ping, Workstation, …):

```
Browse packs… → search "меми" → Download
```

Or manually — drop this folder into `~/.workstation/sounds/` or
`~/.openpeon/packs/`.

## What's in it

| Clips | Category | Fires when |
|---:|---|---|
| 18 | `input.required` | the agent needs you — permission prompt |
| 13 | `task.acknowledge` | you send a message |
| 11 | `task.error` | something failed |
| 10 | `task.complete` | a turn finishes |
| 9 | `session.start` | the agent wakes up |
| 7 | `user.spam` | you click impatiently |
| 6 | `resource.limit` | tokens running low, compaction |

Every clip carries an English meaning-label in `openpeon.json`, so clients that
score clips by meaning (rather than picking at random) will fit the clip to the
moment — a short easy task gets a different "done" than a long grind.

All audio is 48 kHz mono WAV, loudness-matched to −16 LUFS / −1.5 dBTP, so
nothing jumps in volume relative to anything else. Filenames are transliterated
to ASCII (KMU 2010) so they survive URL fetching everywhere.

## Contains strong language

Roughly a sixth of the clips are unfiltered swearing — this is meme audio from
the internet, not a curated safe-for-work set. Judge accordingly before turning
it on in an open-plan office. The three preview clips are clean.

## Rights

**No ownership is claimed over any audio in this pack.**

Every clip is a short excerpt of a recording made by someone else — Ukrainian
television broadcasts, viral video and audio clips, and community soundboard
collections. Rights remain with the original broadcasters, creators and
performers. This pack is not affiliated with, endorsed by, or licensed by any of
them.

What is original here is the curation: which clips were chosen, where they were
trimmed, the loudness matching, the English meaning-labels, and the mapping to
coding events.

Distributed free of charge for personal, non-commercial use as event sounds.
Not for resale, sublicensing or commercial use.

[`ATTRIBUTION.md`](./ATTRIBUTION.md) lists every clip individually with what is
said and where it came from.

**If you hold rights to anything here and want it removed, open an issue and it
will be taken down promptly.**

## Building your own

The tooling used to build this pack — silence-splitting, loudness matching,
Whisper transcription, quote-vs-narration classification and a browser review UI
with a waveform cut editor — is documented separately. Sourcing your own clips
and running that pipeline is the intended way to make a pack like this.
