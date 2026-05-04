# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a single-file Japanese countdown timer web app (`timer.html`). No build tools, no dependencies, no package manager — open the file directly in a browser.

## Architecture

Everything lives in `timer.html` as a self-contained file:

- **CSS** (in `<style>`): dark-theme UI with a pulse animation when the timer hits zero
- **HTML**: display div, minute/second number inputs, Start and Reset buttons, a hidden `<audio>` element
- **JavaScript** (inline `<script>`): vanilla JS with three global state variables (`remaining`, `interval`, `running`)

### Key logic

- `toggleTimer()` — starts or pauses; reads inputs only on the first start (`remaining === 0`)
- `resetTimer()` — clears interval, resets all state
- `playBeep()` — synthesizes three short 880 Hz beeps via the Web Audio API (`AudioContext`), no audio file needed
- `fmt(s)` — formats seconds to `MM:SS`

The `.display.alert` class triggers the red pulse animation on timeout.
