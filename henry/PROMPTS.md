# Media prompts – Henry hat Hunger

Save each result into `henry/assets/` with the exact filename. Until a file exists, the page shows a warm gradient instead.

Shared style (append to every prompt):
> warm natural morning light, cozy independent café, palette of espresso brown, caramel, cream and a touch of terracotta, shallow depth of field, editorial food photography, no text, no logos, no people's faces

## Nano Banana 3 (images)

| File | Format | Prompt |
|---|---|---|
| `hero.jpg` | 16:9, 1920×1080 | Overhead close-up of a ceramic cup of cappuccino with latte art on a worn oak table, a flaky croissant beside it, soft steam, crumbs, morning sun raking from the left. Centered subject, calm space at top and bottom. |
| `fruehstueck.jpg` | 4:5, 1200×1500 | A generous breakfast plate: soft scrambled eggs, sourdough toast with butter, fresh herbs, cherry tomatoes, small bowl of yogurt with berries, on a linen napkin, 45° angle. |
| `kuchen.jpg` | 4:5, 1200×1500 | A slice of homemade crumble cake (Streuselkuchen) on a vintage plate with a fork, rest of the cake blurred on a glass stand behind, sugar dust in the light. |
| `kaffee.jpg` | 4:5, 1200×1500 | Barista hands pouring steamed milk into a flat white, latte art forming a tulip, chrome espresso machine softly blurred behind, warm tungsten glow. |

Tip: generate `hero.jpg` first and use it as the style reference for the others so they match.

## Google Flow (videos, Veo)

| File | Format | Prompt |
|---|---|---|
| `hero.mp4` | 16:9, 1080p, 4–6 s, seamless loop, no audio | Slow locked-off overhead shot of a cappuccino with latte art on an oak table, gentle steam curling up, sunlight shimmer moving softly across the foam, croissant at frame edge. Almost still, cinematic, perfectly loopable – first and last frame identical. Use `hero.jpg` as the start frame (Frames to Video). |
| `atmosphaere.mp4` | 16:9, 1080p, 8 s, loop, no audio | Slow dolly through a cozy café interior at golden hour: blurred warm pendant lights, cake display with pastries, steam from a cup in the foreground, dust floating in sunbeams. No recognizable faces, no signage text. Dreamy, shallow depth of field. |

Export as MP4 (H.264). Keep each video under ~6 MB (e.g. HandBrake, 1080p, RF 26) so the page loads fast.

## Still to fill in
In `index.html`, the "Besuch" section has bracketed fields: address, opening hours, phone, email. I couldn't reach henryhathunger.de from here, so please supply them.
