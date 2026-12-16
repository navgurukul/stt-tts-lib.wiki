The library on the real thing: a real microphone, real loudspeakers and Chrome's own recogniser. It arrives with PR 10 (`npm run bench:room`); the shared microphone it led to is PR 11. Everything on this page is **Measured** on 16 December 2026 on one machine, unless marked otherwise:

- Windows 11 laptop, Chrome 159, laptop loudspeakers at 50%.
- Default microphone: a USB microphone. The built-in microphone array returned silence and was not used.
- Voices: the bench's computer voices. The assistant plays through the library's player. The "user" clips are played by another program, so Chrome's echo canceller does not know them and treats them as a voice in the room.
- No person spoke in the runs quoted here. One early run picked up somebody talking in the room and was thrown away.

One room, one microphone, one volume. Treat every count as "here", not "everywhere", until somebody repeats it. [Open questions](Open-questions) says what still needs a person.

## Running it

```bash
npm run bench:room -- --yes                      # everything, about 15 minutes
npm run bench:room -- --yes --voices=m           # one voice, about 8 minutes
npm run bench:room -- --yes --only=devices,timing,hears,hears-own-stream
```

It opens the microphone, plays voices aloud, and sends what the microphone picks up to the browser's speech service for the whole run: that is why it wants `--yes`. Quiet room, loudspeakers on, no headphones, nobody talking. Chrome's automatic gain moves the system microphone volume while it runs (here from 84% to 92%): note it first and put it back. `bench/README.md` lists every scenario and switch.

## What it showed

### 1. A recogniser opened in the middle of speech returns nothing

With `listenAhead: false` the recogniser is opened when the voice detector reports speech. Chrome then reported no `speechstart` and no result for the rest of that turn, although the voice went on for up to three seconds.

| | `listenAhead: false` | `listenAhead: true` |
| --- | --- | --- |
| Turns delivered, two voices | 1 of 14 | 12 of 14 |
| Turns that lost their first word | 14 of 14 | 2 of 14 |
| Turns delivered, one voice, two more runs | 0 of 7, 0 of 7 | 6 of 7, 6 of 7 |
| Turns delivered, one voice, recogniser on the shared stream (PR 11) | 0 of 7 | 6 of 7 |

The simulated [bench](Conversation-bench) assumed only the words before the recogniser opened were lost and gave 8 of 14. The real browser is worse: the whole turn is lost. This settles the first half of what was open question 2 for this machine. The two turns not delivered with listen-ahead on are "Five." in both voices, which Chrome never recognised from these clips.

The same thing breaks interruptions: when the detector pauses the assistant and only then opens the recogniser, the recogniser returned nothing in 2 of 3 sentences, and the assistant carried on ("Not enough speech").

### 2. Chrome stops sending words partway through long sentences

With listen-ahead on, 25 of 96 words were lost (9, 11 and 16 of 48 in the one-voice runs), nearly all at the ends of the longer sentences: "I finished my homework and then I went out to play cricket" arrived as "I finished my homework and then I went". The log of Chrome's own events shows that Chrome sent no further result after that point and nothing more when the session was stopped. The library passed on everything it was given. **Code:** `STTLogic` has a "freeze guard" for Chrome on Windows and Linux that describes the same behaviour. **Open:** whether this happens with a person's voice at normal loudness, or is down to computer voices over a weak loudspeaker path.

### 3. Chrome's recogniser hears the loudspeaker, unless it is given our stream

| The recogniser listened to | Wrote down some of the assistant's words | Wrote down a voice in the room right after |
| --- | --- | --- |
| Its own copy of the microphone (what it does by default) | 8 of 10 runs | 9 of 10 |
| The stream the voice detector uses, through `recognition.start(track)` | 0 of 7 runs | 7 of 7 |

Three more runs with the assistant at quarter volume are left out of the first row: the recogniser wrote nothing at all in them, the room voice included.

In whole conversations on PR 11 the same held: with the recogniser open during the assistant's replies and nobody speaking, Chrome sent no text at all in two runs of four sentences (full and quarter volume), and all 27 recogniser sessions of that run were started on the shared stream.

This answers what was open question 10: yes, it does, so `listenAhead: "always"` on its own is not safe with loudspeakers. It is also the reason for PR 11 (`stt.sharedMicrophone`): each recognition session is started on a copy of the detector's track. Two further runs on our stream ended with Chrome's "no-speech" while the assistant was talking at full volume, which says the same thing another way.

With the shared stream the recogniser also opens faster: about 10 ms from `start()` to `audiostart`, against a median of about 150 ms (115 to 184 ms, 20 runs) when it opens the microphone itself. Stop to `end` took 85 to 250 ms.

### 4. What the browser's echo canceller does

| At the microphone | Untouched | As the library gets it |
| --- | --- | --- |
| Room noise | about -56 dB | about -55 dB |
| The assistant, played at -19 dB | -39 to -47 dB | -48 to -52 dB |
| A voice in the room | -37 to -47 dB | -22 to -28 dB |

The browser takes 23 to 29 dB of the assistant's voice out of the stream the library uses (five runs), beyond what it does to a voice in the room, which automatic gain lifts. What is left of the assistant is 3 to 8 dB above the room noise.

With nobody speaking and the assistant saying four sentences, it paused itself 0, 0 and 0 times with the echo guard off, and 1, 0 and 0 times with it on; it never interrupted itself. So on this machine the echo canceller already does most of what the bench's echo scenario (which has no echo canceller) needed the guard for. This is what open question 3 asked, for one machine.

### 5. Interruptions depend on the user being louder than the echo

At full volume the "user" clip and the assistant's echo arrive at the microphone equally loud, because both come out of the same loudspeaker. The echo canceller then removes much of the user's voice too: it reached the library at -27 to -57 dB against -25 dB when the assistant was silent.

| Voice in the room over the assistant | Equal loudness | Voice about 11 dB louder than the echo (`--volume=0.25`), recogniser on its own microphone | Same, recogniser on the shared stream (PR 11) |
| --- | --- | --- | --- |
| Sentences: assistant paused / interruption confirmed | 5 of 9 / 0 of 9 | 5 of 6 / 3 of 6 | 6 of 6 / 2 of 6 |
| One word ("stop", "wait"): paused / confirmed | 1 of 25 / 0 of 25 | 9 of 15 / 0 of 15 | 12 of 30 / 0 of 30 |
| "Okay", "right": paused / confirmed | 0 of 2 / 0 of 2 | 0 of 2 / 0 of 2 | 2 of 2 / 0 of 2 |

Each count adds the settings tried (usual, echo guard off, recogniser open during replies); the result files have them apart. Fifteen of the one-word tries at equal loudness were on the shared stream.

The equal-loudness column is the hard case and no setting of the library changed it, the shared stream included: what the browser has removed cannot be detected. A person usually sits closer to the microphone than the loudspeaker's echo is loud, so the other columns are nearer to normal use, but that is an assumption until a person tries it (open question 11).

**No single word was ever confirmed as an interruption: 0 of 70.** Two different causes:

- With the recogniser opened at the pause, it starts in the middle of the word and returns nothing (finding 1).
- With the recogniser open during replies on the shared stream, Chrome reported that it heard speech within 150 ms of the word beginning in 5 of 10 tries, but sent no text for it, neither in the 1.2 seconds the library waits nor after the session was stopped. A one-word answer said alone into a quiet room ("Yes.") was written down. So the word is damaged while the assistant is still talking over it, before the assistant pauses.

So the shared stream removes the reason not to keep the recogniser open during replies, but on this machine with these voices it does not by itself make "stop" work. **Open:** the same with a person speaking.

## What this changes

- **Code, PR 11:** in `"vad"` mode on desktop the recogniser listens to the detector's stream (`stt.sharedMicrophone`, on by default, off on phones).
- **Measured:** the reason given for PR 8 (first words lost) holds in a real browser and is stronger than the bench said.
- **Measured:** the reason `"always"` was opt-in (the recogniser hearing the assistant) is real with the recogniser's own microphone and gone with the shared stream.
- **Open:** whether `"always"` should become the default once PR 11 is in. It needs the person-speaking check first.
