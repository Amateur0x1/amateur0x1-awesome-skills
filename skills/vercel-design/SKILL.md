# Vercel Geist Design System

Vercel's Geist design system reference for building consistent, minimal, high-contrast interfaces. Includes complete design tokens (colors, typography, spacing, components) for both Light and Dark themes, with sRGB hex and Display P3 (oklch) color values.

## Files

- `design.md` — Light theme: colors, typography, spacing, components, layout, elevation, motion, and content guidelines.
- `design.dark.md` — Dark theme: same token structure with dark-adapted values.

## When to Use

Use this skill when building UI that follows Vercel's Geist design language, or when you need a well-structured design token reference for a minimal, developer-focused aesthetic. The files serve as context for AI-assisted code generation — load the appropriate theme file to get accurate color values, typography specs, spacing scales, and component definitions.

## Quick Reference

- **Font**: Geist Sans (UI/prose), Geist Mono (code/data)
- **Spacing base**: 4px scale (4, 8, 12, 16, 24, 32, 40, 64, 96px)
- **Radii**: 6px (controls), 12px (menus/modals), 16px (fullscreen), 9999px (pills)
- **Breakpoints**: sm 401px, md 601px, lg 961px, xl 1200px, 2xl 1400px
- **Color scales**: 100–1000 per hue, encoding intent (100=bg, 400=border, 700=fill, 1000=text)
