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
| Are these the right five parts? What did testing by hand catch that they would miss? | everyone who has tested by hand |
| Are the bars right? | maintainers |
| The first run, as a shakedown of the test itself: what on the screen was unclear, where did the scoring disagree with you? | the project's new owner |
| A run on the Mac where "stop" failed 0 of 30: once with the defaults, once with `listenAhead: "always"` | the maintainer who made that count |
| Hindi words (`--lang=hi-IN`): not yet tried by anyone | any Hindi speaker |

## What comes after a first run

- The result file has the time from Chrome noticing speech to its first text. That is the first measured value for the bench model's `resultLagMs`, which is assumed today.
- It also has what Chrome wrote while only the assistant spoke. That is how Chrome writes down an echo, which pull request 13's third commit could only guess at.
