# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev presentation project for a talk titled "Andromeda - Opinionated Micro-services That Scale at a Bank". Slidev is a presentation framework built on Vue.js that uses Markdown for slide content.

## Commands

```bash
# Install dependencies
pnpm install

# Start development server (opens browser automatically)
pnpm dev

# Build for production
pnpm build

# Export slides to PDF
pnpm export
```

## Architecture

### Slide Content
- `slides.md` - Main presentation file containing all slides in Markdown format with YAML frontmatter for per-slide configuration

### Custom Components
- `components/Badge.vue` - Reusable badge/shield component with color variants (red, green, gray, yellow, blue, or custom hex), sizes (sm, md, lg), and star ratings
- `components/DeploymentCounter.vue` - Animated counter that syncs with the space travel background speed via `window.__spaceInstance`, used for dramatic number reveals
- `components/LaunchCountdown.vue` - Real-time countdown timer to a target datetime, accelerates space travel animation as launch approaches
- `components/AudioPlaylist.vue` - Fixed-position audio player with playlist support, auto-advances tracks

### Visual Effects
- `global-bottom.vue` - Global component providing:
  - **Glow effect**: Animated blurred polygon backgrounds with customizable hue, opacity, seed, and distribution
  - **Space travel animation**: Star-field animation using the `space-travel` package. Exposed globally via `window.__spaceInstance` for dynamic control from components

### Slide Frontmatter Options
Key custom properties for slides:
- `glowSeed` - Seed for deterministic glow polygon generation
- `glowHue` - Hue rotation for glow effect (default: 0)
- `glowOpacity` - Opacity of glow polygons (default: 0.4)
- `glow` - Distribution: 'full', 'top', 'bottom', 'left', 'right', 'center', 'topmost', 'xcenter', 'ycenter', or combinations like 'top-left', 'bottom-right'
- `spaceTravel` - Enable/disable space animation (boolean)
- `spaceThrottle` - Speed of space animation (0-1, default: 0.5)
- `spaceOpacity` - Opacity of space animation (0-1, default: 0.8)

### Global Space Instance
Components can control the space travel animation via `window.__spaceInstance`:
- `__spaceInstance.throttle` - Set speed (0-1)
- `__spaceInstance.pause()` / `__spaceInstance.resume()` - Control playback

### Static Assets
- `public/` - Images, videos, and SVG files used in the presentation

## Technology Stack
- **Slidev** - Vue-based presentation framework
- **Vue 3** - Component framework
- **UnoCSS** - Atomic CSS (enabled via `css: unocss` in frontmatter)
- **Iconify** - Icon sets (carbon, ri, logos, uim)
- **pnpm** - Package manager (required due to `.npmrc` configuration)
