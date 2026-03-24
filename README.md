# Starfleet Chronometer — Stardate

**Live:** [stardate-eight.vercel.app](https://stardate-eight.vercel.app)

A real-time stardate clock built with a split-flap departure board aesthetic.

---

## What is a Stardate?

The term *stardate* was invented for the original *Star Trek* television series (1966–1969) as a way to make the show feel futuristic and placeless — a timestamp that wasn't tied to any specific Earth calendar or timezone. Creator Gene Roddenberry described them in the writers' guide as:

> "A stardate is a number with a decimal point. The first four digits indicate the year, the decimal point and the digit after it indicate the portion of the year."

In practice, the original series used stardates inconsistently. Numbers jumped around, went backwards between episodes, and bore no reliable mathematical relationship to real time. They were essentially narrative props. The writers were told to pick numbers that "sounded right" and avoid contradicting previous episodes where possible — a goal they achieved only intermittently.

*Star Trek: The Next Generation* (1987–1994) introduced a more systematic approach. TNG stardates were formatted as `4XYYY.Y`, where the leading `4` indicated the 24th century, `X` was the season number, and `YYY.Y` represented progress through the year. The premiere episode used stardate `41153.7`. This system was internally consistent within a season but still had no direct mathematical relationship to real-world time — it was designed to evoke precision, not achieve it.

---

## The "Modern" Fan Convention

After TNG popularised the format, fans and developers began constructing their own formulas to calculate a *real-world* stardate — a number that could be computed from the current date and that advanced continuously in real time.

The most widely adopted formula anchors the epoch to **January 1, 2000, 00:00:00 UTC** — the Y2K milestone — and treats each calendar year as exactly 1,000 stardate units:

```
Stardate = (Year − 2000) × 1000 + (Elapsed Days in Year / Total Days in Year) × 1000
```

This produces:

| Date | Stardate |
|------|----------|
| Jan 1, 2000 00:00:00 UTC | 0.0 |
| Jan 1, 2001 00:00:00 UTC | 1000.0 |
| Jan 1, 2026 00:00:00 UTC | 26000.0 |
| Aug 17, 1976 00:00:00 UTC | −23374.3 |

The appeal of this formula is its simplicity: it is easy to calculate by hand, produces numbers in a plausible TNG-adjacent range for near-future centuries, and the epoch (year 2000) is intuitive to a modern audience. It is the formula used on Memory Alpha's stardate calculator and has become the de facto internet standard for "what is the stardate today."

**It is not canonical.** The *Star Trek* franchise has never officially endorsed a real-world calculation method. Under TNG's internal system, the year 2026 would have a stardate somewhere around 103xxx — far beyond what this formula produces. The fan formula is a useful and elegant approximation, not a studio-sanctioned conversion.

---

## Why Not Anchor to 1972?

During development of this chronometer, we considered anchoring the epoch to **January 1, 1972** instead of 2000. The argument was that since we use UTC as our time reference, and since modern UTC — the version with leap seconds — was formally established on January 1, 1972 by the International Telecommunication Union, it would be philosophically consistent to set Stardate 0.0 at the birth of the timekeeping standard the formula depends on.

This argument has some appeal. It would make the year 1972 the natural zero point of "measured time" in our system, and it would make birth dates from 1972 onward positive numbers — a tidier result for most living people.

However, the argument is also self-undermining. If the logic is "anchor to the birth of the relevant standard," then:

- UTC in its *original* form was established **January 1, 1960** — so why not 1960?
- The 1972 revision introduced leap seconds — but the 2016 revision changed how leap seconds are announced, and future revisions may eliminate them entirely. Which revision is the "real" one?
- The Unix epoch is **January 1, 1970** — if we are building on top of computer time, shouldn't we anchor there?
- The Gregorian calendar reform was **October 15, 1582** — should the epoch be there?

Every proposed anchor has a counterargument. The choice of epoch is ultimately arbitrary. The year 2000 wins not because of logical necessity but because of cultural weight: it is the most legible, most memorable, and most widely adopted reference point for this particular formula.

The 1972 argument also has a practical flaw: under a 1972 epoch, today's stardate would be in the 54xxx range — which actually *contradicts* the TNG visual style more than the 2000-anchored 26xxx does.

We kept the epoch at **2000**.

---

## The Formula Used Here

```
Stardate = (Year − 2000) × 1000 + (Elapsed Milliseconds Since Jan 1 UTC / Total Milliseconds in Year) × 1000
```

All calculations are performed in **UTC**. Using local time would produce different stardates for observers in different timezones — defeating the purpose of a universal timestamp. The year boundary, elapsed time, and leap year determination all use UTC methods exclusively.

The fractional component is calculated at millisecond precision and displayed to varying levels:

| Display section | Precision | Example |
|----------------|-----------|---------|
| Main board (`XXXXX.X`) | 1 decimal place | `26226.1` |
| Sub board (`\| XXXX`) | 4 additional digits | `\| 1773` |
| Full precision | 6 decimal places | `26226.117734` |

One stardate unit equals exactly one calendar year divided by 1,000 — approximately **8 hours and 45 minutes** of real time. One decimal place on the main display advances roughly every **52 minutes**. The four sub-digits advance approximately every **3 seconds** at the rightmost position.

---

## Leap Years

Years divisible by 4 are leap years (366 days), except centuries unless also divisible by 400. 2000 and 2400 are leap years; 1900 and 2100 are not. The formula accounts for this: in a leap year, the denominator is 366 × 86,400,000 milliseconds rather than 365 × 86,400,000, ensuring the stardate advances uniformly regardless of year length.

---

## Your Birth Stardate

To calculate any historical or future stardate:

```
1. Determine the UTC year, and whether it is a leap year.
2. Calculate milliseconds elapsed since Jan 1 00:00:00 UTC of that year.
3. Divide by total milliseconds in that year (365 or 366 × 86,400,000).
4. Multiply by 1,000.
5. Add (Year − 2000) × 1000.
```

**Example — August 17, 1976:**

```
Year:            1976  (leap year, 366 days)
Elapsed days:    229.0  (Jan 1 to Aug 17)
Fraction:        229 / 366 = 0.62568
Fraction × 1000: 625.68
Whole part:      (1976 − 2000) × 1000 = −24000
Stardate:        −24000 + 625.68 = −23374.3
```

---

## Technical Notes

- **Language:** Vanilla HTML, CSS, JavaScript — no dependencies, no build step
- **Audio:** Web Audio API, synthesised mechanical clack using band-limited noise bursts
- **Animation:** CSS `rotateX` transform on the top-half flap panel, triggered per digit
- **Fonts:** [Orbitron](https://fonts.google.com/specimen/Orbitron) (display), [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) (digits)
- **Random refresh:** Each page session schedules a full board spin at a random interval between 30 seconds and 10 minutes, simulating a live departure board update cycle

---

*"Captain's log, stardate 26226.1. We have successfully converted the ship's chronometer to the fan-convention UTC epoch."*
