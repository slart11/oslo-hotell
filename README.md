# Oslo-hotell (pskinnes.no/oslo)

Cloudflare Worker som serverer hotelloversikten på [pskinnes.no/oslo](https://pskinnes.no/oslo) for helgen **21.–23. mai 2027** (4 personer, 1 familierom eller 2 rom med minst 1 rullestoltilpasset HC-rom).

## Innhold
- Interaktivt kart (Leaflet + OpenStreetMap, med innebygd SVG-reservekart) med priser og HC-status på mouseover
- Sammenligningstabell for 10 sentrumshoteller i Oslo med filtre for 1 rom vs. 2 rom, sortering og HC-status
- Ferdig e-postmal for forespørsel om rullestoltilpasset rom (HC-rom) med `mailto:`-lenke og kopieringsknapp
- Direktesøk-lenker for 21.–23. mai 2027

## Filer
- `worker.js` – Cloudflare Worker med komplett HTML, CSS og JS
- `wrangler.jsonc` – Cloudflare Workers-konfigurasjon med ruter for `pskinnes.no/oslo`
