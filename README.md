# jbook 🪑⚡

*Hot desk, cold automation.*

**A fun little automation project that books my preferred seat in a hot-desking environment every day, so I don't have to wake up at 7am and quickly book my seat before its gone**

## How it works

- Every morning it logs in just before booking opens, and the moment it does, grabs my favourite seat.
- Seat taken? It works down a fallback list until one sticks.

## Setup

Add these under **Settings → Secrets and variables → Actions**.

**Secrets**

| Name | What |
|---|---|
| `SMARTEN_USER` | Login email |
| `SMARTEN_PASS` | Password |

**Variables**

| Name | Example | What |
|---|---|---|
| `SEAT_NUMBER` | `269` | Dream seat |
| `SEAT_FALLBACKS` | `272,277,268,266` | Plan B, C, D… in order |
| `DAYS_AHEAD` | `14` | How far ahead booking opens |
| `START_TIME_LABEL` | `09:45 AM` | Booking start |
| `END_TIME_LABEL` | `06:00 PM` | Booking end |
| `WAIT_BEFORE_BOOK` | `1` | Wait for release time (else book immediately) |
| `BOOK_AT_SGT` | `07:00:00` | Release time |

## Running

- **Daily:** the *Auto book seat* workflow. Use **one** trigger only; two runs at once log each other out.
- **Dry run:** Actions → *Auto book seat* → Run workflow → tick `dry_run`. Does everything except book.
- **Locally:** `npm run book`, with the setup values exported as env vars.

## Reading the logs

| Log line | Meaning |
|---|---|
| `Booked 6-269` 🎉 | Done, go back to bed |
| `Direct 6-269 failed` | Someone was faster; tried the next seat |
| `401 Invalid session` | Another run kicked this one out |
