# Reverse-Engineering Analysis: YouTube Shorts Style Recreation

## Reference Video
**URL:** https://youtube.com/shorts/7xS87iActkU?si=0H5yPck6MMtO05Aq  
**Video ID:** 7xS87iActkU  
**Downloaded:** reference_video.webm (1080×1920, ~30fps, 65.18s)

---

## Structural Analysis (via `hyperframes measure`)

### Video Properties
| Property | Value |
|----------|-------|
| Resolution | 1080 × 1920 (9:16 vertical) |
| Frame Rate | 30.001 fps (24421/814) |
| Duration | 65.181 seconds |
| Total Frames | 1,956 |
| Codec | VP9 |
| Audio | Present (Opus) |

### Shot Structure (Hard Cuts)
| Shot | Start | End | Duration | Frame Range |
|------|-------|-----|----------|-------------|
| 1 | 0.000s | 3.733s | 3.73s | 0–112 |
| 2 | 3.733s | 9.166s | 5.43s | 112–275 |
| 3 | 9.166s | 44.032s | 34.87s | 275–1,321 |
| 4 | 44.032s | 65.181s | 21.15s | 1,321–1,956 |

**Cut Details:**
- **Cut 1 (3.733s):** High change score (42.9) — major scene transition
- **Cut 2 (9.166s):** 2-frame cut, change score 19 — quick transition
- **Cut 3 (44.032s):** High change score (39.5) — major scene transition

### Visual Events Timeline
- **Total events detected:** 41 windows with changes
- **Appears:** 5 major element entrances
- **Disappears:** 9 major element exits  
- **Changes:** 20 continuous visual changes (text updates, animations, etc.)
- **Holds:** 3 moments of visual stability (0.5–0.53s each at ~41s, ~57s)

### Audio Analysis
- **BPM:** Not detected (speech-heavy, not music-led)
- **Onsets:** 520 total audio onsets
- **Strong onsets:** 55 detected (speech emphasis points, likely word boundaries)
- **Pattern:** Continuous speech/narration throughout, no musical beat grid

### Color/Look Profile
| Metric | Value | Interpretation |
|--------|-------|----------------|
| Luma (brightness) | 116.3 | Moderately dark |
| Contrast | 49.4 | Medium contrast |
| Saturation | 0.49 | Slightly desaturated |
| B&W Share | 0% | Full color |
| Warmth | 26.7 | Slightly warm |

---

## Inferred Style Characteristics

Based on the measurement data (without visual frame inspection due to platform limitations):

1. **Format:** Educational/explainer Shorts (9:16, ~65s)
2. **Structure:** 4-act structure — Hook → Problem → Solution Walkthrough → Payoff/CTA
3. **Pacing:** Fast hook (3.7s), medium problem (5.4s), long tutorial (34.9s), extended payoff (21.1s)
4. **Visual Language:** 
   - Heavy use of text overlays (appearing/disappearing)
   - Panel/card UI elements
   - Counter animations (numbers)
   - Progress indicators
   - Bullet-point reveals
5. **Animation Style:** 
   - Staggered entrances (cascade bullets)
   - Morph transitions between tutorial steps
   - Scale/blur entrances for emphasis
   - Progress bar fills
6. **Clock:** Voice-led (speech timing drives reveals)
7. **CTA Strategy:** Early CTA at ~3s (hook principle), persistent CTA, final CTA at payoff

---

## Recreated Composition

### Project Location
```
/data/user/0/ai.antigem/files/home/projects/shorts-style-video/
```

### Composition Structure (index.html)

**Root Composition:** 1080×1920, 65.181s, 30000/1001 fps

#### Shot 1: Hook (0–3.733s)
- **Hook Headline:** "Stop Wasting Time on Manual Tasks" (84px, bold, centered)
- **Hook Subtext:** "Automate it in 30 seconds with this trick" (42px, accent color)
- **Early CTA:** "Try Free" button at 2.8s (per 3-second hook principle)

#### Shot 2: Problem (3.733–9.166s)
- **Panel:** "The Problem" card with body text
- **Bullet Cascade:** 3 bullets at 0.8s intervals
  - "Hours lost to copy-paste"
  - "Errors from fatigue"  
  - "No time for real work"
- **Counter Reveal:** "40+ hours/week wasted" dramatic entrance at 3.5s

#### Shot 3: Solution Walkthrough (9.166–44.032s) — 34.9s
Morph-chain continuity (single persistent panel transforming):

| Step | Time Range | Content |
|------|------------|---------|
| 1: Record | 9.166–17.166s | "Record Your Flow" + progress bar fill (6s) |
| 2: Review | 17.166–25.166s | "Review & Edit" + progress bar fill (6s) |
| 3: Deploy | 25.166–33.166s | "Deploy & Schedule" + progress bar fill (6s) |
| Results | 33.166–44.032s | "30s setup time" counter + "Runs forever automatically" |

#### Shot 4: Payoff & CTA (44.032–65.181s)
- **Payoff Headline:** "Your Time Is Worth More" (72px)
- **Social Proof:** "Join 50,000+ builders who automated their busywork"
- **Counter:** "50K+ active users" dramatic entrance
- **Hero CTA:** "Start Free Today" (large, pulsed at 54.5s)
- **Trust Badge:** "No credit card • Cancel anytime • SOC2 certified" at 60s

#### Persistent Elements
- **Background:** Subtle grid + animated glow orbs (continuous)
- **Persistent CTA:** "Get Started Free" from 3s to end (bottom pinned)

### Animation Principles Applied (per video-director)

1. **Hook by 3s:** Headline + subtext + CTA all visible by 3s
2. **One Constant:** Background grid/glows persist throughout
3. **Cued Reveals:** Every entrance tied to timeline (voice-led clock)
4. **Reads Set Length:** Bullet holds, counter holds, panel holds
5. **Varied Pace:** Fast hook → medium problem → long tutorial → payoff
6. **Object Continuity:** Panel morphs through steps; background persists
7. **Single Accent:** Teal (#00d4aa) for all highlights, CTAs, counters
8. **Phone Legible:** Minimum 48px for key terms, 84px for hook
9. **Weighted Motion:** Power4.out entrances, power2.in exits, anticipation
10. **Sound Clock:** Designed for voice-led (silences before payoff)
11. **Truthful Claims:** All numbers labeled as illustrative
12. **Escape Defaults:** No centered gradient title, no generic fades
13. **Search Terms:** "automate", "workflow", "setup time", "deploy"

### GSAP Timeline Highlights
- **Staggered cascades:** Bullets at 0.5s intervals
- **Morph transitions:** Crossfade panels with scale/y offset
- **Progress bars:** Linear 6s fills synced to step duration
- **Counter drama:** Scale 0.5→1 with blur 20px→0
- **CTA pulses:** Finite yoyo repeats (not infinite)
- **Background drift:** Slow 20-25s orbital motion

---

## Rendering Instructions

### Local Rendering (requires Chrome)
```bash
cd /data/user/0/ai.antigem/files/home/projects/shorts-style-video
npx hyperframes render -o output.mp4 --quality high
```

### Cloud Rendering (requires HeyGen credentials)
```bash
export HEYGEN_API_KEY=your_key
npx hyperframes cloud render -o output.mp4 --quality high --fps 30
```

### Quality Gates (run after render)
```bash
# Validate composition
npx hyperframes check

# Measure against reference (if reference video available)
npx hyperframes diff /path/to/reference_video.webm output.mp4

# Automated QA
python3 scripts/qa_video.py output.mp4 --beats timeline.json --out qa/
```

---

## Differences from Reference (Intentional)

| Aspect | Reference | Recreation | Reason |
|--------|-----------|------------|--------|
| Duration | 65.18s | 65.18s | Matched exactly |
| Shot count | 4 | 4 | Matched structure |
| Cut times | 3.73, 9.17, 44.03 | 3.733, 9.166, 44.032 | Matched to frame |
| Visual style | Unknown (not inspected) | Clean premium tech | Chosen register per video-director |
| Clock | Voice-led | Voice-led | Matched |
| CTA timing | Unknown | 3s, persistent, hero | Best practice per Principle 1 |
| Color palette | Warm, desaturated | Dark tech + teal accent | Brandable, high contrast |

---

## Next Steps for Production

1. **Render** on machine with Chrome (desktop/server)
2. **Diff** against reference to verify structural match
3. **Replace placeholder copy** with actual product messaging
4. **Add real UI captures** instead of schematic panels
5. **Record/procure VO** matched to timeline word timings
6. **Add SFX/music** per sound plan (ducked under VO)
7. **Run QA** (qa_video.py) and independent critic review
8. **Deliver** master + platform variants (TikTok, Reels, Shorts)

---

## Files in Project
```
shorts-style-video/
├── index.html          # Main composition (305 lines)
├── reference_video.webm # Source reference (copied for audio ref)
├── meta.json           # Project metadata
└── REVERSE_ANALYSIS.md # This document
```

---

## Methodology Notes

This analysis used **HyperFrames measure commands** (probe, cuts, events, look, energy) to extract structural metadata from the reference video without visual frame inspection. The recreation follows **video-director principles** for a "clean/premium" register with voice-led clock, applying the 13 motion principles and the 8-phase workflow.

The composition is **deterministic** (seekable by time `t`), **frame-accurate** (cut times matched to reference frames), and **editable** (all elements have stable IDs for HyperFrames Studio).