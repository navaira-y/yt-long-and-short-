# iMessage header audit — iPhone 17 / iOS 26 vs episode 1 v4.3

Date: 2026-12-23

## Verdict

The user is right. Episode 1 v4.3 uses an iOS 17/18-style Messages header, not the current iPhone 17 / iOS 26 header. The centre profile picture is present in v4.3 (grey silhouette for the unsaved number, purple "M" initial for Maya), but its size, placement and surroundings are the old design. The FaceTime glyph shape (SF Symbol `video.fill`: rounded rectangle body + triangular lens) is broadly correct, but in iOS 26 it is the wrong colour, too large, and missing its glass button — so as rendered it reads fake to a current iPhone owner.

## What iOS 26 actually shows (light mode, 1-to-1 conversation)

- No solid header bar. Controls float over the thread as Liquid Glass; messages scroll underneath with a frosted fade at the top edge. Apple describes Liquid Glass toolbars/navigation in Messages as translucent material bringing focus to content.
- Left: round glass back button. With unread messages it widens into a glass pill containing a dark (black in light mode) back chevron and the unread count as plain dark text — not a blue chevron beside a solid blue badge.
- Centre: the contact's profile picture, larger than iOS 18 (references measured from real screenshots put it around 56–64pt), floating over the thread. The name or number sits in a small glass capsule/pill overlapping the avatar's lower edge, with a small grey chevron (›) after the name. One reference also notes a quiet "iMessage · Encrypted" caption under the pill in some states.
- Right: a round glass FaceTime button (references around 34–44pt) containing a dark `video.fill` glyph, noticeably smaller than the button itself. Tapping it offers FaceTime Audio / FaceTime Video (Apple Support).
- No other permanent header icons in a normal 1-to-1 thread: no separate phone handset, info (i), or search icon in the header itself. Call/info/backgrounds live behind tapping the centre avatar/name pill.
- Outgoing bubble blue is flatter/brighter in iOS 26 (sampled around #0088FF light mode) and bubbles are rounder; composer is a floating glass capsule with the + split into its own glass circle. (Context for episode 2, beyond the header.)

## What v4.3 shows (frames/header-crop.jpg, build.py draw_header/facetime_icon)

- Solid near-white header bar with a hairline divider — iOS 18 look, wrong for iOS 26.
- Blue back chevron + solid blue circular unread badge "3" — old style; iOS 26 uses dark glyphs inside one glass pill.
- Centre avatar present but small (~50px in a 472px-wide screen render) sitting inside the bar, name/number as plain text under it with grey chevron — position idea right, iOS 26 execution (larger floating avatar + glass name capsule overlapping its lower edge) missing.
- FaceTime icon: blue `video.fill`-like glyph drawn bare on the bar, roughly 40px wide with a thick outline stroke making the lens heavy. Shape family right; colour (blue vs dark), container (none vs glass circle) and relative size wrong for iOS 26.
- Unsaved number correctly shows only "+1" readable with the rest blocked — keep this rule in the new capsule.

## Corrected header spec for episode 2+ (light mode)

1. Delete the solid header bar and divider. Thread runs full-height under a soft white frosted fade at the top; bubbles visibly slide under the header controls.
2. Back control: glass pill, top-left, ~44pt tall; black chevron.left + unread count in black when unread > 0, otherwise round glass circle with chevron only.
3. Centre: avatar ~56–64pt, photo/initial/silhouette as story requires; name/number in a glass capsule overlapping the avatar's lower edge, black semibold text, small grey › at the right end of the capsule. Unsaved number: "+1" readable, remaining digits blocked inside the capsule.
4. FaceTime: round glass button top-right matching back-button height; black `video.fill` glyph centred inside at roughly 55–60% of button width; no blue, no outline stroke.
5. Glass treatment: near-white translucent fill, subtle shadow, faint light edge; dark glyphs in light mode (white glyphs if a dark-mode thread is ever used).
6. Status bar unchanged (time, Dynamic Island, signal, 5G, battery). REC indicator stays outside the phone screen area as before.
7. Apply the same header inside miniature screenshots sent to Maya — screenshot theme must match the live thread theme.

Corrected mockup: `imessage-header-ios26-corrected.png` (same folder). It is a spec mockup drawn to the measurements above, not an Apple screenshot; final episode render should be checked frame-by-frame against a real iOS 26 reference screenshot before delivery.

## Sources

- Apple Newsroom, "Apple elevates the iPhone experience with iOS 26" (Liquid Glass design, Messages updates): https://www.apple.com/newsroom/2025/06/apple-elevates-the-iphone-experience-with-ios-26
- Apple, iOS 26 new features PDF (Liquid Glass toolbars/navigation in Messages): https://www.apple.com/au/os/pdf/All_New_Features_iOS_26_Sept_2025_AU_Final.pdf
- Apple Support, Make FaceTime calls on iPhone (tap FaceTime button top-right of Messages conversation; Audio/Video choice): https://support.apple.com/en-bw/guide/iphone/iph7801d5771/ios
- iOS 26 Messages layout measured from real screenshots (glass back/FaceTime buttons, 56pt centre picture, name glass capsule, frosted fade, #0088FF bubbles): https://faceless.so/tools/fake-imessage-generator
- Independent iOS 26 header measurements (34pt glass buttons, 64pt avatar, name pill with chevron): https://larpmaxxingapp.com/tools/imessage-generator
- Liquid Glass header component description (back pill with unread count, centred avatar/name pill, FaceTime button floating over messages): https://www.wesleykamau.com/imessage-ui/components/liquid-glass-header
