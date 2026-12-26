# Motion Specification (`MOTION_MAP.md`)

> Pinned upstream source: `cryals/space-web-kit` @ `999c45910fb98381a19360d04666d2ecb1446fd3` (`MIT`):
> - `packages/design-system/scss/_tokens-primitives.scss:7-17,160-366`
> - `packages/design-system/scss/_motion-keyframes.scss:1-454`
> - `packages/design-system/scss/_sbox-compat.scss:25-53`
> - `packages/design-system/tokens/motion.ts:24-373`

Space Station Social adopts SWK's Material Design 3 Expressive (M3E) **Spatial vs Effects** split while enforcing strict GPU compositing, PJAX cancellation safety, and full `prefers-reduced-motion: reduce` compliance.

## 1. Motion Token Profiles (Source-Verified Values)

| Token | Expressive (`:root` / `[data-swk-motion='expressive']`) | Standard (`[data-swk-motion='standard']`) | Reduced (`[data-swk-motion='reduced']` & OS `reduce`) | Off (`[data-swk-motion='off']`) | Source (`999c4591`) |
| --- | --- | --- | --- | --- | --- |
| `--swk-motion-spatial-fast` | `cubic-bezier(0.42, 1.67, 0.21, 0.90)` / `350ms` (ζ=0.6, k=800) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `350ms` (ζ=0.9) | `cubic-bezier(0.31, 0.94, 0.34, 1.00)` / `140ms` (ζ=1.0) | `linear` / `0ms` | `_tokens-primitives.scss:167-168,222-223,254-255,293-294` |
| `--swk-motion-spatial-default` | `cubic-bezier(0.38, 1.21, 0.22, 1.00)` / `500ms` (ζ=0.8, k=380) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `500ms` | `cubic-bezier(0.34, 0.80, 0.34, 1.00)` / `160ms` | `linear` / `0ms` | `_tokens-primitives.scss:170-171,225-226,257-258,295-296` |
| `--swk-motion-spatial-slow` | `cubic-bezier(0.39, 1.29, 0.35, 0.98)` / `650ms` (ζ=0.8, k=200) | `cubic-bezier(0.27, 1.06, 0.18, 1.00)` / `750ms` | `cubic-bezier(0.34, 0.88, 0.34, 1.00)` / `200ms` | `linear` / `0ms` | `_tokens-primitives.scss:173-174,228-229,260-261,297-298` |
| `--swk-motion-effects-fast` | `cubic-bezier(0.31, 0.94, 0.34, 1.00)` / `150ms` (ζ=1.0) | Same (`150ms`) | Same curve / `120ms` | `linear` / `0ms` | `_tokens-primitives.scss:176-177,263,300-301` |
| `--swk-motion-effects-default` | `cubic-bezier(0.34, 0.80, 0.34, 1.00)` / `200ms` (ζ=1.0) | Same (`200ms`) | Same curve / `150ms` | `linear` / `0ms` | `_tokens-primitives.scss:179-180,264,302-303` |
| `--swk-motion-effects-slow` | `cubic-bezier(0.34, 0.88, 0.34, 1.00)` / `300ms` (ζ=1.0) | Same (`300ms`) | Same curve / `180ms` | `linear` / `0ms` | `_tokens-primitives.scss:182-183,265,304-305` |
| `--swk-motion-exit-fast / default / slow` | `130ms / 180ms / 240ms` (`cubic-bezier(0.31, 0.94, 0.34, 1.00)`) | Same | `100ms / 120ms / 140ms` | `0ms` | `_tokens-primitives.scss:186-189,267-269,307-310` |
| `--swk-motion-stagger-step` (cap 8) | `26ms` | `16ms` | `0ms` | `0ms` | `_tokens-primitives.scss:192,231,271,312` |
| `--swk-motion-travel-xs / sm / md / lg` | `4px / 8px / 14px / 32px` | `3px / 6px / 10px / 22px` | `0px` | `0px` | `_tokens-primitives.scss:193-196,232-235,272-275` |
| `--swk-motion-press-scale` / `hover-lift` / `card-lift` | `0.945` / `-1px` / `-3px` | `0.97` / `0px` / `-2px` | `1` / `0px` / `0px` | `1` / `0px` / `0px` | `_tokens-primitives.scss:197,201-202,236,240-241,276,280-281` |

> **Web Approximation Note:** SWK's `motion.ts` defines analytical harmonic springs (`evaluateM3Spring` / `advanceM3Spring`) alongside official M3 cubic-bezier web conversions in `_tokens-primitives.scss`. SSS uses SWK's exact CSS cubic-bezier curves and CSS Typed OM `@property` registration (no React/Framer runtime), preserving native compositor execution and zero JS overhead on hover/press.

## 2. Mandatory Fixes for 3 Upstream SWK `prefers-reduced-motion` Defects

1. **Default `data-swk-motion` omitted (`Preference.php`):** Unlike SWK's docs shell (which pins `data-swk-motion="expressive"`), SSS defaults to `auto` (omitting `data-swk-motion` on `<html>`), so `@media (prefers-reduced-motion: reduce)` immediately collapses all spatial travel to `0px`, stagger to `0ms`, press scale to `1`, and durations to `100ms–160ms`.
2. **Media query parity (`motion/_reduced-motion.scss`):** Every `[data-swk-motion='reduced']` suppression (offcanvas drawer fade-only, skeleton shimmer off, live indicator pulse off, chamfer cut morph off) is duplicated inside `@media (prefers-reduced-motion: reduce) { :root:not([data-swk-motion='expressive']):not([data-swk-motion='standard']):not([data-swk-motion='off']) { ... } }`.
3. **Zero hardcoded travel distances:** Offcanvas drawers switch cleanly from `translateX(±100%)` to pure `swk-m3-fade-in` / `swk-m3-fade-out` under reduced motion (`<= 150ms`), and all enter/exit keyframes consume `--swk-motion-travel-*` tokens (`0px` when reduced).

## 3. Interaction Motion Matrix

| Interaction | Source SWK Token / Keyframe | SSS Implementation | Duration & Easing | Reduced Motion Behavior | Cancellation & PJAX Lifecycle | Verification Test |
| --- | --- | --- | --- | --- | --- | --- |
| **Buttons / Likes / Toggles** | `Button.scss:67-74,177-216` (`--swk-motion-spatial-fast`, `--swk-motion-effects-fast`, `@property --_btn-cut`) | `transform` press scale + color/border transitions; `@property --_btn-cut` morph restricted to primary CTAs and nav buttons (omitted on dense feed action bars to avoid repaint storms) | `350ms` spatial press, `150ms` effects color; zero `padding`/`flex-grow` neighbor layout shift | `scale: 1`, `hover-lift: 0px`, `120ms` color fade only | Native CSS transitions cancel immediately on pointer up/leave or DOM replacement | `V02`, `V03` |
| **Tabs & Navigation Active State** | `navigation.scss:161-183`, `_topbar.scss:368-375` | Crisp `150ms` effects border/background transition + `transform: scaleX()` active indicator (no `left`/`width` reflow) | `150ms` effects / `350ms` spatial `scaleX` | Instant active bar (`0px` travel, `120ms` opacity/color) | Re-bound safely on `humhub:modules:client:pjax:afterLoad`; never blocks navigation | `V02`, `V03` |
| **Dropdowns & Appearance Popover** | `_motion-keyframes.scss:31-47` (`swk-m3-surface-in-down` + `swk-m3-fade-in`) | `transform` + `opacity` open animation on `.dropdown-menu.show` and `#sss-appearance-popover`; Escape & outside-click close + focus return | `350ms` spatial + `150ms` effects (`130ms` exit) | `0px` travel, `scale: 1`, `120ms` fade | `sss.ui` closes popovers and clears listeners on `pjax:beforeSend` and `Escape` | `V02`, `V03` |
| **Modals & Confirmation Dialogs** | `overlays.scss:34-63`, `_motion-keyframes.scss:124-140` (`swk-m3-modal-in` / `swk-m3-fade-in`) | HumHub `ui.modal` / Bootstrap `.modal.show .modal-dialog` animated via GPU `transform` + `opacity` | `500ms` spatial + `150ms` effects (`180ms` exit) | `0px` travel, `scale: 1`, `150ms` fade | Bootstrap modal handles Escape, focus trap, and focus restoration; `sss.ui` never blocks immediate click/focus | `V02`, `V03` |
| **Mobile Navigation Drawer** | `overlays.scss:113-159`, `_motion-keyframes.scss:160-176` (`swk-m3-drawer-left-in` / `out`) | `#sss-mobile-drawer` slide-in with backdrop fade, JS focus trap, `aria-expanded`, `Escape` close, and guaranteed body scroll-lock cleanup | `650ms` spatial slow / `240ms` exit | Pure fade-only (`150ms` enter / `120ms` exit), zero slide | `pjax:beforeSend` and `resize >= 992px` forcibly close drawer and release body scroll lock | `V01`, `V02`, `V03` |
| **Toasts / Status Notices** | `_motion-keyframes.scss:215-276` (`swk-m3-toast-right-in`, `swk-m3-alert-in`) | HumHub `#humhub-ui-status` + `.alert` entrance using `transform` + `opacity`, positioned clear of composer inputs | `500ms` spatial + `150ms` effects | `0px` travel, `120ms` fade | Pointer/focus pauses auto-dismiss where supported; never intercepts clicks underneath | `V03`, `V05` |
| **Feed Cards & Loading Skeletons** | `_motion-keyframes.scss:182-189,406-423` (`swk-m3-item-in`, `swk-m3-skeleton-pulse`) | Subtle fade/lift on newly appended items (stagger capped at 8, never re-animating entire infinite stream); reserved-height skeletons | `350ms` spatial / `150ms` effects; stagger `26ms` capped at `8` | `stagger: 0ms`, `0px` travel, skeleton pulse/shimmer disabled (`animation: none`) | `animation-fill-mode: backwards` ensures finished animations never trap stacking contexts or override `:hover` | `V03`, `V05`, `V08` |
| **Comment Expansion & Replies** | `data-feedback.scss:3-18` (effects opacity only; no forced scroll jump) | Smooth `opacity` reveal on appended comments without shifting scroll position or stealing focus | `150ms` effects fade | `120ms` fade | Rapid double-clicks guarded by HumHub `data-ui-loader` | `E05`, `V03` |
| **Media Lightbox** | `overlays.scss:10-27` (`swk-m3-fade-in`) | HumHub Blueimp Gallery styled with `--swk-backdrop`, SWK controls, and keyboard Escape/Arrow navigation | `200ms` effects fade | `150ms` fade | Close button and Escape never blocked by transition | `V02`, `V03` |

## 4. Performance Guardrails

- **Compositor-only animations:** Zero animations on `width`, `height`, `top`, `left`, `margin`, `padding`, or `flex-grow` inside feeds, comments, or navigation bars.
- **No infinite decorative loops:** Zero scanline sweeps, CRT blur, or idle pulsing icons in standard social views.
- **PJAX teardown hook:** `humhub.module('sss.ui', ...)` registers a `humhub:modules:client:pjax:beforeSend` cleanup handler that cancels open drawers, popovers, and transient timers before DOM swap.
