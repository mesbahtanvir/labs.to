# Feature Specification: Verified search and family-guided matchmaking

**Feature Branch**: `001-family-guided-matching`

**Created**: 2026-12-28

**Status**: Draft

**Input**: User description, condensed: a serious website for Bengalis living abroad to find
someone to marry, with family involved throughout. Members search and filter instead of swiping,
our own staff validate every profile, and members buy the reach-outs they send with a foreign
credit card, from a company registered in Toronto. The full picture is in
[perspective.md](../../perspective.md).

In this spec a **member** is an adult looking to marry, a **relative** is someone a member invites
to take part, **staff** are our own reviewers, and a **reach-out** is one expression of interest
sent to a profile.

## User Scenarios & Testing *(mandatory)*

The order is the order to build in. Stories 1 to 5 are the first release. The pilot needs 1 to 7.

### User Story 1 - A thorough profile that is mine (Priority: P1)

A woman who has just finished her degree, or a man who has just settled into a good job, fills in a
thorough profile, much like a family biodata: themselves, education and work, faith and how much
they practise it, lifestyle, outlook, family, where they live and would move to, when they hope to
marry and what they look for. They attach what proves it, choose what others see and submit it.

**Why this priority**: Search and trust both depend on complete, consistent profiles, and people,
women especially, will not join without control over who sees them.

**Independent Test**: Submit a profile with photos set to "after mutual interest" and one person
hidden. Nobody can see it before it is approved, and the hidden person never does.

**Acceptance Scenarios**:

1. **Given** a required fact is missing, **When** the member submits, **Then** they are told which
   one and nothing is submitted.
2. **Given** a profile not yet approved, **When** others search, **Then** it never appears.
3. **Given** photos set to "after mutual interest", **When** another member views the profile
   before that, **Then** they see it without photos.
4. **Given** the member hid a person by phone number or email, **When** that person uses the
   service, **Then** neither ever appears to the other, and the hidden person is not told.

---

### User Story 2 - Our staff verify it before anyone finds it (Priority: P1)

Staff check every submitted profile: identity and age from a passport or government ID matched to a
video of the person, their photos, residency status, education, occupation and the record of any
earlier marriage. Family details may be confirmed in a call with a relative. Staff approve the
profile, return it with reasons, or reject it.

**Why this priority**: Data that can be trusted is the reason to choose this over other sites.
Families vet, and marriages that involve moving country attract fraud.

**Independent Test**: Submit one profile with matching documents and one whose document does not
support its claim. The first is approved and shows what was verified. The second comes back with a
reason and stays hidden.

**Acceptance Scenarios**:

1. **Given** a submitted profile, **When** the member looks, **Then** they see where it is in review.
2. **Given** a document does not support a claim, **When** staff return the profile, **Then** the
   member sees why and can fix and resubmit.
3. **Given** an approved profile, **When** anyone views a fact, **Then** it shows as verified (what
   and when), vouched for, or in the member's own words.
4. **Given** an ID showing an age under 18, **When** staff review it, **Then** the profile is
   rejected.
5. **Given** an approved member changes a verified fact, such as a new job, **When** others view it,
   **Then** it does not show as verified until staff have checked it.

---

### User Story 3 - Search for exactly who we are looking for (Priority: P1)

A member searches as on a serious matrimony site: filters on age, height, country and city,
residency status, willingness to move, education, occupation, languages, faith and practice, the
family's home district in Bangladesh or India, family type, marital history and lifestyle, plus
keywords, sorting, saved searches, a shortlist and side-by-side comparison. A profile number finds
one profile directly. There is no swiping.

**Why this priority**: This is how families look, and it is what the owner asked for.

**Independent Test**: With a set of verified test profiles, combine filters and confirm that exactly
the right ones appear, then find one by its number.

**Acceptance Scenarios**:

1. **Given** several filters, **When** the member searches, **Then** only profiles meeting all of
   them appear, with a count.
2. **Given** a profile the searcher may not see, **When** they search or enter its number, **Then**
   it looks the same as a number that does not exist.
3. **Given** an owner hides a fact, **When** anyone filters on it, **Then** that profile is not
   matched by it.
4. **Given** a saved search, **When** a newly approved profile fits it, **Then** the member is told.
5. **Given** a search that finds nobody, **When** the result shows, **Then** it says which filter
   narrows the most.
6. **Given** a member who has not allowed name search, **When** someone searches their name,
   **Then** nothing is found.

---

### User Story 4 - Pay to reach out, connect on a yes (Priority: P1)

A member buys reach-outs and spends one to show interest in a profile. The other person accepts or
declines at no cost. Messaging opens only on a yes, and nothing more is charged for it. A "no" is
quiet and gentle.

**Why this priority**: It is the core loop and how the service earns. A price on each reach-out also
keeps people from approaching everyone.

**Independent Test**: A member buys reach-outs and sends one. The other accepts, they are connected
and the sender's balance is one lower.

**Acceptance Scenarios**:

1. **Given** no reach-outs left, **When** the member tries to reach out, **Then** they are offered
   more and nothing is sent.
2. **Given** a reach-out, **When** the receiver looks, **Then** they see the sender's verified
   profile and can accept or decline for free.
3. **Given** the receiver accepts, **When** both look, **Then** a connection is open and neither is
   charged again, for messaging or for the family introduction.
4. **Given** the receiver declines, **When** the sender looks, **Then** they see only that it will
   not go further: no reason unless one was given, and nothing about whether family had a say.
5. **Given** no answer in 30 days, **When** the reach-out lapses, **Then** it returns to the sender's
   balance.
6. **Given** a payment that fails, **When** the member looks, **Then** nothing is added and they are
   told.
7. **Given** a card issued in Bangladesh or India, **When** someone pays with it, **Then** it is
   refused and they are told why.
8. **Given** a member reports a profile, **When** the report is sent, **Then** that person
   disappears for the reporter at once.

---

### User Story 5 - My family takes part, on my terms (Priority: P1)

A member invites a parent, sibling or other trusted relative and chooses what each may see and do.
The relative opens a link, in Bangla or English. Some see only progress, some comment on what the
member shares, and some search and shortlist for the member. Only the member reaches out.

**Why this priority**: Family taking part is central to how these matches are made, and whether
members and parents want it online is the biggest unknown.

**Independent Test**: A member invites a parent as an advisor and shares their own profile for
comment. The parent opens the link and leaves a note. The member removes the parent, who can then
see nothing.

**Acceptance Scenarios**:

1. **Given** an invitation, **When** the relative accepts it, **Then** they see what their access
   level allows and nothing more.
2. **Given** a relative's note or recommendation, **When** the other person or their family uses the
   service, **Then** they never see it.
3. **Given** a relative with any access level, **When** they use the service, **Then** there is no
   way to reach out, message or share contact details in the member's name.
4. **Given** a relative with access, **When** the member narrows or removes it, **Then** the change
   takes effect at once.
5. **Given** progress-only access, **When** the relative looks, **Then** they see stages and counts
   and no identities.
6. **Given** a verified helper, **When** they search, **Then** they see only what the member could
   see, and can shortlist and recommend.
7. **Given** an owner keeps their profile from other people's relatives, **When** a member shares
   it, **Then** the relative cannot open it until interest is mutual.

---

### User Story 6 - Get to know each other, within agreed limits (Priority: P2)

Connected members talk on the site. Family can read along only if both of them agree. Beside the
chat, each answers questions on what decides a marriage: where to live, work after marriage,
living with in-laws, money and supporting parents, children, faith and customs, and the wedding.
Answers show only once both have answered.

**Why this priority**: With no living together first, frank talk about married life is how fit is
tested.

**Independent Test**: Two connected members exchange messages, both see who can read them, and each
answers one topic without seeing the other's answer first.

**Acceptance Scenarios**:

1. **Given** a new connection, **When** either person opens the conversation, **Then** they see who
   can read it before they can write.
2. **Given** one person wants a relative to read along, **When** the other has not agreed, **Then**
   the relative can read nothing.
3. **Given** both agreed, **When** the relative gets access, **Then** they see only messages sent
   from then on.
4. **Given** one person has answered a topic, **When** the other has not, **Then** neither sees the
   other's answer.
5. **Given** either person ends the connection, **When** they do, **Then** messaging stops for both
   and no reason is required.
6. **Given** a message asking for money, **When** it arrives, **Then** the recipient sees a warning
   and can report it.

---

### User Story 7 - The families meet (Priority: P2)

When both members are ready, and any family agreement a member asked for is given, each side gets a
short summary of the other and the contact details the other chose to share, so the families can
talk as families do. The service then tracks where things stand: in touch, meeting, engaged or
ended.

**Why this priority**: This is where the journey leads and how the hypothesis is measured.

**Independent Test**: Two connected members each ask for an introduction. Contact details are shared
only after the second request.

**Acceptance Scenarios**:

1. **Given** only one member has asked for an introduction, **When** anyone on either side looks,
   **Then** no contact details are shown.
2. **Given** both have asked and no agreement is outstanding, **When** the introduction is made,
   **Then** each side gets the other's chosen contact details and a summary of what both chose to
   share, with every fact marked as in story 2.
3. **Given** a member requires their family's agreement, **When** it has not been given, **Then** no
   contact details are shared.
4. **Given** a relative has not agreed to share their details, **When** the introduction is made,
   **Then** their details are not sent.
5. **Given** an introduction under way, **When** either member ends it, **Then** it ends for both.
6. **Given** both record an engagement, **When** it is saved, **Then** both profiles leave search
   unless their owners reopen them.

---

### User Story 8 - A parent starts it, the person decides (Priority: P3)

Many parents will want to start the search for a son or daughter. A relative may prepare a draft
and send an invitation. The person claims it with their own phone number or email, changes what
they like and submits it for verification, or declines. Until then nobody else can see it.

**Why this priority**: It reaches the families who lead the search today. Done without consent it
does harm, so it comes only after the member-first path works.

**Independent Test**: A relative creates a draft that no member can find. The person claims, edits
and submits it, and the relative then has only the access the person gives.

**Acceptance Scenarios**:

1. **Given** an unclaimed draft, **When** members search, **Then** it never appears.
2. **Given** an invitation to the person's own contact, **When** they claim the draft, **Then** they
   can change or delete every field before anything is submitted.
3. **Given** the person declines or does not answer within 30 days, **When** that happens, **Then**
   the draft and everything in it is deleted.
4. **Given** a claimed profile, **When** the relative who started it looks, **Then** they have no
   access unless the person invites them.

---

### Edge Cases

- A parent and child share a phone number or email: a member needs a contact of their own, and the
  two roles stay separate.
- A member feels pushed by family: they can pause, delete, or narrow access without anyone's
  approval, and the service sends family no notice.
- A relative lives in another country and time zone and reads only Bangla: everything they do works
  from the link in Bangla, in their own time zone.
- A relative is also a member (a brother who is looking too): the two roles share nothing.
- A relative is someone another member has hidden or blocked: that member stays invisible to them.
- A member cannot prove a required fact, say a lost certificate: staff say what else counts, and
  until then the profile stays unpublished.
- A staff member knows the person under review (the community is small): they pass the review on
  without opening the documents.
- Reviews pile up: members see that theirs is waiting and when to expect an answer.
- A forged document: the profile is rejected and the account closed.
- A member at their limit of open connections receives a reach-out: they close one before saying
  yes, and the sender sees only that it is unanswered.
- A member deletes their account with reach-outs unused: they are told before confirming.
- A parent back home tries to buy reach-outs with a local card: it is refused, and the member can
  buy with their own card.
- A profile unused for 60 days drops out of search, so nobody pays to reach someone who has left.
- Someone demands dowry or runs two accounts: others can report it, and it is grounds for removal.
- A member deletes their account: their profile, documents, photos, messages and relatives' notes
  made for them are removed, and the other side sees only that the connection ended.

## Requirements *(mandatory)*

### Functional Requirements

**Consent and ownership**

- **FR-001**: Only people aged 18 or over MAY have a profile, with age confirmed from an identity
  document.
- **FR-002**: A profile MUST be visible to others only after the person it describes has signed in
  with their own contact, submitted it and had it approved. A relative MAY prepare a draft, which no
  member can see and which is deleted if declined or unclaimed after 30 days.
- **FR-003**: Every member MUST state that they are looking to marry.
- **FR-004**: A member MUST be able to pause or delete their profile at any time without anyone
  else's approval.

**Profile**

- **FR-005**: A profile MUST describe the person and their family: name, age, gender, height,
  languages, where they live, residency status, education, occupation, faith and practice,
  lifestyle, outlook, family background and type, the family's home district and where they live
  now, living arrangement expected, willingness to move (where and by when), hoped-for timing,
  marital history and children, and what they look for, with deal-breakers marked.
- **FR-006**: Searchable facts MUST be chosen from fixed lists or ranges. Faith, practice, outlook
  and lifestyle MUST be scales or the member's own words, not either/or labels, and each MAY be
  left unanswered.
- **FR-007**: Faith, residency status and marital history MUST be collected only with explicit
  consent and shown only as the member chooses.

**Verification**

- **FR-008**: Before approving a profile, staff MUST verify identity, age, photos, residency status,
  education and occupation, and any earlier marriage from its divorce or death record. Never having
  married cannot be proven, so it MUST be marked as the member's own words or vouched.
- **FR-009**: Every fact shown MUST be marked verified (what and when), vouched (by what kind of
  person) or the member's own words. An unchecked fact MUST NOT look verified.
- **FR-010**: Staff MUST be able to approve, return with reasons or reject a profile. The member
  MUST see its status and be able to fix and resubmit, or appeal.
- **FR-011**: A changed verified fact MUST NOT show as verified until staff check it. Occupation and
  residency status MUST be checked again every 12 months or when a document expires.
- **FR-012**: Documents MUST be visible only to the staff reviewing them, every opening MUST be
  recorded, and they MUST be deleted within 30 days of the decision, keeping only the result.
- **FR-013**: Staff tools MUST require two-step sign-in, and staff MUST NOT read a conversation
  unless one of its members reports it.

**Search**

- **FR-014**: Members MUST be able to search approved profiles by any combination of filters on the
  searchable facts, including "verified only", and by keywords.
- **FR-015**: Search MUST offer sorting, saved searches with notice of new matches, a shortlist and
  comparison of up to 4 profiles side by side. There MUST be no swiping.
- **FR-016**: Every profile MUST have a number that finds it directly. Search by name MUST find only
  members who have turned it on.
- **FR-017**: Search MUST leave out anyone whose deal-breakers the searcher does not meet, and
  anyone hidden or blocked. A profile the searcher may not see MUST look the same as one that does
  not exist.
- **FR-018**: A fact its owner hides MUST NOT be matched by any filter or keyword.
- **FR-019**: A profile view MUST show how each person meets the other's wishes and where they
  differ.

**Reach-outs and payment**

- **FR-020**: Members with an approved profile MUST be able to buy reach-outs and see their balance,
  history and receipts.
- **FR-021**: A relative MAY buy reach-outs for a member. Only the member can send them.
- **FR-022**: Sending a reach-out MUST use one. Receiving, accepting, declining, messaging and
  introductions MUST be free.
- **FR-023**: A reach-out unanswered after 30 days, or sent to a profile that staff then remove,
  MUST return to the sender's balance. A declined one does not.
- **FR-024**: Bought reach-outs MUST NOT expire while the account exists, and the service MUST NOT
  store card details.
- **FR-025**: Reach-outs MUST be paid for by credit card, and cards issued in Bangladesh or India
  MUST be refused. [NEEDS CLARIFICATION: "foreign credit card" is read as one issued outside those
  two countries. If it means any international card, drop the refusal.]
- **FR-026**: The seller MUST be the company registered in Toronto. The price, any sales tax and the
  refund terms MUST be shown before payment, and each receipt MUST name the company.
- **FR-027**: Members MUST NOT be able to message each other until a reach-out is accepted.
- **FR-028**: A decline MUST carry no reason unless the decliner adds one, and MUST NOT reveal
  whether family had a say.
- **FR-029**: A member MUST be limited to 3 open connections and 5 unanswered reach-outs.

**Privacy**

- **FR-030**: Profiles MUST NOT be public or findable from outside the service. Only approved
  members, and relatives as permitted, can see them. Others see a first name only until an
  introduction.
- **FR-031**: Photos MUST follow a choice the owner makes when creating the profile, with nothing
  pre-selected: with the profile, only after mutual interest, or only to people the owner approves.
  A reach-out also shows the sender's photos to its receiver.
- **FR-032**: Members MUST be able to hide from people by phone number or email and to block anyone.
  That person is not told and cannot see them, as a member or as a relative.
- **FR-033**: A relative MUST NOT see more of another person's profile than the member can, and the
  owner MUST be able to keep it from other people's relatives until interest is mutual.
- **FR-034**: The service MUST limit how many profiles one account can open in a day, to stop
  copying.

**Family**

- **FR-035**: A member MUST be able to invite relatives, set each one's access, and change or remove
  it at any time, with immediate effect.
- **FR-036**: The access levels MUST be progress (stages and counts only), advisor (what the member
  shares, with private notes) and helper (also searches, shortlists and recommends for the member).
  The member MUST choose which parts of their own profile each relative sees.
- **FR-037**: A relative MUST NOT reach out, message, publish or share contact details in a member's
  name.
- **FR-038**: Staff MUST verify a helper's identity before the helper can search.
- **FR-039**: A member MAY require named relatives to agree before an introduction. Only the member
  can set or lift this.
- **FR-040**: Relatives MUST be able to take part from a link without installing anything, in Bangla
  or English, with screens usable at large text sizes. The link MUST admit only the person it was
  sent to.

**Conversation and introduction**

- **FR-041**: A relative MUST be able to read a conversation only if both members agreed, and only
  messages sent after that. Both MUST see who can read before writing, and either MUST be able to
  withdraw agreement.
- **FR-042**: The service MUST offer the topics of story 6 and reveal answers only when both have
  answered.
- **FR-043**: Either person MUST be able to end a connection or introduction at any time without
  giving a reason.
- **FR-044**: Contact details MUST be shared only after both members ask for an introduction and any
  required family agreement is given. Each side chooses whose to share, and a relative's details
  need that relative's consent.
- **FR-045**: The service MUST record each match's stage (reached out, connected, in touch, meeting,
  engaged, ended), show it to both members and, as access allows, to relatives. An engaged member
  MUST leave search.

**Trust, safety and data**

- **FR-046**: Every profile, photo, message and relative MUST be reportable. A report MUST hide the
  reported person from the reporter at once, and reports from 3 different members MUST remove the
  account from search until staff review it.
- **FR-047**: Staff MUST act on reports and appeals within 24 hours.
- **FR-048**: Sexual, hateful or threatening text and photos MUST be blocked before others see them.
- **FR-049**: A message asking for money MUST carry a warning to the recipient, and the community
  rules MUST forbid demanding dowry.
- **FR-050**: The service MUST publish how to contact its operator.
- **FR-051**: Before giving any personal information, members and relatives MUST be told what is
  collected, why, who sees it and how long it is kept, and MUST consent.
- **FR-052**: A breach that puts someone at real risk of significant harm MUST be reported to the
  Canadian privacy regulator and to the people affected.
- **FR-053**: Alerts and invitations the service sends MUST name the company and give a way to stop
  them.
- **FR-054**: Members and relatives MUST be able to download and delete their own data.

### Key Entities *(include if feature involves data)*

- **Member**: an adult looking to marry. Owns one profile, wishes, privacy choices, a family circle
  and a reach-out balance.
- **Relative**: a person a member invited, with an access level. Belongs to that member's circle.
- **Staff**: a reviewer who verifies profiles and handles reports.
- **Profile**: what describes a member and their family. Has a number, a review status and, per
  fact, a visibility and a verification mark.
- **Document**: proof sent for checking. Deleted after the decision.
- **Wishes**: what a member looks for, with deal-breakers.
- **Saved search** and **Shortlist**: a member's kept filters and profiles.
- **Reach-out**: one paid expression of interest: unanswered, accepted, declined or returned.
- **Purchase**: reach-outs bought, by whom and for whom, with a receipt.
- **Connection**: two members getting to know each other. Holds the conversation, who may read it
  and the topic answers.
- **Introduction**: the step where the two sides get each other's contacts, with its stage and any
  family agreement.
- **Report** and **Block**: a member's or relative's action against another person.

## Success Criteria *(mandatory)*

The thresholds are proposals, to settle before the pilot.

### Measurable Outcomes

- **SC-001**: A member with documents to hand can complete and submit a profile in under 30 minutes.
- **SC-002**: 9 in 10 complete submissions get a decision within 3 days.
- **SC-003**: No profile appears in search before staff approve it.
- **SC-004**: A search shows its results within 2 seconds.
- **SC-005**: At least 7 in 10 people who start a profile submit it.
- **SC-006**: At least a third of approved members buy a reach-out within their first month.
- **SC-007**: At least half of active members invite a relative within 2 weeks of approval.
- **SC-008**: At least half of invited relatives come back a second time.
- **SC-009**: A parent can accept an invitation and leave a first note in under 3 minutes without
  help, in Bangla or English.
- **SC-010**: At least 5 introductions with a relative on both sides within 3 months of reaching 50
  approved members.
- **SC-011**: Nothing is ever shown to someone the owner's choices exclude.
- **SC-012**: At least 8 in 10 pilot members say they felt in control of what family could see.
- **SC-013**: At least 8 in 10 pilot members say it was easy to find the kind of person they wanted.

## Assumptions

- Matchmaking is for marriage only, between women and men, as the description has it.
- The community is people of Bengali background from anywhere, of any faith or none. It is
  self-declared, not policed.
- The member decides and family advises. A member who wants the arranged-marriage way can require
  family agreement (FR-039), but family never acts alone.
- It is a website, used on a laptop or a phone browser. There are no native apps.
- Our own staff verify profiles and also handle reports and appeals. They read Bangla and English.
  Having staff is the owner's decision (2026-12-28), and an exception to the repository's rule that
  nothing needs standing human attention.
- Profiles, verification, search and answering are free. Reach-outs are what members pay for.
- Price and pack sizes are not set. The pilot charges, to learn whether people will pay.
- The operator is a company to be registered in Toronto. It must exist, and be able to take card
  payments, before the pilot charges anyone.
- Canadian privacy law applies to the company (today PIPEDA; Bill C-36 would replace it), and the
  laws where members live may too. A lawyer checks this before the pilot.
- The pilot is invite-only, in one community the owner can reach.
- Out of scope: swiping, native apps, calls between members, horoscope matching, wedding planning,
  public social features, immigration advice and any skin-tone field or filter.
