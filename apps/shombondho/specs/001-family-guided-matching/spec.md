# Feature Specification: Family-guided matching

**Feature Branch**: `001-family-guided-matching`

**Created**: 2026-12-28

**Status**: Draft

**Input**: User description, condensed: a dating app for Bengali communities living abroad. Family
and family fit come before personal choice, family wants to be involved in the whole journey, and
couples do not live together first, so vetting, family ties and shared cultural understanding
matter most. The full picture is in [perspective.md](../../perspective.md).

In this spec a **member** is an adult looking to marry, and a **relative** is someone a member
invites to take part.

## User Scenarios & Testing *(mandatory)*

The order is the order to build in. Stories 1 to 3 show whether members bring family in at all.
The pilot needs stories 1 to 6.

### User Story 1 - A profile that is mine, private until I say (Priority: P1)

A woman who has just finished her degree, or a man who has just settled into a good job, creates a
profile of themselves and their family: background, education and work, faith and how much they
practise it, lifestyle, outlook, where they live and where they would move, when they hope to
marry and what they look for. They decide what others see, and nothing shows until they publish.

**Why this priority**: Nothing else works without a profile, and people, women especially, will not
join without control over who sees them.

**Independent Test**: Publish a profile with photos set to "after mutual interest" and one person
hidden. A second member sees only the permitted details, and the hidden person finds no trace.

**Acceptance Scenarios**:

1. **Given** an unpublished profile, **When** other members browse, **Then** it does not appear.
2. **Given** photos set to "after mutual interest", **When** another member views the profile
   before mutual interest, **Then** they see it without photos.
3. **Given** the member hid a person by phone number or email, **When** that person uses the app,
   **Then** neither ever appears to the other, and the hidden person is not told.
4. **Given** a date of birth under 18, **When** the person tries to sign up, **Then** they are
   refused.

---

### User Story 2 - My family takes part, on my terms (Priority: P1)

A member invites a parent, sibling or other trusted relative and chooses what each may see and do.
The relative opens a link, in Bangla or English, sees what they are allowed to see and leaves
private notes. A relative can also get only a progress view, which answers "how is it going?"
without the member having to.

**Why this priority**: Family taking part is what sets this apart, and whether members and parents
want it in an app is the biggest unknown. It has to be tried first.

**Independent Test**: A member invites a parent as an advisor and shares their own profile for
comment. The parent opens the link and leaves a note. The member removes the parent, who can then
see nothing.

**Acceptance Scenarios**:

1. **Given** an invitation, **When** the relative accepts it, **Then** they see what their access
   level allows and nothing more.
2. **Given** a relative's note or suggestion, **When** the other person or their family uses the
   app, **Then** they never see it.
3. **Given** a relative with any access level, **When** they use the app, **Then** there is no way
   to express interest, send a message or share contact details in the member's name.
4. **Given** a relative with access, **When** the member narrows or removes it, **Then** the change
   takes effect at once.
5. **Given** progress-only access, **When** the relative looks, **Then** they see stages and counts
   (for example "one conversation under way") and no identities.
6. **Given** an owner keeps their profile from other people's relatives, **When** a member shares
   it, **Then** the relative cannot open it until interest is mutual.

---

### User Story 3 - Find people who fit us, and say yes (Priority: P1)

A member is shown people who meet what both sides ask for, with why it may work and where the two
differ. They can put a profile in front of family, hear their view and express interest. Contact
opens only when both say yes. A "no" is quiet and gentle.

**Why this priority**: This is the core loop. Without it family has nothing to help with.

**Independent Test**: Two members with compatible wishes: each is shown the other with reasons,
both express interest, and only then are they connected.

**Acceptance Scenarios**:

1. **Given** one person has a deal-breaker the other does not meet, **When** suggestions are made,
   **Then** neither is suggested to the other.
2. **Given** a suggested profile, **When** the member opens it, **Then** they see why it was
   suggested and where the two differ.
3. **Given** interest that is not yet answered, **When** the receiver looks, **Then** they can
   accept or decline, and neither side has messaging or contact details.
4. **Given** one person has expressed interest, **When** the other does too, **Then** a connection
   opens and both are told.
5. **Given** a member declines, **When** the other looks, **Then** they see only that it will not go
   further: no reason unless the decliner chose to give one, and nothing about whether family had
   a say.
6. **Given** a member reports a profile, **When** the report is sent, **Then** that person
   disappears for the reporter at once.

---

### User Story 4 - Get to know each other, within agreed limits (Priority: P2)

Connected members talk inside the app. Family can read along only if both of them agree. Beside the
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

### User Story 5 - The families meet (Priority: P2)

When both members are ready, and any family agreement a member asked for is given, each side
receives a short summary of the other and the contact details the other chose to share, so the
families can talk as families do. The app then tracks where things stand: in touch, meeting,
engaged or ended.

**Why this priority**: This is where the journey leads and how the hypothesis is measured. It comes
after the first three because it needs them.

**Independent Test**: Two connected members each ask for an introduction. Contact details are shared
only after the second request.

**Acceptance Scenarios**:

1. **Given** only one member has asked for an introduction, **When** anyone on either side looks,
   **Then** no contact details are shown.
2. **Given** both have asked and no agreement is outstanding, **When** the introduction is made,
   **Then** each side gets the other's chosen contact details and a summary of what both chose to
   share, with every claim marked self-declared, verified or vouched.
3. **Given** a member requires their family's agreement, **When** it has not been given, **Then** no
   contact details are shared.
4. **Given** an introduction under way, **When** either member ends it, **Then** it ends for both.
5. **Given** both record an engagement, **When** it is saved, **Then** neither profile is suggested
   to anyone again, unless its owner reopens it.
6. **Given** a relative has not agreed to share their details, **When** the introduction is made,
   **Then** their details are not sent.

---

### User Story 6 - Know what is true (Priority: P2)

Families vet. A member can have their identity checked, offer education, job and residency status
for checking, and ask a relative or family friend to vouch for them. Every fact shows whether it
was only claimed, checked, or vouched for, and by what kind of person.

**Why this priority**: Vetting is central to how these families decide, and marriages that involve
moving country attract fraud.

**Independent Test**: A member completes an identity check and gets one vouching. Another member can
tell which facts are checked, vouched or only claimed.

**Acceptance Scenarios**:

1. **Given** a fact nobody checked, **When** anyone views it, **Then** it reads "self-declared".
2. **Given** a completed check, **When** anyone views the fact, **Then** it shows what was checked
   and when.
3. **Given** a member has not agreed to a reference, **When** someone wants one, **Then** no referee
   is contacted.
4. **Given** a check or vouching is withdrawn, **When** anyone views the fact, **Then** it reads
   "self-declared" again.

---

### User Story 7 - A parent starts it, the person decides (Priority: P3)

Many parents will want to start the search for a son or daughter. A relative may prepare a draft
and send an invitation. The person claims it with their own phone number or email, changes what
they like and publishes, or declines. Until then nobody else can see it.

**Why this priority**: It reaches the families who lead the search today. Done without consent it
does harm, so it comes only after the member-first path works.

**Independent Test**: A relative creates a draft that no member can find. The person claims, edits
and publishes it, and the relative then has only the access the person gives.

**Acceptance Scenarios**:

1. **Given** an unclaimed draft, **When** members browse, **Then** it never appears or is suggested.
2. **Given** an invitation to the person's own contact, **When** they claim the draft, **Then** they
   can change or delete every field before anything is published.
3. **Given** the person declines or does not answer within 30 days, **When** that happens, **Then**
   the draft and everything in it is deleted.
4. **Given** a claimed profile, **When** the relative who started it looks, **Then** they have no
   access unless the person invites them.

---

### Edge Cases

- A parent and child share a phone number or email: a member needs a contact of their own, and the
  two roles stay separate.
- A member feels pushed by family: they can pause, delete, or narrow access without anyone's
  approval, and the app sends family no notice.
- A relative lives in another country and time zone and reads only Bangla: everything they do works
  from the link in Bangla, with times in their own time zone.
- A relative is also a member (a brother who is looking too): the two roles share nothing.
- A relative is someone another member has hidden or blocked: that member stays invisible to them.
- A member at their limit of open connections receives interest: they close one before saying yes,
  and the sender sees only that it is unanswered.
- Interest nobody answers lapses after 30 days, and a profile unused for 60 days stops being
  suggested.
- Very few people match: the member is told so and shown which of their wishes narrows the pool
  most. Deal-breakers are never quietly ignored.
- Someone demands dowry, uses another person's photos or runs two accounts: others can report it,
  and it is grounds for removal.
- A member deletes their account: their profile, photos, messages and relatives' notes made for
  them are removed, and the other side sees only that the connection ended.

## Requirements *(mandatory)*

### Functional Requirements

**Consent and ownership**

- **FR-001**: Only people aged 18 or over MAY have an account.
- **FR-002**: A profile MUST be visible to others only after the person it describes has signed in
  with their own contact and published it. A relative MAY prepare a draft for them, which no member
  can see and which is deleted if declined or unclaimed after 30 days.
- **FR-003**: Every member MUST state that they are looking to marry.
- **FR-004**: A member MUST be able to pause or delete their profile at any time without anyone
  else's approval.

**Profile and matching**

- **FR-005**: A profile MUST describe the person and their family: age, gender, languages, where
  they live, residency status, education, work, faith and practice, lifestyle, outlook, family
  background and where the family lives, living arrangement expected, willingness to move (where
  and by when), hoped-for timing, marital history and children, and what they look for.
- **FR-006**: Faith, practice, outlook and lifestyle MUST be answered on scales or in the member's
  own words, not as either/or labels, and each MAY be left unanswered.
- **FR-007**: Faith, residency status and marital history MUST be collected only with explicit
  consent and shown only as the member chooses.
- **FR-008**: Members MUST be able to mark which wishes are deal-breakers.
- **FR-009**: A suggestion MUST meet both people's deal-breakers and MUST show why it was made and
  where the two differ.
- **FR-010**: Members MUST NOT be able to message each other until both have expressed interest.
- **FR-011**: A decline MUST carry no reason unless the decliner adds one, and MUST NOT reveal
  whether family had a say.
- **FR-012**: A member MUST be limited to 3 open connections and 5 unanswered interests sent.

**Privacy**

- **FR-013**: Profiles MUST NOT be public or findable from outside the app. Only members who meet
  both sides' deal-breakers, and relatives as permitted, can see them.
- **FR-014**: Photos MUST follow the owner's choice: visible with the profile, only after mutual
  interest (the default), or only to people the owner approves.
- **FR-015**: Members MUST be able to hide from people by phone number or email and to block anyone.
  A hidden or blocked person is not told and cannot see them, as a member or as a relative.
- **FR-016**: A relative MUST NOT see more of another person's profile than the member can, and the
  profile's owner MUST be able to keep it from other people's relatives until interest is mutual.

**Family**

- **FR-017**: A member MUST be able to invite relatives, set each one's access, and change or remove
  it at any time, with immediate effect.
- **FR-018**: The access levels MUST be: progress (stages and counts only), advisor (profiles the
  member shares, with private notes) and helper (also the member's suggestions, and can recommend
  from them). The member MUST be able to choose which parts of their own profile each relative
  sees.
- **FR-019**: A relative MUST NOT be able to express interest, message, publish or share contact
  details in a member's name.
- **FR-020**: A member MAY require named relatives to agree before an introduction. Only the member
  can set or lift this.
- **FR-021**: Relatives MUST be able to take part from a link on a phone without installing
  anything, in Bangla or English, with screens that stay usable at large text sizes. The link MUST
  admit only the person it was sent to.

**Conversation and introduction**

- **FR-022**: A relative MUST be able to read a conversation only if both people agreed, and only
  messages sent after that. Both MUST see who can read before writing, and either MUST be able to
  withdraw agreement, which ends the relative's access.
- **FR-023**: The app MUST offer the topics of story 4 and MUST reveal answers only when both have
  answered.
- **FR-024**: Either person MUST be able to end a connection or introduction at any time without
  giving a reason.
- **FR-025**: Contact details MUST be shared only after both members ask for an introduction and any
  required family agreement is given. Each side chooses whose to share (their own or a relative's),
  and a relative's details MUST NOT be shared without that relative's consent.
- **FR-026**: The app MUST record each match's stage (interest, connected, in touch, meeting,
  engaged, ended), show it to both members, and show it to relatives as their access allows. An
  engaged member MUST leave suggestions.

**Trust and safety**

- **FR-027**: Members MUST be able to have identity, education, job and residency status checked,
  and to ask a relative or family friend to vouch for them, with no one contacted without the
  member's agreement. Every claim MUST be marked self-declared, verified (what and when) or vouched
  (by what kind of person).
- **FR-028**: Every profile, photo, message and relative MUST be reportable. A report MUST hide the
  reported person from the reporter at once, and reports from 3 different members MUST remove the
  account from suggestions until it is reviewed.
- **FR-029**: Reports and appeals MUST get a timely response. [NEEDS CLARIFICATION: who reviews
  them, and how fast? The repository rules out standing moderation, but a dating app cannot run
  fully unattended.]
- **FR-030**: Sexual, hateful or threatening text and photos MUST be blocked before others see them.
- **FR-031**: A message asking for money MUST carry a warning to the recipient, and the community
  rules MUST forbid demanding dowry.
- **FR-032**: The app MUST publish how to contact its operator.

**Data rights**

- **FR-033**: Members and relatives MUST be able to download and delete their own data.

### Key Entities *(include if feature involves data)*

- **Member**: an adult looking to marry. Owns one profile, their wishes, privacy choices and family
  circle.
- **Relative**: a person a member invited, with an access level. Belongs to that member's circle.
- **Profile**: what describes a member and their family. Each item has a visibility, and each claim
  a status (self-declared, verified, vouched).
- **Wishes**: what a member looks for, with deal-breakers.
- **Interest**: one member's yes to another. Two make a connection.
- **Connection**: two members getting to know each other. Holds the conversation, who may read it
  and the topic answers.
- **Introduction**: the step where the two sides get each other's contacts. Holds its stage and any
  family agreement.
- **Check**: a verification or vouching attached to one claim: who, what and when.
- **Report** and **Block**: a member's or relative's action against another person.

## Success Criteria *(mandatory)*

The thresholds are proposals, to settle before the pilot.

### Measurable Outcomes

- **SC-001**: A new member can publish a profile in under 15 minutes.
- **SC-002**: A parent can accept an invitation and leave a first note in under 3 minutes without
  help, in Bangla or English.
- **SC-003**: At least half of active members invite a relative within 2 weeks of publishing.
- **SC-004**: At least half of invited relatives come back a second time.
- **SC-005**: At least 5 introductions with a relative on both sides within 3 months of the pilot
  reaching 50 members.
- **SC-006**: No profile, photo or contact detail is ever shown to someone the owner's choices
  exclude.
- **SC-007**: At least 8 in 10 pilot members say they felt in control of what family could see.

## Assumptions

- "Dating" here means matchmaking for marriage. Casual dating is out of scope.
- Matching is between women and men, as the description has it.
- The community is people of Bengali background from anywhere, of any faith or none. It is
  self-declared, not policed.
- The member decides and family advises. A member who wants the arranged-marriage way can require
  family agreement (FR-020), but family never acts alone.
- The pilot is invite-only, free, and in one community the owner can reach.
- Paid identity checks wait until the idea is live. Until then the pilot relies on vouching and on
  families' own checks.
- The first release runs in a phone browser. Installable apps come later.
- Out of scope: voice and video calls, payments, horoscope matching, wedding planning, public
  social features and immigration advice.
