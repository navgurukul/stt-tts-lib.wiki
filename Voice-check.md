A test a person runs with their own voice, in about 12 minutes, that ends in a scorecard anyone can compare with theirs. It is a draft, [pull request 14](https://github.com/navgurukul/stt-tts-lib/pull/14), on the branch `test/voice-check` (on top of pull request 13). **Nobody has run it with a voice yet.** This page says what it is for, how to run it, and what is still to be agreed.

## Why

The library has four kinds of test. Each stands in for something.

| Test | What is real | What is a stand-in | What it missed |
| --- | --- | --- | --- |
| Unit tests | the conversation logic | recogniser, voice detector, player | everything about timing in a real browser |
| [Conversation bench](Conversation-bench) | voice detector, logic, player | microphone, recogniser (a model with assumed timings), voices | at the model's default timings it scored one-word interruptions 5 of 5 for a case that failed in live use |
| [Real-room test](Real-room-test) | microphone, loudspeakers, Chrome's recogniser | the "user" is a clip out of the same loudspeaker | a person sits elsewhere and the echo canceller treats them differently |
| Tests by hand | everything | nothing | each tester chose the phrases, counted from the log and wrote it up their own way, so two runs could not be compared |

Every finding that changed the code came from the last row. The voice check keeps what is real about it and takes away the counting by hand.

## Running it

```bash
git fetch && git checkout test/voice-check && npm install
npm run bench:voice -- --yes --label=<your-name>-<machine>-<speakers or headset>
```

Chrome opens a page. Press Start and follow it: it says what to say, and you say it when the screen turns green. After each try over the assistant it asks whether the assistant stopped (Y, N, or M if you missed the cue). At the end the scorecard is in the terminal and in `bench/results/voice-<label>.md`. Paste that file into the pull request you are testing.

- Google Chrome, a quiet room, the window kept in front.
- It uses your microphone, and what it hears goes to Chrome's speech service, as in any use of the library. No sound is recorded or saved.
- The first run downloads the assistant's voice.
- `--tries=2` is a six-minute version.
- Run it twice to compare: once as above (the library's default), once with `--stt='{"listenAhead":"always"}'` and a label that says so. The second is the setting pull request 13 is about.
- The branch has `main` merged in, because the test needs the fix for the voice's first download (pull request 12).

`bench/README.md` on the branch has every switch and how each try is judged.

## What it asks, and the proposed bars

| Part | You | Tries | Line on the scorecard | Proposed bar |
| --- | --- | --- | --- | --- |
| 1 | answer "Yes" or "One two three four five" while the assistant is silent | 10 | quiet answers that reached the app with their first word | 9 of 10 |
| 2 | say nothing while the assistant speaks | 4 | times the assistant stopped itself | at most 0 |
| 3 | say "Stop", "Wait" or "No" over the assistant | 12 | one-word interruptions that stopped it | 10 of 12 |
| 4 | say a sentence over the assistant | 5 | sentence interruptions that stopped it | 4 of 5 |
| 5 | say "Okay" or "Hmm" over the assistant | 4 | small words that wrongly stopped it | at most 0 |
| 6 | say "Stop stop" or "Wait wait" over the assistant | 6 | stop words said twice that stopped it | none yet |
| 7 | only with `--only=7` (draft pull request 22): say "Stop", "Wait" or "No" while the assistant is silent | 12 | stop words in a quiet moment that reached the app | none yet |

The bars are proposals. The scorecard prints counts beside them and gives no verdict on the run: on 4 to 12 tries a line near its bar changes sides from one run to the next by chance.

## How it guards against fooling us

- **Code.** A stop is credited only when the words heard include a word the tester was asked to say. The assistant stopping for its own echo is listed apart.
- **Code.** For every miss it says whether Chrome wrote the word down. That separates "the recogniser did not hear it" from "the library had the word and did not act".
- **Code.** A try is left out only for an error, a hidden tab or a silent assistant, never because the microphone looked quiet: the echo canceller can remove a real voice, and that is a result.
- **Code.** The tester's own Y or N after each try is kept, and the scorecard says how often the tester and the scoring agreed. If they disagree, believe the tester and read that try's timeline in the result file.
- **Open.** The scoring has 33 unit tests. The page has been run only with a sound file in place of a microphone, which shows that it runs and proves nothing about voices.

## To be agreed with the team

| Question | Who |
| --- | --- |
| Are these the right parts (five at first, six since 20 December)? What did testing by hand catch that they would miss? | everyone who has tested by hand |
| Are the bars right? | maintainers |
| The first run, as a shakedown of the test itself: what on the screen was unclear, where did the scoring disagree with you? | the project's new owner |
| A run on the Mac where "stop" failed 0 of 30: once with the defaults, once with `listenAhead: "always"` | the maintainer who made that count |
| Hindi words (`--lang=hi-IN`): not yet tried by anyone | any Hindi speaker |

## The first run (20 December 2026)

**Measured**, by the project's new owner: a MacBook Pro, its own microphone and loudspeakers, Chrome 159, English, on pull request 14 at `2cb846f`. One run with the defaults, one with `listenAhead: "always"`. One person, one room, 4 to 12 tries a line: a first reading, not a verdict.

| Line | Defaults | `listenAhead: "always"` | Proposed bar |
| --- | --- | --- | --- |
| Quiet answers delivered with their first word | 8 of 10 | 7 of 10 | 9 of 10 |
| The assistant stopped itself while nobody spoke | 0 of 4 | 0 of 4 | 0 |
| One-word stops that stopped it | 0 of 12 | 1 of 12 | 10 of 12 |
| Sentence stops that stopped it | 5 of 5 | 5 of 5 | 4 of 5 |
| "okay" / "hmm" that wrongly stopped it | 0 of 4 | 0 of 4 | 0 |

What the breakdown lines say:

- **Quiet answers.** Of the 5 misses in the two runs, 4 are "Chrome wrote nothing like it": the recogniser did not write the answer at all, which no setting of the library changes. 1 (in the `"always"` run) is "Chrome wrote it and the library did not deliver it". That one is the library's, and it is **Open**: the try's timeline is in the result file, which has been asked for.
- **One-word stops, defaults.** All 12 "paused, then carried on", and in all 12 Chrome never wrote the word. That is the known limit of the default mode: the recogniser opens only after the pause, and the word is over by then.
- **One-word stops, `"always"`.** 10 "paused, then carried on", 1 no reaction, 1 stopped. Of the 11 that did not stop it, Chrome "never wrote the word" in 10. The tester saw two things on the screen: Chrome writing "top" for "Stop", and words arriving after the assistant had carried on. The scoring looked for the exact word, so "top" counted as "never wrote the word"; how many of the 10 were "top" and how many nothing is in the result file, not in the scorecard.
- **Timing.** From Chrome noticing speech to its first text: median 267 ms with the defaults (0 to 994), median 981 ms in `"always"` (632 to 3931, 19 tries). The bench model assumes 300 ms; in `"always"`, where the recogniser also hears the loudspeaker, a second is nearer.
- **Loudness at the microphone.** The assistant alone: -64.5 dB and -45.8 dB in the two runs. The tester alone: about -18 dB. On this Mac the echo canceller leaves a wide gap between the two.
- **The tester and the scoring** agreed on whether the assistant stopped in 11 of 21 tries in the first run and 20 of 21 in the second. Both runs used the same wording of the question; it was reworded afterwards ("Did the assistant stop and stay quiet?"), because a pause that carries on is easy to take for a stop.

What changed because of this run (21 December 2026):

- **Code, pull request 13.** A lone word that Chrome writes in a stop word's place counts as that stop word: "top" for "stop" (measured above), "know" for "no", "weight" for "wait", "bus" for "bas" (expected, not measured). In every mode, also for the one word heard while a reply is paused. Unit tests only; **Open** until the one-word parts are run again with a voice.
- **Code, pull request 14.** The scorecard now has a line with what Chrome wrote in the tries that failed, for example `"top" ×6, nothing ×3`, so the next run answers that question on its own. Read that line before pasting a scorecard in public: words spoken in the room can be in it.
- **Code, pull request 14.** A sixth part, a stop word said twice ("Stop stop", "Wait wait"), with no bar yet. **Open**: nobody has run it.

## The three runs read try by try (21 December 2026)

Three runs by the same tester on the same machine (a MacBook Pro's own microphone and loudspeakers, Chrome 159, `en-US`): the two of 20 December above, and a third on 21 December of parts 3 and 6 only, with `listenAhead: "always"`, after "top" had been made to count as "stop". The result files hold, for every try, each event with its time and the loudness at the microphone every 20 ms. Everything below is **Measured** from those files unless it says otherwise.

**A stop word said once was never written by Chrome** in these three runs. (With the word said once on request, the same voice got it written in 7 of 24 tries the same afternoon: see the next section.)

| | Tries | Chrome wrote the word after it was said once | Chrome wrote something else | Chrome wrote nothing before the word was said again |
| --- | --- | --- | --- | --- |
| Part 3, defaults (recogniser closed while the assistant speaks) | 12 | 0 | 0 | 12 |
| Part 3, `listenAhead: "always"`, 20 December | 12 | 0 | 2 ("veg", "rape", for "Wait") | 10 |
| Part 3, `listenAhead: "always"`, 21 December | 12 | 0 | 0 | 12 |

- The word did reach the microphone. Its peaks were -6 to -20 dB, against the assistant's echo at -34 to -46 dB on average and far lower most of the time. So this is not the echo drowning the word, and not the library dropping a word it had.
- When the assistant went on, the tester said the word again: in 33 of the 36 tries, two to five times, about a second and a half apart. Nobody had asked for that; it is what a person does.
- Where Chrome wrote a stop word at all (6 of the 24 tries with `"always"`), it came 0.2 to 1 s after the second or third saying had ended, and as the word twice: "stop stop", "no no", "wait wait", "top top". "Stop" was written "top" in 3 of the 5 tries of parts 3 and 6 in which Chrome wrote it, and "top" also began the sentence "Stop, I want to ask something else".
- In 16 tries Chrome wrote nothing in the 8 s watched, even where the word was said four times; in the other 2 it wrote other words.
- Both stops that the first scorecards counted for part 3 (one in each `"always"` run) came after the second saying. Counted as "one word, said once", all three runs are 0 of 12.

**The word said twice on request (part 6, one run, 6 tries):** 4 stopped (Chrome wrote "top top", "stop", "wait wait", "react weight"), 2 paused and carried on with nothing written. The first scorecard said 3 of 6: it did not take "top top" for "Stop stop".

**A single short word in a quiet moment is not safe either.** "Yes" with the assistant silent and the recogniser already open (the `"always"` run of 20 December): written in 3 of 5 tries, 0.9 and 1.1 s after it began in the two fastest; nothing in 2. So the recogniser's trouble with one short word is not only the loudspeaker. Whether it is worse over the loudspeaker (0 of 24 against 3 of 5) because of the echo canceller is **Open**; a run with headphones would say.

**What the library did with the words it got, and what changed.**

- "top top" and "stop stop" with no pause from the voice detector (3 tries): nothing happened, because two words were left to the voice detector, and it had reported nothing. **Code, pull request 13 (`9309ad8`):** up to three stop words and nothing else are now taken as one stop word is, 0.3 s after the last. Unit tests only.
- "no", then "no no" 173 ms later (1 try): the first was dropped as "not the whole of it". Same change.
- A lone "top" (1 try): handled since `d1370e8`.
- With all of that, 4 more of the 24 tries would have stopped, each only after the word had been said again, 3.5 to 6 s after the cue. That is a guess from the timelines, not a run.

**What follows for one word said once.** On this machine it cannot be fixed in how the library reads the recogniser, because the recogniser gives no word. What could work is not decided and nothing is built: a small keyword model listening to the microphone itself, or stopping when a second short sound follows a pause that had just been called a false alarm. **Open**, and on hold until the open pull requests are merged.

**Code, pull request 14 (`55715b6`), so the next run says this by itself:**

- The page counts how often the tester spoke after the cue (stretches of sound at the microphone 12 dB under the tester's level in the sound check or louder). A stop that came only after the word was said again is listed apart and is not a hit. A line says in how many tries the word was said again.
- The cue for one word now says to say it once only, even if the assistant goes on. Said again is part 6.
- "top" counts as "stop" in the scoring too.
- Scored again with this, the three saved runs give 0 of 12, 0 of 12 and 0 of 12 for one word, and 4 of 6 for the word said twice.

**Open after this:** the same parts on another machine and another voice (one tester on one Mac is all of this); a run with headphones; whether the repeated-word change holds with a voice.

## Said once on request, with headphones, and a second voice (21 December 2026, afternoon)

Three more runs of parts 3 and 6 with `listenAhead: "always"`, each on a MacBook Pro with Chrome 159 and `en-US`. Two are by the tester of the runs above (`komalahire`), on the test as of `55715b6`: the cue says "once only", the page counts the sayings, the library takes a repeated stop word. One of the two is over the loudspeakers, one with headphones. The third is by a second tester over loudspeakers, on the test as it was before those changes; its numbers below are that file scored again with the current scoring. Everything is **Measured** from the result files unless it says otherwise.

| | First tester, loudspeakers | First tester, headphones | Second tester, loudspeakers (older code) |
| --- | --- | --- | --- |
| Loudness at the microphone: the assistant alone, the tester alone | -56.4 dB, -20.5 dB | -74.3 dB, -23.6 dB | -67.4 dB, -16.2 dB |
| One-word tries in which the word was said once only | 11 of 12 | 10 of 12 | 4 of 12 |
| **One word that stopped the assistant** | **3 of 12** | **4 of 12** | **2 of 12** |
| Stopped only after the word was said again | 0 | 1 | 1 |
| The voice detector paused the assistant, Chrome wrote nothing, it carried on | 8 | 5 | 4 |
| Nothing happened at all | 1 | 2 | 5 |
| Which word stopped it | "Wait" 3 of 4, "Stop" 0 of 4, "No" 0 of 4 | "Wait" 2 of 4, "Stop" 1 of 4, "No" 1 of 4 | "No" 2 of 4, "Stop" 0 of 4, "Wait" 0 of 4 |
| **A stop word said twice that stopped the assistant (part 6)** | **4 of 6** | **5 of 6**, the sixth after a third saying | **5 of 6**, the sixth after a third saying |
| Tries in which the assistant paused before anyone spoke | 0 of 18 | 0 of 18 | 0 of 18 |

The headphone run's file says "loudspeakers": the choice on the page was not changed. The assistant at -74 dB at the microphone, which is silence, bears the headphones out.

**It is not the loudspeaker.** With headphones nothing of the assistant reached the microphone, and one word said once still stopped it in only 4 of 12 tries; in 7 of the 8 misses Chrome wrote nothing. Over the loudspeakers it was 3 of 12, with nothing written in all 9 misses. This answers the question the section above left open: the echo is not what keeps the word from being written. 4 against 3 of 12 is within chance. Chrome's recogniser does not write most lone short words, whatever else is sounding.

**Said once, the word is written in about one try in four to one in three, not never.** The voice that got 0 of 24 in the morning got 7 of 24 once the cue asked for the word once only. Why none of the morning's first sayings was written is **Open**: nothing in the files says. Which word it is matters, and differs by voice: "Wait" stopped the assistant in 5 of 8 tries for the first tester and 0 of 4 for the second, "No" in 1 of 8 and 2 of 4, "Stop" in 1 of 8 and 0 of 4. "Stop" did worst, 1 of 12 over the three runs, and in 6 of the 11 tries of both parts in which Chrome wrote it, it wrote "top".

**The voice detector hears the word; the recogniser does not write it.** For the first tester the detector paused the assistant after the word in 20 of the 24 one-word tries; Chrome wrote a word in 8 of the 24. For the second tester the detector reported nothing in 5 of 12 tries, though that voice was the loudest at the microphone of the three runs. Why is **Open**; it has not been looked into.

**Said twice works.** Of 18 tries with a stop word said twice, 14 stopped the assistant, 2 more did after a third saying, and in the 2 that did not Chrome wrote nothing. In every try in which Chrome wrote anything, the assistant stopped. Where the voice detector paused the assistant first (15 of the 16), the stop was confirmed 1.1 to 1.9 s after it went quiet.

**How the stops came about.**

- Of the first tester's 7 one-word stops, 6 came the way pull request 6 works: the voice detector pauses the assistant and the recogniser's word confirms it. That needs the recogniser to be open already, which is `"always"`; with the defaults the same voice got 0 of 12 on 20 December.
- 1 came from the recogniser alone, with nothing from the voice detector (pull request 13's first commit): the assistant stopped 0.8 s after Chrome's text. It is the first time that path has been seen working with a voice.
- The repeated-word change (`9309ad8`) was not put to the test by the first tester's two runs: wherever Chrome wrote the word twice, the detector had already paused the assistant, and the older code would have stopped too. The second tester's run, on the older code, has the case it is for three times ("wait wait" twice and "stop stop" once, written by Chrome while the detector reported nothing: nothing happened). So the fault is real for a second voice, and the fix has still not been run with a voice. **Open.**

**The test itself.** The new cue did its work: the word was said again in 3 of the first tester's 24 one-word tries, against 33 of 36 before. The tester and the scoring agreed on 18 of 18 and 17 of 18 tries; the one they differ on is a stop that came after the second saying. Not built: a line on the scorecard when "loudspeakers" is chosen and the assistant cannot be heard at the microphone, which would have caught the wrong label.

**What follows.** Reading the recogniser cannot reach the proposed bar of 10 of 12 for one word said once: the ceiling is how often Chrome writes a lone short word, and that was 7 of 24 and 2 of 12 here. What is left for one word said once is something that listens to the microphone itself for the few stop words, since the voice detector already hears most of them. Not decided, not built, and on hold until the open pull requests are merged. Until then the honest instruction to a user is: say it twice.

**Open after this:** the second tester's run again on the current code; the first maintainer's Mac (the 0 of 30 of 18 December); Hindi words with `--lang=hi-IN`.

## What comes after a first run

- The result file has the time from Chrome noticing speech to its first text. That is the first measured value for the bench model's `resultLagMs`, which is assumed today.
- It also has what Chrome wrote while only the assistant spoke. That is how Chrome writes down an echo, which pull request 13's third commit could only guess at.

## Where nothing happened: was the voice there? (21 December 2026, from the result files)

**Measured**, by reading the three afternoon result files; no new run.

In 8 one-word tries the assistant was never paused (3 of the first tester's 24, 5 of the second tester's 12). The question was whether the tester's voice reached the microphone at all in those tries.

- It did. The loudest 0.2 s after the cue was between 2.7 dB under and 6.3 dB over the tester's own level in the sound check, in every one of the 8.
- The voice detector logged nothing in all 8: no speech, no "too short".
- Chrome reported speech, or wrote text, in 7 of the 8. In 3 of them it wrote the word (twice in two of them, on code from before the repeated-word fix).

What follows: on those tries the sound was there and the recogniser noticed it, and the voice detector did not. Anything that listens for a stop word at the microphone cannot wait for the voice detector's pause as its only trigger.

**Open:** why the voice detector reported nothing on a voice at normal level. The result files do not say (the echo guard and the detector's minimum speech length are the two candidates; neither logs when it turns a sound down).

## The second tester's rerun on current code (21 December 2026, evening)

**Measured.** Parts 3 and 6, `listenAhead: "always"`, a MacBook's own loudspeakers and microphone, Chrome 159, `en-US`, on the code with the repeated-word change (`9309ad8`).

| | Result |
| --- | --- |
| One word said once | 4 of 12 stopped the assistant at once (wait 3 of 4, no 1 of 4); 1 more ("stop") only after the reply had carried on. The run's own scorecard says 5 of 12: the scoring could not see a reply carrying on until `71b60f9` |
| Chrome wrote the word | the same 5 of 12; nothing in the 7 misses |
| A stop word said twice | 6 of 6 |
| The tester said the word again unasked | 0 of 18 |

- **The repeated-word change works with a voice.** In 3 of the 6 said-twice tries Chrome wrote both words before the voice detector reported anything. On the older code that case did nothing. Now the two words are taken as one stop about 300 ms after the second, and the assistant is quiet about 0.5 s later.
- **A late word is caught, too late to feel like a stop.** Once the reply was paused, carried on after 1.3 s with no words, and then Chrome wrote "stop"; the assistant went quiet 3.8 s after the cue. The scoring of that day said stopped, the tester said not stopped. She was right and the scoring was wrong: fixed in `71b60f9`, where such a try is "stopped only after it had carried on".
- **The voice detector reported nothing in 4 of 12**, three of them "Stop", with the voice 4 to 12 dB over the tester's own level.

**All four said-once runs of 21 December together** (two testers, 48 tries): Chrome wrote the lone word in 14 of 48: "wait" 8 of 16, "no" 4 of 16, "stop" 2 of 16. The voice detector paused the reply in 35 of 48; in 12 nothing happened at all. Said twice: 20 of 24.

**Open:** why the detector is silent on "stop" so often. The library does not log it yet (issue 19).

## Run it on a machine before asking a person (21 December 2026)

**Rule.** Before anybody is asked for a voice run, the same run is made on a machine with nobody speaking, and its result goes with the ask. `npm run bench:voice -- --yes --robot` does that (draft pull request 14): a Windows voice says each phrase through the loudspeakers at the cue. The scorecard says that a computer voice spoke.

**Measured**, one Windows laptop, USB microphone, built-in loudspeakers, Chrome 159, the stack of pull request 11 plus drafts 13 and 14:

| Part | Settings | Computer voice |
| --- | --- | --- |
| 1, quiet answers | defaults | 20 of 20 ("Yes" 10 of 10, "One two three four five" 10 of 10) |
| 2, nobody speaks | defaults | 0 of 4 self-stops |
| 4, a sentence over the reply | defaults | 1 of 5 stopped; paused in all 5; Chrome wrote nothing in 4 |
| 5, small words | defaults | 0 of 1 wrongly stopped; 3 of 4 not heard |
| 3, one stop word | `listenAhead: "always"` | 0 of 12; Chrome wrote none |
| 6, a stop word twice | `listenAhead: "always"` | 0 of 6; Chrome wrote none; paused in 4 |

- **What it is good for:** parts 1 and 2, and finding a broken page or command. It found one at once: `--only=1 --tries=10` ran 5 of each phrase, not 10 (fixed).
- **What it is not:** a check of whether a person can interrupt. Chrome does not write this voice while the assistant speaks, nor in most tries after the reply is paused. People's sentences are written. Parts 3 to 6 need a person.
- **The detector and short words.** With the new log line, 5 of the 12 never-paused stop-word tries said "too short for the voice detector"; in the other 7 the detector noticed nothing although the word is plain in the loudness readings. The real-room test with recorded voices: 11 of 30 "too short". Said twice, the detector paused the reply in 4 of 6. **Open:** the same split for a person's voice.
- **Other sound in the room.** In a first try at part 1, something else sounded for about a minute. Chrome wrote nothing in those five tries in a row; the tries around them were delivered. A block of misses is read against the loudness readings first.
- **Shared microphone on and off** (real-room test, same minutes, 7 turns each, listening ahead on): on 4 and 6 of 7, off 6 and 5 of 7. No difference to see.

- **The voice check itself, corrected the same evening (`71b60f9`).** A late stop is scored as late (no result file before this has a "resume" in it); a line counts tries with other sound at the microphone; the heading names the commit a run was made on.

## Is the word in the sound the library gets? A first check with computer voices (21 December 2026, night)

Draft pull request 22 lets the voice check keep the sound of each try (`--save-audio`, off unless typed, files stay on the tester's machine) and adds part 7, a control: the three stop words with the assistant silent. Both were run on one Windows laptop (Chrome 159, USB microphone, built-in loudspeakers) with two built-in computer voices saying the words through the same loudspeakers. The kept sound was then given to a second recogniser (Whisper small.en, offline on the laptop).

| | Tries | Chrome wrote the word | Second recogniser hears it in the try's sound | The library cut a short-sound piece | Second recogniser hears it in a piece |
| --- | --- | --- | --- | --- | --- |
| One stop word, assistant silent (part 7) | 36 | 2 | 32 | 34 | 29 |
| One stop word over the assistant (part 3) | 24 | 0 | 9 | 9 | 3 |
| Stop word twice over the assistant (part 6) | 12 | 0 | 8 | 6 | 3 |

- **Measured:** with the assistant silent, Chrome wrote a computer voice's lone "stop", "wait" or "no" in 2 of 36 tries. In the same runs it delivered "Yes" and "One two three four five" in 12 of 16. The word was in the sound the library gets: another recogniser read it in 32 of the 36.
- **Measured:** over the assistant, the computer voice reached the library 8 dB (one voice) and 19 dB (the other) quieter than in quiet. It comes out of the same loudspeaker as the assistant, and the browser's echo canceller takes it down with the assistant's voice. A person is not in the loudspeaker's signal, so the two lower rows say little about a person.
- **Measured:** Whisper tiny, the size a browser could carry, heard the word in 22 of the 36 quiet tries and wrote invented sentences in others. Whisper small.en is a stand-in for a listener and far too big for a browser.
- **Open:** whether Chrome writes a person's lone stop word in a quiet moment. Nobody has run part 7 with their own voice. If it does not, the loss of one stop word is not about speaking over the assistant at all.
- **Open:** nobody has listened to the kept clips. In the first of the three runs other people could be heard in the room.

What changes: until now the working guess was that a short word is lost because it is said over the assistant. With computer voices it is lost in a quiet moment too, while the sound has it. That is the case a small keyword model on the library's own sound can fix ([Open questions](Open-questions), row 2).

### A small recogniser limited to the stop words, on the same clips (same night)

Vosk's small English model (40 MB, Apache 2.0) can be given a word list and told to hear nothing else. Run offline on the laptop, in Python, on the clips above and on the bench's clean clips, with the list `stop`, `wait`, `no`:

| Clips | Tries | Chrome | Whisper tiny | Whisper small.en | Vosk small, three words |
| --- | --- | --- | --- | --- | --- |
| One stop word, assistant silent | 36 | 2 | 22 | 32 | 34 |
| The same, from the library's short-sound pieces | 34 | | 17 | 29 | 30 |
| One stop word over the assistant | 24 | 0 | 12 | 9 | 14 |
| One clean stop word (two computer voices, one person) | 9 | | | | 9 |

- **Measured:** false stops: 0 of 31 kept clips of "Yes" and "One two three four five"; 0 of 32 clean sentences; 2 of 17 clean single words or phrases not on the list ("wait" for "Right" and for "Five").
- **Measured:** with thirty-odd common words added to the list as alternatives, those two went away and recall in quiet fell to 27 of 36. The list was written after seeing the two failures, so that is not a test yet.
- **Measured:** 69 ms for a piece of 0.9 s (median), natively. Not measured in a browser.
- **Read (pages, not tried):** there is a Hindi model of the same size and licence; two browser builds exist, `vosk-browser` (Apache 2.0, last commit December 2022) and Vosklet (MIT, maintained, needs cross-origin isolation headers on the page).
- **Open:** everything about people. These are computer voices and nine clean clips. No trustworthy clip of the assistant's own voice exists yet to test false stops on: the run meant to collect them had people talking in the room. The Indian English model of the same family did much worse on these American computer voices (21 of 36) and says nothing yet about Indian speakers.

The trial is written up on issue 21. Nothing of it is in the library.

### The same recogniser, second day: false stops on single words (22 December 2026)

The first day's clips had sentences and a few short answers as the "not a stop word" side. A recogniser limited to a word list calls a sentence "something else". A single word that sounds a little like a stop word is another matter, so 314 clean single-word clips were made for it (two computer voices; lists written before scoring), and the quiet-room runs were repeated.

| Word list given to the model | Lone stop word in quiet, heard (60 kept tries, two days) | Ordinary single words taken for a stop word (120 clips) | Sound-alike single words taken for one (96 clips) | Time for a 0.9 s piece |
| --- | --- | --- | --- | --- |
| Chrome, for comparison | 2 | | | |
| 3 stop words | 55 | 35 | 53 | 57 ms |
| + 36 small words | 46 | 29 | | |
| + 247 everyday words | 42 | 8 | 23 | 100 ms |
| The model's whole vocabulary | 40 | 0 | | 870 ms |

- **Measured:** the more words the model may answer with, the fewer false stops and the fewer real stops. No setting has both. The gate on issue 21 is 85 in 100.
- **Measured:** every false stop in the last two columns was a word that begins or rhymes like a stop word ("now", "way", "top", "waste"). Small words said while listening ("yes", "okay", "right", "hmm", "got it", "I see") gave 0 with the everyday list.
- **Measured:** the quiet control again: Chrome wrote a lone stop word in 0 of 24 tries on the second day, 2 of 60 over both. A larger second recogniser heard the exact word in 22 of those 24.
- **Measured:** the assistant speaking alone in a quiet room, 12 tries, half of them replies that begin with "No," or "Wait": 0 false stops. The echo canceller left the assistant's voice at -63 dB or lower, so the model was given near silence. A machine with a weaker canceller is not covered.
- **Measured, and a limit of the rig:** one stop word over the assistant was heard in 1 of 24 tries on the second day and 14 of 24 on the first; the larger recogniser heard 7 of 24. The computer voice's word arrived 7 to 12 dB weaker than in quiet. A computer voice from the same loudspeaker as the assistant is not a person at the microphone: these runs cannot say how a person's stop word over the assistant fares.
- **Measured:** the keyword spotter (candidate A on issue 21: sherpa-onnx, English, 5 MB small files or 14 MB full files, Apache 2.0) on the same clips: at its best setting 43 of 60 lone stop words in quiet with 11 of 120 ordinary single words mistaken (full files), 37 of 60 with 8 of 120 (small files). About where the word-list recogniser is with its everyday list. Both hear 26 or 27 of 27 clean stop words, so the loss is in the room and in Chrome's processing, not in the word being short.
- **Open:** a person's run of parts 3 and 7 with the sound kept: a person close to the microphone is a different signal from a computer voice across a desk, and no number above speaks for it. Any of it in a browser.

## People on the merged code, and a person's kept sound (22 December 2026)

Two people ran the check on their Macs (Chrome 159, built-in microphone, laptop speakers, library defaults). All **Measured**; the stop-word cases are 12 tries each unless said.

**The default check, on the code of pull requests 8 to 11** (`komalahire`, before she merged pull request 11):

| Part | Result | Bar |
| --- | --- | --- |
| 1. Quiet answers that reached the app with their first word | 19 of 20 ("Yes" 9 of 10, the five numbers 10 of 10) | at least 18 |
| 2. The assistant stopped itself when nobody spoke | 0 of 4 | 0 |
| 4. A sentence stopped the assistant | 5 of 5 | at least 4 |
| 5. Small words wrongly stopped it | 0 of 4 | 0 |

- Every try was on the shared microphone stream. The tester and the scoring agreed on "did it stop" in 9 of 9.
- On `main` the day before, the same tester got "one" in 0 of 11 and "yes" in 0 of 10. This is the first run in which every bar was met.

**One stop word, said once:**

| Where | Quiet moment (part 7) | Over the assistant (part 3) |
| --- | --- | --- |
| `komalahire`, Mac | Chrome wrote it 11 of 12 | 0 of 60 (30 with defaults, 30 with `listenAhead: "always"`) |
| A second tester, Mac | Chrome wrote it 4 of 12 | 0 of 12 |
| Windows laptop, computer voices (the sections above) | 2 of 60 | 0 of 24 on the second day |

- In a quiet moment Chrome can write a lone stop word; how often depends on the speaker and the set-up. One visible difference is level: the first tester's word peaked at about -5 to -16 dB at the microphone, the second tester's at -11 to -20 dB, the computer voice at about -35 dB.
- Over the assistant it is 0 everywhere: 0 of 96 tries on this day.
- The short-sound mark of draft pull request 22 came after the cue in 24 of 24 quiet tries (224 to 864 ms long) and in 8 of 12 tries over the assistant. So the library does get the piece of sound to hand to a model.

**The two keyword candidates on the second tester's kept clips** (24 tries; "with the cut piece" also counts the piece the detector cut out):

| Candidate and setting | Quiet: whole 2.5 s | Quiet: with the cut piece | Over the assistant: whole | Over: with the cut piece |
| --- | --- | --- | --- | --- |
| Word-list recogniser, 3 words | 9 of 12 | 12 of 12 | 10 of 12 | 10 of 12 |
| + 36 small words | 9 of 12 | 12 of 12 | 6 of 12 | 6 of 12 |
| + 247 everyday words | 9 of 12 | 11 of 12 | 4 of 12 | 5 of 12 |
| The model's whole vocabulary | 7 of 12 | 9 of 12 | 4 of 12 | 5 of 12 |
| Keyword spotter, small files | 5 of 12 | 6 of 12 | 1 of 12 | 2 of 12 |
| Keyword spotter, full files | 6 of 12 | 8 of 12 | 3 of 12 | 4 of 12 |
| Chrome, same person and room, a run 15 minutes later | 4 of 12 | | 0 of 12 | |

- The word-list recogniser with its everyday list heard a person's lone stop word in a quiet moment 11 of 12 times where Chrome wrote 4 of 12. That is at the 85-in-100 gate of issue 21, on 12 tries. Over the assistant it heard 4 or 5 of 12 where Chrome wrote none.
- Neither candidate answered with the wrong stop word. The keyword spotter heard "stop" 4 of 4 in quiet, "wait" and "no" 1 or 2 of 8.
- The kept clips are from an attempt about 15 minutes before the run whose Chrome counts are in the last row (the file times show it): same person, room and words, not the same tries. The clips are on one maintainer's laptop and are not shared.
- **Open:** false stops on a person's ordinary words (the 8-of-120 figure is from computer voices); the assistant alone on a Mac; any of it in a browser; a second voice; Hindi.
- **A fault in the tool, not fixed:** a run with a label used before leaves the earlier run's pieces in the sound folder, so a tester who zips the folder sends more than that run.

## The stop-word model in a browser (22 December 2026)

The word-list recogniser of the sections above now runs in a page and is in the library behind an option that is off by default (`stopWordModel`, draft pull request 23, [issue 21](https://github.com/navgurukul/stt-tts-lib/issues/21)). The demo has a switch for it under "Try it on and off": Off, Listening only, On.

**Code.** The voice detector cuts each short sound out of the microphone (pull request 22). With the option on, that sound goes to Vosk's small English model, run by the `vosk-browser` package in a worker of its own. The model may answer only from a list: "stop", "wait", "no", about 250 everyday words, or "none of these". It acts in one case: the detector has paused the reply for that sound, and the model hears nothing but a stop word. Then the reply is stopped; the turn stays open, and its text is what Web Speech wrote, or the model's word if Web Speech wrote nothing. Everything else is only reported (`onStopWordModel`, and log lines that begin `[Stop-word model]`). With `act: false` it never stops anything. With the option off, neither the model nor its package is fetched.

**Measured** (headless Chrome 159 on one laptop; recorded clips or a file in place of the microphone, so no room and no echo):

| What | Result |
| --- | --- |
| Same words as the model run natively, 214 clips | 214 of 214 |
| The second tester's kept clips, quiet | 9 of 12 on the whole clip, 11 of 12 with the cut sound: as native |
| The same clips over the assistant | 4 of 12, 5 of 12 with the cut sound: as native |
| One check of a cut sound (about 0.9 s) | 155 ms in the middle, 190 ms at most; 165 to 235 ms inside the voice check |
| Loading the model | about 2 s the first time from a local server, 0.6 to 0.8 s once the browser has it; the first download is about 40 MB |
| Voice check part 3 with a computer voice's "stop" as the microphone, model off | paused and carried on, 3 of 3 |
| The same, model on | stopped, 3 of 3, about 0.6 s after the detector paused the reply |

**Open.**

- No person has tried it in a live conversation. The voice check takes it as `--sts='{"stopWordModel":{"modelUrl":"…"}}'` and then prints in how many tries the model heard the word and in how many it stopped the reply; run the same parts without it for the comparison.
- How often it stops a reply for a person's ordinary words. Computer voices: 8 of 120 clips of words outside its list were taken for a stop word, and it cannot tell "know" from "no" or "weight" from "wait" (12 of 24).
- In one person's run the detector did not pause the reply at all in 5 of 12 tries. This build only reports a stop word there.
- Where the model file is served from. The library has no address of its own; the demo names the copy the vosk-browser project serves. **Measured (22 December):** that copy holds the same 14 model files, byte for byte, as the model the numbers above come from (41,184,862 bytes; its SHA-256 is in the README). The library itself does not check the file, and that page is not ours.
- English only, three words. Memory use is not measured.

### A person's first live run with the model, and a false-stop count (22 December 2026, afternoon)

**Measured: a second tester, MacBook Pro, Chrome 159, built-in microphone and loudspeakers, parts 3 and 7, the word said once.**

| | Model on | Model off |
| --- | --- | --- |
| One word over the assistant that stopped it | 4 of 12 | 0 of 12 |
| paused, then carried on | 4 | 8 |
| no reaction from the voice detector | 4 | 4 |
| Chrome wrote the word | 0 of 12 | 0 of 12 |

By word, model on: "no" stopped the assistant 4 of 4 times, 0.45 to 0.75 s after the detector's pause. "wait" 0 of 4: the detector paused the reply, the model heard a similar everyday word ("eight", "made", "late"). "stop" 0 of 4 with and without the model: the detector did not react to it at all. In the quiet moment the model heard the right word 12 of 12 times, but it only reports there, so the app got the word only when Chrome wrote it (1 of 12).

**Measured on the same tester's kept sound from the morning:** while the assistant plays, the word reaches the library about half as long as in a quiet moment ("stop" loud for 40 to 280 ms against 400 to 780 ms). The start of the word is what is missing.

**Measured, a control with the same recorded word each time** (kept sound of four computer-voice runs on a Windows laptop, Chrome 159, loudspeakers; the voice says the identical clip over the assistant and in a quiet moment, so the speaker cannot be the difference):

| Run | "stop" over the assistant | "stop" in a quiet moment |
| --- | --- | --- |
| female voice, day 2 | loud for 120 ms, peak -41 dB | 380 ms, -21 dB |
| male voice, day 2 | 140 ms, -33 dB | 340 ms, -28 dB |
| female voice, day 1 | 80 ms, -38 dB | 560 ms, -20 dB |
| male voice, day 1 (played louder) | 370 ms, -21 dB | 540 ms, -11 dB |

"wait" and "no" lose as much. So what the library gets of a word said while the assistant plays is a half to a quarter as long and 5 to 20 dB quieter than the same word in silence, on two machines and two operating systems. This is the reason one word over the assistant fails where a sentence does not: by the time the browser lets the voice through, the word is over. **Open:** whether it also happens with headphones; a headphones run is asked for.

**Measured: it is the browser's echo cancellation** (22 December, about 15:20 IST; one Windows laptop, Chrome 159, a USB microphone, the built-in loudspeakers, a computer voice saying "stop", "wait" and "no" over the assistant, 12 tries a run; the voice check's `--mic` switch asked the browser for other processing than the library does):

| What the microphone was asked for | The word, as the library gets it | The assistant's own voice under it |
| --- | --- | --- |
| everything on, as the library asks | about -39 dB | about -65 dB |
| echo cancellation on, noise suppression and gain control off | about -40 dB | about -53 dB |
| echo cancellation off, the other two on | about -17 dB | about -35 to -40 dB |
| the same word in a quiet moment, everything on | about -24 dB | none |

So echo cancellation takes about 20 dB off a word said while the assistant plays, and the other two steps are not the cause. Turning it off is no way out: the assistant then heard itself and paused its own reply before the cue in 10 of the 12 tries, and the model heard a stop word in 1 of 12. With everything on, this computer voice stopped the assistant 0 of 12 times, with or without the model; with noise suppression and gain control off, 1 of 12.

**Limits of that measurement.** The computer voice comes out of the same loudspeakers as the assistant and is about as loud as its echo, which is the hardest case for an echo canceller. A person sits nearer the microphone: in the people's runs on this page the word over the assistant arrives shorter, but about as loud as in a quiet moment. Read the 20 dB as what the step can do, not as what every person loses.

**Measured, by mixing recordings: listening without echo cancellation is not a way round it.** With a stop word mixed into the assistant's own voice at the same loudness, the word-list model finds it in 4 of 24 mixes (8 of 24 with the three words alone), and never as a lone word; with the word 20 dB louder, 12 of 24.

**Measured: the word list is the only dial.** On that tester's 12 kept tries over the assistant the model hears the word 5 times with the everyday list and 10 times with the three stop words alone; with computer voices the three-word list takes a lone other word for a stop word in 39 of 120 clips against 10 of 120. The model's confidence value does not separate the two, and leaving the sound-alikes out of the everyday list changes nothing.

**Measured: false stops in the conversation bench with the model on** (computer voices, headless Chrome): none. "okay"/"right" 0 of 4, noises 0 of 5, the assistant's own echo 0 of 5, thinking pauses 0 of 18, the assistant's own stop word 0 of 20. "stop", "wait", "no" over the reply stopped it 6 of 6 times.

**Open.** Whether the model should act when the detector never paused the reply (the "stop" case); whether a stop word heard in a quiet moment should reach the app as the user's turn; the word list.

### A second person's run with the model (22 December 2026, about 15:00 IST)

**Measured: the first tester (`komalahire`), MacBook Pro, Chrome 159, built-in microphone and loudspeakers, parts 3 and 7, code `c88d82d`, the word said once.** The two runs were six minutes apart. The check itself left three tries out (the tab was not in front twice, one network error of Chrome's recogniser).

| | Model on | Model off |
| --- | --- | --- |
| One word over the assistant that stopped it | 2 of 11 | 0 of 10 |
| paused, then carried on | 3 | 6 |
| no reaction | 6 | 4 |
| Chrome wrote the word | 0 of 11 | 0 of 10 |
| the model heard the word that was said | 3 of 11 | not running |
| A stop word in a quiet moment that Chrome wrote | 10 of 12 | 4 of 12 |
| the model heard it | 11 of 12 | not running |

By word, model on: "wait" 1 of 4, "no" 1 of 4, "stop" 0 of 3. No false stop: the model checked 27 sounds in the run and stopped the reply twice, both times for a word the tester said.

**Both testers together (Measured):** one word said once over the assistant stopped it in **6 of 23 tries with the model on and 0 of 22 with it off.** "no" 5 of 8, "wait" 1 of 8, "stop" 0 of 7.

**Read try by try, model on (Measured):**

- The detector paused the reply in 5 of 11 tries. In 2 of them the model heard the word and the reply stopped, 0.47 and 0.76 s after the pause. In the other 3 it heard a different everyday word and the reply carried on.
- In the 6 tries with no reaction the sound that reached the library was 128 to 288 ms long, too short for the detector. The model was still given each of those sounds: it heard the right word in 1 ("wait" in 160 ms of sound), a sound-alike of "stop" in 1, another word in 2 and no word in 2. This build only reports there.
- So acting where the detector never paused the reply would have stopped 1 more try of 6 in this run (2 if the sound-alike counted, as it does for Chrome's text since pull request 13). In the second tester's run the model was given a sound in 1 of the 4 such tries and heard another word. That is 1 right word in 10 never-paused tries across both people: the piece of the word that gets through is mostly too little for the model as well.
- Length of the sound the detector cut for each word: "no" 416 to 512 ms in a quiet moment against 128 to 288 ms over the assistant; "wait" 512 to 576 ms against 160, 160, 512 and 640 ms; "stop" 224 to 352 ms against 192 to 288 ms. The same direction as the kept-sound measurements above, from another voice.
- **Why the quiet moment went 10 of 12 in one run and 4 of 12 in the other (Measured, from the files):** in the run without the model, Chrome's recogniser had not closed 0.6 s after the library stopped it in 5 of the 12 quiet tries; the library then sends what it has, which was nothing, and replaces the recogniser. All 5 were lost. In one later try Chrome's text for two earlier words arrived 8 s late. In the run with the model this happened in none of the 12. In 2 more lost tries the detector called a word of about 0.4 s not speech. So that number moved because of Chrome's recogniser, not because of the model, which only reports in a quiet moment. Over both people the model heard the word said in a quiet moment in 23 of 24 tries; the app got it in 11 of 24 (the runs with the model) and 6 of 24 (the runs without). **Open:** whether a lone stop word the model hears in a quiet moment should reach the app as the user's turn when Chrome writes nothing.
- On this Mac the model was ready 13.4 s after the first start (the 40 MB download) and 0.4 s after every later start; one check took 141 to 248 ms.

**The quiet-moment number moved from 10 of 12 to 4 of 12 in six minutes.** **Code:** in a quiet moment the model only reports, so with it on or off the app gets a word only if Chrome writes it. **Measured, from the check's own sound check:** the two runs did not have the same conditions. The assistant alone reached the microphone at -46.5 dB in the model run and at -30.6 dB in the plain run, and other sound was at the microphone in 3 of the plain run's 12 quiet tries (2 of 12 in the model run). The same tester had 11 of 12 that morning. **Open:** what changed between the two runs, and why Chrome's writing of a lone word in silence moves this much on one machine and one voice. Until that is known, a single quiet-moment count is not a result; the over-the-assistant comparison does not rest on it (model off: 0 of 22 across both people).

**Open after two people.** "stop" has not stopped the assistant once (0 of 7): the detector did not pause the reply for it in any of the 7 tries, and the model heard the word in none of the sounds it was given. Whether a sound-alike in the model's answer should count as the stop word, as it does in Chrome's text. A headphones run (asked of the second tester) is still the test of whether the loudspeaker is what cuts the word.

### Would a longer wait for Chrome have saved the lost quiet-moment words? (22 December 2026, from the result files)

Read from the seven result files two people made on Macs (Chrome 159) on 22 December: six runs of the quiet-moment part and one run of short answers, 92 tries. Counts and times only.

- **Code:** at the end of a turn the library stops Chrome's recogniser and waits up to 0.6 s for it to close, so that a last result is not lost. If it has not closed by then, the library sends what it has, aborts the session, and replaces the recogniser if there is still no `end` a second later.
- **Measured: when Chrome closes, it closes fast.** 93 of 98 turn ends closed 2 to 386 ms after the stop (half of them within 96 ms; 9 took over 200 ms, all in one run). None closed between 0.4 and 0.6 s. The other 5 had not closed at 0.6 s, all in one run.
- **Measured: the last result never changed the text.** In 0 of 93 closes did Chrome's result after the stop add or change a word. In all 51 turns that reached the app, Chrome had already sent the words 0.55 to 2.2 s before the detector ended the turn. No try got its first result after the stop.
- **Measured: the 5 tries that had not closed.** Chrome had sent no result before the stop in any of them. After the abort, 2 sessions ended 0.1 and 0.2 s later with no result (0.7 and 0.8 s after the stop). The other 3 did not end and were replaced; a new session started 5 to 6 ms after each replacement and Chrome reported speech on it in 3 of 3. The words of two of those abandoned sessions arrived in a burst during the third try, more than 5 s after that try's own stop; the library did not pass them on (0 of 2), which is right: they belonged to turns already sent. The 5 came in two stretches (tries 1 to 3 and 7 to 8 of that run), which looks like Chrome's speech service not answering for a while. That is a reading; the cause is not known.
- **So a longer wait would not have saved them.** Waiting 1 s instead of 0.6 s brings back none of the 5: three had nothing for seconds, and the two that ended had no result. It would only slow the turns where Chrome hangs.
- **Where the quiet-moment words are lost (72 tries, six runs, two people):** 32 reached the app. In 31 Chrome closed quickly and had written nothing. In 5 Chrome had not closed (above). In 4 the detector did not call the sound speech, so no turn ended. The largest loss by far is Chrome writing nothing for a lone word, which no wait changes. This is the case for handing the model's word to the app in a quiet moment (the model heard it in 23 of 24 tries).
- **Measured for the first time in a person's browser:** the abort-then-replace path of pull request 11 (question 17 on [Open questions](Open-questions)) ran 5 times and the recogniser was listening again after each.
- **A small fault in the check (Code, fixed in draft pull request 24, which is also in pull request 23's branch from commit `d56779a`):** words that arrived late from an abandoned session were written into the "Chrome wrote" column of the try that was running then (1 try). The try's outcome and the counts above are not affected. On those branches such words are now `chrome-late-result` in the timeline and count for no try; unit tests only, no late word has been seen in a run since. On `test/voice-check` and `feat/short-sound`, and in result files made before that commit, the column can still hold them: read it together with the timeline.

### A stop word in a quiet moment can now be the user's turn (22 December 2026, evening)

**Code (draft, pull request 23, commit `e0c78bc`, off by default):** `stopWordModel: { modelUrl, quietMoment: true }`. When no reply is in progress and the model hears nothing but a stop word, the word is kept for the user's turn and is that turn's text if the recogniser has no words for it. The recogniser's words win when it has any, and the app gets one turn. Where the voice detector called the sound too short and no turn is open, one is opened and ended the way any short answer is. It is not taken when the app has had a turn's text since the sound began, when the sound began as the assistant's voice ended, or when the assistant said the word in the last 3 seconds. The demo has a tick box for it under the model choice; part 7 of the voice check says in how many tries the model heard the word, took it and it reached the app.

**Why it was built (Measured, above):** in a quiet moment the model heard the word in 23 of 24 tries by two people; the app got it in 11 of 24 and 6 of 24.

**Measured so far:** unit tests in three recogniser modes; a dry run in headless Chrome with a recorded "stop" for a microphone gave one turn "stop" in 6 of 6 tries and no double turn. Chrome wrote that clean recording itself, so the dry run shows the wiring, not the fallback.

**Measured (the same dry run with a clip Chrome does not write; 22 December 2026, about 18:30 IST, commit `e0c78bc`, headless Chrome 159 on Windows):** the same computer voice's "stop", made worse on purpose by a script (echo and noise added, the word at about -30 dB), was the file for a microphone; part 7, 18 tries a run. Chrome's recogniser wrote nothing in any of the 54 tries of the three runs, so every turn below came from the model's word.

| Run | Tries the clip's word fell in | The model heard "stop" | Taken for the turn | The app got the turn "stop" |
| --- | --- | --- | --- | --- |
| Hand-over on, defaults | 12 | 9 | 9 | 6 of the 6 whose turn ended before the try closed (the other 3 were taken in the try's last half second) |
| Hand-over off, model on | 15 | 14 | 0 | 0 of 14: the detector ended each turn with nothing |
| Hand-over on, the detector's `minSpeechMs` raised to 700 so that it calls the word too short | 11 | 8 | 8 | 6 of the 6 whose turn ended before the try closed (the other 2 were taken in the try's last 0.15 s) |

One turn each, no double turn, and no turn in a try the word did not fall in. From the library's report of the sound to the app having the turn: 0.97 to 1.14 s where the detector had opened the turn (the turn ends when the detector ends it), 0.35 to 0.44 s where the model's word opened it. Limits: one clip of one computer voice saying "stop", made worse by a script and not by a room; a file for a microphone has no echo; the file repeats on its own clock, so the word misses some tries and some tries close before the turn ends; the too-short case was reached through a setting, not at the defaults. This shows that the fallback works in a browser, in both of its cases. It does not show how often a person's word gets that far.

**Open:** a person's part 7 run with it on and off (asked for); false turns in a real room, where a lone "no" from a television or a second speaker would now become a turn whenever the model hears it (in the conversation bench with computer voices: 0 of 69 tries where nobody said a stop word outside a reply).

### The hand-over in a room where somebody is talking (22 December 2026, night; a computer voice, this laptop)

**Measured (15 tries, `quietMoment` on, pull request 23 at `d56779a`, Chrome 159 on Windows, loudspeakers, a USB microphone):** the run was meant for a quiet room and the room was not quiet: other talk reached the microphone at about -32 dB before each cue, as loud as the test voice (the afternoon's quiet run: about -56 dB). So this is no with-and-without count. What it does show:

- The test voice's "stop", "wait", "no" were lost in the room's talk: Chrome wrote none of the 15 and the model heard none of the 15 as said.
- The voice detector cut the room's talk into 36 short sounds and the model was asked about each. It heard words that were not a stop word in 29, no word in 6, and a lone stop word in 1: "no", in a 256 ms sound.
- That one was taken, and the app got a one-word turn "no" (Chrome wrote nothing for it). The test voice had said "stop" half a second earlier. So the hand-over runs end to end through real loudspeakers and a real microphone, and the same try shows its cost: in a room with talk, a short sound can become a turn nobody meant, here once in 36 checks and about four minutes.

**Open:** the quiet-room run with it on and off on this laptop (not done: it needs the room quiet), and a person's run.

### The hand-over in a quiet room, on and off (23 December 2026, a computer voice, this laptop)

**Measured (part 7, pull request 23 at `d56779a`, Chrome 159 on Windows, loudspeakers, a USB microphone, room at about -56 dB; a Windows voice says "stop", "wait", "no" after the cue):**

| | Reached the app | Chrome wrote it | The model heard it |
| --- | --- | --- | --- |
| `quietMoment` on (3 + 12 tries) | 15 of 15 | 0 of 15 | 15 of 15, all taken |
| `quietMoment` off (12 tries) | 0 of 12 | 0 of 12 | 11 of 12 ("none" once), none taken |

With it on the app got one turn per word, about 2.5 s after the cue (the word is said 0.4 s after it). Chrome wrote none of this voice's 27 quiet words, as in the afternoon run (0 of 12), so every one of the 15 turns came from the model. Limits: one computer voice, one laptop, 27 tries. Free memory was 1.2 to 1.7 GB and another job was using the processor; the model's checks took 290 to 670 ms (150 to 350 on a free machine).

**Code (draft, pull request 23, commit `a3f21f9`): a rule against the turn nobody meant.** The evening before, in a room with talk, the model took a lone "no" out of somebody's talk (the section above). Other sound had ended about 0.4 s before it. Each short sound now says how long the microphone had been quiet before it began, and with `quietMoment` a stop word is taken only when that is 0.7 s or more (or not known). The model's log line says the length ("... in a 256 ms sound, 420 ms after other sound, ..."), and part 7's scorecard has two more lines: tries in which the model took a stop word that was not the one said, and words it left alone because other sound had just ended.

**Open:** 0.7 s is a first guess from one turn. It has not been run against real room talk, and no person has run with it. In a person's part 7 run, read the "left alone" line: a real word there means the rule costs something.

**Also found that night (Measured, pull request 29 into `main`):** on Windows on a busy laptop, a bench or voice-check run started right after another failed with "Chrome did not open the bench page" in 3 of 7 tries: the killed Chrome of the run before took 10 to 30 s to go. The script now asks Chrome to close and waits for it; 9 of 9 back-to-back starts worked after that. The same commit is on pull request 23's branch.

### The hand-over with a person's voice, on and off (23 December 2026)

**Measured (part 7, pull request 23 at `1de9aa4`, Chrome 159 on macOS, loudspeakers, the first tester; she says "stop", "wait" or "no" once after the cue while the assistant is silent; 12 tries with `quietMoment` on, then 12 with it off; both result files read try by try, and they match the scorecards):**

| | `quietMoment` on | off |
| --- | --- | --- |
| The model heard the word that was said | 12 of 12 | 12 of 12 |
| Reached the app | 10 of 12 | 8 of 12 |
| "stop" / "wait" / "no" | 4 of 4 / 2 of 4 / 4 of 4 | 4 of 4 / 4 of 4 / 0 of 4 |
| Of those, Chrome wrote it / the model's word was used | 3 / 7 | 8 / 0 |
| Chrome wrote nothing | 7 | 4, all of them "no" |
| A stop word taken that was not the one said (a turn nobody meant) | 0 of 12 | |
| Left alone by the 0.7 s rule | 0 of 12 | |

- **The hand-over did what it is for, with a person.** Chrome left 7 of the 12 words empty in the run with it on, and all 7 reached the app through the model, one turn each. With it off, the 4 words Chrome left empty were lost. The clearest difference is "no": 4 of 4 against 0 of 4.
- **The two misses with it on are Chrome's, not the model's.** The model heard "wait" both times. Chrome wrote a word that sounds like it, and in this build Chrome's text wins whenever it has any. Whether the model's lone stop word should win over one near-miss word from Chrome is **Open**: two tries are too few to decide.
- **No turn nobody meant** in 12 tries in a quiet room, and each try had exactly one sound from the voice detector, one check by the model and at most one turn.
- **The 0.7 s rule was not tested by this run.** One word had other sound before it (1.08 s earlier) and was taken; none was left alone. The scorecard hid that line when its count was 0, which is why the tester could not find it; from commit `752405c` it shows "0 of 12".
- **The model heard this voice in quiet 24 of 24 times; Chrome wrote it 11 of 24.** That is the same order as her quiet-moment counts the day before (11, 10 and 4 of 12).
- **Loudness is not explained.** The sound check read her voice at -46 and -41 dB (by her account much lower than the day before on the same Mac and loudspeakers) and the assistant at -84 and -80 dB, so the page warned that the assistant did not reach the microphone. Inside each run the loudest moment of a try rises from about -36 dB in the first tries to between -10 and -20 dB in the last. That fits the browser's automatic gain starting low, or the tester speaking up; the files cannot tell which. **Open.**
- **A known scorecard fault showed again:** the page's count of how often the tester spoke read 2 to 5 in 15 of the 24 tries, while the voice detector reported one sound in every try. The line "tries with other sound at the microphone" (8 of 12 in both runs) comes from the same count and is too eager. **Fixed in part on 23 December (pull request 14, commit `5dd1f2b`; Code, unit tests only):** in a quiet answer (parts 1 and 7) a sound after the cue counts as the tester speaking only when it is within 12 dB of the loudest sound after the cue. Scored again from the loudness readings of these two runs (Measured): tries with more sounds than the word said, 15 of 24 before and 1 of 24 now; the line "tries with other sound at the microphone", 6 of 12 with `quietMoment` on and 5 of 12 off. No hit or miss changes. Stop words over the assistant (parts 3 to 6) are counted as before, on purpose: there the count decides a hit, and a tester who says the word again says it louder. Open: the line can still read high when a sound began before the cue; the page has not been run in a browser with this change; it reaches testers once it is merged up to pull request 23.

**Limits:** one person, one Mac, 12 tries of each kind, one run each; Chrome's own count moves this much between runs on the same day. A headphones run and a second person's run are open, and so is a maintainer's yes or no on keeping `quietMoment`.

### A headset run: the echo guard, not Chrome, drops the word (23 December 2026)

**Measured (a second tester, Chrome 159 on macOS, a Bluetooth headset and its microphone, pull request 23 at `752405c`, parts 3 and 7):**

| | Without the model | With the model |
| --- | --- | --- |
| Part 3: one word stopped the assistant | 0 of 12 | 5 of 11 |
| Part 3: the echo guard ignored the word | 9 | 4 |
| Part 3: Chrome wrote the word | 0 | 1 |
| Part 7: a quiet stop word reached the app | 9 of 12 | 4 of 12 (the model heard 11; `quietMoment` was not on) |

- The assistant alone read -80 and -56 dB at the microphone and the tester's word about -10 dB: there was no echo, and the library's echo guard still called the word "no louder than the assistant's echo" in 13 of 24 tries, and never took one back. In 17 loudspeaker runs on file (about 250 tries) it did so 0 times.
- Where the detector paused the reply and the model heard the word, the reply stopped: 5 of 5. In 2 more tries the model heard the right word after the guard had already kept the reply playing.
- Without the model Chrome wrote none of the 12 words. So a headset alone does not make a lone word work; it removes the echo, and then the library's own guard is in the way.

**Open ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30)):** why. The guard's class replayed over the levels the page recorded says "the user" in all 13, so the levels the library gave it (from the voice detector's frames) must have differed. Next: the guard's log line says its numbers; two short runs (the same headset; wired earphones with the laptop's microphone); then a fix with a test.

**Code (pull request 23, `e93d3d8`):** the guard's two log lines now give its reason, the microphone's level, the echo it expected, for how long the microphone had been louder, the delay in use, how much it had learnt and whether microphone frames had been missing. The scorecard counts, under "no reaction", the tries in which the guard ignored speech after the cue. No decision changes.

**Open, a candidate cause (shown in a unit test only):** when no microphone frame arrives for 150 ms the guard forgets its levels, and until it has collected as many samples again as its delay estimate (150 to 800 ms) it answers "not the user" where it should answer "cannot tell". A Bluetooth microphone that delivers sound in bursts would trigger this. The next headset run says whether this is it: the ignored tries would read `nothing to compare with` and `frames last missing`.

**Code (pull request 23, `4cf3a73`, 23 December, unit tests only):** that case is closed. After a gap in microphone frames, and until the guard has enough levels again to compare, it has no opinion: the detector's speech is taken as the user's, as with the guard off, and the log says so (`[Echo guard] Cannot tell after a gap in microphone frames`). The scorecard counts the tries in which that happened. The start of a reply and the last of the echo, with no frames missing, are judged as before. The price: over a loudspeaker, an echo the detector reports in the short time after such a gap can pause the assistant for a moment.

**Measured (a second tester, 23 December, Chrome 159 on macOS, part 3, model off, pull request 23 at `e93d3d8`: the build with the numbers in the log line, before the fix of `4cf3a73`):** frame gaps are what happened on the Bluetooth headset.

| | Bluetooth headset and its microphone | Wired earphones |
|---|---|---|
| The assistant alone, the tester, at the microphone | -94.9 dB, -13.6 dB | -69.1 dB, -23.6 dB |
| One word stopped the assistant | 0 of 12 | 1 of 12 |
| The guard ignored the speech | 11 | 1 |
| of those, the line names missing microphone frames | 11 | 0 |
| Paused, Chrome wrote nothing, carried on | 0 | 6 |
| A sound too short for the voice detector | 0 | 4 |
| Nothing reported at all | 1 | 0 |
| Chrome wrote the word | 0 of 12 | 1 of 12 |

- On the Bluetooth microphone all 11 guard lines read `nothing to compare with`, microphone and expected echo `not known`, `0 in this stretch`, and `no microphone frames for` 48 to 105 ms: the frames were still missing when the guard was asked. The detector reported the sound as speech in all 11. Over the whole run the guard learnt from two or three samples, so it hardly ever held levels while the assistant spoke: the gaps come again and again, not once before a word. **Open:** why the detector's frames arrive that way on a Bluetooth microphone.
- **Code, not run:** this is the state `4cf3a73` changes; read against the 11 lines, each would now be let through as "cannot tell". No person has run that build on a headset. Without the model Chrome wrote none of the 12 words, so the fix alone is expected to turn "no reaction" into "paused, then carried on" (a reading, not measured); the run with the model on says whether the reply stops.
- **A second cause, 1 of 12 on the wired earphones, not fixed:** the guard compared, and expected an echo of -24 dB on a microphone the assistant alone reaches at -69 dB (delay 700 ms, learnt from 3 samples, no frames missing). **Code (23 December, the guard's class at `4cf3a73` fed made-up levels by a script; no browser, headset or voice):** with no echo at the microphone, a loud word can make the guard measure its delay anew (the word's rise matches a rise in the assistant's own level some moments earlier, by chance). What it had learnt is thrown away, the next ratios are taken from the person's own word, and after two of them the guard calls the word the echo. In one case followed sample by sample, 350 ms into a word at -18 dB the guard expected an echo of -19 dB, learnt from 3 samples: the shape of the tester's line. Over 108 starting moments it was wrong 0 times with steady speech or phrases of a second, and 5, 12 and 22 times with shorter phrases or a quiet start; always and only when the delay was measured anew during the word. Those rates are from made-up levels and say nothing about a real voice. **Measured levels, replayed (23 December, evening; the guard's class at `4cf3a73` fed the levels kept in 17 result files of two testers, 267 tries of parts 3 and 6, each at 50 positions of the library's 50 ms clock; no browser):** the replay calls the word the echo in one try of the 12 on wired earphones, the try whose log line is quoted here, with nearly its numbers (delay 650 ms, echo expected -21 dB, learnt from 5 samples). It finds a second case that had gone unnoticed: one "ignored" line in another tester's headphones run of 21 December (18 tries), again the one try the replay gets wrong. On loudspeakers (12 runs, 201 tries) the library asked the guard during the word in 98 tries and logged 0 ignored; the replay expects about 0.8 there, so seeing none fits, and about 2.6 more in the 103 tries where the detector never reported the word in time. With real levels the size is about 1 word in 100 asked, not the 5 to 20 of the made-up levels. **Open:** the replay is coarse (the page's meter is not the detector's frames, a try starts 2 s before the cue, what the guard had learnt before is not in a file; in one loudspeaker try it says "echo" where the library took the word as speech), so these are a guide to size, not a count of ignored people ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30#issuecomment-7995374748)). **Corrected (23 December, night):** one result file was missing from that replay, a rerun on loudspeakers of 21 December with the assistant alone at -75 dB at the microphone. It has one "ignored" line, in part 6, 0.4 s into the first of the two words; the try ended with the reply stopped, so the line went unread. The replay goes wrong in exactly that try (27 of 50 clock positions) and in no other of that file. So three words have been ignored for this cause in live runs, one each on wired earphones, headphones and loudspeakers, and the replay points at each. Loudspeakers in full: 13 runs, 219 tries, the library asked the guard during the word in 109 and logged 1 ignored; the replay expects about 1.3. **Code over Measured levels (the same night; copies of the guard's class, each with one change, over 18 files and 285 tries; nothing on a branch, nothing decided):** as it is, the guard is expected to call a tester's word the echo in 4.6 of the 285 tries. Not measuring a new delay while the microphone is louder than the echo learnt so far: 0.2. Keeping what was learnt with the old delay until 20 ratios are learnt with the new one: 2.1. No opinion for a second after a new delay: 7.9, worse, and no opinion for a third of the time the assistant speaks alone. Taking a new delay only when it matches better by a margin: 3.7 to 4.2, little use. The two that help make the guard call the assistant alone "the user" in about half as many samples again (10.7% of the samples before the cue to 16.7% and 14.8%). And the guard takes a new delay 1.8 times a try on average, also with a loud echo, where the true delay does not change. **Open:** the replay cannot size that cost (as it is, the guard calls the assistant alone "the user" for 150 ms or more before the cue in 41% of the tries, and the live library paused the reply there in 2 of the 285: it only asks the guard when the detector reports speech); the conversation bench can. Whether the delay moves as often live is not known for loudspeakers: no loudspeaker run has been made since the log line says the delay ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30#issuecomment-7997632013)). A failing unit test is written out on [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30#issuecomment-7993363844); no fix is made. **Code (23 December, late evening; vitest in a throw-away worktree, nothing pushed):** that test fails as written at `main` (`57ad4f6`) and at pull request 23's `4cf3a73`, with every other test of the file passing. The two changes that helped in the replay both make it pass, and were run against the guard's 48 existing tests: "no new delay while the microphone is louder than the learnt echo", the best in the replay, breaks one of them (with the echo 600 or 800 ms late it stays at a delay of 150 ms and never finds the true one; up to 350 ms it does); "keep the old ratio" breaks the same test with 20 ratios and passes all 48 with 10 (in the replay: 1.9 expected ignored words of 285 against 4.6 as it is). **Open:** the cost on the other side, as before; only this test file was run ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30#issuecomment-7999324537)).
- With wired earphones the guard is a small part of the loss. The larger parts are the ones known from loudspeakers: Chrome writes nothing after the pause (6), and the sound is too short for the detector (4).

**Next:** the same Bluetooth headset at `4cf3a73` or later, part 3, model off and on. Written up on [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30).

**Code (`main` at `57ad4f6`, `userIsSpeaking` in `src/consumer/speech-to-speech.ts`):** the line "no louder than the assistant's echo" covers two cases. One is the comparison it names. The other: the guard has nothing to compare (it holds too few levels to reach back by its delay, 150 ms until measured, or the assistant was silent that long ago) and the assistant was audible within that delay plus 200 ms. One look that finds no microphone frames empties the guard's levels, so a gap in the frames just before a word leads to the second case. Whether the headset runs were that case is **Open**; the old line cannot say.

**In draft pull request 31 (23 December, unit tests only, not run in a browser):** the line now ends with the guard's numbers: the microphone's level now and over 400 ms, the echo it expected, for how long the microphone was louder, its delay and how often the delay was measured anew, and in how many of its looks it found no microphone frames. Nothing the guard decides changes. The branch testers run did not wait for it: it has its own version of the line, written the same hour (the paragraph on `e93d3d8` above). **Measured (a test merge of the two branches, 23 December):** they conflicted in `src/consumer/speech-to-speech.ts` and `tests/echo-guard.test.ts`. **Settled the same day:** pull request 23's version stays. **Code (pull request 31 at `93031e0`):** the branch now holds that version in place of its first one, and the frame-gap fix of `4cf3a73` came with it, so pull request 31 does change one decision of the guard. Left out there: the voice check's scorecard lines, which are not on `main`. Unit tests only; not run on a headset, in a browser or with a voice. **Open:** when `main` with this reaches pull request 23, a trial merge by its author stops in `src/consumer/speech-to-speech.ts` and `README.md` (not repeated here).

### The Bluetooth headset on the fixed build, and a first person on Windows (24 December 2026)

**Measured (a second tester, Chrome 159 on macOS, the same Bluetooth headset and its microphone, part 3, pull request 23 at `4cf3a73`; the assistant alone at -95 and -93 dB at the microphone, the tester at -14 dB):** frame gaps were this headset's cause, and the fix of `4cf3a73` closes it.

| | Without the model | With the model |
|---|---|---|
| One word stopped the assistant | 0 of 11 | 9 of 12 |
| The guard ignored the speech | 0 | 0 |
| The guard could not tell after a gap in microphone frames; the word was taken as speech | 5 | 8 |
| The reply paused | 9 | 10 |
| Paused, then carried on | 9 | 1 |
| No reaction | 2 | 2 |
| Chrome wrote the word | 0 | 0 |
| The model heard the word that was said | not on | 10 |

One try of the run without the model is left out (Chrome's recogniser reported a network error); it has the "could not tell" line too.

- On the build before the fix the guard ignored 11 of 12 words on this headset and the reply never paused. On the fixed build it ignored 0 of 23, wrote "Cannot tell after a gap in microphone frames" in 13 of them, and the reply paused in 19. The same person, headset, laptop and part.
- With the model on, one word stopped the assistant 9 of 12 times ("no" 4 of 4, "wait" 3 of 4, "stop" 2 of 4), against 5 of 11 on the build before the fix. In each of the 9 the detector had paused the reply and the model named the word 0.26 to 0.34 s after the sound ended; the reply was quiet 1.6 to 2.4 s after the cue, the tester's reaction time included.
- The 3 misses with the model on: nothing was reported at the microphone at all (1); a sound of 0.29 s, under the detector's 0.4 s, in which the model heard "stop" but was not allowed to act, because the detector had not paused the reply (1); "wait" heard as another word (1).
- Without the model the count does not move: 0 of 11, because Chrome wrote none of the words. The fix turns "no reaction" into "paused, then carried on" (9 of 11), which is what reading the code had predicted.
- The second cause on [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30) (the guard learns "the echo" from the person's own word) did not show: 0 ignored words in 23 tries. At about 1 word in 100 that neither confirms nor clears it.
- **Open:** why the detector's frames stop on a Bluetooth microphone (14 of the 24 tries have the gap line). What the fix costs on loudspeakers, where an echo reported just after a gap can now pause the assistant for a moment, is not measured: a headset has no echo, and in the loudspeaker run below the gap line was written 0 times in 24 tries.

**Measured (a third tester, Chrome 159 on Windows, the laptop's loudspeakers and built-in microphone, parts 3 and 7, pull request 23 at `4cf3a73`):** the first run of the voice check by a person on Windows.

| | Without the model | With the model |
|---|---|---|
| The assistant alone, the tester, at the microphone | -38.8 dB, -13.2 dB | -26.8 dB, -12.6 dB |
| Part 3: one word stopped the assistant | 0 of 12 | 8 of 12 |
| Part 3: paused, then carried on | 9 | 2 |
| Part 3: no reaction, a sound too short for the detector | 3 | 2 |
| Part 3: Chrome wrote the word | 0 | 0 |
| Part 3: the model heard the word that was said | not on | 9 |
| Part 3: the guard ignored the speech, or could not tell after a gap | 0 | 0 |
| Part 7: a quiet stop word reached the app | 11 of 12 | 10 of 12 (`quietMoment` was not on; the model heard 9) |

- Without the model Windows reads like the Mac: a lone word over the assistant never stopped it, and Chrome wrote none of the 12.
- With the model: 8 of 12 ("stop" 3 of 4, "no" 3 of 4, "wait" 2 of 4), and no stop that nobody meant in the 24 tries. The 4 misses: the model heard another word (2); no word in a sound of 0.16 s (1); "stop" heard in a sound of 0.19 s that was too short for the detector, so the reply had not been paused and the model was not allowed to act (1).
- The word reaches the library short here too: 0.16 to 0.38 s over the assistant (median 0.26 s), 0.22 to 0.61 s in a quiet moment.
- A check by the model took 0.41 to 0.67 s on this laptop, against 0.26 to 0.34 s on the Mac above. The reply was quiet 2.0 to 3.0 s after the cue.
- **Open:** the assistant alone was 12 dB louder at the microphone in the run with the model than in the run without (13 minutes apart); the tester has been asked whether the volume or the laptop's place changed. One person, one machine, 12 tries a column: a handful of tries moves by chance.

**All runs by people with the model off and on, one word said once over the assistant (pull request 23):**

| | Without the model | With the model |
|---|---|---|
| Mac, loudspeakers, two people (22 December) | 0 of 22 | 6 of 23 |
| Mac, Bluetooth headset, before the frame-gap fix (23 December) | 0 of 12 | 5 of 11 |
| Mac, Bluetooth headset, fixed build (24 December) | 0 of 11 | 9 of 12 |
| Windows, loudspeakers, a third person (24 December) | 0 of 12 | 8 of 12 |
| Together | 0 of 57 | 28 of 58 |

No stop that nobody meant was seen in the runs of 22 and 24 December (the headset run of 23 December was not read for it). **Open:** false stops on a person's ordinary speech (a listening-only run, `"act": false`) are still not counted.
