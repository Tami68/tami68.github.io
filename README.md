# tami68.github.io

Stránka s mými WoW addony a blogem. Běží na GitHub Pages (Jekyll), adresa https://tami68.github.io.

## Nový článek do blogu

Přidej soubor do `_posts/` s názvem `RRRR-MM-DD-nazev.md`, třeba `_posts/2027-01-10-ganklog-release.md`:

```markdown
---
title: GankLog 1.0 is out
addons: [ganklog]
---
Text článku v Markdownu. První odstavec se ukáže jako úryvek na hlavní stránce.
```

`addons` je nepovinné: článek se pak ukáže i na stránce daného addonu (pokec, ganklog, dropkit).

## Addon vydán / nová verze

V `_addons/<addon>.md` uprav nahoře:

```yaml
status: released          # wip = V přípravě
version: 1.0.0
curseforge: https://www.curseforge.com/projects/<ID>
```

## Nový addon

Zkopíruj `_addons/pokec.md`, změň `title`, `slug`, `order`, texty a obrázky (logo a banner do `assets/img/`).

Po pushi GitHub stránku sám přestaví do minuty.
