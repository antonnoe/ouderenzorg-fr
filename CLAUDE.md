# CLAUDE.md

Repo: ouderenzorg-fr

## Wat dit is
Dossier ouderenzorg voor Nederlandstaligen in Frankrijk: content en structuur voor de zorgtak van Café Claude en voor de consolidatie van 9 naar 5 of 6 artikelen op Infofrankrijk.com. Levenslooproute in 6 fasen (0 tot 5). Het is een documentenrepo, geen applicatie.

## Live adres
Niet in de repo vastgelegd. `vercel.json` zet op alles `X-Robots-Tag: noindex, nofollow` en `robots.txt` staat op `Disallow: /`.

## Opbouw
- `README.md`, `STRUCTUUR.md` (projectstructuur, fases, bronhiërarchie), `cc-branch-structuur.md` (voorstel voor de tak ouderenzorg in Café Claude)
- `fases/` (nu alleen `fase-0-orientatie.md`)
- `bronnen/` (`bronneninventaris.md`, `bedragen-2026-geverifieerd.md`, `github-inventaris.md`)
- `if-dossier/` (`dossier-skelet.md`, `index.html`, `ouderenzorg-dossier-v1.html`, `ouderenzorg-dossier-v1-script.html`: WordPress/Divi-klare dossiertekst)
- `peil/waarden.json` (kopie van de waarden uit Peil, het parameterregister)
- `tests/` (`peil.test.mjs`, `rekenwijze.test.mjs`)
- `.github/workflows/peil-controle.yml`, `vercel.json`, `robots.txt`

## Techniek
Markdown en losse HTML-fragmenten, geen package.json, geen build. Tests zijn Node-scripts zonder afhankelijkheden en zonder netwerk: `node tests/peil.test.mjs` en `node tests/rekenwijze.test.mjs`.

## Externe diensten en namen van omgevingsvariabelen
Geen omgevingsvariabelen in de code. Vercel (alleen headers via `vercel.json`). Het dossier is bedoeld voor WordPress/Divi op Infofrankrijk.com en gebruikt zelf gehoste lettertypen (fonts/, geladen van ouderenzorg-fr.vercel.app); het noemt DossierFrankrijk, een AI-assistent-widget (iframe) en de abonnee-check via `[ifr_member_attr]`.

## Hoe het live gaat
Niet in de repo vastgelegd. De dossiertekst in `if-dossier/` wordt als HTML in WordPress/Divi geplaatst. De workflow `peil-controle.yml` draait `node tests/peil.test.mjs` bij elke push, wekelijks (maandag) en handmatig.

## Regels en besluiten
Uit `STRUCTUUR.md`, Werkafspraken:
- Git commits onder het account van de eigenaar
- Feitelijke claims verifiëren tegen AAA-bronnen
- Nooit op één bron vertrouwen bij bedragen of termijnen
- Voor de volledige regels: zie de repo `antonnoe/anton-ai-werkwijze`

Uit `STRUCTUUR.md`, Bronhiërarchie: AAA (pour-les-personnes-agees.gouv.fr, service-public.fr, legifrance.gouv.fr, has-sante.fr, ameli.fr), AA (zorginstituutnederland.nl, svb.nl), A (infofrankrijk.com).

Uit `peil/waarden.json`: de waarden zijn een kopie uit Peil en worden bijgewerkt door de Peil-agent.

Laatst nagelopen: 5 november 2026
