What the browser, the voice detector and the runtime actually do. Each entry says how it is known. "Synthetic voice" means a computer voice played into a stand-in microphone, not a person.

## Chrome's speech recogniser

| Fact | How it is known |
| --- | --- |
| On-device language packs on Windows: `en-US` and `en-IN` can be downloaded, `hi-IN` is not offered. | **Measured.** Chrome 159, Windows 11, 15 Dec 2026. |
| On macOS `hi-IN` is offered as a download. So the list of languages depends on the platform, not only on the Chrome version. | **Measured.** Reported on PR 3 by `mayur-ng`. |
| A browser can report an installed pack as "downloadable" until a page asks for it. | **Measured.** Chrome 159, Windows. |
| On-device recognition takes about 3 seconds to start, and words spoken in that time are lost. The web service starts much faster. | **Measured.** Real microphone, reported on PR 3 by `mayur-ng`. This is why PR 3 adds `onListeningReady`. |
| `SpeechRecognition.start(track)` with an audio track you supply: two measurements that disagree. Earlier, on the web service, it returned empty text (it worked on-device), which is why `microphone: "managed"` (PR 3) is used only for on-device sessions. On 16 Dec 2026 the web service, given a copy of a `getUserMedia` track (one channel, echo cancellation, noise suppression and automatic gain on), wrote down a voice in the room in 7 of 7 runs and delivered 6 of 7 turns, and did not write the assistant's voice from the loudspeaker (0 of 7). | **Measured**, both on Chrome 159, Windows. The second with `npm run bench:room`, see [Real-room test](Real-room-test). **Open:** why the first gave empty text. Until somebody repeats it, do not rely on the earlier entry. |
| Word error rate on `en-IN` with a video playing in the background: 22% web service, 18.5% on-device, 25% on-device with the managed microphone. | **Measured**, one run each, real microphone, the same 8 sentences (92 words), one speaker, Chrome 159 on a Mac, reported by `mayur-ng`. The first two differ by 3 words: too small to say on-device is better. It does show the managed microphone gave no gain. |
| A sentence mixing Hindi and English was dropped by both the web service and the on-device recogniser. | **Measured**, same run. The recogniser's limit, not the library's. |
| From `start()` to the `audiostart` event (the recogniser really capturing): median about 150 ms, 115 to 184 ms, when it opens the microphone itself; about 10 ms when given a track that is already open. From `stop()` to `end`: 85 to 250 ms. An earlier two runs in the sample app gave 260 and 404 ms. | **Measured**, 20 sessions, Chrome 159 on one Windows laptop, online recogniser, permission already granted, 16 Dec 2026 (`npm run bench:room -- --yes --only=timing`). Other machines and phones: see [Open questions](Open-questions). |
| A recogniser session started while somebody is already speaking returns no text for the rest of that speech: Chrome fires `start` and `audiostart` but no `speechstart` and no result. | **Measured**, 14 of 14 turns and most interruptions, Chrome 159, Windows, computer voices. See [Real-room test](Real-room-test). This, more than the late start itself, is why `listenAhead` (PR 8) is needed. |
| Chrome's recogniser opens its own copy of the microphone, with no echo cancellation: it wrote down the assistant's voice from the loudspeaker in 8 of 10 runs. | **Measured**, same machine. PR 11 gives it the detector's stream instead. |
| On long sentences Chrome sometimes stops sending results partway and sends nothing more when the session is stopped. | **Measured**, same machine, computer voices over loudspeakers: 9 to 16 of 48 words lost per run, at the ends of the longer sentences. The library passed on everything it was given. Matches what the freeze guard in `STTLogic` was written for. Not checked with a person's voice. |
| While a page has the microphone open with automatic gain on, Chrome moves the system microphone volume: here from 84% to 92% over an hour of tests. | **Measured**, Windows 11, USB microphone. It stays moved after the page closes. |
| Chrome on Android sends separate finals, not finals that repeat everything said so far: "hello", a pause, then "hello how are you" arrived as `["hello", " hello how are you"]`, and "hello" then "good morning" as `["hello", " good morning"]`. | **Measured**, three runs, Chrome 158 on an Android emulator (Pixel 8 image, API 37) with the host microphone, reported on PR 2 by `mayur-ng`. Not a physical phone. The library used to assume the opposite for every Android browser and dropped the first "hello"; since `5aa0c2d` that merging is a setting, `cumulativeFinals`, off by default. |
| While the microphone permission prompt is open, Chrome fires no `start` event at all. | **Measured.** Chrome 159, Windows. A test page whose permission is at "ask" cannot be used to time the recogniser. |
| In an embedded Chromium that is not Google Chrome, the web speech service fails with a `network` error. | **Measured** in one desktop app's built-in browser. Test recognition in real Chrome. |
| After `stop()`, Chrome sometimes does not send `end`. On a session started on a track (PR 11): 3 of 21 stops had not ended after 600 ms, and once it never ended for about a minute; every `start()` meanwhile throws `InvalidStateError`. On the recogniser's own microphone (PR 8): 0 of 14, `end` came 30 to 71 ms after the stop. | **Measured**, a maintainer's voice, MacBook Pro M1 Pro, Chrome 159, 19 December 2026. Whether `abort()` ends such a session: **Open** ([Open questions](Open-questions), row 17). |

## Voice detector (VAD)

| Fact | How it is known |
| --- | --- |
| With `minSpeechMs` at 400 (the 1.0.10 default) a lone "no", "stop" or "wait" is never reported as speech. | **Measured**, synthetic voice. PR 6 lowers the default to 250 in a conversation. |
| After the microphone is refused once, `vad-web` goes to an errored state and every later start does nothing, silently. | **Measured**, Chrome, old and new code side by side. Fixed in PR 5. |
| Pressing stop while the permission prompt is open left the microphone on. | **Measured**, same way. Fixed in PR 5. |
| Once the user has chosen Block, Chrome refuses the microphone at once and does not ask again; no page can make it ask. When the permission is allowed again, the same page gets the microphone without a reload. | **Measured**, Chrome 159 with Chrome's fake microphone, the permission changed from outside the page (19 December). A maintainer saw the first half by hand on a Mac with Chrome 153; the second half has not been checked by hand. An app has to tell the user where the setting is; the sample app does so in PR 5. |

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

## Voice download for text to speech

| Fact | How it is known |
| --- | --- |
| The Piper package's `download()` (`@realtimex/piper-tts-web` 1.1.1) returns before the model file is saved. At the moment it returned, the config file was there (5,033 bytes) and the model file was not; four seconds later the model was there (63,201,294 bytes). | **Measured**, Chrome 159, a new empty profile, voice `en_US-hfc_female-medium`, 16 December 2026. **Code**: it calls its write without waiting for it. |
| Before PR 12, in a browser with empty site data, the first text-to-speech start fails with "No graph was found in the protobuf" and the second start works. | **Measured**, 2 of 2 runs, same setup. First reported by `jabid-navgurukul`. Fixed in `main` (PR 12). |
| Before PR 12, a stored model file that is empty (what a tab closed mid-download can leave) makes every start fail until the site data is cleared. | **Measured**, 2 of 2 starts after emptying the file. **Code**: the package counts a voice as stored if a file of that name exists, whatever its size. Fixed in `main` (PR 12). |
| On `main` since PR 12: first start in a fresh browser works and speaks; a second start downloads nothing; an emptied model and a model replaced by 3 MB of junk are both downloaded again and then work. | **Measured**, one run each, headless Chrome 159 on Windows 11. `jabid-navgurukul` also reports it working in Chrome 158 on an M1 Mac (which of these cases were run is not written down). |
| "No graph was found in the protobuf" has at least two causes: the runtime mismatch in the section above, and the empty model file here. The message alone does not say which. | **Measured** (both). Whether the December measurement of the first cause was partly the second was not re-checked. |
| The default voice's model is 63 MB, not the "~20MB" the README's troubleshooting table says. | **Measured.** The README line is not corrected yet. |
| PR 12 on a phone, in Safari or Firefox, with storage turned off, with two tabs starting at once, or on a slow or dropped connection. | **Open.** Unit tests with a fake file system only. |

## End-of-turn model (PR 4, not merged)

| Fact | How it is known |
| --- | --- |
| One check with Pipecat Smart Turn v3.2 takes about 180 ms on a laptop. | **Measured** on a Windows laptop. |
| A finished sentence ends the turn 0.5 to 1.0 s after speech stops, against 1.2 to 1.5 s with the silence timer. | **Measured**, synthetic voice. |
| Accuracy was mixed: 10 of 12 finished sentences and 9 of 12 cut-off ones judged right, and it varied between runs. | **Measured**, synthetic voice. Not good enough to merge on; it needs a 20-turn run with real speech. |
| With a person's voice in English: 7 of 10 finished sentences were ended by the model; the other 3 waited for the 3 s limit, where the plain timer ends a turn at 1.2 s. | **Measured** by `jabid-navgurukul` on a Mac laptop (model and Chrome version not given), written up on PR 4, 16 December 2026. |
| Ten turns stopped mid-thought: none was ended early, as reported. The same write-up's conclusion says a pause is sometimes taken as a finished sentence. | **Measured**, same run. The two statements disagree; asked on PR 4. |
| Hindi: the turn was judged right in 6 of 10. No last word was lost in either language. | **Measured**, same run. |
| One check took 460 to 565 ms on that Mac, against about 180 ms on the Windows laptop. | **Measured**, from the log lines in that write-up. |
| Not run on a phone: in `"vad"` mode on the phone tried, the microphone attaches and detaches continuously with a beep. | **Reported** by the same maintainer; phone and Chrome version not given. See [Open questions](Open-questions), row 1. |
| A clip cut in the middle of a word with no silence after it is not a fair "unfinished" sample. The model leans towards "finished" as the trailing silence grows. | **Measured.** |
