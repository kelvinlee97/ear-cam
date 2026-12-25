# Product principles: Wax Watch

An ear-cleaning aid that needs no extra hardware. The iPhone rear camera acts as a magnifier, and AirPlay mirrors it to a Mac. The user paints a fluorescent mark at the safe depth on the ear pick. When the mark enters the ear canal or leaves the picture, an alarm goes off.

## Who it is for

People who clean their own ears, with an iPhone and a Mac. They will do it anyway, so we make it less dangerous. We never encourage anyone to start.

Their problems: they cannot see, they fear injury, the light is poor, and they want a record.

## Form

- A web page with nothing to install.
- `index.html` is the landing page. It is mainly in English for an international audience and promoted on Instagram and TikTok.
- `app/index.html` is the tool.
- The cloud AI check is optional and uses the user's own Claude API key.

## Safety standards, above every feature

1. **A false alarm is better than a missed one.** If the mark cannot be seen, sound the alarm, whether it left the picture, was covered or is too dark. Never lower sensitivity to reduce interruptions.
2. **The mark is at most 1 cm from the tip.** Copy, illustrations and instructions all use the same number.
3. **If you can't see it, stop.** Both the tool and the landing page say this.
4. **The alarm is both seen and heard.** Remind users to turn silent mode off before starting.
5. **The AI never says "safe" or "you can continue".** It describes what it sees and adds that AI can be wrong and does not replace a doctor.
6. **Pain, bleeding or discharge means see a doctor.** We offer no treatment advice.
7. **The main function never depends on AI or a network request.** It works fully without a key.

## Never claim

- It is not a medical device. It cannot diagnose or guarantee safety.
- It sees only the outer ear canal, nowhere near the eardrum.
- No "doctor recommended", invented user counts or reviews. Doctors generally advise against putting anything in the ear canal, and the page says so.

## A change is good when

- Someone holding a phone in one hand and an ear pick in the other can use it without instructions.
- Changes to mark detection were tried on a real phone: normal view, entering the canal, leaving the picture, dim light, another mark color.

## Not doing

Accounts, a cloud album, a community, challenges or competitions, or selling ear picks.

## To confirm with Kelvin

- Safety standard 5 is not in the AI prompt yet.
- The Chinese landing demo describes the mark in view as "safe", which conflicts with "never guarantee safety". The wording should change.
- The "Not doing" list and "never encourage anyone to start" are inferred.
