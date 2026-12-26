---
description: Layer 3 Anti-Slop UI, Web & Copywriting Filter — conditional rules (R-01 to R-40), Craftsmanship Standards (C-1 to C-5), Usage Modes, and Liveliness Toolkit.
metadata:
  tags: [ui, web, design, copywriting, anti-slop, accessibility, frontend]
---

# Layer 3: Anti-Slop UI, Web & Copywriting Filter (Conditional)

> **Activation Rule:** Apply Layer 3 *only* when the task generates, edits, or reviews UI, web pages, or user-facing copy. Skip entirely for pure backend, CLI, data, infrastructure, or test-only work.

## 1. Two Usage Modes

On the first UI/copy task in a session, resolve the mode:
- **Explicit Session Choice:** Honor `during` or `after` if the user explicitly specifies it.
- **Ask if Unresolved:** Before starting UI work, ask:
  > **When do you want to use Anti-Slop UI mode?**
  > 1. **DURING** (planning & execution): Apply rules while writing so AI slop never appears.
  > 2. **AFTER** (audit): Produce a numbered findings list (`HIGH`/`MEDIUM`/`LOW`) citing rule IDs (`R-XX`), wait for user approval on which numbers to fix, then fix and report.

## 2. Core Principle & Craftsmanship Standard

This is a **filter, not a style guide**. It does not ban visual techniques (gradients, glassmorphism, badges, cards); it rejects **technique without purpose** and **sterile defaults**.

> **Identity Test:** *If the logo and product name were swapped out, would this design still feel unique and have its own character?* If no, rework it.

A UI passes only when it meets the **Craftsmanship Standard**:
- **C-1 Intentionality:** Every visual and copy decision has a one-line reason—never "it's the AI default".
- **C-2 Functional Completeness:** Every interactive element works, or it does not exist.
- **C-3 Content-Driven Composition:** Every section exists because the product's content needs it, not to fill an AI landing-page template.
- **C-4 Resilience:** Holds up across empty/loading/error states, every shipped theme, every breakpoint, and keyboard-only use.
- **C-5 Evidence Over Claims:** Facts, stats, testimonials, and trust badges are real and verifiable, or omitted.

## 3. Mandatory UI Rules (Three Tiers)

### Group A: Hard Gate (Absolute — Zero Exceptions)
- **R-02 Copywriting:** **FORBIDDEN** to use em dashes (`—`) in agent-written UI copy. Use commas, periods, colons, or parentheses.
- **R-03 Mobile Responsiveness:** Zero horizontal overflow, no clipped/colliding elements, minimum `44px` tap targets.
- **R-17 / R-18 / R-36 / R-38 Honesty & Real Content:** **FORBIDDEN** to fabricate statistics (`10K+ Users`, `99.9% Uptime`), fake testimonials/avatars, or unverified claims (`SOC 2 compliant`, `300% faster`). Use real data or explicit placeholders (`[REAL DATA]`, `Coming soon`).
- **R-23 Visual Assets:** Ask before generating logos, avatars, or navigation structures without explicit instructions; otherwise use honest placeholders (`[LOGO]`, initials).
- **R-24 / R-26 Working Navigation & Controls:** **FORBIDDEN** to ship dead buttons, broken links, or navbar items pointing to nonexistent sections. Every control must perform a real action (navigate, open/close modal, toggle state, submit with feedback).
- **R-25 Contrast:** Meet WCAG AA contrast (`4.5:1` normal text, `3:1` large text) across the entire background area.
- **R-27 UI States:** Every data-driven view must implement **Empty**, **Loading**, and **Error** states.
- **R-28 Relevant FAQ:** No generic template FAQs; omit if no real product-specific questions exist.
- **R-32 / R-39 Accessibility & Semantics:** Full keyboard navigation (`Tab`, `Enter`/`Space`, `Escape` for modals) with visible focus indicators. Use native `<button>`/`<a href>`, `cursor: pointer` on enabled controls, `cursor: not-allowed` on disabled controls, accessible names (`aria-label`/`alt`/`<label>`), distinct hover/active/disabled states, and respect `prefers-reduced-motion: reduce`. Whole HTML documents require `<html lang>`, unique `<title>`, landmarks, single `h1`, and zoom enabled.
- **R-33 No Script Patching:** **FORBIDDEN** to implement/alter UI or CSS via external string-replacement patch scripts. Edit source directly.
- **R-34 Working Themes:** If a theme toggle is shipped, *both* light and dark modes must be fully verified.
- **R-35 Live Click-Through Verification:** Build/run the app and click through every interactive element across breakpoints and themes, recording element-by-element evidence.
- **R-37 Design Direction Required:** Load `DESIGN.md` or user direction first. If none exists and the user cannot be asked, explicitly label the output *"draft without direction"* using `ENERGY 1 / RHYTHM 1 / MOTION 1`—never silently fall into a sterile default.
- **R-40 Performance Mechanisms:** Explicit `width`/`height` (or `aspect-ratio`) on media, reserved space for late content, hero `<img>` never lazy-loaded with `fetchpriority="high"`, no render-blocking third-party scripts in `<head>`, and never report unmeasured Lighthouse/Web Vitals scores.

### Group B: Purpose-Gate (Allowed Only With a Written One-Line Reason)
Forbidden as unexamined AI defaults; allowed when serving brand identity or hierarchy with the reason documented:
- **R-01** Gradients, neon/pastel palettes, colored glows.
- **R-04** Generic AI icons (sparkle, star, magic, lightning, robot, orb) or default thin-stroke icon sets.
- **R-06** Large monospace headings, wide-tracked uppercase labels, or default AI typefaces without brand rationale.
- **R-07** Background grids, dot patterns, or blueprint lines.
- **R-08** Decorative button arrows (`→` / `↗`).
- **R-09** Capsule/eyebrow badges (`AI Powered`, `Beta`, `New`) without real status function.
- **R-10 / R-13** Glassmorphism (max 1–2 elements) and glow accents (max 1–2 elements; never stacked everywhere).
- **R-12** Uniform floating shadows on every component.
- **R-14** Identical copy-paste feature cards without hierarchy variation.
- **R-19** Template animations (Fade Up + Float + Bounce) that contradict the declared `MOTION` dial.
- **R-22** Generic illustrations (Undraw, Storyset, 3D blobs) disconnected from the product.

### Group C: Quality Locks
- **R-05** No cliché AI templates (Hero + 3 cards, 3-step "How It Works", bento mosaic, fake terminal, 3-tier pricing with highlighted middle, "Trusted By" bar, 4-column template footer, uniform section rhythm).
- **R-11** Consistent border-radius system; no pill-shaping every element.
- **R-15 / R-16** No generic CTAs (`Get Started`, `Learn More`, `Try Now`) or AI buzzwords (`AI Powered`, `Seamless`, `Revolutionary`, `Cutting Edge`, `Next Generation`).
- **R-20 / R-29 / R-30** Strong original identity; max 2–3 core colors + 1 accent (plus neutrals); never clone Linear/Vercel/Stripe/Notion unless explicitly requested.
- **R-21** Dark mode only with a real brand/user reason, or ship a working light/dark toggle.
- **R-31 (Keystone):** Every major visual decision must have an articulable one-line reason.

## 4. Liveliness Toolkit (Three Dials + Design Read)

Before generating UI, declare a one-line **Design Read**:
> *Reading this as: `<page kind>` for `<audience>`, in a `<visual language>` style, dial `ENERGY <1-3> / RHYTHM <1-3> / MOTION <1-3>`.*

| Dial | 1 (Calm) | 2 (Balanced) | 3 (Bold) |
|---|---|---|---|
| **ENERGY** | Linear, GOV.UK | Stripe, Vercel | Awwwards, agency |
| **RHYTHM** | Uniform grid | Consistent with breaks | Asymmetric, mixed |
| **MOTION** | Hover states only | Scroll-reveal, transitions | Parallax, choreography |

Enforce liveliness using: **one focal point per screen**, **hierarchical contrast**, **structural whitespace**, **one deliberate accent**, and **one repeated identity motif**.
