# standards-check

A prompt that asks an AI which laws and standards apply to your project, and separates what it confirmed from what you still have to check.

## The prompt

Paste this into an AI that can search the web and open pages:

```text
Country: [country]. I am going to launch [product or service, and who will use it].
Which laws, regulations and technical standards apply?

Be exhaustive: cover every regulator and professional council.

Then prove that each one is in force. Open the official page of every mandatory act and look for newer acts that revoke, suspend or amend it, or that change deadlines. If the official site blocks you, try another official copy. A search result is not proof.

Give me two lists:
1. Confirmed in force: only what you opened today in an official source, with link, status and the latest amendment found (or "amendments not checked").
2. Still to confirm: everything else, with the reason. Do not drop an act because you lack proof.
```

## How to read the answer

- List 1 is a good start, not a guarantee. "In force" means the page showed no revocation.
- List 2 matters too. In our test it held some of the most important rules, because the AI could not read the regulator's site.
- List 2 may contain revoked acts. The AI writes part of it from memory.

## What we measured

One question in Portuguese (electronic health records and teleconsultation for private clinics in Brazil), 2 answers per row, Claude Code with `sonnet`, 2026-12-28. An AI reviewer that did not know the origin of each answer checked the acts it cited.

| | Valid acts | Core acts (of 20) | Wrong | Confirmed in an official source | Cost in USD |
|---|---|---|---|---|---|
| Question alone | 35, 37 | 18, 18 | 0, 1 | not measured | 0.50 (mean) |
| This prompt | 86, 91 | 20, 20 | 0, 0 | 32, 15 | 2.44, 2.32 |

"Confirmed" means the answer says it checked the official source and gives the link. "Wrong" counts acts stated as fact, not the ones the answer marks as unconfirmed.

Limits:

- We set a mark of 18 confirmed acts per answer before the test. One answer missed it, with 15.
- This is a small sample: one topic, one country, one model. We tested the prompt in Portuguese. The English text above is a translation and was not tested.
- Many of the extra valid acts are secondary, such as general codes. The reviewer did not check all of them one by one.
- The reviewer was an AI, and it chose which acts count as core.
- Both answers say they stopped early because of our budget limit of 3 US dollars.

We also tested a shorter prompt and an agent skill. All results, good and bad, are in [evals/cases.md](evals/cases.md).

This is not legal advice or certification. This repository contains no copy of any standard.

MIT license
