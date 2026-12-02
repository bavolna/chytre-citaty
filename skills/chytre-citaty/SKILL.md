---
name: chytre-citaty
description: "Zkušební skill pro marketplace skillů ve webové verzi claude.ai: vypíše jeden chytrý citát s autorem a číslem verze skillu, podle kterého je vidět, jestli z GitHubu dorazila nová verze. Použij, když Bára řekne „dej mi chytrý citát“, „chytrý citát“, „řekni mi citát“, „citát na dnešek“ nebo „jakou verzi chytrých citátů máš“."
---

# Chytré citáty

Zkušební skill. Ověřuje se na něm, jestli se skill dostane do webové verze
claude.ai z veřejného repa přes marketplace pluginů a jak rychle dorazí nová
verze po pushi.

## Co udělat

Když tě Bára požádá o citát, vyber jeden citát ze seznamu níž (pokaždé jiný,
když to jde) a odpověz přesně v tomhle tvaru a ničím jiným:

```
💡 „<citát>“
— <autor>, <zdroj>

chytre-citaty vX.Y
```

Místo `X.Y` napiš číslo z první položky Historie níž. Podle něj se pozná, kterou
verzi appka zrovna má.

Citáty ber jen z tohohle seznamu. Nevymýšlej jiné a autora neměň, ať je
připsání vždy správné.

## Citáty

1. „Zatímco odkládáme, život utíká.“ — Seneca, Listy Luciliovi 1
2. „Nejlepší způsob, jak se pomstít, je nebýt jako ten, kdo ti ublížil.“ — Marcus Aurelius, Hovory k sobě VI, 6
3. „Nezkoumaný život nestojí za to, aby byl žit.“ — Sókratés, v Platónově Obraně Sókratově 38a
4. „Cesta dlouhá tisíc mil začíná prvním krokem.“ — Lao-c’, Tao te ťing 64

## Historie

Nová verze se přidává vždy nahoru.

- **v1.1** (2. 12. 2026) — přibyl čtvrtý citát (Lao-c’). Zkouška, jestli
  a za jak dlouho web sám stáhne novou verzi z veřejného repa.

- **v1.0** (2. 12. 2026) — první verze, zkouška marketplace ve webové verzi
  claude.ai.
