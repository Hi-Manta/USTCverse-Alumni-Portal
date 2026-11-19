# USTCverse Sitemap

Version 0.1 · Companion to `PRD.md` and `design.md`

The structure follows the Stanford Alumni Association pattern: a public, mega-menu driven site on the outside, plus a signed-in network app on the inside.

**Legend**

- 🌐 Public (no login)
- 🔒 Login required (any verified member)
- 🎓 Alumni only
- 🧑‍🎓 Student only
- 🛡️ Admin only
- ⭐ MVP (from the project proposal, FR1 to FR8)
- ➕ Phase 2 (Stanford-inspired addition, outside the original proposal)

---

## 1. Global elements

| Element | Content |
|---|---|
| Skip link | "Skip to main content" |
| Utility bar | Alumni Directory · Jobs and Referrals · Log in |
| Main header | Logo · Events · Careers · Community · Stories · Give Back · About · Search · **Join USTCverse** |
| Footer | About, Help, Policies, Social, University address, legal strip |
| App top bar (signed in) | Logo · Search · Notifications · Messages · Profile menu |

---

## 2. Public site

```
/                                      🌐 ⭐ Home
├── /about                             🌐 ⭐ About USTCverse
│   ├── /about/our-principle           🌐 ⭐ No reels. No wasted time.
│   ├── /about/how-it-works            🌐 ⭐ Sign up, pick a role, join in
│   ├── /about/team                    🌐 ➕ Alumni Association and portal team
│   └── /about/contact                 🌐 ⭐ Contact, FAQ, report a problem
│
├── /events                            🌐 ➕ Events
│   ├── /events/upcoming               🌐 ➕ All events
│   ├── /events/reunions               🌐 ➕ Batch reunions
│   ├── /events/career                 🌐 ➕ Career talks and workshops
│   ├── /events/student                🌐 ➕ Student events
│   ├── /events/university             🌐 ➕ University events (USTC)
│   └── /events/:slug                  🌐 ➕ Event detail and registration
│
├── /careers                           🌐 ⭐ Careers
│   ├── /careers/referrals             🌐 ⭐ Referral board (preview; apply needs login)
│   ├── /careers/guidance              🌐 ⭐ Guidance Q&A (preview)
│   ├── /careers/resources             🌐 ➕ CV tips, interview guides, study abroad guides
│   └── /careers/mentorship            🌐 ➕ Mentorship programme
│
├── /community                         🌐 ⭐ Community
│   ├── /community/directory           🌐 ⭐ Alumni Directory (limited public fields)
│   ├── /community/batches             🌐 ➕ Groups by batch
│   ├── /community/departments         🌐 ➕ Groups by department (CSE, EEE, BBA, and others)
│   ├── /community/regions             🌐 ➕ Groups by city and country
│   ├── /community/interests           🌐 ➕ Professional and interest groups
│   └── /community/groups/:slug        🌐 ➕ Group page
│
├── /stories                           🌐 ➕ Stories
│   ├── /stories/spotlights            🌐 ➕ Alumni spotlights
│   ├── /stories/news                  🌐 ➕ USTC and association news
│   ├── /stories/newsletter            🌐 ➕ Newsletter archive and subscribe
│   ├── /stories/alumni-notes          🌐 ➕ Alumni notes (updates by batch)
│   └── /stories/:slug                 🌐 ➕ Story detail
│
├── /give-back                         🌐 ➕ Give Back
│   ├── /give-back/volunteer           🌐 ➕ Volunteer opportunities
│   ├── /give-back/mentor              🌐 ➕ Become a mentor
│   ├── /give-back/post-a-job          🌐 ➕ Share a vacancy
│   └── /give-back/donate              🌐 ➕ Scholarships and fund (info only at first)
│
└── /legal
    ├── /legal/privacy                 🌐 ⭐ Privacy policy
    ├── /legal/terms                   🌐 ⭐ Terms of use
    ├── /legal/code-of-conduct         🌐 ⭐ Community code of conduct
    └── /legal/accessibility           🌐 ⭐ Accessibility statement
```

---

## 3. Authentication and onboarding

```
/join                                  🌐 ⭐ Sign up (FR1)
├── /join/role                         🌐 ⭐ Pick a role: Alumni or Student (one time)
├── /join/verify                       🌐 ⭐ Verification details
│     Alumni: batch, department, student ID or graduation proof
│     Student: current batch, department, student ID or USTC email
├── /join/pending                      🌐 ⭐ "Waiting for admin approval" state
└── /join/welcome                      🔒 ⭐ First-run checklist (complete profile, connect, first post)

/login                                 🌐 ⭐ Log in
/forgot-password                       🌐 ⭐ Reset request
/reset-password/:token                 🌐 ⭐ Reset form
```

Role is chosen once and shown as a tag on every profile and post.

---

## 4. Member app (signed in)

```
/app                                   🔒 ⭐ Home feed (FR3)
├── /app/feed                          🔒 ⭐ Feed with composer
│   └── /app/posts/:id                 🔒 ⭐ Post detail and comments
│
├── /app/network                       🔒 ⭐ My network (FR4)
│   ├── /app/network/connections       🔒 ⭐ Connections
│   ├── /app/network/requests          🔒 ⭐ Sent and received requests
│   ├── /app/network/following         🔒 ⭐ Following
│   └── /app/network/suggestions       🔒 ➕ People you may know
│
├── /app/search                        🔒 ⭐ Search people, posts, jobs
│   └── filters: role, batch, department, company, city, skill
│
├── /app/people/:username              🔒 ⭐ Profile view (FR2)
│   ├── tab: About
│   ├── tab: Posts
│   ├── tab: Experience (work history)
│   ├── tab: Skills
│   └── tab: Referrals (alumni: posted · students: applied)
│
├── /app/referrals                     🔒 ⭐ Referral board (FR5, FR6)
│   ├── /app/referrals/:id             🔒 ⭐ Referral detail
│   ├── /app/referrals/new             🎓 ⭐ Post a vacancy
│   ├── /app/referrals/mine            🎓 ⭐ Vacancies I posted and applicants
│   └── /app/referrals/applications    🧑‍🎓 ⭐ My applications and status
│
├── /app/guidance                      🔒 ⭐ Guidance Q&A (FR6)
│   ├── /app/guidance/ask              🧑‍🎓 ⭐ Ask a question
│   ├── /app/guidance/:id              🔒 ⭐ Question detail and answers
│   └── /app/guidance/answer-queue     🎓 ⭐ Questions waiting for an alumni answer
│
├── /app/messages                      🔒 ⭐ Messages (FR7, connected users only)
│   └── /app/messages/:conversationId  🔒 ⭐ Thread
│
├── /app/events                        🔒 ➕ My events and RSVPs
├── /app/groups                        🔒 ➕ My groups
├── /app/saved                         🔒 ➕ Saved posts and jobs
├── /app/notifications                 🔒 ⭐ Notifications and daily digest
│
└── /app/settings
    ├── /app/settings/profile          🔒 ⭐ Edit profile (headline, skills, work history)
    ├── /app/settings/account          🔒 ⭐ Email, password
    ├── /app/settings/privacy          🔒 ⭐ Who can see what, who can message
    ├── /app/settings/notifications    🔒 ⭐ Digest and email settings
    ├── /app/settings/mentoring        🎓 ➕ Open to mentor, topics, availability
    └── /app/settings/data             🔒 ➕ Download or delete my data
```

---

## 5. Admin console

```
/admin                                 🛡️ ⭐ Dashboard (queue counts)
├── /admin/verification                🛡️ ⭐ Account verification queue (FR8)
├── /admin/moderation                  🛡️ ⭐ Flagged posts and comments (FR8)
├── /admin/reports                     🛡️ ⭐ User reports
├── /admin/users                       🛡️ ⭐ Users list, search, suspend
├── /admin/roles                       🛡️ ⭐ Roles and tag changes
├── /admin/referrals                   🛡️ ⭐ Review and close vacancies
├── /admin/content                     🛡️ ➕ Stories, events, news, groups
├── /admin/announcements               🛡️ ➕ Site-wide notices
└── /admin/audit-log                   🛡️ ⭐ Who did what, and when
```

---

## 6. Mega-menu content

| Menu | Group heading | Links |
|---|---|---|
| **Events** ➕ | Events | All events, Reunions, Career events, Student events, University events |
| | Host | Propose an event, Event guidelines |
| **Careers** ⭐ | Opportunities | Referral board, Post a vacancy, Mentorship |
| | Guidance | Ask a question, Browse answers, Resources |
| | Network | Alumni Directory, Find by company |
| **Community** ⭐ | Groups | By batch, By department, By region, By interest |
| | People | Alumni Directory, Young alumni, Students |
| | Leaders | Group leader resources |
| **Stories** ➕ | Read | Spotlights, News, Newsletter, Alumni notes |
| **Give Back** ➕ | Volunteer | Volunteer, Mentor, Share a vacancy |
| | Support | Scholarships and fund |
| **About** ⭐ | USTCverse | Our principle, How it works, Team, Contact, FAQ |

---

## 7. Footer map

| Column | Links |
|---|---|
| USTCverse | About, Our principle, How it works, Team |
| Members | Join, Log in, Alumni Directory, Referral board, Guidance |
| Community | Events, Groups, Stories, Give Back |
| Help | Contact, FAQ, Report a problem, Update my contact info |
| Legal | Privacy, Terms, Code of conduct, Accessibility |
| University strip | USTC home, Maps and directions, Emergency info, Copyright line |

Also: social links (Facebook, LinkedIn, YouTube) and the university address.

---

## 8. Page access summary

| Area | Visitor | Student | Alumni | Admin |
|---|---|---|---|---|
| Public site | Yes | Yes | Yes | Yes |
| Directory (limited fields) | Yes | Full | Full | Full |
| Feed, network, search | No | Yes | Yes | Yes |
| Post a vacancy / refer | No | No | Yes | Yes |
| Ask guidance / apply for referral | No | Yes | No | No |
| Answer guidance | No | Yes (peer comments) | Yes (marked as alumni answer) | Yes |
| Messaging | No | Connected only | Connected only | Yes |
| Admin console | No | No | No | Yes |

---

## 9. Key user journeys

1. **Student gets a referral.** Home → Join → Role: Student → Verify → Wait for approval → Referral board → Open vacancy → Apply → Track status in Applications → Message alumnus after connecting.
2. **Alumnus helps a junior.** Login → Guidance answer queue → Answer a question → Junior follows up → Connect → Message.
3. **Alumnus posts a vacancy.** Login → Referrals → Post a vacancy → Review applicants → Refer a junior.
4. **Admin verifies.** Admin → Verification queue → Open request → Approve, reject or request more info → User is notified.
5. **Visitor explores.** Home → Stories or Directory preview → Join prompt.
