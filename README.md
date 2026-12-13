# MiniSumo Agility – Dokumentacja sprzętowa (Hardware)

Repozytorium zawiera kompletną dokumentację mechaniczną oraz elektroniczną autonomicznego robota klasy MiniSumo **Agility**, zaprojektowanego i wykonanego w ramach pracy dyplomowej.

Konstrukcja spełnia wymagania regulaminowe kategorii MiniSumo (wymiary $\le 100 \times 100\text{ mm}$, masa $\le 500\text{ g}$) i wykorzystuje fuzję sensora optycznego **PMW3360** oraz jednostki inercyjnej **IMU (LSM6DS3TR-C)**.

## Struktura repozytorium

```text
.
├── mechanics/
│   ├── stl/             # Pliki gotowe do druku 3D (korpus, felgi, forma do opon)
│   └── step/            # Uniwersalne modele bryłowe CAD (.step)
└── electronics/
    ├── kicad/           # Pliki źródłowe projektu PCB (KiCad)
    ├── gerber/          # Pliki produkcyjne Gerber oraz wierceń
    ├── schematic.pdf    # Schemat ideowy w formacie PDF
    └── bom.csv          # Wykaz elementów (Bill of Materials)
