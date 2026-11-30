# Changelog

## v1.0.2 [unreleased]

- Rename the ISRU contract `Forbidden = JNSQLindor` on every occurrence: the key is multi-valued and the previous edit only changed the first one, left by classic JNSQ.
- Rename JNSQ-Reborn's ResearchBodies node even when ResearchBodies is not installed (the node exists anyway; `check_cache.py` reported it as a leftover).
- `check_cache.py` ignores Kopernicus' `Kopernicus_config_backup` snapshot, taken before `:FINAL` and never written back.
- Validated against JNSQ-Reborn 1.0.1; verified inert on stock KSP and on classic JNSQ without JNSQ-Reborn.

## v1.0.1

- Rename Firefly, Kerbalism, Distant Object and PlanetShine body nodes even when the consumer mod is not installed (the nodes exist anyway; `check_cache.py` reported them as leftovers).
- Remove the stock-Kerbin bases shipped by Kerbin Side Remastered and Ordinary Konstruction Co (their models are used by JNSQ-Reborn, their placements assume the stock Kerbin); `--gamedata` option to read the groups from the installed packs.

## v1.0.0

- First release, generated against JNSQ-Reborn v1.0.0 (31 prefixed bodies).
- `00_DedupeLeftovers.cfg`: removal of the classic-JNSQ / stock EVE / Firefly / Scatterer configs that would otherwise load twice (`:FINAL`, applied first).
- `01_StockNames.cfg`: rename of bodies and of every JNSQ-Reborn config keyed on them (`:FINAL`).
- `02_Fixes.cfg`: re-applies the Kerbin `initialRotation` offset that JNSQ-Reborn's `OffsetTime.cfg` schedules in a pass that runs too early.
- Tools: `generate.py`, `check_reborn.py`, `check_cache.py`.
