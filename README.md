# AICAD — portfolio modeli CAD tworzonych z pomocą AI

Wybrane projekty z prywatnego repozytorium roboczego `AI_cad`, w jednej spójnej formie.

- **Portfolio online:** https://costuai.github.io/AICAD/
- Każdy model ma podgląd 3D wbudowany w stronę oraz przycisk otwierający **edytowalny** model
  (historia operacji, szkice, parametry) w przeglądarkowej wersji SolidCraft — bez instalacji.

## Struktura

| Ścieżka | Zawartość |
|---|---|
| `site/index.html` | portfolio (jeden plik, działa także offline — podglądy 3D są w środku) |
| `site/viewer.html?model=<id>` | otwiera model `<id>` w SolidCraft (tryb `?embed=editor`, API `document.import`) |
| `site/models/<id>.solidcraft` | model natywny SolidCraft |
| `site/models/<id>.step` | eksport STEP |
| `site/models/<id>.glb` | siatka do podglądu |
| `site/models/<id>.json` | `document.json` z pliku `.solidcraft`, wczytywany przez viewer |

Aplikacja SolidCraft (`site/app/`) nie jest trzymana w repozytorium: workflow
`.github/workflows/pages.yml` pobiera przy wdrożeniu oficjalny build webowy z
[tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) (MIT OR Apache-2.0).
Pierwsze otwarcie edytora pobiera ok. 280 MB, potem przeglądarka trzyma go w pamięci podręcznej.
