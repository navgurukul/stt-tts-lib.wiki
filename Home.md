# speech-to-speech: project wiki

This wiki holds what the team knows about the library, so that it lives here and not only in one developer's head or in a chat thread. The README says how to use the package. This wiki says how it works inside, what has been measured on real browsers, how changes get reviewed and released, and what is still unknown.

## What the library is for now

Decided by the project lead on 16 December 2026:

1. **The target is Chrome on laptops and desktops.** It has to work there without rough edges before anything else.
2. **Phones are a second track, not a gate.** Work on Android can go on alongside, so that the design does not have to be redone when phones are taken up. A pull request never waits for a phone result.
3. Other desktop browsers (Edge, Safari, Firefox) are not a focus. Firefox has no speech recognition API, so the recogniser side cannot work there.

What that means day to day:

- A pull request merges on the desktop Chrome checks it lists.
- The defaults that are off on phones (`listenAhead`, `sharedMicrophone`) stay off there, so nothing changes for an app that runs on one.
- A change that would make phones harder later (for example, logic that only works with two microphone streams) is called out in its pull request.
- Phone facts are still worth writing down when somebody has them: device, Chrome version, the log. They go in [Browser and device facts](Browser-and-device-facts) and [Open questions](Open-questions), marked as not blocking.
- Tested so far: Chrome on Windows and on a Mac.

## How to read it

Every statement here carries one of three labels.

| Label | Meaning |
| --- | --- |
| **Code** | Read in the source at the version named. Anyone can check it by opening the file. |
| **Measured** | Seen in a browser. The entry says which browser, with what input, and when. One run on one machine is still one run. |
| **Open** | Somebody said it, or it looks likely, but nobody has checked it. Do not build on it until it moves up. |

If you learn something by testing, add it with the same detail. If you find an entry is wrong, fix it and say how you found out.

## Pages

- [Start here](Start-here): for somebody picking the project up. The goal, where each pull request stands, what the job is, and ten things that are easy to get wrong.
- [How it works](How-it-works): the three hooks, the two listening modes, restarts, interruptions, the audio queue.
- [Browser and device facts](Browser-and-device-facts): what Chrome's recogniser, the voice detector and the runtime actually do.
- [Conversation bench](Conversation-bench): a repeatable test of turns, pauses, interruptions, noise and echo, and what it has shown.
- [Real-room test](Real-room-test): the same conversation on a real microphone, real loudspeakers and Chrome's own recogniser, and what that showed.
- [Voice check](Voice-check): a 12-minute test a person runs with their own voice, ending in a scorecard. Run by three people since 20 December.
- [Review, test and release](Review-test-and-release): who merges, what must be tested by hand, how a release is cut.
- [Open questions](Open-questions): what nobody has verified yet.

## Where things stand (23 December 2026)

- **22 December:** pull requests 7 to 11 are on `main` (bench, listen-ahead, echo guard, real-room test, shared microphone). Pull request 11 was merged by `komalahire` after her own voice run met every bar (quiet answers 19 of 20, no self-stop in 4, a sentence stopped the assistant 5 of 5, small words 0 of 4) and after her four checks; 8, 9 and 10 came in with it. One word said over the assistant still stops it 0 times in 96. See [Voice check](Voice-check), the section on people on the merged code. **Since the same day there is a first build of a way round that:** a small speech model in the page that hears a lone "stop", off by default, with a switch in the demo (draft pull request 23). A second tester's live run the same afternoon: one word stopped the assistant 4 of 12 times with it on, 0 of 12 with it off; no false stop in the bench. See [Voice check](Voice-check), last section. The bullets below are the record up to 19 December.
- Pull request 2 merged into `main` on 16 December 2026, after a maintainer re-ran the Android repeated-words case on an emulator. Pull request 12 followed the same evening. `main` is now 1.0.10 plus pull requests 2 and 12. It calls itself 1.1.0 and is not published: npm still serves 1.0.10.
- **22 December, evening:** a second person ran the stop-word model the same afternoon. Both people together: one word stopped the assistant 6 of 23 times with it on, 0 of 22 with it off. Pull request 3 had its person's check (`jabid-navgurukul`: on-device `en-IN` 5 of 5 sentences reported right with a 15 to 18% error rate, first word there in 5 of 5 fresh starts) and waits for a maintainer's reading and merge. [Start here](Start-here) has the list of what is open and the next steps.
- **23 December:** the stop-word model's second case (`quietMoment`, draft pull request 23) ran through a laptop's loudspeakers with a computer voice in a quiet room: 15 of 15 lone stop words said while the assistant was silent reached the app with it on, 0 of 12 with it off; Chrome wrote none of the 27. In a room with talk it once took a "no" nobody meant (1 of 36 short sounds), so a stop word less than 0.7 s after other sound is now left alone (a first guess). See [Voice check](Voice-check).
- **23 December, later:** pull request 3 (optional on-device recognition) is on `main`, merged by `komalahire` after she wrote its three merge decisions in her own words; its voice check was a second maintainer's, the day before. The same morning a person ran `quietMoment` on and off (part 7, Mac, loudspeakers, quiet room): 10 of 12 lone stop words reached the app with it on, 7 of them through the model where Chrome wrote nothing, against 8 of 12 with it off; no turn nobody meant. See [Voice check](Voice-check), the last section. Open: a maintainer's yes or no on keeping it, a second person, and a headset run with it on.
- **23 December, midday:** a second tester ran parts 3 and 7 on a Bluetooth headset (Chrome 159, macOS). One word stopped the assistant 0 of 12 times without the stop-word model and 5 of 11 with it. New in that run: the library's own echo guard ignored 13 of the 24 words though no echo reached the microphone; in the loudspeaker tries on file it had ignored one word in 219 (first read as none; the one line was found later the same day, see [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30#issuecomment-7997632013)). The cause is open ([issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30)). The guard's log line now says its numbers on the branch testers run (pull request 23 at `e93d3d8`), so that the next run shows why; nothing the guard decides changes. Draft pull request 31, for `main`, held a second version of the same line; since `93031e0` it holds pull request 23's version and the fix named next, so one version is left. One cause found in a unit test is closed on that branch at `4cf3a73` (after a gap in microphone frames the guard lets speech through and logs that it could not tell); the two reruns of the same day (on the build before that fix) show it is the Bluetooth headset's cause: the guard ignored 11 of 12 words and all 11 lines name missing microphone frames; on wired earphones it ignored 1 of 12, for another reason. Next is the same headset on the fixed build. See [Voice check](Voice-check), the last section.
- **24 December:** that run is in (the same tester and Bluetooth headset, part 3, pull request 23 at `4cf3a73`). The guard ignored 0 of 23 words (11 of 12 before the fix) and the reply paused in 19; one word stopped the assistant 9 of 12 times with the stop-word model on and 0 of 11 with it off, because Chrome wrote none of the words. So frame gaps were the headset's cause and the fix closes it; the second cause on [issue 30](https://github.com/navgurukul/stt-tts-lib/issues/30) did not show and is not fixed. The same day a third tester made the first run by a person on Windows (loudspeakers, parts 3 and 7): 0 of 12 without the model, 8 of 12 with it, no stop that nobody meant. All runs by people so far: 0 of 57 without the model, 28 of 58 with it. See [Voice check](Voice-check), the last section.
- Open for review: pull request 4 (brought up to date with `main` on 23 December; at its head of 24 December, `bb1babe`, GitHub reports no conflict with `main`; its voice test is still below the bar), and five fixes from a read-through of `main` on 24 December, 33, 34, 35, 37 and 39 (unit tests in CI only: no browser, no person yet; what that read-through left unfixed is in [issue 36](https://github.com/navgurukul/stt-tts-lib/issues/36)). 32 and 38, from the same read-through, are on `main` since 24 December (32 after its two hand checks passed with a real voice on Windows and on a Mac, and after the maintainer who merged it had answered its three questions), and so are the three small fixes 25, 28 and 29 (merged by a maintainer who had read each); `main` is `262ef4f`. Drafts: 13, 14, 22, 23, 24, 27, 31, 40, 41 and 42 (42, opened on 24 December, is the follow-up from the review of 32: the recogniser reports a speech end only when it reported the start; unit tests in CI only). Anything this wiki says about an open one is marked "in PR n". Where a page says "in PR 2", "in PR 3", or "in PR" 5 to 12 or 20, read "in `main`".
- Pull request 12 fixed text to speech failing the first time in a fresh browser, found by a maintainer after pull request 2 merged. See [Browser and device facts](Browser-and-device-facts).
- Pull requests 3, 4, 5 and 6 are based on `main`. Pull requests 7 to 11 (the bench, listen-ahead, the echo guard, the real-room test, the shared microphone) are stacked on 2 + 5 + 6. See [Review, test and release](Review-test-and-release) for the order.
- A maintainer's test with his own voice on a Mac (16 December) found that PR 8 lost the first of several short words and most quick one-word answers. Both were fixed that day. His rerun on 17 December passed "yes" (9 of 10) and failed "one" in one run of two on PR 8, and found three more defects, fixed the same day: a first word the detector missed was dropped, a turn taken from a short sound was cut off while he was still speaking, and a last word reported after the stop was lost. No one has checked these fixes with a voice yet. See [Real-room test](Real-room-test).
- Pull requests 5 and 6 have a maintainer's written results (18 December) and are ready to merge. On 6, a single word said over the assistant stopped it 0 of 30 times with his own voice, the same as with computer voices. See [Review, test and release](Review-test-and-release).
- 19 December: a maintainer reran the voice tests and ran pull requests 9, 10 and 11 on a Mac. Pull request 11 (one shared microphone stream) is where the stack is judged: 9 of 10 and 7 of 10, with one bug found and fixed the same day (Chrome sometimes never ends a recognition session). It needs one more run. See [Real-room test](Real-room-test) and [Start here](Start-here).
- The real-room test (16 December) measured the library on a real microphone and loudspeakers for the first time. Short version: listen-ahead is needed and works; the browser's echo cancellation does most of the echo guard's job on the one machine tried; Chrome's recogniser hears the loudspeaker unless given the detector's stream; and no single word said over the assistant has yet interrupted it. See [Real-room test](Real-room-test).
