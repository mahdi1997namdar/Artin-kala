---
name: artinkala-frontend
description: Use when changing the Artinkala storefront's HTML, CSS, layout, or responsive behavior.
---

# Artinkala frontend

Work on this project as a lightweight, static storefront built with HTML and CSS.

## Project conventions

- Preserve the existing HTML/CSS approach. Do not add a framework, build system, or dependency unless requested.
- Keep changes focused on the requested page or component; reuse existing classes and styles where practical.
- The storefront content is primarily Persian. Preserve its right-to-left reading order and existing visual direction.
- Keep existing local image and font paths intact. Before adding an asset reference, verify that the file exists in the project.
- Prefer external stylesheets over new inline styles, following the existing `style.css` pattern.
- Avoid adding JavaScript when the requested behavior can be achieved with semantic HTML and CSS.

## Implementation workflow

1. Read the relevant markup and styles before editing.
2. Make the smallest change that fully meets the request.
3. Check the result at narrow and wide viewport widths when layout is involved.
4. Confirm that local asset references and existing sections still work.
5. Report what changed and any checks that could not be run.
