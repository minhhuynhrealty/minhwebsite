# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A static single-page marketing website for Zarklow AI — an AI consulting company. The entire site lives in `index.html` with no build tooling, no framework, and no backend. The video asset (`Building Video.mp4`) must remain in the same directory as `index.html`.

## Running Locally

Open `index.html` directly in a browser. No server, no build step, no npm install.

## Architecture

Everything — HTML, CSS, and JS — is in a single `index.html` file. Key design patterns:

- **CSS custom properties** defined in `:root` drive the entire color system (`--bg`, `--blue`, `--amber`, etc.)
- **Scroll animations** use the Intersection Observer API: elements get a `.reveal` class added on scroll; stagger timing uses `reveal-delay-1` through `reveal-delay-4` utility classes
- **Dual-video crossfade loop**: two `<video>` elements crossfade with JS-managed opacity to create a seamless background loop; the overlap window is ~0.8s before `video.duration`
- **Form handling** is client-side only — submission hides the form and shows a success state; no data is sent anywhere
- **Responsive breakpoints** at 900px and 600px via media queries

## Sections (in order)

1. Fixed navigation with CTA
2. Hero — dual-video background, scroll indicator
3. Mission — reveal-animated value props
4. Services — 4-card grid
5. Process — 4-step flow with animated connecting line
6. Audit CTA — lead gen form
7. Footer

## Skill Files

`.claude/SKILL.md` and `.claude/seedance-loop-prompt/example-prompts.md` define a Claude Code skill for generating Seedance 2 video loop prompts. These are unrelated to the website itself and are used for video asset creation workflows.
