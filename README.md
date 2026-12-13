# dungeon-core

Le vocabulaire commun aux bibliothèques et aux éditeurs de donjons : des points, des grilles
et des tirages aléatoires. Bibliothèque C++20 sans dépendance, composée uniquement d'en-têtes.

| En-tête | Contenu |
|---|---|
| `dg/core/Geometry.hpp` | `Point`, `Rect`, `Directions`, `distance2` |
| `dg/core/Grid.hpp` | `Grid<T>`, une grille de valeurs |
| `dg/core/Rng.hpp` | `Rng`, `hashText`, `hashCell` |

## Dépendances

Aucune : la bibliothèque n'utilise que la bibliothèque standard du C++20.

Les cinq bibliothèques de la famille, chacune dans son dépôt :

```
dungeon-core ─┬─ dungeon-algo
              └─ dungeon-map ── dungeon-render ── dungeon-ui
```

## Utilisation

```cmake
include(FetchContent)
FetchContent_Declare(dungeon_core
    GIT_REPOSITORY https://github.com/christophedlr-ia/Dungeon-Core.git
    GIT_TAG v0.1.0)
FetchContent_MakeAvailable(dungeon_core)
target_link_libraries(mon-editeur PRIVATE dg::core)
```

```cpp
#include "dg/core/Grid.hpp"
#include "dg/core/Rng.hpp"

dg::Grid<int> heights(60, 42);              // remplie de 0
dg::Rng rng(dg::hashText("BM-ABC"), "relief");
for (int& h : heights)
    h = rng.range(0, 9);

heights[{3, 4}] = 5;                        // rapide, la case doit être dans la grille
const int edge = heights.at(-1, 0, 99);     // vérifié : 99, car hors de la grille
```

## Garanties

- **`Rng`, `hashText`, `hashCell` et l'ordre de `Directions` ne changent jamais.** Une graine doit
  toujours redonner le même donjon ; les tests comparent ces tirages à des valeurs figées.
- **Attention à l'ordre des tirages.** C++ ne fixe pas l'ordre d'évaluation des arguments d'une
  fonction : `f(rng.range(0, 9), rng.range(0, 9))` peut donner un résultat différent selon le
  compilateur. Il faut tirer chaque valeur dans sa propre variable.
- **`Grid` :** `[]` ne vérifie rien ; `at`, `set` et `fill` acceptent les cases hors de la grille.

## Ce qui entre ici

Un élément n'a sa place dans `dungeon-core` que s'il sert à au moins deux bibliothèques et ne
connaît rien aux donjons.

## Compiler et tester

Prérequis : CMake 3.24 ou plus, Git et un compilateur C++20 (essayé avec GCC 16 sous Linux).

```sh
cmake -S . -B build
cmake --build build
ctest --test-dir build
```

| Option | Effet |
|---|---|
| `DG_CORE_TESTS` | compile les tests |

Les tests ne sont compilés que si la bibliothèque est le projet principal, pas quand un autre projet l'inclut.

| Test | Vérifie |
|---|---|
| `core-geometry` | points, rectangles, distances, ordre des directions |
| `core-grid` | accès aux cases, dans la grille et en dehors |
| `core-rng` | tirages et hachages, comparés à des valeurs figées : ils ne doivent jamais changer |

## Versions

| Version | Changements |
|---|---|
| v0.1.0 | Première version, extraite de Dungeon-Generator avec son historique. |

## Licence

MIT, voir [LICENSE](LICENSE).
