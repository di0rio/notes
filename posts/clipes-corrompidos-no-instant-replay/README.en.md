---
title: 8 of my 14 clips opened broken, and it was the file size
description: NVIDIA's Instant Replay was saving Valorant clips with a smeared start. how my first scan fooled me, the math that pointed to a buffer wrapping around, and the tool that came out of it
date: 2026-12-23
---

# 8 of my 14 clips opened broken, and it was the file size

## tl;dr

I had 14 Valorant clips saved by the NVIDIA App's Instant Replay, and 8 of them opened grey, green or smeared. the damage was always a single block, at the start, 7 to 26 seconds long. measuring every clip on the machine, the ones with up to 850 MiB of video were fine and the ones with 874 MiB or more were broken. the simplest reading is a **900 MB circular buffer that wraps around and writes over the start**. out of that came [clipfix](https://github.com/di0rio/clipfix), which finds the bad part and cuts it off without re-encoding.

## the file looked whole

`ffprobe` opened all 14 with the right duration. but when decoding everything, a good clip gave 0 errors and a bad one gave around 21,600 lines of this:

```text
no frame!
Invalid data found
reference count overflow
```

I went to look at the bytes, in a session with Claude Code. in an MP4 with H.264, each frame comes with 4 bytes saying its size and then the content. in the bad clips the size was **always right**. the next byte, which says what kind of frame it is, was garbage: `0xD9`, a value that isn't even allowed there.

so the file was put together correctly around content that was already broken.

## my first scan fooled me

to find out how big the damage was, the first scan looked only at that byte: if the value was possible, the frame counted as good. the result was damage all over the place, in 284 holes.

except random garbage hits a possible value about **11% of the time**. the "good frames" in the middle of the damage were luck.

with a stricter check, the 284 holes became one block per clip:

| clip | corrupted frames | how far it goes |
| --- | --- | --- |
| Nov 27, 21:52 | 421 of 6019 | 7.0 s |
| Nov 29, 00:45 | 1545 of 6003 | 25.8 s |
| Dec 12, 12:21 | 1570 of 6029 | 26.2 s |
| Dec 12, 12:43 | 860 of 6007 | 14.3 s |

the other four are the same: one continuous block at the start and everything intact after it.

that changed what was possible. with small scattered holes, you could try to make up the missing frames from their neighbours. with 26 seconds in a row missing, there are no neighbours.

## the math that explained it

the next day I measured all 28 clips on the machine, with the replay set to 100 seconds:

- 15 clips had up to 850 MiB of video. all clean;
- 13 had 874 MiB or more. all corrupted;
- in those 13, the good part was always 853 to 858 MiB, whether the damage lasted 2 seconds or 26.

900 MB is 858.3 MiB.

and the garbage belonged to someone. the bad bytes were **newer frames from the same clip**, always about 858 MiB away. in 3 clips that I checked 1 KiB at a time, at least 98.2% of the garbage had a copy further ahead in the file.

that's what happens when a 900 MB circular buffer is too small: it wraps around and writes the end of the replay over the start. my clips run at about 93 Mbps, so 100 seconds come to around 1.16 GB. it doesn't fit.

NVIDIA hasn't confirmed any of this, and I don't know if the buffer size changes with the settings. by the math, 100 seconds only fit up to about 72 Mbps.

## what can be saved

the original start was overwritten, so it isn't coming back. what you can do is cut at the first clean keyframe, which is a frame that opens on its own, without depending on the ones before it. and cut by copying, without re-encoding, so the rest keeps the quality it had.

the first version of clipfix was a Python script and took 1.84 s per clip, almost all of it waiting on `ffprobe`. the Rust version reads the MP4 tables directly and takes **0.17 s** on a 1.1 GB clip:

```text
$ clipfix scan "D:\Clips"
D:\Clips\a.mp4: h264, 6003 packets, 1545 corrupted
  corrupted 0.00s .. 8.55s
  corrupted 8.62s .. 25.78s
  clean segment 26.00s .. end
```

that jump from 8.55 to 8.62 is 3 frames that really are good, lost in the middle of the garbage. but one or two "good" frames surrounded by garbage are almost always luck, so `scan` counts them as bad:

```rust
// src/scan.rs
for (bad, range) in runs.iter().skip(1).take(runs.len().saturating_sub(2)) {
    if !bad && range.len() <= ISLAND {
        for s in &mut report.samples[range.clone()] {
            s.bad = true;
        }
    }
}
```

tested with random garbage, it catches 99.87% in H.264 and 99.91% in HEVC. on the 6 clean clips, no false alarms.

## what's still missing

between the end of the garbage and the first clean keyframe there are a few whole frames left, up to about 0.5 s per clip, that don't open because they depend on a picture that's gone. I have a research script that rebuilds part of that. in 12 of the 13 clips the picture came out recognizable, but with tears, so it didn't make it into the tool.

`refill` fills the hole with another recording of the same moment, like Valorant's own replay. it passed the test with a good clip that I erased on purpose. it still has to be tested with the replay of a clip that really got corrupted.

## what I take from this

- **a loose check makes up patterns.** an 11% hit rate by luck was enough to break the blocks into 284 holes;
- **measure the good clips too.** the cause only showed up when the 15 clean ones went into the math;
- **see where the time goes before rewriting.** the slow part wasn't Python, it was calling `ffprobe`.

all the measurements, step by step, are in [`docs/HISTORICO.md`](https://github.com/di0rio/clipfix/blob/main/docs/HISTORICO.md) in the repository (in Portuguese).
