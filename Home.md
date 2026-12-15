# speech-to-speech: project wiki

This wiki holds what the team knows about the library, so that it lives here and not only in one developer's head or in a chat thread. The README says how to use the package. This wiki says how it works inside, what has been measured on real browsers, how changes get reviewed and released, and what is still unknown.

## How to read it

Every statement here carries one of three labels.

| Label | Meaning |
| --- | --- |
| **Code** | Read in the source at the version named. Anyone can check it by opening the file. |
| **Measured** | Seen in a browser. The entry says which browser, with what input, and when. One run on one machine is still one run. |
| **Open** | Somebody said it, or it looks likely, but nobody has checked it. Do not build on it until it moves up. |

If you learn something by testing, add it with the same detail. If you find an entry is wrong, fix it and say how you found out.

## Pages

- [How it works](How-it-works): the three hooks, the two listening modes, restarts, interruptions, the audio queue.
- [Browser and device facts](Browser-and-device-facts): what Chrome's recogniser, the voice detector and the runtime actually do.
- [Conversation bench](Conversation-bench): a repeatable test of turns, pauses, interruptions, noise and echo, and what it has shown.
- [Review, test and release](Review-test-and-release): who merges, what must be tested by hand, how a release is cut.
- [Open questions](Open-questions): what nobody has verified yet.

## Where things stand (16 December 2026)

- `main` is the code published to npm as `speech-to-speech` 1.0.10.
- Pull requests 2 to 9 are open. Until they merge, anything this wiki says about them is marked "in PR n".
- Pull requests 7, 8 and 9 (the bench, listen-ahead, the echo guard) are stacked on 2 + 5 + 6. See [Review, test and release](Review-test-and-release) for the order.
