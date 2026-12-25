# Threat model: Wax Watch

A static page with no backend, accounts or analytics. The biggest risk is **physical injury**. Privacy comes second.

## What we protect

1. **The user's ears.** A failed alarm is worse than any data problem.
2. **The camera picture.** Images of someone's ear are private body data.
3. **The user's own Claude API key.**

## Fail-safe standard

- If the mark is not detected, the picture stops or an error occurs, treat it as danger, not as normal.
- After changing detection, sound or camera code, confirm that the alarm still goes off. If sound cannot play, show that to the user.

## Privacy standards

| Data | Where it goes |
|---|---|
| Live video | Processed on the device only. No audio recording, no upload |
| Photos and recordings | Handed to the system share sheet only when the user taps save |
| AI check | Only when the user taps it, one frame goes from the browser directly to Anthropic |
| API key | Stored in the browser's `localStorage` and sent only to Anthropic |

Any new destination for data is explained in the interface first and started by the user.

## Must hold

1. No third-party scripts, analytics or external fonts. Any script on the page can read the camera and the key.
2. Show text from the AI with `textContent`. Treat coordinates as numbers.
3. URL parameters and AI text never go into `innerHTML`. It holds only the repository's own copy, the QR code generated on the page, and AI coordinates already converted to numbers.
4. Keep the key out of URLs, logs, error messages and screenshots.
5. The repository is public. Never commit real ear photos or an API key.

## Accepted risks

- The key is stored in the browser, so anyone who can use the device can get it. Suggest a dedicated key with a spending limit.
- Pages on the same origin share `localStorage`, so only pages we trust belong on that origin.
- A web page cannot control the silent switch and usually cannot turn on the flashlight. It can only remind the user.

## Do not over-engineer

There is no server or database, so no defenses are needed for login, CSRF, SQL injection or rate limiting.

## Ask Kelvin first

Uploading any image, storing API keys for users, adding analytics, or changing when the alarm goes off.

## To confirm with Kelvin

- **The current code does not meet the fail-safe standard.** If the picture freezes, the camera stops or the main loop fails, no alarm sounds and the status may still say it is watching. There is also no notice when sound fails to start. Until this is fixed, never claim that these cases trigger the alarm. This comes from reading the code and has not been tested on a real phone.

## Reporting a problem

Open a GitHub issue without details and ask for a private contact. Do not publish exploit steps or personal images.
