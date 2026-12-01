# Drop engine

One site template, one config per drop. A drop = one garment worn by Yas Min, shown with one or more animals. The site has an animal switcher (#leopard, #tiger, …): the garment and product section stay, each animal brings its own film, colours, copy, fact and look photos. Layout, motion and pipeline stay fixed.

## Layout
- Repo root `index.html` + `assets/` = the LIVE drop (Vercel serves the root). Deployed automatically on push to main.
- `site/index.html` — the clean template. Everything a drop changes lives in the `DROP` object at the bottom.
- `drops/<slug>/drop.json` — the config for one drop (same shape as `DROP` under `site`, plus brief slots and Higgsfield job ids).
- Older drops are archived at `drops/<slug>/index.html` + `drops/<slug>/assets/` (served at /drops/<slug>/).
- Assets: `assets/coat/` (or the garment's name) = p-front/back/detail/lining.jpg, shared. `assets/<animal>/` = film.mp4, hero-first.jpg, hero-last.jpg, look-portrait.jpg, look-walk.jpg.
- Add an animal = one object in `DROP.animals` + one `assets/<animal>/` folder. Nothing else changes.
- `.vercelignore` keeps the engine files off the public site.
- `brief/template.md` — the generation brief with {{slots}}.

## Fixed rules
- **Brand:** Benjamin, with the small subline "voorbeeld premium kleding" under the logo. `DROP.brand` / `DROP.subline`.
- **Type:** all big capital text uses Supreme Extrabold (self-hosted in `assets/fonts/`, Fontshare FFL licence, allowed for our own sites). Body Familjen Grotesk, labels Azeret Mono. Supreme is wide: test headlines at 320 px and 375 px wide, nothing may overflow.
- **Model:** Yas Min in every drop. Higgsfield element id `ea5f40fd-652a-4771-8e13-4571de9db463` (handle `yasmin`). Put `<<<ea5f40fd-652a-4771-8e13-4571de9db463>>>` in every prompt that shows her. Never use a generated image of her as a face reference — only the element. That stops the face drifting.
- **Garment consistency:** the garment's own reference photo (in drop.json) goes into every shot that shows it. Product shots are made once per garment, not per animal.
- **Styling:** bare hands with silver rings. No gloves.
- **Accent colour** = the animal's eye colour, used on the page only (ring, progress line, buy button). No yellow gloves or other accessories in that colour on Yas Min.
- **Cost:** Yas Min drop ≈ 200 Higgsfield credits (stills ~10, product shots ~30, two 5 s Seedance 2.5 1080p takes ~160). Quote with `estimate_*_cost` before each video. Never retry a failed generation without saying so.
- **Models:** stills + product shots `gpt_image_2_6` (quality high, 2k). Film `seedance_2_5`: take 1 `omni_reference` (start_image = still A, image_references = still B + Yas Min portrait), take 2 `video_extension` forward from take 1.
- **Finish:** join takes with ffmpeg, check the seam (mean pixel diff last→first frame), first frame → hero-first.jpg, last → hero-last.jpg, encode H.264 CRF 24 + AAC, keep film.mp4 under 15 MB.
- **Page:** never change layout per drop. Only `DROP`. Copy is short, no AI-sounding lines.
