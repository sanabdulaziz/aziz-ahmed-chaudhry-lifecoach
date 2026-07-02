# Aziz Ahmed Chaudhry — Life Coach & Mentor

Interactive single-page website for Aziz Ahmed Chaudhry: Life Coach, Educationist and Assistant Professor. Covers mentorship, career/degree counselling, student motivation, mindset coaching and parenting guidance.

## Run it

No build step — just open [index.html](index.html) in any browser.

## Sections & interactive features

| Section | What it does |
|---|---|
| Hero | Typing-effect roles, animated counters, floating credential badges, gold starfield canvas |
| About | Journey timeline (UK master's → professions → professor → life coach) + core belief quote |
| Coaching | Six coaching-area cards (career, motivation, mindset, relationships, parenting, study skills) |
| **Degree Clarity Quiz** | 5-question interactive quiz with progress bar, scored verdict and personalised advice → CTA to book |
| **Daily Dose** | Quote generator (English + Urdu) with fade transitions |
| Content Hub | Tabbed hub — YouTube / TikTok / Instagram / Podcast — linking to his real profiles |
| Stories | Auto-rotating testimonial slider with dots |
| FAQ | Accordion |
| **Booking** | Full one-on-one booking flow: session type (Free Discovery 15 min / Mentorship 60 min / Parent Guidance 45 min) → date picker → time-slot chips → details → composes a ready-to-send booking email with live summary |

Also: scroll-progress bar, glow cursor, reveal-on-scroll animations, mobile burger nav, back-to-top button.

## Social links used

- YouTube: https://www.youtube.com/channel/UCBxT3rgGV7SkZo50uXIM9qw
- TikTok: https://www.tiktok.com/@lifecoachazizchaudhry
- Instagram: https://www.instagram.com/aziz.ahmed.chaudhry
- Facebook: https://www.facebook.com/azizahmedchaudhry/

> Note: external links open in the system browser. Inside the Claude preview panel, popups to external sites may be blocked — test by opening `index.html` directly in Chrome/Edge.

## Customising

- **Photo**: replace the `AAC` initials avatar in the hero (`.avatar`) with an `<img>` once a real photo is added to `assets/`.
- **Email**: booking form currently targets `contact@azizahmedchaudhry.com` — change in the `bookForm` handler at the bottom of `index.html`. A WhatsApp link (`https://wa.me/<number>`) can be swapped in instead.
- **Stats**: hero counters (`data-count`) are estimates — update with real numbers.
- **Colors**: edit CSS variables in `:root` (gold `--gold`, teal `--teal`, navy `--bg`).
