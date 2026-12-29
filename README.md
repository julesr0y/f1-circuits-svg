# F1 Circuits SVG

> **Disclaimer:** This is an independent, unofficial project. It is not affiliated with, endorsed by, or associated with Formula 1, Formula One Management (FOM), the FIA, or any other project or organization.

This repository contains SVG layouts and historical evolutions of all circuits that have hosted at least one Formula 1 World Championship Grand Prix.

- Evolutions only concern the track layout (not pitlane changes, resurfacing, or track widening).
- All layouts are provided in **minimal** SVG format (`viewBox="0 0 500 500"`).

### Included circuits

<details>
  <summary>78 circuits (160 layouts)</summary>
  • Adelaide Street Circuit (Adelaide) <br>
  • Ain-Diab Circuit (Casablanca) <br>
  • Aintree Motor Racing Circuit (Aintree) <br>
  • Algarve International Circuit (Portimão) <br>
  • Anderstorp Raceway (Anderstorp) <br>
  • Autodromo Internazionale Enzo e Dino Ferrari (Imola) <br>
  • Autodromo Internazionale del Mugello (Scarperia e San Piero) <br>
  • Autodromo Nazionale Monza (Monza) <br>
  • Autódromo Hermanos Rodríguez (Mexico City) <br>
  • Autódromo Internacional Nelson Piquet (Rio de Janeiro) <br>
  • Autódromo José Carlos Pace (São Paulo) <br>
  • Autódromo Juan y Oscar Gálvez (Buenos Aires) <br>
  • Autódromo do Estoril (Estoril) <br>
  • Automobil-Verkehrs- und Übungs-Straße (Berlin) <br>
  • Bahrain International Circuit (Sakhir) <br>
  • Baku City Circuit (Baku) <br>
  • Brands Hatch (Fawkham) <br>
  • Buddh International Circuit (Greater Noida) <br>
  • Bugatti Circuit (Le Mans) <br>
  • Caesars Palace (Las Vegas) <br>
  • Canadian Tire Motorsport Park (Bowmanville) <br>
  • Charade Circuit (Clermont-Ferrand) <br>
  • Circuit Bremgarten (Bern) <br>
  • Circuit Gilles Villeneuve (Montreal) <br>
  • Circuit Mont-Tremblant (Mont-Tremblant) <br>
  • Circuit Park Zandvoort (Zandvoort) <br>
  • Circuit Paul Ricard (Le Castellet) <br>
  • Circuit Zolder (Heusden-Zolder) <br>
  • Circuit de Barcelona-Catalunya (Montmeló) <br>
  • Circuit de Monaco (Monte Carlo) <br>
  • Circuit de Nevers Magny-Cours (Nevers) <br>
  • Circuit de Spa-Francorchamps (Spa) <br>
  • Circuit of the Americas (Austin) <br>
  • Circuito da Boavista (Porto) <br>
  • Circuito de Jerez (Jerez de la Frontera) <br>
  • Circuito de Madring (Madrid) <br>
  • Circuito de Monsanto (Lisbon) <br>
  • Circuito de Montjuïc (Barcelona) <br>
  • Circuito del Jarama (Madrid) <br>
  • Detroit Street Circuit (Detroit) <br>
  • Dijon-Prenois (Dijon) <br>
  • Donington Park (Leicestershire) <br>
  • Fair Park (Dallas) <br>
  • Fuji Speedway (Oyama) <br>
  • Hockenheimring (Hockenheim) <br>
  • Hungaroring (Budapest) <br>
  • Indianapolis Motor Speedway (Indianapolis) <br>
  • Istanbul Park (Istanbul) <br>
  • Jeddah Corniche Circuit (Jeddah) <br>
  • Korea International Circuit (Yeongam) <br>
  • Kyalami Racing Circuit (Midrand) <br>
  • Las Vegas Street Circuit (Las Vegas) <br>
  • Long Beach (Long Beach) <br>
  • Losail International Circuit (Lusail) <br>
  • Marina Bay Street Circuit (Singapore) <br>
  • Melbourne Grand Prix Circuit (Melbourne) <br>
  • Miami International Autodrome (Miami Gardens) <br>
  • Nivelles-Baulers (Nivelles) <br>
  • Nürburgring (Nürburg) <br>
  • Okayama International Circuit (Aida) <br>
  • Pedralbes Circuit (Barcelona) <br>
  • Pescara Circuit (Pescara) <br>
  • Phoenix Street Circuit (Phoenix) <br>
  • Prince George Circuit (East London) <br>
  • Red Bull Ring (Spielberg) <br>
  • Reims-Gueux (Reims) <br>
  • Riverside International Raceway (Riverside) <br>
  • Rouen-Les-Essarts (Rouen) <br>
  • Sebring International Raceway (Sebring) <br>
  • Sepang International Circuit (Sepang) <br>
  • Shanghai International Circuit (Shanghai) <br>
  • Silverstone Circuit (Silverstone) <br>
  • Sirius Autodrom (Sochi) <br>
  • Suzuka Circuit (Suzuka) <br>
  • Valencia Street Circuit (Valencia) <br>
  • Watkins Glen International (Watkins Glen) <br>
  • Yas Marina Circuit (Abu Dhabi) <br>
  • Zeltweg (Zeltweg) <br>
</details>

### Styles

All layouts are available in **minimal** style (track layout only) across **4 visual variants** (backgrounds are transparent in the actual SVG files; solid backgrounds are added in the previews below for visibility):

- **Black** (`circuits/minimal/black/`):

  <img src="readme/minimal/kyalami-2.svg" alt="Kyalami" width="150" height="150">

- **Black outline** (`circuits/minimal/black-outline/`):

  <img src="readme/minimal/spa-francorchamps-3.svg" alt="Spa-Francorchamps" width="150" height="150">

- **White** (`circuits/minimal/white/`):

  <img src="readme/minimal/estoril-2.svg" alt="Estoril" width="150" height="150">

- **White outline** (`circuits/minimal/white-outline/`):

  <img src="readme/minimal/monza-2.svg" alt="Monza" width="150" height="150">

A **detailed** style (track layout, starting line, track direction) is also available in the `circuits/detailed/` directory for circuits from 2026 and 2027 season (also **4 visual variants**):

- Example with **white-outline**:

 <img src="readme/detailed/istanbul-1.svg" alt="Istanbul" width="150" height="150"> 

### Structure

```text
.
├── README.md
├── package.json
├── circuits.json                  # Metadata for all 78 circuits and 160 layouts
├── circuits/
│   └── minimal/
│       ├── black/                 # Solid black stroke (#000, stroke-width="20")
│       ├── black-outline/         # Black outer stroke (#000, 20) + white inner stroke (#fff, 5)
│       ├── white/                 # Solid white stroke (#fff, stroke-width="20")
│       └── white-outline/         # White outer stroke (#fff, 20) + black inner stroke (#000, 5)
│   └── detailed/
│       ├── black/                 # Solid black stroke (#000, stroke-width="20")
│       ├── black-outline/         # Black outer stroke (#000, 20) + white inner stroke (#fff, 5)
│       ├── white/                 # Solid white stroke (#fff, stroke-width="20")
│       └── white-outline/         # White outer stroke (#fff, 20) + black inner stroke (#000, 5)
│
├── readme/                        # Preview SVGs used in this README
└── scripts/
    └── personalize-f1-orientation.js
```

About the `layouts` key in `circuits.json`:
- Each layout uses the circuit `id` followed by `-<number>` (e.g. `monza-1`, `monza-2`, ...).
- Each layout lists the seasons during which it was used (e.g. `"1958,1960-1962"`).

### Manual customisation

All SVGs use `viewBox="0 0 500 500"`. By default, `stroke-width` is set to `20` for the main/outer stroke and `5` for the inner outline stroke:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 500">
  <path d="M ... Z" fill="none" stroke-linecap="round" stroke-linejoin="round" stroke="#000" stroke-width="20" />
</svg>
```

You can easily customise colors (`stroke`), thickness (`stroke-width`), or display size directly via CSS or SVG attributes.

### Automatic customisation using scripts

`scripts/personalize-f1-orientation.js` rotates the SVG files to match the official Formula 1 orientation for every layout that defines an `f1-orientation` angle in `circuits.json`. During rotation, the canvas is expanded to `viewBox="0 0 600 600"` and centered automatically so the layout never clips.

Run with Node.js:

```bash
npm run personalize:f1-orientation
```

Generated files are saved in `circuits/f1-orientation/` across the minimal and detailed styles.

### Sources

The following sources were used to create the track layouts and document `circuits.json`:

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Wikipedia](https://en.wikipedia.org/wiki/List_of_Formula_One_circuits)
- [Motorsport Magazine](https://www.motorsportmagazine.com/database/circuits/)
