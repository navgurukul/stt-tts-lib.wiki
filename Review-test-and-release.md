# Review, test and release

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

## Testing by hand

`sample-consumer` is the test app. `npm run speech-to-speech` there builds the library and installs it into the sample; `npm run dev` starts it.

- Test recognition in Google Chrome itself, not an embedded browser.
- Make sure the microphone permission for the page is already granted before timing anything.
- After changing the `onnxruntime-web` version, clear the site data for the page once.
- When you report a result, give the browser and version, the device, the language, whether you used headphones, and the log lines.

## Order of the open pull requests

2, then 5, then 6, then 3, then 4. Pull request 2 is the base of the other four. Pull request 4 does not merge until a 20-turn test with real speech has been run and its numbers are in the pull request.

## Releases

- `main` is the release line. Since 15 December 2026 it equals npm 1.0.10.
- Earlier releases were published from per-version branches (`V-009`, `V109`, `V1010`) that were never merged, so `main` stayed at 0.1.8 while npm reached 1.0.10. Cut releases from `main` so this cannot recur.
- The next version is 1.1.0, not 1.0.11: PR 2 changes defaults (see "Upgrading from 1.0.10" in its README).
- Publishing to npm is done by a maintainer, after the merge, from `main`.
- An app that pins `^0.1.x` gets none of the 1.x releases. Check what your app pins.
