---
description: Make a new animal × garment drop with Yas Min. Usage: /new-drop <animal> <garment>
---

New drop: animal = first words of $ARGUMENTS, garment = the rest.

1. Read CLAUDE.md and brief/template.md.
2. Write `drops/<slug>/drop.json`: copy the shape of `drops/black-leopard-bomber/drop.json` and fill it for this animal and garment:
   - the animal's signature mark (rosettes, stripes, scales, feathers) and a garment detail that echoes it
   - theme: bg = a flat studio colour that makes the animal pop, accent = the animal's eye colour, ink and bone stay
   - headline (2–4 words), intro (2–3 short lines), 3 captions, end line, one true animal fact for the band (check it with a web search)
   - all prompts from the brief template with the slots filled
   Show me drop.json and the credit quote, then continue unless I say stop.
3. Generate still A and still B (batch). Still B must use the Yas Min element.
4. Take 1 (omni_reference), then take 2 (video_extension forward). Quote each first.
5. Six product shots (batch), all with still B as image reference; portrait + walk-away also with the Yas Min element.
6. Archive the current live drop: move root `index.html` + `assets/` to `drops/<previous-slug>/`. Download the new drop's files into root `assets/`, join and encode the film, pull first/last frames, convert photos to JPG (max 1600 px long side, q82).
7. Copy `site/index.html` to root `index.html`, replace the `DROP` object with drop.json's `site` fields. Nothing else changes.
8. Commit and push to main. Vercel deploys it.
9. Report: credits used, any shot that needed a retry, path to the page.
