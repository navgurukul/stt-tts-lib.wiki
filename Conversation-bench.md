A repeatable test of a spoken conversation in `"vad"` mode. It arrives with PR 7. Everything on this page is **Measured** on the bench, in December 2026, unless marked otherwise. Read "What is real" before quoting any number.

## Running it

```bash
powershell -File bench/make-clips.ps1   # once, on Windows: makes the voice clips
npm run bench                           # all scenarios, headless Chrome
npm run bench -- --only=turn,pause      # some of them
npm run bench -- --only=echo --echoLevels=-12 --log=1
```

A full run takes 10 to 17 minutes, depending on the branch. One run at a time: it uses fixed ports. Results go to `bench/results/<label>.json`, with one row per clip. `bench/README.md` lists every switch.

## What is real and what is a stand-in

| Part | On the bench |
| --- | --- |
| Voice detector (Silero), conversation layer, interruption logic, audio player | Real, the library's own code |
| Microphone | Stand-in: a Web Audio graph. No real microphone is opened. |
| Recogniser | Stand-in. It is scripted from each clip's word timings and takes 300 ms from `start()` to hearing anything. Nothing is sent to a speech service. |
| The user | Computer voices: two Windows voices, 50 clips |
| The assistant's voice | Recorded clips in place of Piper |
| Echo | The assistant's audio fed back into the microphone 40 ms late at a fixed level. No echo cancellation, no automatic gain, no room. |

So the numbers say what the library does **if the recogniser behaves as modelled**. One number in that model was measured (see [Browser and device facts](Browser-and-device-facts)); the rest are assumptions. Nothing here used a real microphone, real loudspeakers or a phone. [Open questions](Open-questions) 2, 3, 9, 10 and 11 are the checks that would confirm or overturn this page.

The [Real-room test](Real-room-test) has since checked three of the model's assumptions against a real browser, on one machine. The first-word loss is real and worse than modelled (a recogniser opened mid-speech returns nothing at all). The echo scenario here has no echo canceller, and the browser's removed 23 to 29 dB, so this bench overstates how often the assistant pauses itself. And the recogniser does hear the assistant on its own microphone, as scenario 3 below assumed it might.

## Results

"Base" is PR 2 with PR 5 and PR 6 merged. Each later column adds one pull request.

| Measure | Base | + listen-ahead (PR 8) | + echo guard (PR 9) |
| --- | --- | --- | --- |
| Turns delivered | 8 of 14 | 14 of 14 | 14 of 14 |
| Turns that lost their first word | 14 of 14 | 0 of 14 | 0 of 14 |
| Words lost | 33 of 96 | 0 of 96 | 0 of 96 |
| End of turn, median after speech ends | 1.37 s | 1.37 s | 1.38 s |
| Cut off in a 0.7 s / 1.0 s / 1.5 s thinking pause | 0 / 0 / 6 of 6 | same | same |
| An answer about 0.4 s after the assistant stops: lost its first word | not run | 14 of 14 | 14 of 14 |
| An answer about 1 s after the assistant stops: lost its first word | not run | 0 of 14 | 0 of 14 |
| A far voice just before the user, delivered as the user's words | not run | 0 of 4 | 0 of 4 |
| Sentence interruptions that stopped the assistant | 6 of 6 | 6 of 6 | 6 of 6 |
| Assistant quiet, median after the user starts | 0.37 s | 0.32 s | 0.35 s |
| One-word answers the detector called too short (`short`, added 16 December): delivered | not run | 0 of 12 before the fix of 16 December, 12 of 12 after | not run on its own |
| One-word interruptions ("stop", "wait") that stopped the assistant | 0 of 10 | 0 of 10 | 0 of 10 |
| "Okay" / "right" wrongly treated as an interruption | 0 of 4 | 0 of 4 | 0 of 4 |
| Noises that paused / stopped the assistant | 0 / 0 of 5 | same | same |
| Self-pauses in one reply, echo at -6, -12, -20 dB | 12 to 13 each | 12 each | 0 |
| Self-pauses in one reply, echo at -30 dB | 8 to 12 | 11 | 0 |
| Self-pauses in one reply, echo at -40 dB | 0 | 0 | 0 |

Changes to the bench itself on 16 December, after a maintainer read its code: a pause is now silence of exactly the stated length (it was 0.15 to 0.25 s longer, because a clip's own leading silence was not allowed for; each row now records `actualPauseMs`), and a turn is scored on every final transcript of its session, not only the first. The table above was measured before those two changes.

One row moves with the corrected timing. "An answer about 1 s after the assistant stops" was meant to be 0.9 s. At exactly 0.9 s after the assistant's last sound the first word was lost in 5 of 14 (8 of 14 on the code before the listen-ahead fix of 16 December); at 0.3 s, 14 of 14; at about 1.0 s, 0 of 14. **Measured**, bench, computer voices. So an answer within about a second of the assistant can lose its first word, not half a second as PR 8's README first said.

Changes on 17 December, with the fixes from the second voice run ([Real-room test](Real-room-test)). Two counts are stricter: a far voice counts as delivered when any word comes before the user's own first word (it was: when the far voice's first three words appear), and a pause counts as "cut off" when the sentence arrives in two parts (it was: when a final arrived before the second half began, which undercounts now that a final waits for the recogniser to close). The end of a turn is about 150 ms later than in the table above, which is the time the bench's recogniser takes to close.

## What a clean score does not show

Computer voices are easy for the voice detector: clear, evenly loud, slow. On 16 December a maintainer's run with his own voice found two defects in PR 8 that this bench scored as "0 words lost": short words said with gaps lost the first ones, and a quick "yes" was mostly not delivered (see [Real-room test](Real-room-test)). Both came from the detector confirming speech late or not at all, which a computer voice does not provoke. The `short` scenario now forces one of the two cases. Read "turns delivered 14 of 14" as "the logic is right when the detector hears the speech", not as "a person will be heard".

## What it showed

1. **The start of every turn was lost.** The recogniser was opened when the detector reported speech, 250 ms after the speech began, and needed about 300 ms more. "My name is Ravi and I live" arrived as "ravi and i live". "Yes." and "Five." did not arrive at all. Opening the recogniser while waiting (PR 8) removes this, except for an answer given within about half a second of the assistant stopping.
2. **A lone "stop" does not interrupt.** The recogniser is closed while the assistant speaks. With `listenAhead: "always"` (PR 9, opt-in) it was 10 of 10, and the quick answer kept its first word in 14 of 14.
3. **`"always"` is not safe where the recogniser can hear the assistant.** With the model told to transcribe the assistant's voice, a user who said only "okay" was delivered as "describes how water okay moves" and it counted as an interruption, 4 of 4. Whether Chrome really does this through a loudspeaker is [open question](Open-questions) 10.
4. **Echo pauses the assistant constantly, and a stricter detector does not help.** At `positiveSpeechThreshold` 0.8 and `minSpeechMs` 400 the self-pauses were 12 / 11 / 10 / 9 against 13 / 13 / 12 / 12. An echo is real speech.
5. **Comparing loudness does help.** With the echo guard (PR 9) there were no self-pauses at any level, and with echo on at -12 dB a sentence still interrupted 6 of 6 times. A loud noise then paused the assistant for a moment in 4 of 5 cases; it carried on each time.
6. **Thinking pauses.** A 1.5 s pause in the middle of a sentence ends the turn every time (`minSilenceMs` is 1200). The end-of-turn model in PR 4 is the attempt at that; it is not part of these numbers.

## Using it for a change

Run it before and after, with the same clips, and put both tables in the pull request. If a number moves that you did not mean to move, find out why before asking for review. If you change what the scripted recogniser assumes, say so: the earlier numbers are then not comparable.

## A person's recorded voice (19 December 2026)

A maintainer recorded the bench's sentences himself: 20 clips in English and 10 in Hindi, through a headset, 16 kHz mono. The bench was run on them at pull request 11's head (`63195e2`), next to the computer voice on the same code. **Measured**, headless Chrome 159 on Windows, real voice detector, modelled recogniser, no microphone.

| | His voice, English | His voice, Hindi | Computer voice |
| --- | --- | --- | --- |
| Turns delivered | 7 of 7 | 5 of 5 | 7 of 7 |
| Words lost across turns | 0 of 48 | 0 of 51 | 0 of 48 |
| End of turn after speech, median | 1371 ms | 1401 ms | 1495 ms |
| One-word answers the detector called too short: delivered | 5 of 5 | 2 of 2 | 6 of 6 |
| Answer under 600 ms after the assistant: delivered | 4 of 7 | 4 of 5 | 4 of 7 |
| Cut off during a 700 ms or 1000 ms pause | 0 of 4 | not run | 0 of 6 |
| Sentence interruptions that stopped the assistant | 3 of 3 | 1 of 1 | 3 of 3 |
| Assistant quiet after the user starts, median | 342 ms | 400 ms | 370 ms |
| One-word interruptions that stopped the assistant | 0 of 5 | 0 of 3 | 0 of 5 |
| A far voice delivered as the user's words | 0 of 4 | 0 of 4 | 0 of 4 |

What this shows:

- **Given clean audio, the detector and the conversation logic treat a person's voice like the computer voice.** No sentence was missed or called too short. So the sentences the detector missed in his live runs on a Mac (5 of 10 on pull request 8) are not explained by his voice or by the logic. What is left is the audio the microphone stream delivers in a live browser, which fits the result that one shared stream (pull request 11) mostly cures it. See [Open questions](Open-questions), row 15.
- **One word still never interrupts**, with a real voice too: 7 of 8 paused the assistant and it carried on, and one ("No.") the detector did not notice at all.
- The quick answer right after the assistant stops (under 600 ms) is the weakest row for both voices: about half are delivered and each loses its first word.

**Trim recordings before using them.** The bench finds the speech in a clip with a fixed loudness threshold (10 ms windows louder than 0.01). A recording with room noise, and a second of it before the person speaks, is placed wrongly: the first run on the untrimmed clips put every word about a second early and reported pauses cut off and interruptions noticed late that were not real. Cut each clip to about 100 ms before the speech and 200 ms after it, or the numbers mean nothing. A threshold relative to the clip's own noise would remove the need; not done yet.

## One-word interruptions: the draft in pull request 13 (19 December 2026)

Draft pull request 13 (on top of 11) takes a single stop word from the recogniser alone when `listenAhead` is `"always"`, and no longer restarts the recogniser after a pause that was not an interruption. **Measured** with the bench, headless Chrome 159 on Windows, the maintainer's recorded English clips (5 stop-word clips), `--stt='{"listenAhead":"always"}'`, before (`63195e2`) and after (`b1d2fee`):

| Run | Before | After |
| --- | --- | --- |
| Words reported 0.3 s after they are said (the model's default): one-word interruptions | 5 of 5 | 5 of 5 |
| Words reported 1.8 s late (`--model='{"resultLagMs":1800}'`): one-word interruptions | 0 of 5 | 4 of 5, each after the reply had carried on for a moment; the fifth clip is "hold on", two words |
| Sentence interruptions, both timings | 3 of 3 | 3 of 3 |
| "okay" taken as an interruption | 0 of 1 | 0 of 1 |
| Noises that stopped the assistant | 0 of 5 | 0 of 5 |
| Echo at -6 to -40 dB: the assistant interrupting itself | 0 | 0 |
| Worst case (`hearsAssistant`, echo at -12 dB): noises that stopped the assistant | 4 of 5 | 4 of 5 |
| Worst case: "okay" taken as an interruption | 1 of 1 | 1 of 1 |

Two things to take from this:

- **The bench's default timing hid the live failure.** With words reported after 0.3 s, a single "stop" already interrupted 5 of 5 in `"always"` mode before the change, while a person on a Mac got 0 of about 5 on the same code. The model's `resultLagMs` is assumed, not measured. Told to report words 1.8 s late, the bench reproduces what the person saw (paused, "Not enough speech", carried on). When a bench result and a live result disagree, change the model until the bench shows the live result, then fix.
- **This is not a live result.** Nobody has tried pull request 13 with a microphone. How late Chrome reports a short word, and how often the detector notices it, are still not known. Not run: the late-word run with the computer voice and the Hindi clips, and a default-mode run after the change (the laptop ran short of memory).

The bench now prints a second score line, "one-word interruptions that stopped it only after it had carried on", for the late-word case.

### The assistant's own stop word (second commit, 20 December 2026)

A reply can contain a stop word of its own ("No.", "Wait."). Where the recogniser hears the loudspeaker and the echo guard cannot tell whose voice it was, the first commit took that word for the user's. The second commit (`a02410f`) has the audio player remember the words of the clips it plays, and ignores a lone stop word that the assistant said itself in the last 3 s when the guard cannot tell.

**Measured** with a new bench case, `own-word`: the reply begins with "Stop.", "Wait.", "No." or "Pause.", nobody speaks, and the recogniser is set to hear the loudspeaker. `--only=own-word --stt='{"listenAhead":"always"}'`, first commit (`b1d2fee`) against second:

| Run | First commit | Second commit |
| --- | --- | --- |
| Echo guard off (`--sts='{"echoGuard":false}'`): the assistant stopped itself | 4 of 4 | 0 of 4 |
| Echo guard on, echo at -12 dB: stopped itself | 0 of 4 | 0 of 4 |
| Echo guard on, echo at -30 dB: stopped itself | 5 of 12 | 5 of 12 |
| Late-word run from the table above, repeated: one-word interruptions | 4 of 5 | 4 of 5 |

- With the guard on, the stop word was ignored by the loudness check before and after: the own-words check matters where the guard is off or cannot tell.
- **The -30 dB row is an older weakness, not the stop word.** The log shows the stop word ignored, and then "[Echo guard] The user is speaking": at a faint echo the guard sometimes takes the echo for a voice, the reply is paused, the recogniser's words (the assistant's own) confirm an interruption. Same rate before and after. Not fixed. It varies from run to run, so one run of four says little: repeat it.
- **Reasoned, not measured:** the 3 s window, and the list of words a recogniser writes the same way ("know" for "no", "weight" for "wait").

### The assistant's own words during a pause (third commit, 20 December 2026)

The third commit (`3233231`) deals with the -30 dB row above. When a paused reply is judged, two or more heard words that are nothing but words following one another in what the assistant said in the last 8 s are taken for its echo, and the reply carries on. **Measured**, same bench, the recogniser set to hear the loudspeaker, second commit against third:

| Run | Second commit | Third commit |
| --- | --- | --- |
| `own-word`, echo guard on, echo at -30 dB: the assistant interrupted itself | 5 of 12 | 0 of 12 |
| The same runs: the reply paused once and carried on | not counted | 4 of 12 |
| Worst case (`--model='{"hearsAssistant":true}' --echo=-12`): noises that stopped the assistant | 4 of 5 | 1 of 5 |
| Worst case: one-word / sentence interruptions | 5 of 5 / 3 of 3 | 5 of 5 / 3 of 3 |
| Worst case: "okay" taken as an interruption | 1 of 1 | 1 of 1 |
| Normal timing, recogniser does not hear the assistant: one-word / sentence interruptions, "okay", noises that stopped it | 5 of 5 / 3 of 3, 0 of 1, 0 of 5 | the same |
| Words 1.8 s late: one-word interruptions | 4 of 5 | 4 of 5 |

- The worst-case figures in the "second commit" column were measured on the first commit; the second changed nothing on that path.
- **What is left in the worst case.** The one noise that still stopped the assistant (claps) was heard as the assistant's words out of order. "Okay" still interrupts there, because it is heard in the middle of the assistant's words ("describes how water okay moves") and the words are judged as a whole. Taking the assistant's words out first and judging what is left would deal with both; not built. It waits for a live microphone run of pull request 13, so the "okay" row stays open until then.
- **The bench flatters this change.** Its recogniser writes every word of the echo correctly. How Chrome writes an echo it half hears is not known, and a garbled echo will still pass for an interruption. This needs a live run with loudspeakers and `sharedMicrophone: false`.
- **Bench runs sometimes fail to start** ("Chrome did not open the bench page", 3 times in about 20 runs on this laptop, when memory was short). Run again.

### A word written in a stop word's place (fourth commit, 21 December 2026)

**Code.** A lone "top" counts as "stop" (and "know" as "no", "weight" as "wait", "bus" as "bas"). The reason is a run with a person's voice, see [Voice check](Voice-check). The bench's recogniser writes every word correctly, so it cannot show this case: it rests on unit tests. The bench was run to see that nothing else moved.

**Measured** (default two computer voices, `listenAhead: "always"`):

| Run | Result |
| --- | --- |
| One-word interruptions that stopped the assistant | 10 of 10 |
| Sentence interruptions | 6 of 6 |
| "okay" / "right" taken as an interruption | 0 of 4 |
| `own-word` over five echo levels (-6 to -40 dB), echo guard on: the assistant stopped itself | 2 of 20 (paused itself in 7) |
| The same `own-word` run on the third commit | 1 of 20 (paused itself in 3) |

**Open.** The last two rows show a hole the tables above missed: with the echo guard on, the assistant still stops at its own "Pause." or "No." in 1 or 2 replies of 20, in different rows from run to run. The recogniser wrote the assistant's exact word each time, so the fourth commit is not the cause. The earlier tables ran one echo level at a time and happened to show none. Not fixed.

### A stop word said again (fifth commit, 21 December 2026)

**Code.** Up to three stop words and nothing else ("stop stop", "no no no", "top top") are taken as one stop word is. The reason is in the result files of three runs with a person's voice, see [Voice check](Voice-check): a stop word said once was written by Chrome in none of 24 tries, and where Chrome wrote one after it was said again, it wrote it twice.

**Measured** (the same run as above, on the code with the commit in):

| Run | Result |
| --- | --- |
| One-word interruptions that stopped the assistant | 10 of 10 |
| Sentence interruptions | 6 of 6 |
| "okay" / "right" taken as an interruption | 0 of 4 |
| `own-word` over five echo levels, echo guard on: the assistant stopped itself | 1 of 20 (paused itself in 5) |

Nothing moved. **Open:** the bench cannot show the change itself. Its recogniser writes a word said once, correctly, 0.3 s late; the measured one writes it in none of 24 tries. And none of its cases says a stop word twice. The change rests on unit tests until it is run with a voice. A bench recogniser that drops a lone short word is not built.

