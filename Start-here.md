# Start here: picking up the project

This page is for somebody taking the project over. It takes about 15 minutes to read. It says what the library is for, where it stands on 23 December 2026, what the job is, and the things that are easy to get wrong. The other pages hold the detail and the evidence.

## The goal, in one paragraph

`speech-to-speech` is an npm package that lets a web app hold a spoken conversation: it listens (Chrome's speech recogniser), knows when the person started and stopped talking (a voice detector, "VAD"), and speaks the reply (Piper text to speech, in the browser). The goal set for this round of work: **the voice-detection flow works without rough edges, and a person can interrupt the assistant and talk to it like a normal human conversation.** The target is Chrome on laptops and desktops. Phones are a second track and never hold up a merge.

## Where it stands

- `main` is npm 1.0.10 plus pull requests 2, 3, 5 to 12 and 20 (5, 6, 7 and 20 were merged by `komalahire` on 21 December and 11, which brought 8, 9 and 10, on 22 December, each after she had run it and answered its questions in writing; 3 on 23 December, after she wrote its three merge decisions in her own words, on another maintainer's voice check of the day before). It calls itself 1.1.0. **1.1.0 is not published.**
- Four pull requests are open for review: 4, 25, 28 and 29.
  - 3 was merged on 23 December (`57ad4f6`). Its person's check was done on 22 December by `jabid-navgurukul` (Chrome 159: on-device `en-IN` 5 of 5 sentences reported right with a 15 to 18% error rate, first word there in 5 of 5 fresh starts); the maintainer who merged it read it and wrote its three merge decisions in her own words on the pull request, and did not test it herself. Still open in it: `microphone: "managed"` is experimental (measured with a recorded clip only).
  - 4 is up to date with `main` since 23 December (commit `0857419`: `main` with 3 merged in, both sides kept in the README and one types file; unit tests and CI only). Its voice test is still below the bar.
  - 25 and 28 are small fixes into `main`, independent of everything else: 25 makes `destroy()` cancel a restart the recogniser had pending; 28 takes the recogniser's sentence markers (`</S>`) out of the text the app gets. Unit tests only. Each has a short reading ask in its description. 25 now has a reason to go early: on a slow or busy machine the test suite passes every test and still ends with an error from that pending restart (seen twice on 23 December; gone with 25 applied).
  - 29 is a small fix to the bench scripts only, into `main`: at the end of a run the script asks its Chrome to close and waits for it, also when the script is stopped from outside. Before it, a run started right after another failed to start on Windows in 3 of 7 tries; after it, 9 of 9 started. Checked on Windows and macOS, not on Linux.
- Seven more are drafts. Five are stacked (14 on 13, 22 on 14, and both 24 and 23 on 22): 13 (a single stop word taken from Chrome's recogniser), 14 (the voice check), 22 (the voice detector hands over short sounds, the voice check can keep its sound: groundwork, no behaviour changed), 24 (two voice-check scoring fixes) and 23 (a small speech model in the page that hears a lone "stop"; an experiment, off by default, with a switch in the demo; 23 already contains 24). 27 is separate, into `main`: the clip-maker on a Mac finds a voice listed with its language in brackets. 31 is separate too, into `main`: the echo guard's log line for a sound it ignored says the guard's numbers (step 1 of [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30); nothing the guard decides changes; unit tests only; pull request 23 has carried its own version of this line since `e93d3d8`, and the two conflict). Each waits for a person to test it with a real voice where it changes behaviour, explain it in their own words, and then merge it.
- The work is not blocked by code. It is blocked by people's time: testing by voice, reading the change, merging.

| PR | Branch | What it does | State (5 to 11: how each was tested before it merged) |
| --- | --- | --- | --- |
| 5 | `fix/vad-lifecycle` | The voice detector starts, stops and fails safely; microphone errors reach the app | **Merged 21 December.** |
| 6 | `fix/barge-in` | Interruptions: Hindi words count, the old reply's audio is dropped | **Merged 21 December.** |
| 7 | `test/conversation-bench` | `npm run bench`: a repeatable test with computer voices | **Merged 21 December.** Run on a Mac by the maintainer first: on `main`, a lone "yes" was lost 10 of 10 and the first word of a five-word answer 11 of 11, the same picture as on Windows. |
| 8 | `feat/listen-ahead` | The recogniser opens before the detector is sure, so first words are not lost | **Merged 22 December, with 11.** Voice test on 19 December: quick "yes" 9 of 10, five-word sentence with long gaps 5 of 10, below the bar on its own. See below. |
| 9 | `feat/echo-guard` | Stops the assistant pausing at its own voice from the loudspeaker | **Merged 22 December, with 11.** Voice test: no false pauses in 17 replies. Sentence interruptions 11 of 11. |
| 10 | `test/room-bench` | `npm run bench:room`: the same test on a real microphone and loudspeakers | **Merged 22 December, with 11.** Run on a Windows laptop and a Mac. No library code. |
| 11 | `feat/shared-microphone` | The recogniser listens on the detector's microphone stream, not its own | **Merged 22 December** by `komalahire` after her own voice run met every bar (quiet answers 19 of 20, no self-stop in 4, a sentence stopped the assistant 5 of 5). Before that, on 19 December: "yes" 9 of 10, five-word sentence 7 of 10, one bug found and fixed the same day (point 7 below). Run without a person on 21 December (a computer voice, Windows laptop, defaults): "Yes" 10 of 10, five-word answer 10 of 10, 0 of 4 self-stops. |
| 3 | `feat/on-device-recognition` | Optional on-device recognition | One small voice test. After the stack. Brought up to date with `main` again on 22 December, after pull request 11: a real merge in the recogniser code, and one bug found and fixed in it (a replaced recogniser left on-device recognition). **Checked by a person on 22 December** (see above). **Merged 23 December** by `komalahire` after she wrote its three merge decisions in her own words; she did not test it herself. |
| 4 | `feat/smart-turn` | Optional model that decides when a sentence is finished | Voice test below the bar (7 of 10). **Do not merge yet.** Brought up to date with `main` on 21, 22 and 23 December (the last one after 3 was merged: commit `0857419`, unit tests and CI only); the first merge needed real work in the voice detector and it has not been run with a voice since. Smart end of turn together with a recogniser that begins to listen late (after "finished" the turn waits at most 0.9 s for text, and on-device recognition took about 3 s to begin listening): Code, since 23 December (commit `5a2c5ea`, tests only): in a simulated conversation with a stand-in recogniser that begins 3 s after it is opened, smart end of turn lost no more words than the plain timer in each of four cases, and a sentence that starts after the recogniser listens was delivered 0.8 s sooner. Open: the same in a browser, with a real on-device recogniser and a voice. Seen in that work with both settings, so older than this pull request, and Open: ending a turn closes a recogniser that has not begun to listen and the next one waits from zero; whether a real browser takes that long for every session after the first is not known (the delay in `onListeningReady` would show it). |

Pull requests 3 and 5 to 11 are merged (the rows above are kept as the record of how each was tested). Next the small fixes, then the drafts, then 4. [Review, test and release](Review-test-and-release) has the full order and the reasons.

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

Open the address it prints in **Google Chrome itself**, allow the microphone, and hold a conversation in the speech-to-speech tab. The log panel on the page is what you paste into a pull request. Pull requests 5 to 11 are on `main` now, so that conversation already runs the merged code. To hear what they changed, use the **Try it on and off** box in the same tab: set "Listen before you speak" (`listenAhead`) or "One microphone for both" (`sharedMicrophone`) to Off, press Initialize and hold the same conversation again. The log says which settings a conversation started with.

Then read, in this order: [How it works](How-it-works), [Real-room test](Real-room-test), [Open questions](Open-questions).

## Ten things that are easy to get wrong

1. **A recogniser opened in the middle of speech returns nothing.** Chrome's recogniser takes 150 to 250 ms to start and drops what was said before. That is why turns lost their first word, and why pull request 8 ("listen-ahead") opens it early.
2. **Chrome's recogniser and the voice detector disagree.** The recogniser can return a whole sentence that the detector never noticed, and the detector can fire on a sound that has no words. Most of the conversation layer is rules for which one to believe. Words the detector did not confirm are treated as a far voice and dropped, on purpose.
3. **Two microphone streams behave differently from one.** By default the recogniser opens its own microphone and the detector opens another. On the recogniser's own stream Chrome wrote down the assistant's words from the loudspeaker (8 of 10 runs); on the detector's stream it did not (0 of 7). Pull request 11 gives the recogniser the detector's stream.
4. **"Final" does not mean the person finished.** Chrome marks single words final in the middle of a sentence.
5. **The browser already removes 20 to 29 dB of the assistant's echo.** On the machines tried, the assistant did not pause at its own voice even with the echo guard off. The guard is a safety net, not the main defence. And it can get in the way: on a Bluetooth headset on 23 December it ignored 13 of 24 one-word interruptions though no echo reached the microphone (cause open, [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30)).
6. **A single word does not interrupt the assistant on `main`.** "Stop", "no", "ruko" stopped it 0 of 30 times with a person's voice on 18 December, 0 of 70 with computer voices, and 0 of 96 tries on 22 December on the merged code (72 by two people, 24 with computer voices). A sentence does interrupt it (11 of 11). This is the biggest gap against the goal. Two drafts work on it. Pull request 13 takes a lone stop word from Chrome's recogniser in `listenAhead: "always"`, but Chrome wrote a word said once over the assistant in only 14 of 48 tries. Pull request 23 adds a small speech model in the page: with two people on 22 December, one word stopped the assistant 6 of 23 times with it on and 0 of 22 with it off. One cause is measured on one laptop with a computer voice: Chrome's echo cancellation takes about 20 dB off a word said while the assistant plays, and the word reaches the library cut short. See [Voice check](Voice-check), last sections, and [Open questions](Open-questions), rows 2 and 21.
7. **Chrome sometimes never ends a recogniser session.** Seen on pull request 11's shared stream: 3 of 21 stops, and once the recogniser stayed deaf for about a minute. Fixed on that branch in `63195e2`: the library aborts such a session and, if that does not help, replaces the recogniser. Seen in a person's browser for the first time on 22 December (Mac, Chrome 159): of 5 sessions that had not closed, the abort ended 2 and 3 were replaced a second later; Chrome was listening again after all 5. Other machines are still open ([Open questions](Open-questions), row 17).
8. **After a person blocks the microphone, Chrome never asks again.** The app has to tell them to allow it from the address bar. No reload is needed afterwards.
9. **The embedded browser in a desktop tool cannot reach Google's speech service.** Recognition can only be tested in real Chrome.
10. **After the `onnxruntime-web` version changes, clear the site data once**, or the detector fails with "no available backend found".

## How pull request 8 is judged

Pull request 8 on its own fails the five-word test when the gaps are long (5 of 10): on the Mac, the detector on its own microphone stream misses whole sentences that the recogniser heard. On pull request 11, which shares one stream, the detector missed 1 of 10. So the stack was judged at pull request 11: 8 to 11 merge together once 11 passes 9 of 10 on both runs. Two of 11's three losses on 19 December were the bug in point 7. That happened on 22 December: 11 met every bar in a maintainer's own voice run and 8, 9 and 10 merged with it. This section is kept as the record.

## The labels

Every statement in this wiki is **Code** (read in the source), **Measured** (seen in a browser, with which browser and when) or **Open** (said or likely, not checked). Do not build on an Open item. When you measure one, move it up.

## Next steps, in order

As of 23 December 2026, midday.

1. **Pull request 3: done.** Merged on 23 December. Pull request 4 has `main` merged in since the same day; the stacked drafts (13, 14, 22, 24, 23) still need it.
2. **The small fixes into `main`: 25, 28 and 29**, and 27 once it leaves draft. Each is independent; read, then merge. A maintainer wrote her reading on all three on 23 December; they wait for the merge. 25 and 28 both touch the recogniser file, so whichever merges later may need a small conflict resolved.
3. **A maintainer's yes or no on keeping `quietMoment`** (draft pull request 23), now that a person has run it. Part 7 of the voice check, first tester, Mac, loudspeakers, quiet room, 23 December: with it on 10 of 12 lone stop words said while the assistant was silent reached the app, 7 of them through the model where Chrome wrote nothing; with it off 8 of 12, and the 4 Chrome left empty were lost. No turn nobody meant. The 2 misses with it on: the model heard "wait", Chrome wrote a near-miss word, and Chrome's text wins. [Voice check](Voice-check), last section. Still open there: the rule that leaves a stop word alone less than 0.7 s after other sound has not been tested by a person (nothing was left alone in that run), and a second person's run.
4. **The echo guard on a headset ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30)).** The headphones run of parts 3 and 7 with the model on and off was done on 23 December (a second tester, a Bluetooth headset and its microphone). Without the model one word stopped the assistant 0 of 12 times; with it 5 of 11, and 5 of 5 where the detector paused the reply and the model heard the word. What it found: the library's own echo guard ignored 13 of the 24 words though there was no echo (0 in about 250 loudspeaker tries). The cause is open. Step 1 is done on the branch testers run (`feat/stop-word-model`, pull request 23 at `e93d3d8`): the guard's log line says its numbers, and nothing it decides changes. Draft pull request 31 holds a second version of that line for `main`; the two conflict in two files (a test merge, 23 December) and have to be made one before 31 leaves draft. Next, asked for the evening of 23 December: two five-minute runs of part 3 with that line (the same headset; wired earphones with the laptop's microphone), read with the fix that is now on that branch (`4cf3a73`, unit tests only): after a gap in microphone frames the guard no longer calls speech the assistant's own voice, it lets it through and logs that it could not tell. The runs show whether frame gaps were the cause. Still open from that run: part 7 on a headset with `quietMoment` on (it was off).
5. **The drafts, in this order: 13, 14, 22, 24, 23.** They are stacked (24 and 23 both sit on 22, and 23 already contains 24), so each merges with a merge commit, never a squash. Whoever merges one has tested it with a voice where it changes behaviour and can explain it. Pull request 23 has six decisions for the maintainers listed in its description (among them the new dependency and where the 40 MB model file is hosted).
6. **Pull request 4.** Up to date with `main` since 23 December; its voice test is below the bar (7 of 10). It needs a new voice run (the 20-turn test, on commit `5a2c5ea` or later) before anything else. New tests on 23 December cover a recogniser that begins to listen late, in simulation only.
7. **Open from people's runs, not tied to a pull request:** interruptions that get weaker in later turns of one conversation (reported on pull request 3 on 22 December, cause open, followed on issue 19), and unplugging or switching the microphone in the middle of a conversation, which this wiki has no result for.
8. Publish 1.1.0.
