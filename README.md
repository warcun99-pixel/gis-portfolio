# Asher Cunningham — Geospatial Portfolio

A responsive, dark-themed static portfolio designed for GitHub Pages. Built with HTML, CSS and vanilla JavaScript, with Leaflet + OpenStreetMap for interactive study-area maps.

## Preview locally

Open `index.html` in a browser. The interactive maps require an internet connection to load Leaflet and OpenStreetMap tiles.

## Publish with GitHub Pages

1. Create a new public GitHub repository, for example `gis-portfolio`.
2. Upload all files and folders in this project (keep `index.html`, `styles.css`, `script.js` and `assets/` at the repository root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. GitHub will provide the public website URL after deployment finishes.

## Personalise before publishing

- In `index.html`, replace `YOUR.EMAIL@example.com` with your professional email address.
- Replace `https://www.linkedin.com/in/YOUR-LINKEDIN/` with your LinkedIn profile URL.
- Add your current CV as `assets/cv.pdf` to enable the CV download link.
- Replace the illustrative artwork panels with your own exported maps, charts and field photographs. The current visual artwork is decorative and is not presented as your actual analytical output.
- Add verified final project figures, references, exact methods and findings to each case study. The summaries are based on project details previously discussed and intentionally avoid inventing results.
- Check the Hurricane case-study details against your final presentation before publication.

## Interactive maps and data integrity

The Leaflet maps show general project study-area context only. They do not display the historical accident point dataset, actual suitability raster, marsh classification raster or surveyed topographic data. Add your own validated GeoJSON or raster services if you want to publish those analytical outputs. OpenStreetMap map tiles require internet access and attribution is included in the map.

## Files

- `index.html` — page structure and project content
- `styles.css` — responsive dark visual design
- `script.js` — navigation, case-study dialogs and interactive maps
- `assets/` — add your CV and project image exports here
