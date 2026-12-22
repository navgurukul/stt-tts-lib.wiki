## Who merges

The maintainers merge. The author of a pull request does not merge it, however sure they are.

A maintainer merges a pull request when both of these are true:

1. **They have tested it** on a real device, with the checks the pull request lists.
2. **They have read the change well enough to own it.** After the merge, a bug in that code is theirs to explain and fix. If you could not explain to a new teammate what the change does and why, you are not ready to merge it. Ask the author until you can.

An approval that says only "looks good" does not meet this bar. Say what you ran and what you saw.

## What automated checks cover, and what they do not

From PR 2 on, these run on every push (`.github/workflows/ci.yml`) and can be run locally:

| Command | What it checks |
| --- | --- |
| `npm run lint` | TypeScript types |
| `npm test` | Unit tests, with a stand-in recogniser and fake timers |
| `npm run build` | The package builds |
| `npm run check:dist` | The built files match what `package.json` exports |
| `npx tsc --noEmit` in `sample-consumer` | The sample app still compiles against the library |

At 1.0.10 the repository has no tests and no CI.

Unit tests use a stand-in for the browser's recogniser and for the microphone. They cannot show:

- what a real recogniser returns, or how long it takes to start;
- anything on a phone;
- echo from a loudspeaker into the microphone;
- behaviour in a noisy room.

Those need a person. Each pull request lists its own device checks; run them and paste what you saw into the pull request.

From PR 7 on there is also `npm run bench`, the [conversation bench](Conversation-bench). It runs the real voice detector, conversation layer and player in headless Chrome against recorded computer voices, and prints a table of numbers. Run it before and after any change to turn-taking or interruptions and put both tables in the pull request. Its recogniser is a model, so it does not replace the checks by hand.

## Testing by hand

`sample-consumer` is the test app. `npm run speech-to-speech` there builds the library and installs it into the sample; `npm run dev` starts it.

- Test recognition in Google Chrome itself, not an embedded browser.
- Make sure the microphone permission for the page is already granted before timing anything.
- After changing the `onnxruntime-web` version, clear the site data for the page once.
- When you report a result, give the browser and version, the device, the language, whether you used headphones, and the log lines.

### Try it on and off

**Code** (pull request 11's branch and above, 21 December). The speech-to-speech panel of the test app has a box called "Try it on and off" with one choice each for `listenAhead` (library default, off, on, always), `sharedMicrophone` and `echoGuard` (library default, off, on). "Library default" sets nothing, so you hear what an app gets when it leaves the option out. "Change settings" ends the session so the other setting can be tried without reloading the page. At start the log says what the conversation was started with; paste that line with your result.

The rule from now on: an option that changes how a conversation feels gets a switch in this box in the same change that adds the option. A number on a pull request is not enough; a person should be able to hear the difference.

**Open:** the "Change settings" button has not been seen working after a finished Initialize, and the box has not been used in a voice test yet. Pull request 11 lists four comparisons to run with it.

## Order of the open pull requests

Pull requests 2 and 12 merged on 16 December 2026, 5, 6 and 7 on 21 December, and 11 on 22 December, which brought 8 (listen-ahead), 9 (echo guard) and 10 (real-room test) with it. What is left: 3, then 4. 3 was brought up to date with `main` on 22 December and had its person's check the same day (`jabid-navgurukul`, Chrome 159: on-device `en-IN` 5 of 5 sentences reported right with a 15 to 18% error rate, first word there in 5 of 5 fresh starts); it waits for a maintainer to read the three points under "What the merge decides" on the pull request, write them in their own words, and merge. 4 was brought up to date with `main` again on 22 December and no longer conflicts; its voice test is still below the bar. Two small fixes into `main` are also open, 25 and 28, and one draft, 27; the drafts 13, 14, 22, 24 and 23 are stacked in that order. [Start here](Start-here) lists them. The bullets below about the merged ones are kept as the record of how they were tested.

- Pull requests 3, 4, 5 and 6 are based on `main`. 5 and 6 both add changelog lines at the same place in `README.md`: whichever merges second keeps both blocks. A local trial of `main` + 5 + 6 + 7 to 11 had no other conflict and passed 343 unit tests (17 December).
- Where each stood in the early hours of 17 December 2026, from what is written on the pull requests:
  - 5: the five checks were run by `jabid-navgurukul` on a Mac laptop on 18 December. Stop during the permission prompt turns the microphone off; a two-minute conversation logged no microphone warning; it still listens after another tab and a screen lock; with the headset removed it moved to the laptop's microphone. After a blocked microphone Chrome did not ask again (that is the browser: see [Browser and device facts](Browser-and-device-facts)), and he reloaded the page after allowing it, so a second start without a reload has been checked only with a fake microphone. The sample app printed a wrong reason for the failed start; fixed on the branch on 19 December (sample app and README only). **Ready to merge.**
  - 4: tested by the same maintainer with a voice on a Mac: 7 of 10 finished sentences ended by the model, Hindi 6 of 10. Below the bar in the description. **Do not merge yet.**
  - 7: `mayur-ng` ran it and read the code; his two notes on the bench are fixed on the branch.
  - 8: the same maintainer's voice test found two defects (see [Real-room test](Real-room-test)). Fixed on the branch the same day. **Do not merge before he repeats the two tests.**
  - 9: one false pause of about 1 s in a five-minute conversation, same maintainer. Still being tested.
  - 6: tested by `jabid-navgurukul` with a voice. The assistant did not pause by itself, a Hindi sentence interrupts it, and interrupting a long reply works. His count of 18 December (Mac M1, Chrome 153, built-in speakers and microphone): "stop", "no" and "ruko" stopped the assistant 0 of 30 times (17 paused it and it carried on, 13 got no reaction); "hmm" and "achha" stopped it 0 of 10 times, which is intended. One-word interruptions stay open (see [Open questions](Open-questions), row 2); the condition for merging, that nothing got worse and small words do not stop the assistant, is met. **Ready to merge.** Android does not work.
  - 3: one voice test each with on-device recognition off and on, too small to compare them.
  - 8, 9, 10, 11 on 19 December (`mayur-ng`, his own voice, a Mac): 8 passes "yes" (9 of 10) and fails the five-word run (5 of 10) on its own; 11 gets 9 of 10 and 7 of 10, with one bug (a session Chrome does not end) fixed on its branch the same day in `63195e2`. 9: no false pause in 17 replies, 11 of 11 sentence interruptions. 10: run on the Mac, numbers in [Real-room test](Real-room-test). **8 to 11 merge together once 11 passes both runs (9 of 10 each) at `63195e2` or later.** Still to do on 11: unplug or switch the microphone during a conversation.
- Pull requests 7 to 11 are stacked: 7 is based on `main` (since 21 December), 8 on 7, 9 on 8, 10 on 9, 11 on 10. The branch `integration/vad` now equals `main` and is no longer needed.
- Pull requests 3 and 4 were brought up to date with `main` on 21 December. 3 conflicted only in the changelog. 4 conflicted in the voice detector: pull request 5 uses the per-frame callback to notice that audio has stopped arriving, and 4 uses the same callback to feed its turn model. The merged code does both in one handler, and a unit test fails if the first half is removed. **Open:** neither has been run with a voice since the merge.
- Pull request 10 adds no library code. Run it on your own machine before merging and add your numbers to [Real-room test](Real-room-test): one machine's numbers are all there is.
- Pull request 11 does not merge until somebody has run its four checks with their own voice (they are listed on the pull request). It also contradicts the reason pull request 3 keeps its managed microphone to on-device sessions; see [Browser and device facts](Browser-and-device-facts). Settle that before merging 3.
- Pull request 3 changes the same recogniser code as 8. Whichever merges second needs its conflicts resolved by someone who has read both.
- Pull request 4 does not merge until a 20-turn test with real speech has been run and its numbers are in the pull request.
- Pull requests 8 and 9 each list a real-microphone check that must be run, and its numbers written on the pull request, before merging.

## Releases

- `main` is the release line. From 15 December 2026 it equalled npm 1.0.10; since 16 December it also holds pull requests 2 and 12 and calls itself 1.1.0, which is not published.
- Earlier releases were published from per-version branches (`V-009`, `V109`, `V1010`) that were never merged, so `main` stayed at 0.1.8 while npm reached 1.0.10. Cut releases from `main` so this cannot recur.
- The next version is 1.1.0, not 1.0.11: PR 2 changes defaults (see "Upgrading from 1.0.10" in its README).
- Publishing to npm is done by a maintainer, after the merge, from `main`.
- An app that pins `^0.1.x` gets none of the 1.x releases. Check what your app pins.
