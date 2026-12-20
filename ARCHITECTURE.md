# SquadStreak — Architecture & Free-Tier Scaling Plan

Goal: a public group-challenge tracker that stays **free to run at 1,000+ daily active users** without crashing. Users create challenges (Gym, No-Junk, No-Smoke…), set the points and the tenure, log daily, compete on weekly/monthly leaderboards, and place text-based prize bets.

Forked from `bros-tracker` @ f9f4b9b. We reuse the **UI and the scoring engine**; we replace the **data layer**, because the old one cannot scale (see below).

---

## 1. The real bottleneck (and why it won't actually crash)

Static hosting never "crashes" under load — it's just files on a CDN, effectively infinite. **The only thing that can hit a wall is the database**, and it fails by hitting free-tier *quotas* (requests/day), not by falling over.

Two facts make this very achievable on free tier:

- **SquadStreak is many small groups, not one giant crowd.** "1,000 users" = hundreds of small challenges of ~3–20 friends each. A leaderboard read only touches one group's members, never all 1,000 people. This is naturally cheap.
- **The old app's fatal flaw is avoidable.** bros-tracker recomputes every score from each member's *entire* history on every screen load. At 1,000 users that would blow any free tier instantly. We fix it with one rule ↓.

### The one rule that keeps us free at scale
**Store standings pre-aggregated; never recompute from raw logs on read.**

- Each member in a challenge has a tiny `standings` record: `{ totalPoints, weekPoints, monthPoints, gymStreak, goodDayStreak, lastUpdated }`.
- When someone logs, we **incrementally update** their standings (one small write).
- A leaderboard view = **read one small standings list for that group** (not all logs). 1 read, not N.
- Raw daily logs are still stored (history/audit) but are **never read to build a leaderboard**.

This single decision is the difference between "free forever" and "quota exceeded by lunch."

---

## 2. What RTDB can't do (why we're changing the DB)

The current stack is Firebase **Realtime Database**, free tier:
- **100 simultaneous connections** — a hard cap. 1,000+ concurrent users is impossible. ❌
- 10 GB/month egress — naive leaderboard reads would burn it fast.

So RTDB is out at this scale regardless. A data-layer rewrite is unavoidable — but the UI and scoring rules carry over.

---

## 3. Recommended free stack

| Layer | Choice | Why / Free limit |
|---|---|---|
| **Frontend** | Static PWA on **Vercel** or **Cloudflare Pages** | Free, CDN-served, scales infinitely. You already use Vercel. |
| **Auth** | Supabase Auth (email + Google) | Free at this scale; social login = frictionless onboarding. |
| **Database** | **Supabase (Postgres)** | 500 MB (we use a few MB), **unmetered reads** (no per-read charge like Firestore), SQL leaderboards, Row-Level Security for multi-tenant safety. |
| **Scheduled jobs** | Supabase `pg_cron` | Settle weekly/monthly winners + prize bets automatically, free. |
| **Realtime** | Supabase Realtime, **per challenge only** | Subscribe to a group's standings (small), never a global feed. |
| **Caching** | Client `localStorage` + stale-while-revalidate | Don't refetch on every tab switch; cuts DB hits hard. |

### Why Supabase over the alternatives
- **vs Firestore:** Firestore's free tier meters **20k writes/day** — at 1,000 users × ~20 logs that's your ceiling on day one, forcing the paid plan. Supabase isn't metered per-write, and SQL makes weekly/monthly/bet logic one query instead of manual aggregation.
- **vs Cloudflare D1:** D1 has even bigger free limits but needs you to hand-build an API + auth layer. More plumbing than a solo launch needs. Keep as the "if we outgrow Supabase free" option.

**Watch-items (all non-issues here):** Supabase free projects pause after ~1 week of *zero* traffic (we'll have daily traffic); 500 MB cap (our rows are tiny — challenges, members, logs, standings).

---

## 4. Data model (multi-tenant, Postgres)

```
profiles      (id=auth uid, display_name, avatar, created_at)
challenges    (id, name, owner_id, type, start_date, end_date,
               tenure 'weekly|monthly|custom', rules_json, invite_code, is_public)
members       (challenge_id, user_id, role 'owner|member', joined_at)  -- PK (challenge_id,user_id)
logs          (id, challenge_id, user_id, date, payload_json, created_at)  -- raw history
standings     (challenge_id, user_id, total_points, week_points, month_points,
               streaks_json, updated_at)  -- the pre-aggregated leaderboard source
periods       (id, challenge_id, kind 'week|month', start, end, winner_id, settled)  -- leaderboard wins
bets          (id, challenge_id, period_id, text, stakeholders_json, status, settled_at)  -- prize bets (text)
```

Leaderboard = `SELECT * FROM standings WHERE challenge_id=? ORDER BY week_points DESC`. Cheap, indexed, one query.

### Security (non-negotiable before public)
Row-Level Security: a user can read/write rows only for challenges they're a member of; only the owner edits challenge settings; logs are writable only by their own author. This replaces the old "world-open test mode" rules.

---

## 5. Features → what each needs (all free-tier friendly)

- **Create challenge / set points & tenure** → one `challenges` row + `rules_json`. Scoring engine reused from bros-tracker, made config-driven (no hardcoded Gym +10 etc.).
- **Join by invite code** → public read of a challenge by `invite_code`, then insert into `members`.
- **Daily log** → insert `logs` row + incremental `standings` update (the scaling rule).
- **Weekly / monthly leaderboard wins** → `pg_cron` job at period end snapshots the winner into `periods`. Free, automatic.
- **Prize bets (text)** → `bets` rows, settled when their period closes. Text-only = **no media storage/bandwidth cost** (keep it that way for v1).
- **Abuse control (public app)** → RLS + server-side validation of log payloads; basic per-user write sanity checks.

---

## 6. Capacity sanity check (≈1,000 DAU)

- Writes: ~1,000 users × ~10–20 logs/day ≈ 10k–20k writes/day → trivial for Postgres, unmetered on Supabase.
- Reads: leaderboard reads hit one small `standings` list + client cache → well within free limits.
- Storage: tiny JSON rows → single-digit MB for months.

**Verdict: comfortably free at 1,000+ DAU.** The moment we'd outgrow it (10k+ heavy users), the escape hatch is Supabase Pro (~$25/mo) or the Cloudflare D1 stack — no re-architecture needed, because the aggregation design already does the hard part.

---

## 7. Backend: Supabase (decided)
Postgres + Auth + Realtime + `pg_cron`, on the free tier. Data model and scaling rule above are built for it.

---

## 8. Photo proof & monthly recaps (the #1 budget risk)

Photos are what actually blows a free tier — raw uploads plus everyone viewing them. **Rule: never store or serve raw photos.** There are two *different* needs with two *different* homes:

### A) Photo proof — others must see it (challenge toggles "photo required")
A pic only your own device holds is not proof — the squad can't verify it. So shared storage is needed, but kept cheap:
- **Compress on-device before upload** → ~720px WebP (~40–70 KB), never the raw 2–4 MB photo. 10–40× smaller.
- **Auto-expire.** Proof is transient — it matters in the moment, not forever. A cron job deletes proof images after the period (e.g. 14–30 days), so storage stays flat instead of growing.
- **Where:** start on **Supabase Storage** (1 GB / 5 GB egress — fine with small+expiring thumbnails at launch). If views grow, move blobs to **Cloudflare R2** (10 GB free and **zero egress fees** — the key win when many people view images); Supabase keeps only the URL.
- **Privacy:** signed URLs + RLS so only challenge members see a member's proof.

### B) Personal recap — only you see it (the "1-month gym recap" montage)
This is the perfect job for **on-device** storage, and it costs the DB nothing:
- Keep full-res copies in the logger's own browser (**IndexedDB**).
- Generate the recap **client-side** (collage / reel) from those local photos; the user exports/shares the finished file.
- Trade-off: device-only isn't backed up (clearing the browser loses it) — offer an optional user-controlled "save recap" export.

**Net:** mandatory-photo proof → small, expiring, shared thumbnail (cheap). Monthly recap → full-res, on-device, free. Don't conflate the two.
