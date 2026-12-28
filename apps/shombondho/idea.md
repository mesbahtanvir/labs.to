# Shombondho

> Matchmaking for marriage, for Bengalis living abroad, with family taking part on the member's terms.

Shombondho (সম্বন্ধ) is the word for a match proposed between families. It is a working name.

## Problem

For many Bengalis abroad, finding a spouse is a family project that starts under pressure: for
women after a bachelor's degree, for men after a good job. Family fit comes before personal
preference, and couples do not live together first, so the vetting and the shared understanding
have to happen up front. How people cope today is still to be checked: most likely through
relatives and family friends, matrimony sites and general dating apps.

The full picture is in [perspective.md](perspective.md).

## Hypothesis

If we build matchmaking where the member holds the controls and the family has a real part at
every stage (profile, shortlist, conversation, meeting), then more mutual matches will go on to a
family introduction, because the family's vetting and support happen inside the process instead
of around it.

## Success metric

Proposed: family introductions, meaning both members have agreed and contact details have passed
between a relative on each side. At least 5 within 3 months of an invite-only pilot reaching 50
members.

## Kill criteria

Proposed:

- Before any code: interview about 15 members and 5 parents. Stop or rethink if most members
  would not invite family into an app.
- In the pilot: fewer than half of active members invite a relative, or most invited relatives
  never come back, or there is no family introduction within 3 months of reaching 50 members.

## Notes

- First spec: [family-guided matching](specs/001-family-guided-matching/spec.md).
- Riskiest assumption: members will invite their family, and family will use it.
- Competition: Muzz already offers a chaperone who can follow chats, and a way to invite
  relatives to help find a match (from a web search on 2026-12-28; check the current features).
  So "family can join in" is not enough on its own. What would set this apart is Bengali
  community fit (every faith, Bangla), family fit as part of matching, and family taking part
  from first profile to family introduction.
- App Store: Apple takes a new dating app only if it offers a meaningfully different or improved
  experience (guideline 4.3(b)), and an app with user content needs filtering, reporting with
  timely responses, blocking and published contact details (1.2). Start on the web.
- Cold start: matching needs enough compatible people. Start with one community that can be
  reached by invitation.
- Open: who handles safety reports (FR-029 in the spec). The repository's rule is that nothing
  needs standing attention, and a dating app cannot fully meet it.
