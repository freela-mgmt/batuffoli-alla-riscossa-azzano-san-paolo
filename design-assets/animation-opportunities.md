# First-layout animation opportunities

Read-only sweep of studio.tsx and design-system/index.tsx against the actual Kireys blueprint.

| Candidate | Frequency | Purpose | Speed/function | Decision |
| --- | --- | --- | --- | --- |
| Mobile drawer | Occasional | Spatial consistency | Measured300ms linear transform; no reading movement | Keep source timing; preserve intermediate transform on interruption |
| Official player | Occasional | Prevent jarring change/state indication |200ms strong ease-out scale.97/opacity; keyboard immediate | Already implemented; no further effect |
| Contact buttons | Occasional | Feedback |160ms.97 press, reduced immediate | Already implemented |
| Static service/gallery cards | Reading | No demonstrated motion purpose | Movement hinders information | Reject entrance/reveal/loop |
| Hero animals and paws | First visit | Decoration alone | Source is static | Reject float/parallax; preserve composition |
| Products/price information | Reading | No demonstrated motion purpose | Avoid moving facts | Reject |

No 3D/scroll SDK needed. The sole implementation handoff is interruption cleanup in the source-authoritative native drawer; no extra decorative animation.
