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

**A person's voice, 18 December 2026** (**Measured** by `jabid-navgurukul`, PR 6 alone, so the recogniser opens at the pause; Mac M1, Chrome 153, built-in speakers and microphone). "stop", "no" and "ruko", ten times each, said clearly over the assistant: stopped it 0 of 30; paused it and it carried on 17 of 30; no reaction 13 of 30. "hmm" and "achha", five times each: stopped it 0 of 10, paused 7, no reaction 3. So with a person the first cause above holds as well, and there is a third: in 13 of 30 tries the voice detector did not report a clearly spoken word while the loudspeakers were playing. Why is not known. The browser's echo cancellation thinning the voice is a guess; the same ten tries with a headset would test it. Not yet tried with a person: the recogniser open during replies (PR 9 and PR 11).

## A second machine, with a person's voice (16 December 2026)

Run by the maintainer `mayur-ng` and written up on pull requests 7 and 8. MacBook Pro (MacBookPro18,1), macOS 15.7.8, Chrome 159, the sample app on the branch of PR 9 (so PRs 7, 8 and 9 together), his own voice in English. A headset microphone for the short phrases; the laptop's loudspeakers and built-in microphone for the conversation.

| What was said | `listenAhead: false` | `listenAhead` on (the default) |
| --- | --- | --- |
| "one two three four five", about 3 s apart | "one" reached the app in 0 of 5 turns; the first 1 to 1.5 s (2 to 3 words) of every turn was lost | the recogniser heard the phrase in full on 12 of 13 tries, but only 6 turns were delivered, and "one" was in 1 of them; 7 tries were never delivered |
| "yes", ten times | 0 of 10 delivered; the detector noticed all ten (6 as speech, 4 as too short) | 2 of 10 delivered |
| A conversation of about 5 minutes over the loudspeakers | not run | 10 of 10 turns delivered, each with its first word; none of the assistant's words in the transcript; no reply cut; one false pause of about 1 s while he was silent (the echo guard, PR 9) |

All **Measured**, by hand, one person, one machine.

What the listen-ahead column showed is two defects in PR 8 as it was then, both since confirmed in the code:

- **Code.** A turn's first words were taken to begin 250 ms before the detector confirmed speech. The detector confirms only once 250 ms of speech has added up, which for short words with gaps between them is at the second or third word. The earlier words had already been reported by then and were cut off as "somebody else's". That is "three four five".
- **Code**, and **Measured** in the bench. A sound the detector called too short was dropped together with the words the recogniser had for it. In the bench's `short` scenario (one-word clips, the detector's minimum raised until it calls them too short) the old code delivered 0 of 12 and the fixed code 12 of 12.
- **Code.** While listening ahead, the log printed nothing when the detector confirmed speech and nothing when it called a sound too short. So "the detector noticed 3 of 10" in the table above is a count of turns that ended. How many of the other seven were "too short" and how many were not noticed at all is not known from that run.

Both are fixed on the PR 8 branch (16 December), with a log line for each case:

- A turn now starts at the first sound the detector noticed, at most 2.5 s before it confirmed speech.
- A sound the detector calls too short is delivered as a turn when the recogniser has one to three words for it within 0.8 s. Not when the sound began while the assistant was audible, and in PR 9 not when it began within the echo's tail after the assistant's voice. So a lone "stop" over a reply still does not interrupt.

The bar asked for on PR 8: "one" in at least 9 of 10 turns, "yes" at least 9 of 10.

## The rerun (17 December 2026)

The same maintainer, the same Mac, Chrome 159 and headset, his own voice. The sample app with no API key, so the assistant stays silent; filler words off; `listenAhead` at its default. PR 8 at `ea992fe`, PR 11 at `b0a4e86`. Tries were counted from the log. "Silence" is the time from the end of one turn to the start of the next try. Written up on pull request 8.

| # | Build | Said | Silence between tries | Result |
| --- | --- | --- | --- | --- |
| 1 | PR 8 | "one two three four five" | 5 to 7 s | "one" in **1 of 10**, the whole sentence in 0 of 10 |
| 2 | PR 8 | "yes" | 2 to 3 s | **9 of 10** |
| 3 | PR 11 | "one two three four five" | 1 to 3 s | 10 of 10 |
| 4 | PR 11 | "yes" | about 2 s | **7 of 10** |
| 5 | PR 11, `sharedMicrophone: false` | "one two three four five" | 1 to 2 s | 8 of 10 |
| 6 | PR 8 | "one two three four five" | about 1 s | 10 of 10 |
| 7 | PR 11 | "one two three four five" | 2 to 3 s | 10 of 10 |
| 8 | PR 11 | "one two three four five" | 4 to 9 s | 14 of 14 |

All **Measured**, by hand, one person, one machine, one session.

Against the bar: on PR 8 "yes" passes; "one" failed in run 1 and passed in run 6. On PR 11 "one" was 34 of 34 and "yes" 7 of 10.

**Measured, from the log of run 1.** The voice detector heard him badly in that run and in no other: it called 5 of the 10 sentences "too short", which no other sentence run did once. The recogniser heard "one" in 9 of 10 tries. **Open:** why. The maintainer's first guess, two microphone streams, does not fit run 6 (same code, 10 of 10) and his second, long silences, does not fit run 8 (PR 11, long silences, 14 of 14). Run 1 was the first of the session, and the recogniser had silently restarted just before the first try. He withdrew the guess that an open recogniser changes what the detector hears.

What run 1 showed in PR 8's code, all three **Code**, confirmed by reading it against his log:

1. **A first word reported before the detector noticed any sound was dropped.** In most tries the recogniser reported "One" before the detector's first frame of speech. The turn was taken to begin at that frame, so "One" was cut off as somebody else's.
2. **A turn taken from a "too short" sound was ended at once.** With the detector deaf to most of the sentence, the short-word rule of 16 December took the first one to three words as a turn and closed it while he was still speaking. One sentence became two turns ("One", then "Four five"), and one lost its end.
3. **A last word could be dropped.** The turn's text was sent the moment the detector ended the turn. In one try Chrome had settled "Two" and was about to report "three" as its next result; in another "five" had not been reported yet. What the browser reports after it has been told to stop was thrown away.

Fixed on the PR 8 branch on 17 December (`e4d5be6`, `5b491c0`), and merged into PRs 9 (`0f99649`), 10 (`a1bb362`) and 11 (`8c2c997`):

1. A turn the detector has confirmed also takes the words the recogniser reported up to one pause (`vad.minSilenceMs`, 1.2 s by default) before the detector's first sound; 2.5 s in all at most. Only a new utterance counts: where the recogniser was adding words less than 0.5 s before the first early word, they carry on somebody else's sentence and are left out. Without that rule the bench delivered the end of a far voice's sentence at the start of the user's turn, 4 of 4; with it, 0 of 4 (**Measured**, bench). The cost that is left: a short remark by somebody else that begins and ends in the last 1.2 s before the user speaks is taken as the start of the turn. A new log line says each time early words were taken, and how many milliseconds early. With `listenAhead: "always"` (PR 9) no early words are taken, because there they may be the assistant's own. The 1.2 s and the 0.5 s were reasoned, not measured.
2. A turn taken from a "too short" sound ends when the recogniser has reported no new word for 0.8 s. If the detector confirms speech meanwhile, it is one turn and the detector ends it. A lone "yes" whose word was reported 0.8 s or more before the detector gave up is still delivered at once.
3. The end of a turn waits for the browser to close the recognition session, at most 0.6 s, before `onFinalTranscript`. On one Windows laptop Chrome took 85 to 250 ms to close a session ([Browser and device facts](Browser-and-device-facts)), so that is the delay this adds to every turn. A new log line gives the time for each turn and says whether the last result changed the text.

On PR 11 the merge needed two changes of its own (**Code**, with tests): a session the library stopped at the end of a turn is not counted as one the browser closed early on the shared stream (two of those take the recogniser off the shared stream), and the copy of the microphone track is still released if the browser never reports the end.

On the [conversation bench](Conversation-bench), old code against new on the same night (**Measured**, computer voices): turns delivered 14 of 14 and no words lost, both; one-word answers the detector called too short 12 of 12, both; end of turn 1343 ms before, 1508 ms after (fix 3: the bench's recogniser takes 150 ms to close); first word lost in an answer 0.9 s after the assistant, 5 of 14 twice before, and 6, 6 and 7 of 14 after. That last case sits on a timing edge (the same clip flips between two runs of the same code) and no path was found by which the change could move it, but a difference of one or two in 14 is not ruled out as real.

**Not fixed by these, and Open:**

- A sentence of more than three words that the detector calls "too short" is still dropped whole, as a faint or far voice. That is the right call when the detector is right and the wrong one in a run like run 1. The cure is the detector hearing the speaker, which is the open question above.
- On PR 11, 2 of the 3 lost "yes" ended with no result from the recogniser at all. Fix 3 delivers such a word if the browser reports it after the stop. Whether it does is not known.
- On PR 8 the tenth "yes" was settled by the recogniser but the detector never noticed a sound, so no turn began. The log line for that case was held back in a run of quick answers; it now prints.

**Open:** nobody has repeated any of this with a voice since the fix. It is checked with unit tests (the three cases above replayed from his log) and the simulated bench only. Before PR 8 merges: runs 1 and 2 again on the new branch, with long silences, and the counts of the new log lines.

## A person's voice again, and a first Mac run of the bench (19 December 2026)

The same maintainer, MacBook Pro (M1 Pro), macOS 15.7, Chrome 159. All of this is **Measured** by him; the numbers and logs are in his comments on pull requests 8, 9, 10 and 11.

**The two voice tests on the new heads** (same headset as 17 December; run 1 first thing in a fresh tab with 3 to 7 s between tries, run 2 right after with 3 to 5 s):

| | PR 8 run 1 (five words) | PR 8 run 2 ("yes") | PR 11 run 1 (five words) | PR 11 run 2 ("yes") |
| --- | --- | --- | --- | --- |
| Delivered whole | 5 of 10 | 9 of 10 | 7 of 10 | 9 of 10 |
| Sentences the detector missed or called too short | 5 | 0 | 1 | 1 |
| Stops where Chrome had not closed the session after 600 ms | 0 of 5 | 0 of 9 | 2 | 1 |
| Silent restarts | 0 | 1, after the run | 0 | 0 |

- The three fixes of 17 December hold: every try the detector caught was delivered whole, a first word that came before the detector was kept, and no last word was lost.
- PR 8 on its own still fails the five-word run, and not because of restarts. The detector on its own stream missed whole sentences that the recogniser heard. With one shared stream (PR 11) it missed 1 of 10. Pull requests 8 to 11 are therefore judged together, on PR 11.
- New on PR 11: Chrome sometimes does not end a session. After each of the 3 such stops the next try went wrong, and once the recogniser heard nothing for about a minute after a confirmed interruption. Fixed on the branch in `63195e2` (abort, then replace the recogniser); not yet seen in a browser. See [Open questions](Open-questions), row 17.

**Echo guard (PR 9), built-in microphone and speakers:** the assistant did not pause at its own voice in 17 replies, with the guard off (10) or on (7). Sentence interruptions stopped it 11 of 11 times (7 at normal volume, 4 at full volume); each lost its first one or two words, because in the default mode the recogniser opens after the pause. With headphones, 1 of 3. With a podcast playing from the same speakers the person's interruptions got through 0 of 3 or 4 times and the podcast caused one false interruption and three false turns.

**`listenAhead: "always"`:** on the recogniser's own microphone it wrote down every reply of the assistant; none became a turn while nobody spoke, but on interruptions the assistant's words leaked into the person's turn in at least 4 of 6. On the shared microphone (PR 11) the same test gave 4 of 4 interruptions with none of the assistant's words.

**One word:** "stop" never stopped the assistant (about 5 tries with `"always"`, 1 with the default, 0 of 15 in the bench), although on the shared stream the recogniser wrote "Stop" each time. See [Open questions](Open-questions), row 2.

**The room bench on the Mac** (`npm run bench:room -- --yes --voices=m` on PR 11's head, built-in microphone, built-in speakers at 69%, quiet room, 27 clips made with macOS `say`):

| | This Mac | The Windows laptop |
| --- | --- | --- |
| Echo removed by the browser | 20.7 dB | 23 to 29 dB |
| `start()` to audio captured, `stop()` to `end` (median) | 211 ms, 139 ms | about 150 ms, 85 to 250 ms |
| Turns delivered, listen-ahead off / on | 4 of 7 / 7 of 7 | 0 to 1 of 7 / 6 of 7 |
| First word lost, off / on | 7 of 7 / 0 of 7 | 14 of 14 / 2 of 14 |
| Words lost with listen-ahead on | 0 of 48 | 25 of 96 |
| Self-pauses with nobody speaking | 0 in each setting | 0 or 1 per run |
| Recogniser wrote the assistant's words, own microphone / shared stream | 0 of 3 / 0 of 3 | 8 of 10 / 0 of 7 |
| One-word stops confirmed | 0 of 15 | 0 |

Chrome stopping partway through long sentences, seen on Windows, did not happen on the Mac. The "own microphone 0 of 3" on the Mac does not match his real conversations, where the recogniser wrote down every reply, so that check cannot be trusted as a negative on macOS ([Open questions](Open-questions), row 19).

## What this changes

- **Code, PR 11:** in `"vad"` mode on desktop the recogniser listens to the detector's stream (`stt.sharedMicrophone`, on by default, off on phones).
- **Measured:** the reason given for PR 8 (first words lost) holds in a real browser and is stronger than the bench said.
- **Measured:** the reason `"always"` was opt-in (the recogniser hearing the assistant) is real with the recogniser's own microphone and gone with the shared stream.
- **Open:** whether `"always"` should become the default once PR 11 is in. It needs the person-speaking check first.
