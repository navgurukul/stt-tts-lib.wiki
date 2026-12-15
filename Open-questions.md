# Open questions

Nobody has verified these. Each has an owner to ask and a way to settle it. When one is settled, move the answer to the right page with how it was measured, and delete it here.

| # | Question | Why it matters | How to settle it |
| --- | --- | --- | --- |
| 1 | Does `"vad"` mode work in Chrome on Android? A maintainer has said the voice detector and the recogniser cannot both use the microphone in a mobile browser. The code has no check for this and gives no error. | If it is true, `"vad"` mode silently fails on phones, apps there must use `"manual"`, and the library should say so in code and in the README. | Run the sample app's speech-to-speech tab on an Android phone in `"vad"` mode. Report the phone, the Chrome version and the log. |
| 2 | When the recogniser is opened only after the voice detector hears speech, does Chrome still return a lone "stop"? | It decides whether one-word interruptions work at all in `"vad"` mode. | Real microphone: say only "stop" over the assistant, ten times. Count how many pause it. |
| 3 | Without headphones, does the assistant's own voice from the loudspeaker pause it? | A laptop on a desk is the common case. | Real microphone, speakers at normal volume, let it speak a long reply. Count false pauses. |
| 4 | What exactly went wrong on low-end devices in the apps that use this library? | Without a list, nobody can tell whether the open pull requests fix it. | The maintainers who saw it write the list: device, what the user did, what happened. |
| 5 | Why does the freeze guard use 20 seconds and 2 seconds, and why only Windows and Linux? | It recycles sessions mid-utterance. Nobody can tune or remove it safely without the reason. | Whoever wrote it adds the reason to the source comment and to this wiki. |
| 6 | How long is the gap when an on-device session restarts in the middle of listening? | Starting on-device takes about 3 seconds. If restarts take as long, words are lost mid-sentence. | PR 3 branch, real microphone, `onDeviceRecognition: "prefer"`, speak for two minutes, paste the "Browser is listening: N ms after a silent restart" lines. |
| 7 | Does `onDevicePackWaitMs: 0` ever give an on-device first session in a real browser? | An installed pack can report "downloadable" until asked for, so `0` may always fall back to the web service. | PR 3 branch, pack installed, reload, read whether the first ready line says "on-device". |
| 8 | What should the library do for speech that mixes Hindi and English? | Both of Chrome's recognisers dropped such a sentence in one test. | Not a quick test. Needs a decision on whether to look at another recogniser. |
