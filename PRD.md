# USTCverse: Product Requirements Document

| | |
|---|---|
| Product | USTCverse, Alumni Portal of the University of Science and Technology Chittagong (USTC) |
| Version | 0.1 (draft) |
| Date | 19 November 2026 |
| Team | [Team name and members] |
| Course teacher | [Teacher name] |
| Related files | `design.md`, `design.html`, `sitemap.md` |

---

## 1. Summary

USTCverse is a web application that works like a focused professional network for the USTC community. Alumni and students create tagged profiles, post updates, connect, ask and answer guidance questions, and share and apply for job referrals.

The public side of the product follows the layout and style of the Stanford Alumni Association website (a trusted, institutional alumni homepage). The signed-in side is a purpose-built network app. Its founding principle is: **no reels, no wasted time.** Every feature must help a junior reach an alumnus or help an alumnus help a junior.

This PRD is built from the project proposal presentation ("USTCverse Alumni Portal", 15 slides) and the Stanford-inspired design direction. Items that come from the proposal are marked **MVP**. Items inspired by Stanford and beyond the proposal are marked **Phase 2** so the team can decide scope deliberately.

---

## 2. Problem

From the proposal:

1. **Juniors lack guidance.** Students have few ways to reach seniors who walked the same path.
2. **Openings stay hidden.** Job vacancies and referrals travel through personal contacts, so many juniors never hear of them.
3. **No dedicated space.** Alumni are scattered across general social media, which is full of distractions.

## 3. Vision and goals

**Vision:** One place where USTC alumni and juniors connect and help each other.

| Goal | Meaning |
|---|---|
| Connect | Link juniors with alumni working across the world |
| Guide | Give students career and study advice from people who have done it |
| Refer | Let alumni share vacancies and refer capable juniors |
| Build community | Keep graduates engaged with USTC after they leave campus |

### Non-goals

- Not a general social network. No reels, no short video, no infinite scroll, no engagement-bait features.
- Not a public job board for outsiders. Applying needs a verified account.
- Not a payments or fundraising platform in MVP (donation info only, Phase 2).
- Not a replacement for the university's official student information system.

## 4. Users and personas

| User | Description | Main needs |
|---|---|---|
| **Student** | Current USTC student, such as a 7th-semester CSE student looking for internships and first jobs | Find seniors, ask for guidance, see openings, apply for referrals |
| **Alumni** | USTC graduate, working in Bangladesh or abroad | Give back simply, share openings, find capable juniors, stay in touch with batchmates |
| **Admin** | Alumni Association or university staff and portal team | Verify accounts, moderate content, manage roles, handle reports |

### Persona sketches

- **Rafi, 7th-semester CSE student.** Wants to know how seniors got into software jobs. Does not know anyone at the companies he likes. Wants one place, not ten Facebook groups.
- **Nusrat, alumna, software engineer abroad.** Willing to refer good juniors and answer questions, but only if it takes little time and the requests are relevant.
- **Admin Mahmud, Alumni Association volunteer.** Needs a short queue of verification requests and clear tools to remove spam.

## 5. Principles

1. **Purpose over attention.** A feature ships only if it connects or helps. Nothing is built to keep people scrolling.
2. **Trust first.** Every member is verified. Role tags are visible everywhere.
3. **Low effort to help.** Alumni actions (answer, refer, post a job) take few steps.
4. **Calm by default.** Digest notifications, bounded feeds, no counters that create pressure.
5. **Simple to learn.** Clean pages anyone can use in the first session.

## 6. Scope

### 6.1 MVP (from the proposal)

| ID | Requirement | Actor | Priority |
|---|---|---|---|
| FR1 | Register and choose a role | All users | Must |
| FR2 | Create a profile with a role tag | All users | Must |
| FR3 | Write posts and view the feed | All users | Must |
| FR4 | Send and accept connection requests | All users | Must |
| FR5 | Post job vacancies and refer juniors | Alumni | Must |
| FR6 | Ask for guidance and apply for referrals | Student | Must |
| FR7 | Send private messages | Connected users | Must |
| FR8 | Verify accounts and moderate content | Admin | Must |

### 6.2 Phase 2 (Stanford-inspired additions)

These do not come from the proposal. They come from features on the Stanford alumni site that fit USTC. Confirm with the course teacher before committing.

| ID | Feature | Stanford equivalent |
|---|---|---|
| P2-1 | Events (reunions, career talks, registration) | Events, Reunion |
| P2-2 | Groups by batch, department, region, interest | Communities |
| P2-3 | Stories: alumni spotlights, news, newsletter | STANFORD magazine, Newsletters |
| P2-4 | Alumni notes (updates by batch) | Class Notes |
| P2-5 | Mentorship programme (structured matching) | Career Connections |
| P2-6 | Career resources library | Career Resources |
| P2-7 | Volunteer opportunities | Volunteer |
| P2-8 | Give Back and scholarships (information only) | Give to Stanford |
| P2-9 | Member perks and discounts | Perks for All Alumni |
| P2-10 | People you may know | Alumni Directory discovery |

## 7. Detailed functional requirements

### 7.1 Registration, roles and verification (FR1, FR8)

- User signs up with name, email and password.
- User chooses **Alumni** or **Student** once. The choice cannot be edited by the user. Only an admin can change it.
- Alumni enter batch, department and graduation year, plus a proof item (student ID number or graduation document).
- Students enter current batch, department and student ID, or a USTC email.
- New accounts are **Pending** until an admin approves them.
- Pending users can log in but see only a waiting screen and profile editing.
- Admin can approve, reject or request more information. The user gets an email for each outcome.
- Approved accounts show a **Verified** badge.

**Acceptance criteria**
- A user cannot post, connect or message while Pending.
- Role tag appears on profile, posts, comments, search results, referral rows and message headers.
- A rejected user sees the reason and can resubmit.

### 7.2 Profiles (FR2)

- Fields: name, photo, headline, role, batch, department, location, about, skills, work history (company, title, dates), education at USTC.
- Alumni extras: "Open to mentor", "Can refer", areas of guidance.
- Student extras: interests, looking for (internship, job, higher study).
- Privacy controls: who sees contact details, who can message.
- Each user has exactly one profile.

### 7.3 Posts and feed (FR3)

- Post types: update, tip, opportunity (link or text). Text first; one image optional.
- Feed shows posts from connections, followed people and batch or department groups, newest first, with a light relevance boost for same department.
- Feed loads 10 posts, then "Load more". It ends with "You're all caught up".
- Actions: Helpful (one tap, private count shown to author only), Comment, Save, Report.
- No video upload, no autoplay, no public like counts or view counts.
- Authors can edit for 15 minutes and delete anytime.

**Acceptance criteria**
- No infinite scroll anywhere.
- A post shows author, role tag, batch and time.

### 7.4 Connections and following (FR4)

- Send a connection request with an optional short note.
- Receiver can accept or ignore. Either side can remove a connection later.
- Anyone can follow an alumnus to see their public posts without connecting.
- Rate limit on requests per day to prevent spam.

### 7.5 Job referrals (FR5, FR6)

- **Alumni** create a referral post: job title, company, location, type (internship, full time, part time, remote), requirements, how to apply, deadline, department focus.
- **Students** apply with a short message and their profile. Optional CV upload (PDF).
- The alumnus sees applicants, can **Refer**, **Decline** or **Ask for more**.
- Status values: Open, Closed (vacancy). Applied, Under review, Referred, Declined (application).
- Students are notified when status changes.
- An alumnus can close a vacancy at any time. Vacancies auto-close after the deadline.
- Limit one active application per student per vacancy.

### 7.6 Guidance Q&A (FR6)

- Students post questions with a topic (Career, Higher study, Interview, Abroad, Projects, Other).
- Alumni get an "Answer queue" filtered by their department and topics.
- Answers from alumni carry the Alumni tag and are ranked above student comments.
- Question author can mark an answer as Helpful.
- Questions can be public or private to one chosen alumnus (after connection).

### 7.7 Messaging (FR7)

- One-to-one messaging only between connected users.
- Text plus optional file (PDF, image) with size limits.
- Read state per conversation. No typing indicators or online-presence dots in MVP.
- Block and report from any thread.
- Email notification for new messages, batched.

### 7.8 Search and directory

- Search by name, batch, department, company, city, skill, role.
- Public directory shows limited fields (name, batch, department, role) for members who opt in. Full detail requires login.
- Students cannot see alumni private contact details.

### 7.9 Notifications

- In-app list plus a **daily email digest** by default.
- Instant notification only for: connection accepted, referral status change, direct message, guidance answer.
- Users can adjust all settings.

### 7.10 Admin and moderation (FR8)

- Dashboard with queue counts.
- Verification queue, flagged content queue, user reports, user list with suspend and restore, role and tag changes, referral review.
- Audit log of admin actions.
- Code of conduct enforced by remove, warn, suspend.

### 7.11 Phase 2 modules (summary)

- **Events:** list, detail, RSVP, calendar download, reunion pages.
- **Groups:** auto-created for each batch and department; regional and interest groups created by admin or approved leaders.
- **Stories and newsletter:** admin-published articles with image cards; email newsletter.
- **Alumni notes:** short member updates grouped by batch, moderated.
- **Mentorship:** alumni list topics and capacity; students request; admin sees stats.
- **Volunteer and Give Back:** opportunity listings, scholarship info.

## 8. Non-functional requirements

From the proposal, made measurable:

| Area | Requirement | Target |
|---|---|---|
| **Security** | Verified members, protected personal data | Hashed passwords (bcrypt or argon2), HTTPS only, role-based access control, input validation, CSRF and XSS protection, file upload scanning and limits |
| **Privacy** | Control over personal data | Privacy settings per field, data export and delete request (Phase 2), no sale of data |
| **Performance** | Fast pages and feeds on normal connections | LCP under 2.5 s on 4G, feed first load under 1.5 s server time, API 95th percentile under 500 ms |
| **Usability** | Clean, simple pages anyone can learn quickly | New user reaches first connection request or post in under 5 minutes; WCAG 2.2 AA |
| **Scalability** | Room to grow | Designed for 10,000 members and 100,000 posts without redesign; indexed queries; pagination everywhere |
| **Availability** | Reliable service | 99 percent uptime target for MVP |
| **Localization** | Local audience | English UI first. Bangla text supported in content and fonts. Bangla UI is Phase 2 |

## 9. System analysis

### 9.1 Use cases (from the proposal)

| Student | Alumni | Admin |
|---|---|---|
| Search alumni | Post job vacancy | Verify accounts |
| Request guidance | Refer a junior | Moderate content |
| Apply for referral | Answer questions | Review reports |
| View job posts | Share career tips | Manage roles and tags |

All users can also register, edit their profile, connect and message.

### 9.2 Data entities

Core entities from the proposal:

| Entity | Fields (proposal) |
|---|---|
| User | user_id, name, email, role |
| Profile | profile_id, user_id, skills, work_history |
| Post | post_id, user_id, content, created_at |
| Connection | connection_id, sender_id, receiver_id, status |
| Referral | referral_id, alumni_id, job_title, status |

Relationships: a user has one profile, writes many posts and makes many connections. Alumni create referrals that students can apply to.

**Additions needed to deliver the requirements above** (the proposal's entity list is a starting point):

| Entity | Purpose | Key fields |
|---|---|---|
| Application | Student applies to a referral | application_id, referral_id, student_id, message, cv_url, status, created_at |
| Question | Guidance Q&A | question_id, student_id, topic, body, visibility, created_at |
| Answer | Reply to a question | answer_id, question_id, user_id, body, is_helpful |
| Message / Conversation | Private chat | conversation_id, message_id, sender_id, body, sent_at, read_at |
| Verification | Admin review | verification_id, user_id, proof_ref, status, reviewed_by, reviewed_at, note |
| Report | Moderation | report_id, reporter_id, target_type, target_id, reason, status |
| Notification | In-app and digest | notification_id, user_id, type, payload, read_at |
| Comment, Reaction | Post interaction | comment_id, post_id, user_id, body; reaction (Helpful) |
| Audit log | Admin trace | log_id, admin_id, action, target, created_at |

Also add to User: batch, department, student_id (private), status (Pending, Active, Suspended), verified_at.

Phase 2 entities: Event, EventRSVP, Group, GroupMember, Story, Newsletter, MentorshipRequest, Resource.

### 9.3 Onboarding flow (from the proposal)

1. Sign up: create an account.
2. Pick a role: Alumni or Student.
3. Get a tag: a badge shows on the profile.
4. Join in: post, connect and message.

Addition: an admin verification step sits between steps 3 and 4.

## 10. Information architecture and design

- Full page map: `sitemap.md`.
- Visual language, tokens, components and templates: `design.md`.
- Clickable visual reference: `design.html`.

Key layout decisions inherited from Stanford:

- Dark utility bar, mega-menu header, full-width hero with welcome heading.
- Stack of image cards for stories, benefits and events.
- Three large benefit cards (Students, Alumni, USTC).
- Multi-column footer with a university legal strip.

Key USTCverse differences:

- Role tags on every identity.
- Bounded feed, no reels.
- Referral board and Guidance Q&A as first-class pages.
- Admin verification built into onboarding.

## 11. Success metrics

Measure from the first term after launch. Targets are suggestions to confirm with the team.

| Metric | Target |
|---|---|
| Verified members | 500 in the first 3 months (alumni and students combined) |
| Alumni share of members | At least 30 percent |
| Students who send 1 or more connection requests in first week | 60 percent |
| Referral vacancies posted | 25 in the first 3 months |
| Guidance questions with 1 or more alumni answer | 70 percent, median first answer under 3 days |
| 30-day return rate of verified members | 40 percent |
| Verification turnaround | Under 48 hours |
| Reports resolved | 90 percent within 3 days |

Do not track time spent in app as a success metric. It conflicts with the core principle.

## 12. Development plan

From the proposal:

| Phase | Name | Content |
|---|---|---|
| 1 | Analysis | Study the problem, gather requirements, model use cases |
| 2 | Design | Plan the database, screens and system architecture |
| 3 | Build | Develop the web app one feature at a time |
| 4 | Test | Try it with students and alumni, then launch |

Timeline: [add project dates here]

Suggested build order for Phase 3:

1. Auth, roles, admin verification (FR1, FR8)
2. Profiles (FR2)
3. Connections (FR4)
4. Posts and feed (FR3)
5. Referrals and applications (FR5, FR6)
6. Guidance Q&A (FR6)
7. Messaging (FR7)
8. Public site, directory, polish and accessibility
9. Phase 2 modules, as time allows

## 13. Technology (suggested, not decided)

The proposal does not name a stack. A reasonable default for a student team:

- **Frontend:** server-rendered pages with light JavaScript, or a React framework, using the tokens in `design.md`.
- **Backend:** any mainstream framework (Node.js, Laravel, Django).
- **Database:** relational (MySQL or PostgreSQL), which fits the entity model above.
- **Storage:** object storage for photos and CV files.
- **Email:** transactional email service for verification, digest and notifications.
- **Hosting:** managed platform with HTTPS.

Team to confirm the stack.

## 14. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Too few alumni join, so juniors see an empty portal | Product fails | Seed with batch representatives; invite via Alumni Association; launch with a few real vacancies |
| Fake or impersonated accounts | Trust lost | Mandatory admin verification, proof items, report tools |
| Alumni overwhelmed by requests | Alumni leave | Request rate limits, answer queue filtered by topic, "Open to mentor" switch |
| Admin workload too heavy | Slow approvals | Clear queue UI, bulk actions, trained volunteer admins, 48 hour target |
| Spam and low-value content | Portal becomes noise | Code of conduct, report flow, rate limits, no reshare feature |
| Personal data exposure | Legal and trust harm | Privacy settings, minimal public directory, data export and delete |
| Scope creep from Phase 2 features | MVP late | Keep Phase 2 clearly separate; ship MVP first |
| Palette taken from logos, not the university stylesheet | Slight mismatch with the university website | Tokens isolated in one block; confirm with the university brand owner |

## 15. Open questions

1. Does USTC have an official brand guide? The design uses green sampled from the emblem (`#069F44`) and the CSE logo (`#3CB65D`, `#CFE8CF`). Confirm permission to use both logos.
2. Who owns the portal after the course project: the Alumni Association or the university IT office?
3. What proof will the university accept for alumni verification (ID card, transcript, registrar list)?
4. Is there an existing alumni database that can be imported?
5. Which Phase 2 features should the team build, given the course timeline?
6. Is a Bangla interface required at launch?
7. Is a donation or scholarship flow in scope, or information only?
8. What are the project dates and the final demo date?

## 16. Expected benefits (from the proposal)

- **For students:** real guidance from seniors and a clearer path to jobs.
- **For alumni:** a simple way to give back and to find capable juniors.
- **For USTC:** a stronger community that stays connected for life.
