# Shombondho

> A serious matrimony website for Bengalis living abroad: staff-verified profiles you can search
> properly, with family taking part on the member's terms.

Shombondho (সম্বন্ধ) is the word for a match proposed between families. It is a working name.

## Problem

For many Bengalis abroad, finding a spouse is a family project that starts under pressure: for
women after a bachelor's degree, for men after a good job. Family fit comes before personal
preference, and couples do not live together first, so the vetting and the shared understanding
have to happen up front. A decision this serious calls for facts that can be trusted and searched,
not swiping. How people cope today is still to be checked: most likely through relatives and family
friends, matrimony sites and general dating apps.

The full picture is in [perspective.md](perspective.md).

## Hypothesis

If we build a website where our own staff verify every profile, members and their families can
search it precisely, and the member holds the controls, then people will pay to reach out and more
matches will go on to a family introduction, because families can trust what they read and vet
inside the process.

## Success metric

Proposed: family introductions, meaning both members have agreed and contact details have passed
between a relative on each side. At least 5 within 3 months of reaching 50 approved members in an
invite-only pilot.

## Kill criteria

Proposed:

- Before any code: interview about 15 members and 5 parents. Stop or rethink if most members would
  not invite family online, or would not pay for each reach-out.
- In the pilot, any of these: fewer than half of those who start a profile submit it; fewer than
  a third of approved members buy a reach-out in their first month; fewer than half of active
  members invite a relative; no family introduction within 3 months of reaching 50 approved
  members.
- Cost: verifying a profile takes more staff time than its reach-outs pay for.

## Decided by the owner (2026-12-28)

- A website, not a native app.
- Search and filtering, not swiping.
- Our own staff validate every profile.
- Members buy the reach-outs they send, by foreign credit card.
- The company is to be registered in Toronto.

Staff review is an exception to the repository's rule that nothing needs standing human attention.

## Notes

- First spec: [verified search and family-guided matchmaking](specs/001-family-guided-matching/spec.md).
- Riskiest assumptions: members will invite family, people will finish verification, and people
  will pay per reach-out.
- Competition: [Bengali Matrimony](https://apps.apple.com/us/app/id1044254323) (Matrimony.com)
  already offers search by city, education, occupation, community and religion, and its store
  description says nothing about ID or document checks (read 2026-12-28). Muzz offers chaperones
  and family matchmaking. Search is expected, so the edge has to be checking every profile,
  privacy and the family's part.
- Cold start: search needs enough verified people to be worth using. Start with one community that
  can be reached by invitation.
- Open: price and pack sizes, and what "foreign credit card" means (the spec reads it as issued
  outside Bangladesh and India). The spec proposes that an unanswered reach-out is returned, and
  assumes the same staff handle safety reports.
- Before the pilot: register the company, and have a lawyer check privacy (PIPEDA, which
  [Bill C-36](https://gowlingwlg.com/en/insights-resources/articles/2026/understanding-bill-c36)
  would replace, plus members' own countries), consumer terms for paid reach-outs and anti-spam.
