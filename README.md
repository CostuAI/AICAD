# AICAD — portfolio modeli CAD tworzonych z pomocą AI

Sześć części odtworzonych z rysunków technicznych i skanów 3D przez agentów AI,
w jednym formacie: parametryczne modele **SolidCraft 0.74** (`.sc`) + STEP.

- **Portfolio online:** https://costuai.github.io/AICAD/
- Każdy projekt ma streszczenie (podgląd 3D, wyniki, odnośniki) i pod nim część szczegółową: analizę krok po kroku z wykresami i zdjęciami użytymi w analizie, historię wersji i liczby.
- **Jeden plik do udostępniania:** [`site/index.html`](site/index.html) — działa offline, ma w środku
  podglądy 3D (GLB) i rysunki. Przyciski „Otwórz edytowalny model” i linki do plików prowadzą do strony online.
- **Edycja w przeglądarce:** `https://costuai.github.io/AICAD/viewer.html?model=<id>` otwiera model
  w SolidCraft z pełną historią operacji, szkicami i parametrami (bez instalacji).

| id | Projekt | Źródło | Status |
|---|---|---|---|
| `clamp1` | Obejma | rysunek | gotowy, z założeniami |
| `gear` | Koło zębate | skan 3D | gotowy, z założeniami |
| `piston` | Tłok | skan 3D | gotowy, z założeniami |
| `shaft1` | Wał | rysunek | gotowy, z założeniami |
| `sleeve3` | Tuleja | rysunek | gotowy |
| `blade` | Łopatka turbiny | skan 3D | model porównawczy |

Modele ze skanu (`gear`, `piston`, `blade`) mają w pliku `.sc` przezroczystą siatkę skanu
(uproszczoną do 80 tys. trójkątów) jako osobne ciało do porównania.

## Struktura

| Ścieżka | Zawartość |
|---|---|
| `site/index.html` | portfolio, jeden plik |
| `site/viewer.html` | otwiera `models/<id>.sc` w aplikacji SolidCraft (ta sama domena, plik podany aplikacji jak upuszczony) |
| `site/models/<id>.sc` | model natywny SolidCraft z zapisaną bryłą (otwiera się bez przeliczania) |
| `site/models/<id>.step` | eksport STEP (tylko bryła CAD) |
| `site/models/*_rysunek_*.pdf` | rysunki wykonane w projekcie (koło: D, tłok: F) |
| `site/models/input/` | dane wejściowe: rysunki źródłowe (JPG) i skany uproszczone do 80 tys. trójkątów (STL) |

Aplikacja SolidCraft (`site/app/`) nie jest w repozytorium: workflow
`.github/workflows/pages.yml` pobiera przy wdrożeniu oficjalny build webowy
[tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) (MIT OR Apache-2.0).
Pierwsze otwarcie edytora pobiera ok. 100 MB (skompresowane), potem przeglądarka trzyma je w pamięci.

Źródła, skrypty budujące i historia prac są w prywatnym repozytorium roboczym `AI_cad`
(`portfolio_work/`, `*/SolidCraft/build_*.py`).

Żaden model nie jest zwolniony do produkcji — brak uzgodnionych materiałów i tolerancji.
