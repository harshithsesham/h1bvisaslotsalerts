# H1B Slot Alerts: source research and MVP plan

_Researched 10 December 2026. Member counts and policies change often, so re-check before relying on them._

## 1. The situation the app serves

- **Every H-1B and H-4 applicant now needs an in-person interview.** Dropbox (interview waiver) is gone for these categories, so "dropbox slot" chatter in older groups is stale. ([visarun.ai, Nov 2026](https://visarun.ai/blog/h1b-visa-stamping-appointments-in-india-2026))
- **Applicants must apply in their country of nationality or residence** (guidance updated July 2026), so third-country stamping is mostly off the table and India demand stays concentrated on the five Indian posts.
- **Slots appear irregularly and in small numbers.** Since the Dec 2025 social-media-vetting rescheduling, H-1B dates were pushed into 2027; openings since then have come as scattered cancellations, often one VAC (biometrics) slot at a time, mostly Chennai and Hyderabad. ([Business Standard](https://www.business-standard.com/immigration/h-1b-visa-holders-stranded-in-india-no-one-seems-concerned-say-experts-126032600735_1.html), [inkl](https://www.inkl.com/news/h-1b-stamping-slots-opening-at-random-for-indians-after-100-days-what-to-know))
- **Speed is the whole game.** A slot seen in a group is often gone in minutes; members tend to book first and post after. ([Blind thread](https://www.teamblind.com/post/how-to-check-h1b-dropbox-availability-for-each-city-in-india-vghb0mkq))
- **The Mission is hostile to automation on the booking portal.** US Mission India cancelled ~2,000 bot-made appointments in March 2025 and warns against agents and fixers. ([Scroll](https://scroll.in/latest/1080720))

## 2. Where the community chatter lives

| Source | Activity | How data could be read | Terms / legal | Signal quality |
|---|---|---|---|---|
| **Telegram slot groups** (e.g. `@h1b_slots`, ~15k members, H-1B/H-4/L-1/O-1 alerts only; sister groups for F-1 and B1/B2; others reported at 80k–100k+) | Highest. Real-time, around the clock during releases | Bot API only sees groups the bot is added to. Reading groups you don't own needs a user account via MTProto (Telethon/Pyrogram) | API ToS has no blanket scraping ban, but forbids AI training on Telegram data and acting on a user's behalf without consent. Heavy user-account automation risks bans. Ask group admins for permission where possible | Fast but noisy: lots of "any slots?" chatter, stale screenshots, and paid-agent scams posing as admins |
| **checkvisaslots.com** (extension, ~60k users, 4.3★ / 1.1k ratings, plus iOS/Android apps) | High | No public API. Data comes from users' screenshots of the official portal shared through the site | Their data; do not scrape | Good: it's grounded in screenshots of the real portal. **This is the main competitor.** |
| **Reddit** (r/h1b, r/usvisa, slot threads) | Medium; spikes when slots drop. Press now cites Reddit as the first place openings are reported | Official Data API, 100 QPM free for non-commercial use; new apps need Reddit approval (Responsible Builder Policy) and commercial use needs a separate deal | OK for a non-commercial MVP once approved | Slower than Telegram but higher quality, with longer first-hand reports |
| **Blind / Fishbowl** | Low–medium, mostly discussion | No API; logged-in | Scraping prohibited | Useful for sentiment, not alerts |
| **WhatsApp groups** | High but fragmented | No API for reading groups | Not viable | Skip |
| **Other alert tools** (Abroadly, VisaSentinel, SlotOwl, Notifi, VisaSlotWatch…) | Small (hundreds of users each) | They watch the portal from the user's own logged-in browser | Grey area with the portal | Shows the space is crowded but undifferentiated |
| **Official sources** (State Dept wait-time table, in.usembassy.gov notices) | Monthly / ad hoc | Public pages, safe to poll politely | Fine | Authoritative but not real-time; good for context and "bulk release" news |

## 3. Where the opening is

Existing tools either watch the portal (grey area, and crowded) or are raw firehose groups (noisy, scam-prone). The gap is **turning community chatter into a clean, trustworthy, filtered alert**:

1. Read the high-volume channels (Telegram first, Reddit second).
2. Use an LLM to extract structured sightings from free text and screenshots: visa type, post (Chennai, Hyderabad, Mumbai, New Delhi, Kolkata), slot kind (VAC/biometrics vs consular interview), dates seen, time observed.
3. Score confidence: corroboration across independent reporters within a few minutes, screenshot present, reporter history, and penalties for agent/payment language.
4. Push only what matches each user's filters, within seconds, and drop the "any slots?" noise.

Hard rules: **never log in to, automate, or book on the official portal**, never ask for users' portal credentials, and never sell or broker slots.

## 4. MVP (about 2–3 weeks of evenings)

**Scope:** H-1B/H-4 in India, the five posts, Telegram delivery only.

- **Ingest:** one Telethon user-session worker reading 3–5 public slot groups the operator has joined (ideally with admin consent). Reddit poller added in v1.1 once API approval lands.
- **Extract:** each message, plus OCR'd image text, goes to an LLM with a strict JSON schema. Messages that aren't sightings get dropped.
- **Cluster and score:** group sightings by (post, slot kind, date window) in a 10-minute window, score confidence, and suppress duplicates.
- **Deliver:** a Telegram bot (`/start`, pick visa type, posts, slot kind, minimum confidence). Alert format: "🟢 Hyderabad VAC, Jan 14–16 seen by 3 people in the last 4 min · Book on the official portal →".
- **Feedback loop:** "Got it / Gone / Fake" buttons on each alert, used to improve scoring and reporter reputation. Users can also report sightings to the bot directly, which builds a first-party data source over time.

**Out of scope for MVP:** mobile apps, payments, other countries, WhatsApp.

## 5. Architecture

```
Telegram groups ──► Ingest worker (Telethon) ─┐
Reddit (v1.1) ────► Reddit poller ────────────┤──► Queue ──► Extractor (LLM + OCR) ──► Sightings DB (Postgres)
User reports ─────► Bot "/report" ────────────┘                                            │
                                                                                         ▼
                                                        Scorer / clusterer ──► Alert fan-out ──► Telegram bot ──► users
                                                                                         ▲
                                                                       Feedback buttons ─┘
```

- **Stack:** Python (Telethon, python-telegram-bot, PRAW), Postgres, Redis (queue and dedupe), one small VM or Fly.io/Railway. Cost is mostly LLM tokens; a small model handles extraction, with a larger one only for ambiguous cases.
- **Data model:** `raw_messages`, `sightings` (post, visa, slot_kind, date_from, date_to, observed_at, source, reporter_hash, has_image, confidence), `clusters`, `subscribers` (filters), `alerts_sent`, `feedback`.
- **Privacy:** store reporter IDs hashed, keep raw text for 30 days only, and don't republish usernames.

## 6. Risks

- **Telegram account bans or group admins objecting.** Mitigate by reading only, at low rate, asking admins and offering them a cut or credit, and building the first-party `/report` channel early.
- **Telegram ToS 1.5 forbids AI training on Telegram data.** Use LLMs for inference only and never fine-tune on the data.
- **Accuracy:** wrong alerts burn trust quickly, so show confidence and corroboration count and keep feedback visible.
- **Scams:** filter messages mentioning payment, agents, or "guaranteed" dates, and never surface them.
- **Policy shifts** (dropbox return, new rules): keep visa-type and post lists configurable, and add an official-notice watcher.
- **Competition from checkvisaslots:** differentiate on speed, noise filtering, and Telegram-native delivery rather than portal screenshots.

## 7. Open decisions for Harshith

1. Free hobby project or paid product later? This decides whether the Reddit commercial terms matter.
2. Do you want to approach Telegram group admins for partnership, or read quietly at first?
3. India H-1B only to start, or include F-1 and B1/B2? Their groups are larger and could help with growth.
