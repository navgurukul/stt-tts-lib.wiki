Everything on this page is **Code**, read at `main` (version 1.0.10, commit `9d6efcf`) unless a line says "in PR n".

## The pieces

| Piece | What does the work | Where |
| --- | --- | --- |
| Speech to text | The browser's own `SpeechRecognition` (Web Speech). The library has no recogniser of its own. | `src/stt/stt-logic.ts` |
| Voice detection (VAD) | Silero v5 through `@ricky0123/vad-web`, running on `onnxruntime-web`. It opens its own microphone stream. | `src/stt/vad-controller.ts` |
| Text to speech | Piper voices through `@realtimex/piper-tts-web`, also on `onnxruntime-web`. | `src/tts/` |
| Playback | One shared audio queue for the whole page. | `src/tts/audio-player.ts`, `src/consumer/shared-audio-player.ts` |
| Fillers | Optional short phrases that cover the wait for a reply. | `src/consumer/filler-llm.ts`, `src/tts/filler-manager.ts` |
| Asset serving | A Vite plugin that serves the runtime and model files at `/ort/` and `/vad/`. | `src/vite/speech-assets-plugin.ts` |

## The three hooks

All three are exported from `speech-to-speech/react`.

- **`useSpeechToSpeech`**: the whole conversation loop. Listening, optional fillers, speaking the reply, interruptions.
- **`useSpeechToText`**: recognition only. It has no voice detector. The app starts and stops it, or sets `continueOnSilence: false` with `silenceThresholdMs` to have it stop after a silence.
- **`useTextToSpeech`**: speaking only. Text goes in, audio goes into the shared queue.

## The two listening modes of `useSpeechToSpeech`

`stt.mode` is `"vad"` or `"manual"`. The default is `"vad"`.

### `"vad"`: the voice detector decides the turn

1. When the conversation starts, the voice detector opens the microphone and keeps listening until the conversation ends.
2. When it hears speech it starts the browser's recogniser.
3. When it has heard silence for `vad.minSilenceMs` (default 1200 ms) it stops the recogniser. Whatever text the recogniser produced is delivered through `onFinalTranscript`.
4. Sounds shorter than `vad.minSpeechMs` (default 400 ms) are never reported as speech.

**The first words of a turn.** Step 2 costs the start of every turn: the detector reports speech only after `minSpeechMs` of it, and the browser then needs about 0.3 s before it captures audio (see [Browser and device facts](Browser-and-device-facts)). On the [conversation bench](Conversation-bench) every turn lost its first word and short answers were lost whole. In PR 8, `stt.listenAhead` (on by default on desktop, off on Android and iOS) opens the recogniser while the conversation waits for the user; the detector still decides when a turn starts and ends, text reaches the app only during a turn, and words heard before the user began are cut from it. Three additions from tests with a person's voice ([Real-room test](Real-room-test)): a turn reaches back for words reported up to one pause (1.2 s) before the detector's first sound, because the detector can miss a soft first word; a sound the detector calls too short is still a turn when the recogniser has one to three words for it, and that turn ends when the recogniser has added nothing for 0.8 s; and the end of a turn waits up to 0.6 s for the browser's last result. The recogniser is closed while the assistant speaks, and after two minutes with no turn. The cost: with the online recogniser, microphone audio goes to the browser's speech service whenever the conversation is waiting, not only after speech is detected.

Two things read the microphone at the same time in this mode: the voice detector and the browser's recogniser. See [Open questions](Open-questions) for what that means on phones.

### `"manual"`: the app decides the turn

The app calls `startTranscription`, `pauseTranscription` and `resumeTranscription`. The recogniser listens until the app pauses it, and the pause is what delivers `onFinalTranscript`. While the assistant is speaking, the recogniser is opened only to catch an interruption.

## Silent restarts

Browsers end a recognition session by themselves, after a silence or after a while. The library opens the next session and joins the text, so the app sees one continuous transcript.

The option `sessionDurationMs` (default 30000) is accepted and stored, but at 1.0.10 no timer reads it. Sessions change only when the browser ends one or the freeze guard below recycles one.

**Freeze guard.** On Windows and Linux (a user-agent test), if a session is older than 20 seconds and produces no result for 2 seconds, the library recycles it without telling the app. The source comment gives the reason: Chromium there often stops emitting results in the middle of an utterance without firing `end`. Why 20 seconds and 2 seconds were chosen is not written down anywhere; see [Open questions](Open-questions).

Nothing is heard between one session ending and the next one starting. In PR 3 the app can see this gap: `onListeningInterrupted` fires when a session ends, `onListeningReady` when the next one is really listening, with the length of the gap.

## Interruptions (barge-in)

`bargeIn` is on by default, and so is `smartBargeIn`.

1. The assistant is speaking and a sound is detected.
2. With smart barge-in, playback pauses and the recogniser listens.
3. The new words decide. It is a real interruption if there are two or more words, or one word from a built-in list (`stop`, `wait`, `no`, `hey`, `hold`).
4. Real interruption: the assistant's queued audio from before the pause is dropped. False alarm: playback resumes from where it paused.

**The assistant hearing itself.** On loudspeakers the detector hears the assistant's voice and step 1 fires on it. In PR 9 an echo guard compares how loud the microphone is with how loud the player is. It learns how much of the output comes back and how late, and takes speech during a reply as the user's only when the microphone has been louder than that echo by 6 dB for 150 ms. `echoGuard: false` turns it off. It judges loudness only: a user no louder at the microphone than the loudspeaker cannot interrupt while it is on.

**A lone "stop".** In `"vad"` mode the recogniser is closed while the assistant speaks and opened when the detector reports speech, too late to hear one short word. In PR 9, `stt.listenAhead: "always"` keeps it open during replies as well. It is opt-in: the library has no filter for the assistant's own words, so on loudspeakers the recogniser may transcribe the assistant.

Known fault at 1.0.10: before counting, every character outside `a-z` is removed from each word. A sentence in Devanagari therefore counts as zero words, and a Hindi interruption is never accepted. Fixed in PR 6, which also adds Hindi stop words.

## Speaking (TTS)

1. The text is split into sentences at `. ! ? ;`.
2. Each sentence is synthesised by Piper and added to the shared queue.
3. The queue plays clips one after another. Playback is held while the user is speaking.

Fillers and replies share that queue.

## Assets and the Vite plugin

The voice detector needs the `onnxruntime-web` runtime files and the Silero model. `speechAssetsPlugin()` from `speech-to-speech/vite` serves them at `/ort/` and `/vad/` during `vite` and `vite preview`, and copies them into the build output. In production your own host serves the copies.

The URLs carry no version. See "Runtime upgrades" in [Browser and device facts](Browser-and-device-facts) for why that matters.
