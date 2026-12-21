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

## What comes after a first run

- The result file has the time from Chrome noticing speech to its first text. That is the first measured value for the bench model's `resultLagMs`, which is assumed today.
- It also has what Chrome wrote while only the assistant spoke. That is how Chrome writes down an echo, which pull request 13's third commit could only guess at.
