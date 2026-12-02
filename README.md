# Chytré citáty

Malé testovací repo. Ověřuje, jestli se skill pro Clauda dá přidat do webové
verze claude.ai přímo z GitHubu (jako marketplace pluginů) a jak rychle tam
dorazí nová verze.

Obsahuje jeden skill, `chytre-citaty`: na požádání vypíše jeden chytrý citát
s autorem a číslem verze skillu.

## Jak repo přidat

1. Na claude.ai otevři **Customize → Plugins**.
2. Klikni na **Add marketplace** a vlož `bavolna/chytre-citaty`
   (nebo `https://github.com/bavolna/chytre-citaty`).
3. V seznamu pluginů najdi **chytre-citaty** a klikni na **Add**.
4. V novém chatu napiš „dej mi chytrý citát“.

Na konci odpovědi je číslo verze (např. `chytre-citaty v1.0`). Když se v repu
vydá nová verze, poznáš podle něj, že už dorazila.

## Struktura

```
.claude-plugin/marketplace.json   seznam pluginů pro claude.ai
skills/chytre-citaty/SKILL.md     samotný skill
```
