---
name: show-the-product
description: Design, implement, or audit a product page, launch section, interactive demo, or technical explainer for any brand. Use when asked for a cinematic product hero with an animated backdrop, a looping walkthrough the visitor can take over, or technical diagrams. Keep the existing product identity and the scope of the requested surface.
---

# Show the Product

Give visitors a concrete promise and a working example they can inspect in the first screen. Start from the product's own material. When a reference is provided, extract its rhythm, proportions and interaction patterns. Leave its brand, claims, code and artwork with the original owner.

For an original, self-contained example, open [the interactive study](assets/study.html). It demonstrates the proportions, textured light, live state changes and a ruled technical section with a fictional audio editor. Adapt individual techniques. Choose imagery and controls that belong to the actual project.

## Find the story

- On an existing project, inspect its public page, a representative product screen and its design tokens. Keep its mark, fonts, CTA conventions, localization, routes, analytics and accessibility behavior. Scope changes to the requested section. Use an existing demo if it already shows the right interaction.
- For a new product, pick one visitor, their question, the object they work on and the outcome they can check. Choose a motif derived from that object. A simple working sample can carry the page before a live service exists. Identify simulated data clearly.
- For a full page, map the product’s main capabilities to questions a visitor would ask. Choose a promise broad enough to cover the most important ones. Give each section a different job. A scheduling tool might let visitors choose a time in the demo, show how it handles a conflict in the diagram, and show the updated calendars in the result. For a single feature page, stay with that feature.
- Write the shortest concrete headline that names that outcome. Pair it with one constraint or differentiator and one primary action the visitor can actually complete. Only include secondary proof such as customer names, numbers or deployment options with a source.

## Compose the page

Use the rows that serve the brief. The ranges below are starting points at normal desktop scale.

| Moment | Treatment |
| --- | --- |
| Entry | Slim horizontal navigation on a solid surface, one fine lower rule. An announcement earns space only for a real offer or event. For centered links, give the logo and actions equal outer grid tracks. Collapse navigation before the longer side collides with the center. On a long scroll, keep the identity and useful action available without obscuring anchor targets. |
| Hero | Center a tightly set sans headline, usually two balanced lines. Try 56–80 px, line height 1.02–1.1 and tracking around −0.04em. Set the quieter supporting sentence at 17–20 px within about 52 characters per line. Group actions nearby. Avoid an extra eyebrow repeating the title. |
| Atmosphere | Let a wide band of textured light cross the full bleed behind the hero and fade under the demo. Build an original weave from the product's material, such as waveform strokes, layers of paper, stitched contours or plotted routes. Concentrate detail near an edge, keep a low-contrast pocket behind text and use a solid fallback. |
| Product | Bring the actual working surface into the first viewport. Try a single broad plane with 4–7% side gutters, capped near 1200 px. Give it one clear top edge. Avoid stacking a browser mock around a window inside another card. Use legible native controls and realistic content. |
| Explanation | After the dense demo, allow a quieter headline and one diagram showing how inputs become an outcome. Use aligned hairlines, sparse registration marks, dots or a single highlighted path. Anchor short captions to the part they explain. Reserve monospace for values and coordinates. |
| Detail | Switch to smaller left-aligned text. A shared grid of numbered steps, a before/after comparison, or one synchronized figure can explain complexity. Let rules divide adjacent cells. Keep one spacing system across sections. |
| Decision | Resolve the buyer's hardest objection, show relevant evidence or limits, then repeat the useful action. Include comparison, trust or pricing sections only if they help this decision. |

Use deep ink, warm white and one signal color when starting without a brand. In a light identity, use paper, dark ink and translucent strokes. Preserve contrast between large expanses and fine details in either theme. Reserve vivid color for the result and actions. A wall of identical cards, generic glowing blobs or scattered badges erases the hierarchy.

## Make it work

Give the visitor a small decision that changes the evidence. When an example continues across sections, keep its names, units and numbers consistent. Give a new example its own context. Derive labels, charts and totals from one state. Make the first still frame useful. A diagram's labels should explain the relationship even if motion is off. Keep controls keyboard accessible, support reduced motion, and avoid mandatory scroll animation or automatic sound.

For a collaboration product, show a conversation becoming an assigned item with the original context intact. For a physical product, let someone change a material and inspect the corresponding section drawing and dimensions. In an existing app, use the relevant pattern locally, such as a comparison in onboarding. Keep daily navigation and information density familiar.

## Direct the motion

For a full landing page, plan the still frame and the next ten seconds together. Keep motion tied to the story and the visitor in control.

- **Behind the title** let texture travel slowly through light and shade. Draw a continuous cycle from the same material as the still. Keep the center calm throughout. A compact silent inline loop with a matching poster or independently animated CSS layers works well. Reserve its dimensions. Check the seam and the brightest frame.
- **Inside the product** show a complete decision and result without waiting for a click. Hold the starting state, highlight a real target, change a field or open a detail, let the update register, then loop. Prefer a scripted live interface for a hands-on demo. When showing a recording, start muted and inline, include captions for speech, expose play/pause and offer a clear switch to the working example. Enable audio only on an explicit sound action.
- **Hand control over** on pointer, touch or keyboard interaction with the example. Stop the timeline before the next step. Preserve the current selection and keyboard focus until the visitor restarts. Suppress repetitive live-region announcements during playback. Reserve room for the largest state.
- **Explain the mechanism** using an exploded stack for stages or dotted paths for several inputs feeding one result. Use thin isometric outlines and a sparse dot grid, with a brighter pulse along the active path. Align short annotations to nodes, use small corner ticks sparingly and place a ruled row of readable details underneath. Reuse the example's data. At the closing action, echo one motif such as a receding pixel field around the edges.
- **Budget for attention and power** with a visible pause control, reduced-motion stills, idle offscreen media and no timers in hidden tabs. Keep the page usable if autoplay is blocked. Do not capture scrolling to run the tour.

## Verify the result

Read just the headline, demo choices, section headings and final action in order. Would a first-time visitor mistake one feature for the entire product? If two sections answer the same question, combine them or use one to show a missing part of the workflow.

Match the deliverable to the request. For a review, give prioritized changes tied to the surface. For implementation, use the project's stack and test the result. Inspect the full scroll at wide and narrow widths, a short laptop height and the longest supported copy. Check the first visible part of the demo, navigation alignment against the viewport, sticky overlaps, contrast, keyboard focus and every state change. At narrow widths, redraw diagrams vertically or turn them into labeled steps. Keep real text readable. Observe a complete loop and interrupt it mid-step. Verify no surprise sound, reset, jump or focus change. Report any unverified states.
