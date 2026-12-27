# AI Build Log: Checkout Fix

Mukund Srivastava · BITS Pilani · Track 1: Recover and Grow with AI
Scoping began Dec 23, 2026. Prototype and deliverables were built on Dec 27, 2026.

## Roles and ownership
| Area | My direction and decisions | AI execution (Claude) |
| --- | --- | --- |
| Problem selection | Requested a comparison of both tracks; selected Track 1 for customer impact | Market research and idea options, including Checkout Fix |
| Product scope | Required coverage of multiple failure cases for generalisation | Designed and coded the four-case flow |
| Differentiation | Set the bar for a more innovative, distinctive idea | Proposed the live-traffic framing and cross-store comparison |
| Experience design | Reviewed outputs and requested clearer, more visual versions | Built the redesign, deck and video |

## Tools and models
| Tool / model | Used for |
| --- | --- |
| Claude (Anthropic; Sonnet 5.6) | Reading the brief, researching Razorpay products, comparing ideas, writing prototype code, drafting the one-pager, deck, video script and this log |
| Kokoro v1.0 text-to-speech (voice am_michael) | Video voiceover |
| Playwright and FFmpeg, run by Claude | Screen capture and video assembly |

## Workflow and key prompts
I worked step by step: problem, feasibility and impact, design, build, then review. Key prompts, edited for grammar and clarity:

1. "Let's work step by step: understand the problem statement, identify what is feasible and most impactful, then design it for my review."
2. "Also evaluate the second problem statement."
3. "This covers only one case. We need to generalise the product."
4. "Make it more innovative. Take inspiration from how Google approaches things, without copying it."
5. "The prototype still looks somewhat blank, and the video feels basic."

## AI output I significantly improved
The first prototype showed only one case, a UPI failure. I asked for all cases, to check that different possibilities are handled and that the product generalises. It became one flow with four cases: UPI jam, card OTP failures, short outage (wait), and a problem in the store's own app (no reorder).

## AI errors corrected
The first version showed a 3-day test that needed about 7, and mixed two success metrics. Claude found and fixed both during a later improvement pass.

## Limitations, risks and verification
- Data, AI diagnosis, cross-store comparison, checkout changes and test results are simulated. No Razorpay integration.
- The merchant pain point is not validated.
- Segment-level checkout changes and overlap with Razorpay routing and downtime tools are unconfirmed.
- Risks: wrong diagnosis, privacy in cross-store comparison, misleading small samples. Proposed controls: merchant approval, evidence shown, minimum sample, stop rule, rollback.
- Verified so far: script syntax check, visual check of video frames, one-page length of the product note. The stop rule and learning are described, not implemented.
