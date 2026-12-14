---
name: owndale-build
description: Design and build a new product for sale on Owndale.
---

# owndale-build

Identify the audience, the problem and the most useful capability. Inspect the controls, actual outputs and limitations. Preserve the visual identity. Never impose a dashboard or business workflow on another product.

- Build: plan a usable first screen, accessible controls and a repeatable demonstration during development. Use stable IDs, a clean reset, synthetic inputs where relevant and a visible result. Test small screens, touch, and installation instructions for installable web apps.
- Start by agreeing on a buyer and a recurring task. Define a small working release and its success criteria. Build the complete path from first use to a visible outcome. Avoid unnecessary dependencies. Document installation and any costs.

For games verify scoring and progression. For business tools verify calculations. For creative tools compare before and after. For agents and workflows verify a trigger and result. For unfamiliar products observe real use first. Keep a suitable existing icon. If the creator needs a new icon and you can create images, offer original artwork. Use one recognizable object that shows the main function. Center it on a distinctive full-bleed background with clear contrast, balanced spacing, subtle depth and light. Avoid generic symbols, small details, text and baked-in rounded corners. Check the icon at 32 pixels and 48 pixels with rounded corners. For optional style references, use /play/roamly.svg, /play/invoice.svg and /play/inbox.svg on the Owndale site that served these instructions. If working offline or the images are unavailable, follow the design guidance above. Do not copy the artwork. Show the icon to the creator for approval before including it. Run npx owndale demo check, validate and preview on the project. Check licensing, setup, secrets and portability. Ask before changes. Hand off to owndale-publish only on request.

## Mobile compatibility

For static and full-stack web apps, design for phones, tablets and desktops. Use a device-width viewport, responsive navigation, tables, charts, forms and dialogs. Keep controls large enough for touch. Include browser games and other products with a relevant web interface. Desktop-only products and tools without a web interface can report Not applicable.

With permission, test the main workflow at 360×640, 390×844, 430×932, 768×1024 and 1440×900. Use touch on phones. Check for clipped text, overlap, horizontal overflow, hidden controls, mouse-only actions and inaccessible results. Record the failing size and step. Ask before modifying an existing app. Retest after corrections.

Report Passed only after successful tests. Otherwise report Needs attention, Not tested when browser testing is unavailable, or Not applicable. Mobile issues do not block publication. Keep all security checks.

Use synthetic data and stable IDs. The mobile recording uses the desktop steps by default. If navigation differs, provide demo.mobileSteps in version 2 as a complete alternative workflow with the same result and the same 1–12 step rules. Check the result with expectText. Never remove masks to obtain video. Only use a successful phone recording for mobile promotion. Explain missing assets and offer another recording after corrections.
