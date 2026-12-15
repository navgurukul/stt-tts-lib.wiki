What the browser, the voice detector and the runtime actually do. Each entry says how it is known. "Synthetic voice" means a computer voice played into a stand-in microphone, not a person.

## Chrome's speech recogniser

| Fact | How it is known |
| --- | --- |
| On-device language packs on Windows: `en-US` and `en-IN` can be downloaded, `hi-IN` is not offered. | **Measured.** Chrome 159, Windows 11, 15 Dec 2026. |
| On macOS `hi-IN` is offered as a download. So the list of languages depends on the platform, not only on the Chrome version. | **Measured.** Reported on PR 3 by `mayur-ng`. |
| A browser can report an installed pack as "downloadable" until a page asks for it. | **Measured.** Chrome 159, Windows. |
| On-device recognition takes about 3 seconds to start, and words spoken in that time are lost. The web service starts much faster. | **Measured.** Real microphone, reported on PR 3 by `mayur-ng`. This is why PR 3 adds `onListeningReady`. |
| `SpeechRecognition.start(track)` with an audio track you supply returns empty text on the web service. It works on-device. | **Measured.** Chrome 159, Windows. This is why `microphone: "managed"` (PR 3) is used only for on-device sessions. |
| Word error rate on `en-IN` with a video playing in the background: 22% web service, 18.5% on-device, 25% on-device with the managed microphone. | **Measured**, one run, real microphone, reported on PR 3 by `mayur-ng`. Too small to rank the three; it does show the managed microphone gave no gain. |
| A sentence mixing Hindi and English was dropped by both the web service and the on-device recogniser. | **Measured**, same run. The recogniser's limit, not the library's. |
| From `start()` to the `audiostart` event (the recogniser really capturing): 260 ms and 404 ms. | **Measured**, two runs, Chrome on one Windows laptop, online recogniser, permission already granted, Dec 2026. Two runs is very little; see [Open questions](Open-questions). |
| While the microphone permission prompt is open, Chrome fires no `start` event at all. | **Measured.** Chrome 159, Windows. A test page whose permission is at "ask" cannot be used to time the recogniser. |
| In an embedded Chromium that is not Google Chrome, the web speech service fails with a `network` error. | **Measured** in one desktop app's built-in browser. Test recognition in real Chrome. |

## Voice detector (VAD)

| Fact | How it is known |
| --- | --- |
| With `minSpeechMs` at 400 (the 1.0.10 default) a lone "no", "stop" or "wait" is never reported as speech. | **Measured**, synthetic voice. PR 6 lowers the default to 250 in a conversation. |
| After the microphone is refused once, `vad-web` goes to an errored state and every later start does nothing, silently. | **Measured**, Chrome, old and new code side by side. Fixed in PR 5. |
| Pressing stop while the permission prompt is open left the microphone on. | **Measured**, same way. Fixed in PR 5. |

Not yet measured with a person speaking: all three rows above.

## Runtime upgrades (`onnxruntime-web`)

| Fact | How it is known |
| --- | --- |
| A fresh install of 1.0.10 could not start text to speech: npm installed `onnxruntime-web` 1.23 while Piper loaded the 1.22 WASM file from a CDN. | **Measured.** Fixed in PR 2 by loading the WASM for the installed version. |
| A fresh install in December 2026 brings `onnxruntime-web` 1.31.1. Text to speech and the voice detector both run on it. | **Measured** in the sample app, PR 2 branch. |
| The Vite plugin served `/ort/` and `/vad/` with a one-year cache on URLs that carry no version. After an upgrade the browser ran the old runtime's JavaScript against the new WASM and the voice detector failed with "no available backend found". | **Measured**, 1.23 to 1.31 on the same `localhost` port. Fixed in PR 2 for the dev and preview server. |

Two things follow for anyone running this:

- A browser that cached the old files needs its site data cleared once.
- In production, your own host serves `/ort/` and `/vad/`. Do not give them a long cache lifetime unless their URL changes with each release.

## End-of-turn model (PR 4, not merged)

| Fact | How it is known |
| --- | --- |
| One check with Pipecat Smart Turn v3.2 takes about 180 ms on a laptop. | **Measured** on a Windows laptop. |
| A finished sentence ends the turn 0.5 to 1.0 s after speech stops, against 1.2 to 1.5 s with the silence timer. | **Measured**, synthetic voice. |
| Accuracy was mixed: 10 of 12 finished sentences and 9 of 12 cut-off ones judged right, and it varied between runs. | **Measured**, synthetic voice. Not good enough to merge on; it needs a 20-turn run with real speech. |
| A clip cut in the middle of a word with no silence after it is not a fair "unfinished" sample. The model leans towards "finished" as the trailing silence grows. | **Measured.** |
