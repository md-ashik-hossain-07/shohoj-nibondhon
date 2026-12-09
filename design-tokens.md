# BDRIS Redesign — Design Tokens / Spec Sheet (Phase 1)
For Figma transfer (Phase 6) and all screens. Approved-pending: Ashik review 2026-12-10.

## Colors
- Primary Green: #006A4E (বাংলাদেশের পতাকার সবুজ) — primary buttons, header accents, links
- Dark Green: #004D38 — headings, footer background
- Green Tint: #E6F4EA — section backgrounds, card hover, icon chips
- Accent Red: #F42A41 — শুধু ছোট accent / জরুরি নোটিশ (পতাকার লাল), never large areas
- Warning: bg #FFF8E1, border #FFC107, text #7A5C00
- Info Blue: #1565C0
- Success: #1E7E34
- Text Primary: #1A1A1A | Text Secondary: #5F6368
- Border: #DADCE0 | Page Background: #F8F9FA | Card: #FFFFFF

## Typography — Hind Siliguri (Bangla + Latin)
- H1: 32px / 44px, Bold (mobile 26px)
- H2: 24px / 34px, SemiBold
- H3 / Card title: 19px / 28px, SemiBold
- Body: 16px / 26px, Regular (min body size 16 — accessibility)
- Small/help: 14px / 22px
- Button: 16px SemiBold
- Numbers/fees may use Bengali digits in UI copy

## Shape & Spacing
- Card radius 16px, Button radius 12px, Input radius 12px, Chip radius 999px
- Spacing scale (8pt): 4, 8, 12, 16, 24, 32, 48
- Card padding 20px (mobile 16px), Section gap 32px
- Content max width 1200px, side padding 20px (mobile 16px)
- Shadow: 0 1px 3px rgba(0,0,0,.08) cards; hover 0 4px 14px rgba(0,106,78,.14)
- Min touch target: 48×48px

## Components
- Service Card: icon chip (48px, tint bg, SVG icon), title, 1-line plain description, bottom row: fee badge (chip) + time, whole card clickable, arrow
- Primary Button: Primary Green bg, white text, min-height 48px
- Secondary Button: white bg, green border+text
- Input: label above, help text below, example placeholder, 48px height, focus ring 3px rgba(0,106,78,.35)
- Step Tracker: numbered circles, done = filled green + check, current = ring, line connects
- Warning Card: amber, icon + bold title + 1-2 lines
- Status Tracker: vertical/horizontal steps with timestamps
- Accessibility Toolbar: A− / A / A+ font size, High Contrast toggle, সহজ মোড (Easy Mode) toggle — in header on every page

## Accessibility Rules (non-negotiable)
1. Body text ≥16px; contrast ≥4.5:1 for text
2. Never information by color alone — icon + text together
3. All info as real text, never inside images
4. CAPTCHA replaced by OTP / audio alternative in flows
5. Touch targets ≥48px; visible focus states
6. Bangla first, plain language; administrative term + simple meaning in brackets
7. Easy Mode: larger text (+2px), fewer items per screen, extra spacing
