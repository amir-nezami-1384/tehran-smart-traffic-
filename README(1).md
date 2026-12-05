# Tehran Smart Traffic

A responsive, bilingual educational website about graph theory, urban traffic networks, Dijkstra routing, and the concept of Graph Neural Networks (GNNs).

## Project files
- `index.html` — complete static website (HTML, CSS, JavaScript)
- `vercel.json` — rewrites `/presentation.html` to the single-page app

## Run locally
Open `index.html` in a browser. For the presentation route, use a local static server that supports rewrites, or open `index.html?view=presentation`.

## Deploy to Vercel
1. Upload these files to the root of your GitHub repository.
2. Import the repository in Vercel.
3. Choose **Other** as the framework preset.
4. Leave Build Command empty; deploy the project.

## Features
- Persian / English interface
- Dark / light theme (preference saved in local storage)
- Interactive schematic road network
- Traffic intensity and time controls
- Road closure scenario and alternative route demonstration
- Educational Dijkstra routing explanation
- Conceptual GNN introduction
- Separate 9-slide presentation with keyboard navigation and fullscreen

## Important
All traffic indicators and map values are illustrative educational data. This project is not connected to Tehran's live traffic systems. The GNN section is conceptual; no trained prediction model is included.
