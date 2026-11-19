# USTCverse Design System

Version 0.1 · Companion to `design.html` (visual reference), `sitemap.md`, `PRD.md`

## 1. Design intent

USTCverse is the alumni portal of the University of Science and Technology Chittagong (USTC). It connects alumni and students for guidance, job referrals and community.

The layout and visual language take inspiration from the Stanford Alumni Association website (alumni.stanford.edu). That site works because it is:

- **Institutional and trustworthy.** A strong brand color, serif headlines and a calm, spacious layout.
- **Easy to scan.** A mega-menu header, a large hero, then a vertical stack of card sections.
- **Consistent.** One card pattern (image, title, short text, link) reused everywhere.
- **Community-first.** Directory, events, careers and groups are visible from the first screen.

USTCverse keeps this structure but adds a second layer Stanford does not need: a logged-in **network app** (feed, connections, referrals, guidance Q&A, messaging).

### Core principle: no reels, no wasted time

Every design decision must pass this test: *does it help a junior reach an alumnus, or help an alumnus help a junior?* If not, it does not ship.

Design consequences:

- No infinite scroll. The feed uses a visible "Load more" button and a "You're all caught up" end state.
- No autoplay video, no short-video reels, no auto-refreshing counters.
- No public like-count race. Reactions are private to the author, or limited to a single "Helpful" action.
- Notifications are batched. A daily digest is the default.
- Every screen has one clear primary action.

## 2. Brand

| Item | Value |
|---|---|
| Product name | USTCverse |
| Tagline | "Where USTC connects." |
| Hero heading | "Welcome Home, USTC Alumni" |
| Voice | Warm, direct, respectful. Plain English. Short sentences. |
| Logo | The official USTC emblem (green book and crest, supplied by the team) next to the wordmark "USTC" in bold sans plus "verse" in serif italic. Keep clear space equal to the emblem's book width. On dark backgrounds, place the emblem on a white chip, because it is a green mark on a transparent background. Do not recolor the emblem. |

> **Palette source.** Colors are sampled from the two USTC logos supplied by the team: the university emblem (green `#069F44` on white) and the Department of CSE logo (leaf green `#3CB65D` on mint `#CFE8CF`, black linework). The USTC website stylesheet could not be read, so the palette is not checked against it. Everything in the system references tokens, so a later change touches one block of values.

## 3. Color tokens

### Brand

The brand is the green of the USTC emblem, with white and black from the logos. Green is the only hue in the system, so tags and surfaces use tint and darkness for variety, not new hues.

| Token | Hex | Source | Use |
|---|---|---|---|
| `--c-primary-900` | `#04371B` | Forest, darkened from emblem green | Header utility bar, footer, hero overlay, dark bands |
| `--c-primary-700` | `#057A35` | Emblem green, darkened for text | Buttons, links, eyebrow labels on light backgrounds |
| `--c-primary-500` | `#069F44` | Emblem green (sampled) | Logo, large graphics, icons, gradients. Not for small text |
| `--c-primary-400` | `#3CB65D` | CSE logo green (sampled) | Main call-to-action button (with dark text), accents on dark backgrounds |
| `--c-primary-200` | `#CFE8CF` | CSE logo mint (sampled) | Tinted panels, Student tag, step badges, logo chip backgrounds |
| `--c-primary-100` | `#E8F5E9` | Lightened mint | Tinted sections, selected rows, mega-menu feature panel |

Aliases kept for older code: `--c-accent-600` = primary-700, `--c-accent-400` = primary-400, `--c-accent-100` = primary-200.

Why two greens for actions: the emblem green `#069F44` has only 3.5:1 contrast with white text, which fails AA for normal text. So filled buttons with white text use `#057A35` (5.5:1). The brighter `#3CB65D` is used with near-black text (6.9:1) for the main call-to-action, which matches the CSE logo.

### Role tags (key to the product)

Role is chosen once at signup and appears on every profile and post. All tags stay in the green family and use a text label, so role never depends on hue alone.

| Role | Token | Background | Text | Look |
|---|---|---|---|---|
| Alumni | `--c-role-alumni` | `#04371B` | `#FFFFFF` | Solid forest, white text |
| Student | `--c-role-student` | `#CFE8CF` | `#064E24` | Light mint, dark green text |
| Admin | `--c-role-admin` | `#101412` | `#FFFFFF` | Solid black, white text |
| Verified | `--c-verified` | `#E8F5E9` | `#057A35` | Pale tint, green text and check icon |

### Neutrals and status

| Token | Hex | Use |
|---|---|---|
| `--c-ink` | `#101412` | Body text (near the black of the logos) |
| `--c-ink-muted` | `#566259` | Secondary text |
| `--c-line` | `#D8E2DA` | Borders, dividers |
| `--c-surface` | `#FFFFFF` | Cards |
| `--c-bg` | `#F4F8F4` | App background |
| `--c-success` | `#1E7A4C` | Success |
| `--c-warning` | `#B45309` | Warning |
| `--c-danger` | `#B42318` | Error, destructive |

Contrast rules:

- Body text on any background must reach WCAG AA (4.5:1). `--c-ink` on `--c-bg` and on white passes.
- Measured ratios: white on `#057A35` 5.5:1, white on `#04371B` 13.4:1, `#057A35` on `#E8F5E9` 4.9:1, near-black on `#3CB65D` 6.9:1, `#3CB65D` on `#04371B` 5.1:1.
- Do not put white text on `#069F44` or `#3CB65D` (3.5:1 and 2.9:1). Do not use `#069F44` or `#3CB65D` as text on white. Use `#057A35` or darker.
- Do not put `#057A35` text on `#CFE8CF` (4.2:1). Use `#064E24` there.

## 4. Typography

| Role | Font | Fallback |
|---|---|---|
| Headings | Source Serif 4 | Georgia, serif |
| Body and UI | Source Sans 3 | system-ui, sans-serif |
| Numbers, IDs | Source Sans 3, tabular figures | system-ui |

Both fonts are free (Google Fonts). Bengali text should fall back to **Noto Sans Bengali** (body) and **Noto Serif Bengali** (headings) so Bangla names and posts display well.

| Style | Size / line height | Weight | Use |
|---|---|---|---|
| Display | 56 / 62 | 600 serif | Hero heading (desktop) |
| H1 | 40 / 48 | 600 serif | Page titles |
| H2 | 30 / 38 | 600 serif | Section titles |
| H3 | 22 / 30 | 600 serif | Card titles |
| H4 | 18 / 26 | 600 sans | Sub-headings, form groups |
| Body L | 18 / 28 | 400 sans | Intro paragraphs |
| Body | 16 / 26 | 400 sans | Default text |
| Small | 14 / 20 | 400 sans | Meta text, captions |
| Label | 13 / 16 | 600 sans, uppercase, +0.06em | Tags, eyebrows |

Mobile: Display drops to 36 / 42, H1 to 30 / 38, H2 to 24 / 32.

Line length: 60 to 75 characters for reading text.

## 5. Spacing, shape, elevation

- Base unit: 4 px. Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Page max width: 1200 px. Reading column: 720 px. App feed column: 640 px.
- Section vertical padding: 64 px desktop, 40 px mobile.
- Radius: 4 px (inputs, buttons), 8 px (cards), 999 px (tags, avatars).
- Borders over shadows. Cards use a 1 px `--c-line` border. Shadow is only for menus and dialogs: `0 8px 24px rgba(4,55,27,.16)`.
- Focus ring: 3 px `--c-primary-500` at 55 percent opacity, 2 px offset. Always visible.

## 6. Layout system

- 12-column grid, 24 px gutters desktop, 16 px mobile.
- Breakpoints: 640 (small), 900 (tablet), 1200 (desktop).
- Public pages: full-width bands stacked vertically, content constrained to 1200 px.
- App pages: three columns on desktop (left nav 240 px, feed 640 px, right rail 320 px). Right rail hides below 1200 px. Left nav becomes a bottom tab bar below 900 px.

## 7. Page templates

### 7.1 Public homepage (Stanford-inspired)

Top to bottom:

1. **Skip link** ("Skip to main content").
2. **Utility bar.** Alumni Directory, Jobs and Referrals, Log in. Dark forest green (`--c-primary-900`).
3. **Main header.** Logo left. Mega-menu centre (Events, Careers, Community, Stories, Give Back, About). Search icon and "Join USTCverse" button right.
4. **Hero.** Full-width campus image with a forest-green overlay. Heading "Welcome Home, USTC Alumni". One paragraph. Two buttons: "Join USTCverse" (primary) and "Find an alumnus" (secondary).
5. **Stats strip.** Four numbers (alumni, students, referrals made, countries). Real values only. Hide a number until it is real.
6. **Stories.** Three image cards. Alumni spotlight, news from USTC, a message from the Alumni Association.
7. **How it works.** Three steps from the onboarding flow: sign up, pick a role, join in.
8. **Benefits.** Three large cards: For Students, For Alumni, For USTC. Same pattern as Stanford's Career, Students, Community cards.
9. **Featured event band.** Tinted background, one big upcoming event with date, place and register button.
10. **Referral board preview.** Three recent openings with a "See all openings" link (sign-in required to apply).
11. **Principle band.** "No reels. No wasted time." on solid forest green.
12. **Communities.** Chips by batch, department, city and country.
13. **Footer.** Four link columns, social links, university address, legal strip.

### 7.2 Mega-menu

Each top item opens a panel with 3 to 4 grouped columns, a heading per group and an optional featured card on the right. Keyboard operable. Opens on click and on focus. Closes on Escape. On mobile it becomes an accordion drawer.

### 7.3 App shell (logged in)

- Top bar: logo, global search, notifications bell, messages icon, profile menu.
- Left nav: Home feed, My network, Referrals, Guidance, Messages, Events, Profile.
- Right rail: "People you may know", open referrals, upcoming events, one daily tip.
- Primary action in the feed: a composer card at the top ("Share an update, tip or opportunity").

### 7.4 Profile

- Cover band (solid color, no required image).
- Avatar, name, **role tag**, verified badge, headline, batch and department.
- Actions: Connect, Message, Follow.
- Tabs: About, Posts, Experience, Skills, Referrals.
- Alumni profiles show "Open to mentor" and "Can refer" switches.

### 7.5 Referrals board

Filterable list (role, company, city, department, remote). Each row: job title, company, posted-by alumnus with tag, posted date, status (Open, Closed), primary button "Apply for referral". Students see their application status on the same page.

### 7.6 Guidance Q&A

Question list with topic chips (Career, Higher study, Interview, Abroad, Projects). Each question shows status (Unanswered, Answered) and the answering alumni with tags. Answers from alumni are visually marked.

### 7.7 Messages

Two-pane layout. Left: conversation list. Right: thread. Messaging is only enabled between connected users. Show a clear "Connect first to send a message" state otherwise.

### 7.8 Admin console

Dense table layouts. Queues for Account verification, Reported content, Role and tag changes. Each queue item has Approve, Reject and Request more info.

## 8. Components

### Buttons

| Type | Style | Use |
|---|---|---|
| Primary | Solid `--c-primary-700`, white text | One per view |
| Accent | Solid `--c-primary-400`, near-black text | Join USTCverse, featured events, Give back |
| Secondary | White fill, 1 px primary border | Alternate actions |
| Ghost | No border, primary text | Low-emphasis actions |
| Danger | Solid `--c-danger` | Destructive, always confirmed |

Height 44 px (touch target minimum). Padding 0 20 px. Label is a verb: "Join USTCverse", "Request guidance".

### Role tag

Pill, 12 px uppercase label, color pair from section 3. Appears next to the name on profiles, posts, comments, referral rows, search results and message headers. It must never be hidden or editable by the user after signup (changes go through admin).

### Verified badge

Small check-circle icon with the text "Verified" in tooltips and screen-reader text. Shown only after admin approval.

### Content card (the one shared card)

Image (16:9, optional) on top, then: eyebrow label, H3 title (link), two-line description, text link with arrow. Used for stories, events, benefits and resources. This mirrors the Stanford card rule and keeps the site consistent.

### Post card

Avatar, name, role tag, batch, time. Body text. Optional image or link preview. Footer actions: Helpful, Comment, Save. No share count, no view count.

### Person card

Avatar, name, role tag, headline, shared batch or department. Button: Connect or Message.

### Referral row

Title, company, posted-by, location, status badge, action button.

### Form fields

Visible label above field. Helper text below. Error text in `--c-danger` with an icon. Never rely on color alone. Fields are 44 px high with a 1 px `--c-line` border and a primary border on focus.

### Tabs, chips, filters

Tabs have a 3 px accent underline on the active item. Chips are removable and keyboard operable.

### Feedback

- Toasts for success (bottom-left, 5 s, dismissible).
- Inline banners for warnings and errors.
- Empty states always explain what to do next and include one action.

### Icons

Outline style, 1.5 px stroke, 24 px grid (Lucide recommended). Always paired with a text label in navigation.

## 9. Imagery

- Department logos: the Department of CSE logo (mint circle, leaf-green tiles) is used as the group avatar for the CSE department group. Other departments need matching logos in the same circular format. Show them at 48 px in circles.
- Hero and story images: real USTC campus, events and alumni photos. No stock images of other universities.
- Photo treatment: slight forest-green gradient overlay on hero images so white text stays readable.
- Avatars: user photo, else initials on a role-tinted circle.
- Do not use photos of people without consent.
- Every image needs useful `alt` text, or empty `alt` if decorative.

## 10. Motion

- Short and functional: 150 to 200 ms ease-out for hover, menu open and focus.
- No parallax, autoplay carousels or looping animation.
- Respect `prefers-reduced-motion`: remove all non-essential transitions.

## 11. Accessibility

- Target WCAG 2.2 AA.
- Skip link on every page. Landmarks: header, nav, main, footer.
- Full keyboard support for the mega-menu, dialogs, tabs and the composer.
- Visible focus on every interactive element.
- Touch targets at least 44 by 44 px.
- Text resizes to 200 percent without loss.
- Forms: associated labels, error summary at top, error text next to fields.
- Support Bangla and English content in posts and profiles, with correct font fallbacks.

## 12. Performance and usability budgets

These come from the non-functional requirements in the project proposal.

- Largest Contentful Paint under 2.5 s on a mid-range phone on 4G.
- Hero image under 200 KB (modern format, responsive sizes).
- Feed returns the first 10 posts, then 10 per "Load more".
- Pages must work with JavaScript-light navigation (server-rendered public pages).
- A new user must reach "first post" or "first connection request" in under 5 minutes.

## 13. Content rules

- Sentence case for headings and buttons ("Find an alumnus", not "Find An Alumnus").
- Use "alumni" for the group and "alumnus" or "alumna" for individuals, or "alum" where space is tight.
- Dates: 12 March 2027. Times: 5:00 PM (Bangladesh time, BST/UTC+6) with the time zone stated on events.
- Never write "click here". Links describe their destination.

## 14. Responsive behavior

| Component | Desktop | Tablet | Mobile |
|---|---|---|---|
| Header menu | Mega-menu | Mega-menu, narrower | Drawer with accordion |
| Hero | 560 px tall, two buttons side by side | 480 px | Auto height, buttons stacked |
| Card grids | 3 columns | 2 columns | 1 column |
| App layout | 3 columns | 2 columns | 1 column plus bottom tab bar |
| Referral table | Table | Table | Stacked cards |

## 15. Implementation notes

- Build tokens as CSS custom properties (see `:root` in `design.html`).
- Suggested stack is left to the team. The design needs no specific framework.
- Keep one shared card component and one shared role-tag component. They appear on nearly every page.
