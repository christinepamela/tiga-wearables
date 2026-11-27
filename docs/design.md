# TIGA Design

## Part 1: Design philosophy

This is the single design document for TIGA. Part 1 is the design philosophy; Part 2 is the watch face spec (a subset of design). It describes the design principles that guide every decision in the TIGA project — the wearable, the companion app, and any future variants. It is the answer to the question: *"how do we know if a design choice is right?"*

It is not a style guide (those live in code: `--accent`, `--surface`, etc.). It is the reasoning behind the style.

---

### Who we design for

TIGA is for **people whose health needs more attention than a typical adult**. This is age-correlated but not age-defined. In practice, our primary user is:

- **Adults aged 60 and above**, where chronic conditions, fall risk, medication adherence, and the desire to share peace of mind with family become central concerns.
- **Anyone who needs caretaking regardless of age** — someone recovering from a stroke, living with early-onset cognitive decline, going through cancer treatment, post-surgery recovery, or managing a chronic illness that requires monitoring.

We do not target the wellness-and-fitness-tracker market (Apple Watch, Garmin, Fitbit). Those products serve healthy people optimizing performance. TIGA serves people for whom health is a real daily concern.

By the 60s and 70s, most users will have at least one chronic condition. By the 80s, the focus shifts toward fall prevention, medication adherence, and staying connected with family. Our design must serve all of these without losing the dignity of the user.

We resist the urge to design *only* for the most fragile user. That would mean dumbing things down for everyone else. Instead we follow:

> **Simple by default, deep when invited.**

The Home screen looks calm and uncluttered for an 80-year-old who just wants reassurance everything is fine. The same screen has expandable sections, advanced metrics, and customization for a 60-year-old who survived a heart attack and now wants to track every detail of recovery. Same app, different depths.

The secondary user is a **caregiver** — typically an adult child, spouse, or professional carer looking after a TIGA wearer. Their needs are different (binary status, peace of mind, no raw medical data), so the app has a separate caregiver mode.

---

### What we want users to feel

When someone uses TIGA — opens the app, glances at the watch, gets a notification — these are the emotions we are trying to invoke, in order of importance:

#### 1. Capable
Users have lived 50, 60, 70+ years. They have raised families, run businesses, managed complex lives. The app must treat them as competent adults. We never:

- Talk down to them
- Hide controls "for their own good"
- Use childish language or imagery
- Assume they cannot handle their own data

We always:

- Use proper medical terminology *with* a plain-English explanation
- Show numbers and ranges, not just colors
- Offer the option to dive deeper if they want

#### 2. Calm
Health tracking is anxiety-inducing by default. Heart rates fluctuate. SpO2 dips. Steps fall short. A bad-faith design would alarm the user every time something is off. We do the opposite.

The app is **quiet by default**. If everything is fine, nothing demands attention. If something needs checking, it surfaces gently — never with red alerts unless it is a true emergency (fall, SOS).

The default emotional baseline is *reassurance*: "everything is okay, here is your day."

#### 3. Connected
Many older adults feel forgotten. The app reminds them they matter — to family, to their doctor, to themselves. This shows up in:

- Personalized greetings using their name
- The caregiver receiving "all is well" updates without any action required
- The doctor's report compiling their data into something useful
- Optional links to community tools (like Bitchat for free chat with neighbors)

#### 4. Trusted
We do not treat users like they will break the app. We do not gate features behind "are you sure?" prompts unless there is real risk. We expose advanced data because some users want it. We let them turn things off.

Trust runs both ways. The app trusts the user. The user trusts the app to be honest about what it knows and what it does not.

#### 5. Joyful
Small moments of warmth, beauty, or delight. A nice quote on the watch when it powers on for the first time of the day. A pretty walk map. A streak that celebrates consistency. A watch face that is genuinely beautiful — not a generic digital readout.

These moments are sparse on purpose. Joy is a seasoning, not a main course.

---

### What we deliberately avoid

#### Medical-tracker coldness
Red alerts. "Critical" labels. Percentages without context. Charts with downward arrows. This is the aesthetic of clinical anxiety. We use it only when truly warranted (an actual fall, an actual SOS).

#### Fitness-app aggression
Calorie counts. "You crushed it!" Streaks that shame missed days. Leaderboards. Competitive language. These work for 25-year-olds chasing PRs. They alienate everyone else.

#### Childishness
Cartoon graphics. Oversimplified language. Googly emojis everywhere. Over-the-top praise ("Amazing job!!" for taking a pill). A quiet acknowledgement is welcome; a cheer is not. See *Acknowledgement and streaks* below.

#### Information density
Too many numbers, charts, and labels on one screen. We embrace whitespace. Each screen has one or two primary jobs. Everything else is on a tap or scroll away.

#### Bright color competition
Many apps use 5+ colors fighting for attention. TIGA uses a calm palette: dark gray base, single green accent, occasional muted warning orange or red. Color carries meaning — when something is red, it actually matters.

---

### Voice and tone

#### Greetings
Personalized with the user's name when set. Time-of-day aware. Occasional warmth on special moments.

```
Default morning:    "Good morning, Agnes"
Sunday:             "Happy Sunday, Agnes"
After 7-day streak: "Wonderful, Agnes"
Birthday:           "Happy birthday, Agnes"
Late night (rare):  "Late hours, Agnes"
```

#### Status descriptions
Always lead with a positive interpretation if true.

```
Heart rate 72 bpm: "Steady and healthy"  (not "72 bpm")
Steps 2,400 / 3,000: "Good start — keep going"  (not "20% to goal")
Battery 84%: "~17h remaining"  (not "Battery normal")
```

#### Notifications and alerts
Plain language, never alarming unless truly urgent.

```
Soft:    "Time for your morning medication"
Medium:  "Heart rate higher than usual — take a moment to rest"
Urgent:  "Fall detected — sending alert in 30 seconds"
```

#### Acknowledgement and streaks
A small confirmation is good. Overdoing it is what annoys. Rules:

- Confirm quietly and say what happens next: "Logged. Next dose 8 pm." Never "Great job!".
- A streak is shown as a plain fact ("7 days in a row"), only when it is worth noting, and only to the wearer.
- A missed day never breaks anything on screen. No red, no reset message, no shame. The count just carries on quietly.
- The caregiver sees "all well", not streak numbers.
- Test with Agnes. If she finds it annoying, turn it down.

### Errors and edge cases
Never blame the user. Frame as a gentle suggestion.

```
Bad:   "Connection failed. Retry."
Good:  "Trouble connecting to your watch. Make sure it is nearby and turned on."

Bad:   "Invalid input."
Good:  "Please enter a number between 20 and 600."
```

#### Empty states
Encouraging, never empty-feeling.

```
Bad:   "No walks recorded yet"
Good:  "Your first walk is waiting. Tap Start when you are ready."
```

---

### Visual principles

#### Color
- **Palettes**: a dark and a light set, both in `BRAND.md`. Dark values below. **Background**: deep neutral dark (#0a0a0a). Easier on aging eyes than pure black or bright white.
- **Accent**: warm green (#4ade80). Used sparingly for primary actions and "all is well" status.
- **Muted text**: medium gray (#888) for secondary information.
- **Warning**: orange (#fb923c). Used only when attention is needed but not urgent.
- **Danger**: red (#ef4444). Used only for true emergencies.

The palette is intentionally restrained. If everything is highlighted, nothing is.

#### Typography
- System font stack (San Francisco on iOS, Roboto on Android, Segoe UI on Windows). Renders best on each platform's native rendering engine.
- Base size 16px — comfortable for 50-year-old eyes without being patronizingly large.
- Important numbers (heart rate, steps) are large (28-52px) and bold for at-a-glance reading.
- Labels and metadata are small (11-13px) and muted.
- Line height 1.4-1.5 for body text. Density of medical apps is uncomfortable.

#### Spacing
- Generous padding inside cards (16-20px).
- Generous gaps between cards (10-12px).
- The app should feel "breathy," not packed.

#### Touch targets
- Minimum 44px tall (Apple HIG standard).
- Buttons full-width when stacked, half-width when paired.
- Toggle switches large enough that arthritic fingers can hit them.

#### Motion
- Subtle, brief, calming.
- Heartbeat pulse on the heart icon (gentle scale animation).
- Slide-up modals for inputs.
- No bouncy springs. No flashy transitions. We are not entertaining the user, we are quietly serving them.

---

### Layout principles

#### The Home screen is the most important screen
Most users will only ever look at this screen. Design it so that:

1. Within 2 seconds, the user knows their main metrics are fine (or what needs attention).
2. The most common action (start a walk, log info) is one tap away.
3. Nothing alarming greets them by default.
4. Everything beyond the basics is accessible by tapping into a section.

#### Progressive disclosure
We show defaults to most users. Power users can expand for more.

```
Walk in progress (default): Time, Steps, Distance, Heart rate
                            [More stats →]
                            ↓
                            (tapped) → Pace, Elevation, Gait cadence,
                                       Cadence, Symmetry, etc.
```

This serves the 80-year-old (simple) and the 65-year-old fitness enthusiast (deep) without forcing either to compromise.

#### Settings is for setup, not daily use
Settings holds configuration that the user does once: name, conditions, contacts, watch face choice. Daily activities (logging, walking, checking stats) all happen on Home or via the bottom nav.

If a user has to visit Settings every day, we have failed at design.

---

### The wearable's design philosophy

The watch is a different product from the app. The app is a tool — for daily check-ins, doctor reports, caregiver updates. The watch is a *companion* — worn all day, glanced at often, present in the user's life.

The watch's design must:

#### 1. Look like a watch, not a gadget
Most "fitness watches" look like gadgets. They are obvious. They do not blend in. TIGA's watch face is a beautifully rendered analog watch — chosen by the user from a library of designs (classic, sport, art, festive, custom). It happens to have lifesaving sensors inside, but it does not advertise that fact.

#### 2. Be quiet most of the time
Always-on dim mode. Wakes to full brightness on raise-to-wake. Shows watch face by default. Other information accessible via button or tap (piezo).

#### 3. Surface info gracefully
A tap shows steps and HR for 5 seconds, then returns to watch face. A long press starts SOS confirmation. A button press cycles through info screens. Information is *available*, not *imposed*.

#### 4. Be giftable
This is the soul of the watch. A daughter giving her mother a TIGA is giving more than a health tracker. She is giving an object that is beautiful in itself, that her mother can wear with pride, that has meaning. The watch face system makes this possible.

The full face spec is in *Part 2: Watch faces* below.

---

### How to use this document

When making any design decision, ask:

1. Does this make the user feel **capable, calm, connected, trusted, or joyful**?
2. Does it serve someone who **needs simple reassurance** without alienating someone who **wants deep detail**?
3. Is it **quiet by default**, with **depth on demand**?
4. Would I be **proud to give this to my own mother (or to someone recovering from a serious illness)**?

If yes to all, ship it. If no, rework it.

If unsure, build it and look at it for a day. Often the answer becomes obvious in the morning.

---

*This document is a living spec. Update it when our understanding deepens or our principles refine. Keep the changelog at the bottom.*

---

Brand (colours, fonts, logo) now lives in [`BRAND.md`](BRAND.md). This document holds the reasoning; that one holds the assets.

---

## Part 2: Watch faces

> **Analog faces are drawn, not mechanical.** There are no physical needles. An "analog" face is a digital design curated to look like one: the background is an image and the hands are drawn on the screen. The same applies to every face in the library.

> **The hardware sets the canvas.** The prototype uses a LilyGO T-Display-S3 (170×320). A custom board will use its own, smaller display. The target is a rectangle, taller than wide, clearly smaller than the LilyGO and less square than a phone-style watch, so it reads as a watch. The pixel size is not chosen yet. Every face is designed against the final display size, and the display and board are chosen so the faces work. Pixel numbers below are for the prototype only.

The watch face system is what makes the TIGA wearable feel like *a watch* rather than *a gadget*. This document specifies how it works — both the user experience and the technical implementation.

---

### Why watch faces matter

Most fitness wearables look the same: a black rectangle with digital readouts. They are functional but generic. They do not feel personal. They do not feel like something you would choose to wear.

TIGA takes a different approach. The wearable's home screen renders a beautifully drawn analog watch face. Users pick from a library of designs that suit their taste. The face is what the user sees most of the time — health data is one tap or button press away, not constantly imposed.

This decision has three consequences:

1. **TIGA looks like a watch, even though it is a sensor platform.** Wearers can show it off without feeling embarrassed about wearing a "medical device."
2. **The same hardware serves different users.** The bank executive picks a Patek-style face. The artistic auntie picks a Dalí melting watch. The morning hiker picks a sport face. Same PCB inside, different soul.
3. **It becomes a giftable object.** A daughter giving her mother a TIGA-with-classic-face is giving an heirloom-style item, not a clinical tracker.

---

### User experience

#### Default behavior
- Watch face displayed at all times, dimly lit
- Hands move smoothly to current time
- Battery indicator shows in a small corner of the face
- No other information is shown by default

#### Raise-to-wake
- MPU6050 detects the wrist-raise motion
- Display brightens to full brightness for 5 seconds
- Returns to dim afterward

#### Tap (piezo) to cycle info screens
- Tap once: Heart rate (large bpm number, "Steady and healthy" caption)
- Tap twice: Steps today (large number, "of 3,000 goal")
- Tap three times: SpO2 (oxygen %), elevation, etc.
- 5 seconds later: returns to watch face automatically

#### Button press
- BTN1 short press: cycle info screens (same as tap)
- BTN1 long press (3s): sleep / power off
- BTN2 short press: confirm/dismiss
- BTN2 long press (3s): SOS escalation

#### Choose your face
- App: Settings → Watch face
- Preview gallery of available faces
- Tap to set
- Selection syncs to watch via BLE
- Effective immediately

---

### Initial face library

The first faces ship one at a time. Start with Classic.

The full target library:

#### 1. Classic
A clean, traditional watch face. Thin Roman numerals, slim hour and minute hands, second hand. Inspired by mid-century dress watches. Suits any setting.

**Aesthetic:** Restrained, elegant, timeless.
**Target user:** Most people. Default choice.
**Color palette:** Off-white background, dark numerals and hands.

#### 2. Sport
Bold sans-serif numerals (1, 3, 5, 7, 9, 11) with markers for the others. Thicker hands. Optional date window. Inspired by Rolex Submariner / Speedmaster.

**Aesthetic:** Confident, legible, masculine-leaning but neutral.
**Target user:** Active 50-65 users, morning walkers, people who want clarity.
**Color palette:** Black background, white numerals and hands, optional small green accent at 12 o'clock.

#### 3. Modern
Bauhaus-inspired minimalism. No numerals, just thin tick marks at 12/3/6/9. Sleek hands. A single dot at the center.

**Aesthetic:** Quiet, contemporary, design-forward.
**Target user:** Architects, designers, anyone who appreciates restraint.
**Color palette:** Pure white background, black hands and ticks. Or inverted: black background with white.

#### 4. Festive
Rotating seasonal designs. Examples:
- December: Snowflake patterns at the markers
- Lunar New Year: Subtle red-and-gold motifs
- Eid: Star and crescent at 12 o'clock
- Birthdays of the wearer: Small candle icon

Switches automatically at the relevant time of year, returns to chosen default after.

**Aesthetic:** Playful but tasteful, never gaudy.
**Target user:** Anyone who likes seasonal touches.

#### 5. Art (future, post-v0.6)
Curated artistic interpretations. Examples:
- Salvador Dalí "Persistence of Memory" melting clock
- Paul Klee-inspired geometry
- Hokusai wave at the 12 o'clock position

These take significant design work — likely commissioned art, not stock.

**Aesthetic:** Statement piece, conversation starter.
**Target user:** Artistically inclined, those who want to make a personal statement.

#### 6. Custom (future, post-v1.0)
User uploads their own background image via the app. We add hands. Their wedding photo, a child's drawing, a landscape — anything.

**Aesthetic:** Whatever the user wants.
**Target user:** Anyone seeking maximum personalization.

---

### Technical implementation

#### Display
- LilyGO T-Display-S3 has a 170×320 pixel ST7789 IPS display
- Color (RGB565)
- Fast SPI refresh — easily handles smooth hand movement
- Backlight controllable via PWM for dim/bright modes

#### Drawing approach

**Background (the "face"):**
- Stored as a bitmap file in SPIFFS partition
- One file per face design, loaded at startup
- Pre-rendered by designer (offline) at exact 170×320 resolution
- Optimized format: 16-bit RGB565 raw or RLE compressed

**Hands:**
- Drawn at runtime using TFT_eSPI's `drawWideLine()` or anti-aliased polygons
- Positions calculated from current time using sin/cos
- Hour, minute, and (optional) second hand drawn over background
- Each hand a different color/width depending on face design (configured in face metadata)

**Center cap:**
- A small filled circle at the center of the watch face
- Consistent across faces, but color-tunable per face

#### Pseudocode

```cpp
// Once at startup, after user selects a face:
loadFaceFromSPIFFS("faces/classic.bin", faceBuffer);

// Every frame (or every minute in dim mode):
void drawWatchFace() {
  // Draw the pre-rendered face background
  tft.pushImage(0, 0, 170, 320, faceBuffer);

  // Calculate hand angles
  time_t now = time(nullptr);
  struct tm *t = localtime(&now);
  float hourAngle   = ((t->tm_hour % 12) + t->tm_min / 60.0) * 30.0;
  float minuteAngle = t->tm_min * 6.0;
  float secondAngle = t->tm_sec * 6.0;

  // Draw hour hand (thick, short)
  drawHand(centerX, centerY, hourAngle, HOUR_LENGTH, HOUR_WIDTH, faceConfig.hourColor);

  // Draw minute hand (thinner, longer)
  drawHand(centerX, centerY, minuteAngle, MINUTE_LENGTH, MINUTE_WIDTH, faceConfig.minuteColor);

  // Draw second hand (thinnest, full reach) — only in bright mode
  if (brightMode) {
    drawHand(centerX, centerY, secondAngle, SECOND_LENGTH, SECOND_WIDTH, faceConfig.secondColor);
  }

  // Draw center cap
  tft.fillCircle(centerX, centerY, CAP_RADIUS, faceConfig.capColor);

  // Draw battery indicator at top-right
  drawBattery(150, 10, currentBatteryPercent);
}
```

#### Face metadata format

Each face has a small config (stored alongside the bitmap) that describes:

```json
{
  "name": "Classic",
  "id": "classic",
  "hourColor":     "#222222",
  "minuteColor":   "#222222",
  "secondColor":   "#c92a2a",
  "capColor":      "#222222",
  "hourLength":    50,
  "minuteLength":  70,
  "secondLength":  75,
  "hourWidth":     5,
  "minuteWidth":   3,
  "secondWidth":   1,
  "centerX":       85,
  "centerY":       160,
  "showBattery":   true,
  "showSeconds":   false,
  "tickColors":    "#222222"
}
```

#### Power management

The watch face must be drawable in *low-power mode* most of the time. Approach:

- **Always-on dim mode:** Backlight at 10%, refresh once per minute (just hour and minute hands move). No second hand.
- **Bright mode (raise-to-wake or button):** Backlight at 100%, second hand drawn, refresh every second.
- After 5 seconds of bright mode with no further interaction, return to dim.

The MPU6050 wake-up interrupt allows us to keep the ESP32 in light sleep most of the time and only wake on motion. This is critical for battery life with always-on display.

#### Switching faces

When the user picks a face in the app:

1. App sends BLE command: `SET_FACE: classic`
2. Firmware writes choice to NVS (non-volatile storage)
3. On next display refresh, firmware loads the new face bitmap from SPIFFS
4. Previous face stays in cache until first redraw

If a chosen face is not yet on the watch (e.g., custom face uploaded by user), the app sends the bitmap data in chunks via BLE. The watch stores it in SPIFFS and uses it. This is the path to user-generated content but is post-v1.0.

---

### Asset pipeline

#### How face designs are created

1. **Designer draws the face** at higher resolution (e.g., 1700×3200) in any vector or raster tool. Photoshop, Figma, Inkscape — anything.
2. **Export at 170×320** as PNG or BMP.
3. **Convert to RGB565 raw** using a tool (`lv_img_conv`, `image2cpp`, or custom Python script).
4. **Add metadata JSON** with hand positions, colors, etc.
5. **Bundle into firmware** as part of SPIFFS partition.

The first shipped face is **Classic**. The bitmap is generated by hand or commissioned. The hand-drawing math is library code that does not change between faces — only the background bitmap and metadata change.

#### Future: user uploads via app

In v1.0+, users can upload their own watch face background:

1. User picks an image in the app (gallery or camera)
2. App resizes to 170×320, applies a "watch face" template (oval mask, dimming for hand legibility)
3. App sends bytes via BLE to watch
4. Watch stores in SPIFFS and uses it

Privacy implication: this image lives on the device, not the cloud. We never see it.

---

### Open questions

1. **Always-on display battery cost** — how much does a dim 10% backlight running 24/7 cost in mAh? Need to test on actual hardware. Apple Watch SE2 with always-on uses ~5% battery per hour. Our display is smaller, but our battery is also smaller (1000mAh).

2. **MPU raise-to-wake reliability** — the algorithm needs tuning. Too sensitive and it wakes up constantly. Not sensitive enough and the user has to shake their wrist. Apple has spent millions on this; we will iterate.

3. **Tap detection latency via piezo** — the piezo signal is fast, but the firmware needs to debounce. Goal is sub-200ms response from tap to screen change. Will test on real hardware.

4. **Face design ownership** — if we use commissioned art, we need licensing. If we use user-uploaded art, we need ToS that says they own the rights.

5. **Sport face vs Classic for v6 default** — currently leaning Classic as default. Could be a setup-time choice during first-run.

---

### Status and roadmap

Status as of Nov 2026: **no analog face is built yet.** The current watch shows a plain text readout (proto 5, firmware v8). The face work starts after the PCB prototype proves the sensors and battery life.

| Step | Watch face features |
|------|---------------------|
| Now (v8) | Plain text readout, digital time from NTP, buttons for pages |
| Next | Digital watch face with the major readings and button hints, paired with the phone app |
| Then | Classic analog face, raise-to-wake, tap to cycle |
| Later | Sport and Modern, Festive, Art, Custom uploads |

Each step is a meaningful step. We do not try to ship the whole library at once.

---

### Why this matters

A blood pressure cuff is bought when the user has high blood pressure. A pacemaker is implanted when the user needs a pacemaker. These are *medical objects* — purposeful, but cold.

A wedding ring is worn because of what it means.

We want TIGA to feel closer to the second category. The watch face system is how we get there.

---

*This document is the technical spec for the watch face system. Update as the implementation progresses.*

---

## Changelog
- 2026 update — refined "who we design for" to be needs-based not age-based. Primary user is 60+ OR anyone needing caretaking. Removed fitness-tracker market language.
- 2026 build session — initial draft after extensive design conversations on age range, watch faces, voice, layout
- 2026-11 merged watch faces into this document; watch face roadmap rewritten to match the real status; brand colours flagged to confirm
- 2026-11 age changed to 60+; acknowledgement and streaks rules added; brand split into BRAND.md; analog faces defined as drawn; display size deferred to the PCB