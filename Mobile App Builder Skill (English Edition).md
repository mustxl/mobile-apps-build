# Mobile App Builder — Comprehensive Engineering & Design Guide for Mobile Apps (10/10)

This guide is the mandatory reference for building mobile applications (iOS / Android / Cross-Platform) with high standards of quality, user experience (UX), Arabic & RTL support, and performance.

---

# 0. Quick Intake

Before writing any code or designing any screen, gather the following information concisely:
1. **App Idea & Core Goal:** What problem does the app solve in one sentence?
2. **Target Audience & Platforms:** (iOS, Android, or both) and typical device tier of the audience (flagship vs. budget/low-end).
3. **Business Model:** Free, commercial (subscription, in-app purchases, ads), or internal.
4. **Visual & Technical References:** Are there existing brand guidelines, a design link (e.g., Figma), or a preferred stack (Flutter, React Native, Swift, Kotlin)?

---

# 1. Engineering Planning (Approval Gate #1)

**Strict Rule:** Writing UI code or business logic is prohibited before the outputs of this phase are approved.

## 1.1 Mini-PRD
- **Problem & Solution:** Executive summary.
- **MVP Scope:** Core features only.
- **Out of Scope ("Later"):** Features deferred until after initial launch validation.
- **North Star Metric:** How success is measured.

## 1.2 User Flow
- Map primary journeys from app launch (Onboarding / Auth) to completing the Core Action, including branching and error paths.

## 1.3 Screen Inventory
A table defining each screen, its type, purpose, core components, and data states:

| Screen Name | Type (Data / Static) | Purpose | Core Components | Loading State | Empty State | Error / Offline State |
| --- | --- | --- | --- | --- | --- | --- |
| Example: Home | Data | Display personalized feed | Search bar, cards | Skeleton | Illustration + Refresh CTA | Retry CTA |

*(Note: Refer to Section 14 for rules on filling this table for static vs. data screens).*

## 1.4 Data & API Schema
- Define core entities (Models) and required fields.
- Specify local caching / offline-first strategy and sync behavior.

---

# 2. Design System (Approval Gate #2)

## 2.1 Brand Identity & Semantic Color Tokens
- Define semantic colors (Primary, Secondary, Background, Surface, Error, Success) for both **Light** and **Dark** modes.
- **Contrast:** Maintain a minimum contrast ratio of `4.5:1` for normal text and `3:1` for large text and interactive elements in both modes.

## 2.2 Typography
- Establish a clear type scale (Display, Headline, Title, Body, Label).
- Choose a typeface that pairs Arabic and Latin harmoniously with high legibility at small sizes (e.g., IBM Plex Sans Arabic, Cairo, Tajawal, Readex Pro).

## 2.3 Spacing & Touch Targets
- Use a consistent spacing scale based on multiples of 4 or 8 (`4pt, 8pt, 16pt, 24pt, 32pt`).
- **Touch Targets:** Minimum tappable target size is `44×44 pt` on iOS and `48×48 dp` on Android, with at least `8dp` clearance between adjacent interactive targets.
- Respect Safe Area, Notch, Dynamic Island, Home Indicator, and virtual keyboards.

## 2.4 Design Link Integration (Optional)
- Enabled only when a design link (such as Figma) is provided to extract tokens and dimensions accurately.

---

# 3. Arabic & RTL Support (Mandatory from Day One)

1. **Logical Properties:** Use `start` and `end` instead of `left` and `right` for margins, padding, and alignment.
2. **Directional Icons:** Mirror directional icons (back/forward chevrons, drawers) in RTL layouts, while keeping media controls (play, pause) and clocks un-mirrored.
3. **Numbers & Dates:** Standardize numeral formatting (Western `123` or Eastern `١٢٣` per user/locale preference) and prevent BiDi text glitches (e.g., phone numbers or codes inside Arabic sentences).
4. **Arabic Typography:** Set appropriate line height (`line-height` between `1.4` and `1.6`) to prevent clipping of diacritics (`tashkeel`) or ascenders/descenders.

---

# 4. Motion & Micro-interactions

## 4.1 Core Rules
- Keep everyday interactions snappy and purposeful (`120ms` to `300ms`) with natural easing curves (Ease-out on enter, Ease-in on exit).
- Respect system accessibility settings (`Reduce Motion`).

## 4.2 Haptics
- Pair key actions (success, delete, toggle) with subtle, platform-appropriate haptic feedback.

## 4.3 3D Graphics (WebGL / Three.js / Shaders — Optional)
- An add-on enabled strictly when the requirements explicitly call for 3D scenes or advanced visual shaders, while monitoring battery impact and frame rate (`60fps`).

---

# 5. QA & Visual Inspection

## 5.1 Four-State Coverage for Data Screens
No data screen is complete unless it clearly handles:
1. **Loading:** Shimmer / Skeleton or clear progress indicator.
2. **Empty:** Friendly guidance explaining why it's empty and what action to take next.
3. **Error:** Human-readable message (no raw technical dumps) with a retry action.
4. **Offline:** Non-intrusive status indicator with cached data displayed when available.

## 5.2 Viewport & Font Scaling
- Test across the smallest supported viewport (e.g., `375pt` width) and largest viewports, verifying no text overflow or clipping under enlarged system font scales (`Dynamic Type / Font Scale`).

## 5.3 Visual & Technical Honesty Rule
- Never claim a feature is implemented, a backend is connected, or a visual check passed if it has not actually been executed and verified in code. Explicitly state what uses Mock Data vs. real integration.

---

# 6. Security & Privacy

1. **No Client Secrets:** Never hardcode secret API keys or credentials inside client application code.
2. **Secure Storage:** Store session tokens and sensitive secrets in `Keychain` (iOS) or `EncryptedSharedPreferences / Keystore` (Android).
3. **Input Validation:** Sanitize and validate all user inputs before sending to backend services.

---

# 7. Master Execution Prompt

When starting implementation, follow this sequence:
- Declare the **Mandatory Core (11.1)** and any active **Optional Add-ons** for the project.
- Scaffold a clean project structure (Clean Architecture / Feature-first) with Design System, Arabic typography, and RTL configured first.
- Build screens incrementally with full four-state handling (loading, empty, error, offline).
- Enforce touch targets (`44pt/48dp`) and contrast (`4.5:1`), then verify end-to-end flows.

---

# 8. Performance Optimization

- Load images at appropriate resolutions with caching and placeholders.
- Use lazy/virtualized lists for long collections.
- Avoid unnecessary UI rebuilds/re-renders and clean up streams/listeners when screens dispose.

---

# 9. Store & Platform Readiness

- Prepare app icons across required sizes, splash screens, and store screenshots.
- Request system permissions (camera, location, notifications) just-in-time with clear contextual rationale.
- **Alternative Stores & HMS (Optional):** Enabled only when targeting Huawei devices without Google Mobile Services (GMS) to provide map, push, and payment alternatives.

---

# 10. Base Definition of Done

- [ ] Code compiles with no build errors or critical warnings.
- [ ] All user-facing strings are localizable and RTL-safe without layout collisions.
- [ ] Both Light and Dark modes are verified.
- [ ] Permissions and external links behave safely.

---

# 11. Mandatory Core & Priorities (Mandatory Before Optional)

To prevent overlooking items in a long specification, divide rules into two layers:

## 11.1 Mandatory Core (Non-negotiable in any project)
1. **Approval Gates:** No code before approving specs and design system.
2. **RTL & Arabic Typography from Day One** (Section 3 in full).
3. **Security:** No secrets in client code; tokens in secure storage.
4. **Loading / Empty / Error / Offline states** for every data screen.
5. **Actual Visual Inspection with the Honesty Rule (5.3).**
6. **Touch targets `44pt/48dp` and contrast `4.5:1`** in both modes.
7. **No claiming platform-unsupported features.**

## 11.2 Optional (Based on project needs)
- **Advanced Motion (Section 4):** Often satisfied with `120–300ms` duration rules.
- **WebGL/Three.js & Shaders (4.3):** Add-on enabled only when 3D scenes are explicitly requested.
- **Design Link Integration (2.4):** Only when a design reference is provided.
- **Alternative Stores & HMS (Section 9):** Only when targeting non-GMS devices.

> **Start Rule:** At the start of any task, state the Mandatory Core governing the work, then enable only the required add-ons.

---

# 12. Real-Device Testing Plan

Minimum of two devices before release:

| Category | Reference Specs | Why |
| --- | --- | --- |
| **Modest Modern Device** | 3–4 GB RAM, Snapdragon 4xx/6xx class SoC, Android 11+ | Catch performance bottlenecks, dropped frames, and slow cold starts |
| **Reference Device** | Modern iPhone or Android with common viewport (`390×844` or `412×915`) | Catch Safe Area, notch, and keyboard layout issues |

- Modest device testing is mandatory if the audience includes budget/low-end markets: measure cold start time (**target ≤ 2 seconds**), watch for memory pressure on long lists, and test motion on the physical device rather than an emulator alone.

---

# 13. Business Model (Optional — For Paid or Monetized Apps)

If the user states the app is commercial, add to Phase 1:
- **Monetization Model:** Subscription, In-App Purchase (IAP), Ads, or One-time Paid — with a one-line rationale.
- **Platform Constraints:** Store commission (`15–30%`), Google Play / App Store IAP rules, and data privacy regulations (GDPR or local equivalents).
- **"Later" Financial List:** What is deferred until after proving traction (North Star Metric in Section 1.1).
- **Ad Guardrails:** If monetized via ads, review each store's ad policies before submission and separate ads from primary touch targets to prevent accidental clicks.

---

# 14. Compact Screen Inventory Rules

The full 7-column table in 1.3 applies to **data screens** only:
- **Data Screens (feeds, details, search, profile):** All states are mandatory.
- **Static Screens (simple settings, about, onboarding):** Purpose, components, and empty state (if dynamic content exists) are sufficient.
- **Tie-breaker Rule:** Any screen displaying a table, list, or images fetched from a server is treated as a data screen without exception.

---

# 15. Final Definition of Done Update

Mandatorily append these items to the Definition of Done before shipping any project:
- [ ] Mandatory Core (Section 11.1) applied without exception.
- [ ] Tested on a real modest device (if audience includes budget markets).
- [ ] Business model and financial/store policies reviewed (if commercial).
- [ ] Optional add-ons recorded: what was enabled, what was excluded, and why.