# সহজ নিবন্ধন (Shohoj Nibondhon) — BDRIS Website Redesign

A citizen-first redesign of Bangladesh's **Birth & Death Registration** website
([bdris.gov.bd](https://bdris.gov.bd)), created for the **a2i UI Design Challenge 2026**
(challenge.gov.bd).

## Live preview

Enable GitHub Pages for this repository (Settings → Pages → Deploy from branch
`main`, folder `/ (root)`), then open:

**https://md-ashik-hossain-07.github.io/shohoj-nibondhon/**

Or simply open `index.html` in any browser — it links to every screen.

## The screens

| Screen | Desktop | Mobile |
| --- | --- | --- |
| Homepage | `homepage-desktop.html` | `homepage-mobile.html` |
| Birth Certificate Correction (inner page) | `correction-desktop.html` | `correction-mobile.html` |
| Login / Register (bonus) | `login-desktop.html` | `login-mobile.html` |

## Why this design

The redesign is based on a full UX audit of the live BDRIS websites
(`bdris.gov.bd`, `orgbdr.gov.bd`, `everify.bdris.gov.bd`) which found 24 problems,
including:

- An essentially empty homepage with no service cards, search, or status check
- **No correction page at all** — even though correction applications
  (101,396 on 02/02/2025) exceed new birth applications (94,765) in the site's
  own daily statistics
- No application status tracking anywhere
- Fees published only as scanned PDFs; a non-working English toggle
- Image-only CAPTCHAs with no audio/refresh — inaccessible to many citizens
- Services split across three disconnected domains

Key design responses: task-first service cards with fees shown upfront, a
homepage tracking card, a dedicated 4-step correction flow with a Bangla ⇄
English name-checking step (spelling mismatch is the top cause of corrections),
OTP instead of image CAPTCHA, HTML fee tables, and one unified site.

## Design system

- Flag green `#006A4E`, dark green `#004D38`, tint `#E6F4EA`, red accent `#F42A41`
- Font: **Hind Siliguri**; body text minimum 16px; contrast ≥ 4.5:1
- Touch targets ≥ 48×48px; accessibility toolbar (font size, High Contrast,
  Easy Mode); never colour alone — icon + text together
- Full token list in [`design-tokens.md`](design-tokens.md)

## Tech

Plain HTML + CSS (no build step) so the design can be reviewed like a real
website and later transferred to Figma for the official submission.

---

Designed by **Md Ashik Hossain** · Redesign concept — not an official government website.
