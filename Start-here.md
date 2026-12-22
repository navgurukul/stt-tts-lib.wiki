# Start here: picking up the project

This page is for somebody taking the project over. It takes about 15 minutes to read. It says what the library is for, where it stands on 19 December 2026, what the job is, and the things that are easy to get wrong. The other pages hold the detail and the evidence.

## The goal, in one paragraph

`speech-to-speech` is an npm package that lets a web app hold a spoken conversation: it listens (Chrome's speech recogniser), knows when the person started and stopped talking (a voice detector, "VAD"), and speaks the reply (Piper text to speech, in the browser). The goal set for this round of work: **the voice-detection flow works without rough edges, and a person can interrupt the assistant and talk to it like a normal human conversation.** The target is Chrome on laptops and desktops. Phones are a second track and never hold up a merge.

## Where it stands

- `main` is npm 1.0.10 plus pull requests 2, 5 to 12 and 20 (5, 6, 7 and 20 were merged by `komalahire` on 21 December and 11, which brought 8, 9 and 10, on 22 December, each after she had run it and answered its questions in writing). It calls itself 1.1.0. **1.1.0 is not published.**
- Two pull requests are open for review: 3 and 4. 3 is next: it was brought up to date with `main` on 22 December (its own microphone feed and the shared microphone both hand the recogniser a track; with a shared stream the managed microphone is not opened) and needs one person's 10-minute check, listed on the pull request. 4 conflicts with `main` since pull request 11 merged. Four more are drafts: 23 (a small speech model in the page that hears a lone "stop"; an experiment, off by default, with a switch in the demo), 22 (the voice detector hands over short sounds, the voice check can keep its sound: groundwork for a keyword model, no behaviour changed), 13 (a single stop word) and 14 (the voice check). Each waits for a person to test it with a real voice, explain it in their own words, and then merge it.
- The work is not blocked by code. It is blocked by people's time: testing by voice, reading the change, merging.

| PR | Branch | What it does | State on 19 December |
| --- | --- | --- | --- |
| 5 | `fix/vad-lifecycle` | The voice detector starts, stops and fails safely; microphone errors reach the app | **Merged 21 December.** |
| 6 | `fix/barge-in` | Interruptions: Hindi words count, the old reply's audio is dropped | **Merged 21 December.** |
| 7 | `test/conversation-bench` | `npm run bench`: a repeatable test with computer voices | **Merged 21 December.** Run on a Mac by the maintainer first: on `main`, a lone "yes" was lost 10 of 10 and the first word of a five-word answer 11 of 11, the same picture as on Windows. |
| 8 | `feat/listen-ahead` | The recogniser opens before the detector is sure, so first words are not lost | Voice test: quick "yes" 9 of 10, five-word sentence with long gaps 5 of 10. **Below the bar on its own.** See below. |
| 9 | `feat/echo-guard` | Stops the assistant pausing at its own voice from the loudspeaker | Voice test: no false pauses in 17 replies. Sentence interruptions 11 of 11. |
| 10 | `test/room-bench` | `npm run bench:room`: the same test on a real microphone and loudspeakers | Run on a Windows laptop and a Mac. No library code. |
| 11 | `feat/shared-microphone` | The recogniser listens on the detector's microphone stream, not its own | Voice test: "yes" 9 of 10, five-word sentence 7 of 10. **One bug found and fixed the same day** (point 7 below); needs one more voice run by a person. Run without a person on 21 December (a computer voice, Windows laptop, defaults): "Yes" 10 of 10, five-word answer 10 of 10, 0 of 4 self-stops. |
| 3 | `feat/on-device-recognition` | Optional on-device recognition | One small voice test. After the stack. Brought up to date with `main` again on 22 December, after pull request 11: a real merge in the recogniser code, and one bug found and fixed in it (a replaced recogniser left on-device recognition). Not run with a voice since. |
| 4 | `feat/smart-turn` | Optional model that decides when a sentence is finished | Voice test below the bar (7 of 10). **Do not merge yet.** Brought up to date with `main` on 21 December; the merge needed real work in the voice detector and has not been run with a voice since. |

Pull requests 5 to 11 are merged (the rows above are kept as the record of how each was tested). Next 3, then 4. [Review, test and release](Review-test-and-release) has the full order and the reasons.

## What the job is

1. **Test with your own voice.** The automated tests and the bench use a stand-in recogniser or computer voices. They cannot show what a person's voice does, and twice already a clean bench hid a real loss of words. Each pull request lists its checks. Run them in real Google Chrome and paste what you saw: device, Chrome version, headset or loudspeakers, the counts, and the log lines.
2. **Read a change well enough to own it, then merge it.** The author of a pull request does not merge it. After the merge, a bug in that code is yours to explain.
3. **Report bugs with the log.** A bug report with the log lines and a count ("3 of 21 stops") gets fixed the same day. "It sometimes fails" does not.
4. **Keep this wiki true.** Anything you measure goes here with the browser, the input and the date.
5. **Publishing 1.1.0 to npm** happens last, from `main`, by a maintainer.

## Your first hour

```
git clone git@github.com:navgurukul/stt-tts-lib.git
cd stt-tts-lib
npm install
npm run lint && npm test && npm run build
cd sample-consumer
npm install
npm run speech-to-speech   # builds the library and installs it into the sample app
npm run dev
```

Open the address it prints in **Google Chrome itself**, allow the microphone, and hold a conversation in the speech-to-speech tab. The log panel on the page is what you paste into a pull request. Then check out `feat/shared-microphone` (pull request 11, the top of the stack, which contains everything in 5 to 10), repeat `npm run speech-to-speech`, and hold the same conversation. The difference you notice is what the stack is for.

Then read, in this order: [How it works](How-it-works), [Real-room test](Real-room-test), [Open questions](Open-questions).

## Ten things that are easy to get wrong

1. **A recogniser opened in the middle of speech returns nothing.** Chrome's recogniser takes 150 to 250 ms to start and drops what was said before. That is why turns lost their first word, and why pull request 8 ("listen-ahead") opens it early.
2. **Chrome's recogniser and the voice detector disagree.** The recogniser can return a whole sentence that the detector never noticed, and the detector can fire on a sound that has no words. Most of the conversation layer is rules for which one to believe. Words the detector did not confirm are treated as a far voice and dropped, on purpose.
3. **Two microphone streams behave differently from one.** By default the recogniser opens its own microphone and the detector opens another. On the recogniser's own stream Chrome wrote down the assistant's words from the loudspeaker (8 of 10 runs); on the detector's stream it did not (0 of 7). Pull request 11 gives the recogniser the detector's stream.
4. **"Final" does not mean the person finished.** Chrome marks single words final in the middle of a sentence.
5. **The browser already removes 20 to 29 dB of the assistant's echo.** On the machines tried, the assistant did not pause at its own voice even with the echo guard off. The guard is a safety net, not the main defence.
6. **A single word does not interrupt the assistant.** "Stop", "no", "ruko" stopped it 0 of 30 times with a person's voice and 0 of 70 with computer voices. A sentence does interrupt it (11 of 11). This is the biggest gap against the goal, and it is **on hold until the open pull requests merge**. The newest lead is in [Open questions](Open-questions): on the shared stream with `listenAhead: "always"`, the recogniser did hear "stop" cleanly every time.
7. **Chrome sometimes never ends a recogniser session.** Seen on pull request 11's shared stream: 3 of 21 stops, and once the recogniser stayed deaf for about a minute. Fixed on that branch in `63195e2`: the library aborts such a session and, if that does not help, replaces the recogniser. Checked with unit tests only; nobody has seen it in a browser yet ([Open questions](Open-questions), row 17).
8. **After a person blocks the microphone, Chrome never asks again.** The app has to tell them to allow it from the address bar. No reload is needed afterwards.
9. **The embedded browser in a desktop tool cannot reach Google's speech service.** Recognition can only be tested in real Chrome.
10. **After the `onnxruntime-web` version changes, clear the site data once**, or the detector fails with "no available backend found".

## How pull request 8 is judged

Pull request 8 on its own fails the five-word test when the gaps are long (5 of 10): on the Mac, the detector on its own microphone stream misses whole sentences that the recogniser heard. On pull request 11, which shares one stream, the detector missed 1 of 10. So the stack is judged at pull request 11: 8 to 11 merge together once 11 passes 9 of 10 on both runs. Two of 11's three losses on 19 December were the bug in point 7.

## The labels

Every statement in this wiki is **Code** (read in the source), **Measured** (seen in a browser, with which browser and when) or **Open** (said or likely, not checked). Do not build on an Open item. When you measure one, move it up.

## Next steps, in order

1. Merge pull requests 5 and 6.
2. Rerun the two voice tests on pull request 11 at `63195e2` or later (ten quick "yes" answers; ten five-word sentences with 3 to 7 s gaps, first thing in a fresh tab). Bar: 9 of 10 each.
3. Merge 7 to 11.
4. Unplug or switch the microphone in the middle of a conversation on pull request 11. Not yet tried by anyone.
5. One-word interruptions: a draft is up as pull request 13, on top of 11 ([Open questions](Open-questions), row 2; numbers on [Conversation bench](Conversation-bench)). It is checked with unit tests and the bench only. It needs one live run with a microphone before it is reviewed, and it is not to be reviewed or merged before 7 to 11 are in.
6. Pull requests 3 and 4.
7. Publish 1.1.0.
