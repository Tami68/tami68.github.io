# tami68.github.io

Stránka s mými WoW addony a blogem, anglicky a česky. Běží na GitHub Pages (Jekyll), adresa https://tami68.github.io (česky /cs/).

## Dva jazyky

| | Anglicky | Česky |
|---|---|---|
| Články | `_posts/` | `cs/_posts/` |
| Addony | `_addons/` | `_addons/cs/` |

Překladům dej stejné `ref:` (třeba `ref: ganklog-release`), přepínač jazyka pak vede přímo na druhou verzi. Bez překladu vede na hlavní stránku druhého jazyka.

## Nový článek do blogu

Přidej soubor do `_posts/` s názvem `RRRR-MM-DD-nazev.md`, třeba `_posts/2027-01-10-ganklog-release.md`:

```markdown
---
title: GankLog 1.0 is out
ref: ganklog-release
addons: [ganklog]
---
Text článku v Markdownu. První odstavec se ukáže jako úryvek na hlavní stránce.
```

`addons` je nepovinné: článek se pak ukáže i na stránce daného addonu (pokec, ganklog, dropkit).

## Addon vydán / nová verze

V `_addons/<addon>.md` i `_addons/cs/<addon>.md` uprav nahoře:

```yaml
status: released          # wip = V přípravě
version: 1.0.0
curseforge: https://www.curseforge.com/projects/<ID>
github_download: https://github.com/Tami68/<Addon>-download   # nepovinné: tlačítko „Stáhnout zip / instalátor“ + návod (_includes/install.html)
```

## Nový addon

Zkopíruj `_addons/pokec.md` a `_addons/cs/pokec.md`, změň `title`, `slug`, `ref`, `order`, texty a obrázky (logo a banner do `assets/img/`).

Po pushi GitHub stránku sám přestaví do minuty.
