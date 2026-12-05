---
version: alpha
name: Rizz Flow
description: Talk, pick a vibe, send. A quiet Mac utility with one loud color.
colors:
  primary: "#CC3A20"
  light:
    background: "#FFFFFF"
    surface: "#F6F6F7"
    text: "#1B1B1F"
    text-muted: "#76767A"
    line: "#E6E6E8"
    accent: "#CC3A20"
    on-accent: "#FFFFFF"
    success: "#2F7D5B"
    warning: "#B45309"
    error: "#B42318"
  dark:
    background: "#111113"
    surface: "#1B1B1E"
    text: "#E6E6E9"
    text-muted: "#9A9AA0"
    line: "#2A2A2E"
    accent: "#FF7A5C"
    on-accent: "#111113"
    success: "#86C9A4"
    warning: "#FBBF24"
    error: "#F87171"
  brand:
    coral: "#FF5A3C"
    ink: "#111113"
typography:
  display:
    fontFamily: SF Pro Rounded
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  title:
    fontFamily: SF Pro Text
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: SF Pro Text
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: SF Pro Text
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.3
  key:
    fontFamily: SF Mono
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.2
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 40px
rounded:
  sm: 6px
  md: 8px
  lg: 12px
  pill: 999px
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  style-flash:
    duration: 1200ms
    delay: 0ms
    timingFunction: ease-out
components:
  button-primary:
    backgroundColor: "{colors.light.accent}"
    textColor: "{colors.light.on-accent}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    height: 30px
    padding: 12px
  button-secondary:
    backgroundColor: "{colors.light.background}"
    textColor: "{colors.light.text}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    height: 30px
    padding: 12px
  input:
    backgroundColor: "{colors.light.background}"
    textColor: "{colors.light.text}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    height: 30px
    padding: 10px
  style-row:
    backgroundColor: "{colors.light.background}"
    textColor: "{colors.light.text}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: 40px
    padding: 12px
  style-row-selected:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.accent}"
    typography: "{typography.title}"
    rounded: "{rounded.md}"
  recording-pill:
    backgroundColor: "{colors.brand.ink}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    height: 40px
    width: 172px
  keycap:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.text}"
    typography: "{typography.key}"
    rounded: "{rounded.sm}"
    padding: 6px
---

# Rizz Flow

## Overview

Rizz Flow turns what you say into the message you meant to send, in the tone you pick. It is a utility you use fifty times a day, so it stays out of the way: a settings window that reads like Apple Notes or Linear, and a small black pill at the bottom of the screen while you talk.

The personality lives in two places only: the coral accent and the words. The style names (Gen Z, Mom Text, Corporate Speak) and the rewrites carry the humor; the chrome never jokes.

Rizz Flow is a playful nod to Wispr Flow, so it must never look like it. Wispr Flow is editorial and calm: cream paper, serif headlines, lavender and deep teal. Rizz Flow is the opposite on purpose: pure white or near black, system sans-serif, and one hot coral.

## Colors

Mostly neutral, with one accent used sparingly.

- **Coral (#FF5A3C):** The brand color. App icon, the recording waveform, the style name that flashes in the pill. Never used for small text on white, where it is too light to read.
- **Deep Coral (#CC3A20):** The accent in light mode, for the primary button, links, the selected style and focus rings. Passes WCAG AA for text on white and white text on it.
- **Soft Coral (#FF7A5C):** The accent in dark mode, with near-black text on it.
- **Ink (#111113) and White:** Backgrounds. The recording pill is always Ink, in both themes, so it reads the same over any app.
- **Greys:** Muted text, lines and the light surface fill. Hierarchy comes from these greys, not from more colors.
- **Status colors** (moss green, amber, red) appear only for status: success, warnings and errors.

No gradients, no purple, no teal, no cream.

## Typography

System fonts only, so the app feels native and ships nothing extra.

- **SF Pro Rounded** for the few large display titles in onboarding. The rounded shapes are the one soft touch.
- **SF Pro Text** for everything in settings: 15px semibold titles, 13px body, 12px labels.
- **SF Mono** for keycaps such as Control and Option.

Sentence case everywhere. No serif fonts: serifs belong to Wispr Flow's look.

## Layout

Settings is a single centered column, at most 768px wide, with groups of rows like macOS System Settings. Spacing follows a 4px base: 8px inside controls, 12–16px between rows, 24px between groups, 40px at the bottom of a page.

One thing per row: a title on the left, its control on the right. Descriptions hide behind a tooltip instead of sitting under the title.

## Elevation & Depth

Flat. Groups are separated by 1px lines and the light surface fill, not shadows. The only shadow belongs to the recording pill, which floats over other apps and needs a soft drop shadow and a 1px light ring to stand out on both light and dark windows.

## Shapes

Small, consistent corners: 6px for buttons, inputs and keycaps, 8px for rows and menus, 12px for cards and panels. The recording pill and toggles are fully round.

## Motion & Micro-interaction

Quick and quiet. State changes take 120ms; panels enter in 200ms and leave in 150ms. When the user switches style mid-dictation, the new style name flashes in the pill for 1.2 seconds, then the waveform returns. Respect Reduce Motion: fade instead of scale or slide.

## Voice & Content Strategy

- Plain words, short labels, sentence case: "Switch style", not "Cycle Through Available Styles".
- No helper text under settings. If something needs explaining, put it in a tooltip or leave it out.
- Name keys the way the Mac does: Control, Option, Command.
- Humor goes in style names, the README and launch posts, never in error messages. Errors say what happened and what to do.

## Components

- **Primary button:** Deep Coral fill, white label, 30px tall. At most one per screen.
- **Secondary button:** White fill, 1px line, dark label.
- **Input and dropdown:** 30px tall, transparent, 1px line that turns Deep Coral on focus.
- **Style row:** One row per style in the Styles list, with a drag handle, the name and an eye icon to hide it from the shortcut. The selected style shows its name in Deep Coral on the light surface.
- **Recording pill:** Ink, fully round, 40px tall, centered at the bottom of the screen. Shows a coral waveform while listening, the style name when it changes, and a short status while rewriting.
- **Keycap:** SF Mono on the light surface with a 1px line, for shortcuts like Control + Option.

## Do's and Don'ts

- Do keep coral to one or two elements per screen.
- Do test every screen in light and dark mode.
- Do keep the recording pill the same size and position in every state, so it never jumps.
- Don't use Wispr Flow's look: no cream backgrounds, serif headlines, lavender buttons or teal panels, and never their logo.
- Don't add helper text, badges or secondary labels to settings rows.
- Don't put coral text on white at body size; use Deep Coral.
- Don't add a second accent color.
