# NYC Recycle

A static web app that helps New York City residents recycle correctly. 

## Features

- **Recycling basics** — an overview of what NYC's program accepts: metal, glass, rigid plastic, paper, cardboard, and cartons.
- **Bin color guide** — a breakdown of what belongs in each color bin (blue, brown, green, black).
- **Quick facts** — commonly misunderstood items (things people assume are recyclable but aren't, and vice versa), plus tips for sustainable habits.
- **Recycling Bin Game** (`game.html`) — an interactive game where players sort items into the correct bin, reinforcing the guide above.
- **Recycling & Sustainability Center Map** (`map.html`) — a map of recycling and sustainability center locations across NYC, pulled from `locations.json`.
- **Policy overview** — a summary of recent NYC/NY State recycling regulations, including the Zero Waste Act and the Bag-Waste Reduction Act.

## Tech stack

- HTML/CSS/JavaScript
- [Tailwind CSS](https://tailwindcss.com/) for styling (configured via `tailwind.config.js`, compiled output in `dist/`)

## Project structure

```
nyc-recycle/
├── index.html          # Main landing page with recycling info, bin guide, and quick facts
├── game.html            # Interactive recycling sorting game
├── game.json            # Game data (items/categories used by the game)
├── map.html             # Map of recycling/sustainability centers
├── locations.json       # Location data for the map
├── main.css             # Custom styles
├── static/               # Images (bin photos, etc.)
├── dist/                 # Compiled Tailwind CSS output
└── tailwind.config.js    # Tailwind configuration
```
