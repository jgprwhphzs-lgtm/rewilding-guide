# Regeneration de el Campo

A guide to one rewilding plot, with a 3D model, a plan map, a storm simulator, and screens for water, planting and species.

It is a plain website with no build step. The 3D view and the maps need a web server, so opening `index.html` by double-clicking does not show everything. In this folder, run `python3 -m http.server` and open http://localhost:8000.

## Credits

- Aerial photos, heights and laser survey: © Instituto Geográfico Nacional (PNOA, MDT50 cm, PNOA LiDAR), CC BY 4.0.
- Spring aerial photo (2022): © Institut Cartogràfic Valencià, CC BY 4.0.
- Autumn and winter ground colours: contains modified Copernicus Sentinel data 2022 to 2026.
- Heights further out: Terrain Tiles (Mapzen, with USGS and Copernicus EU-DEM data).
- Robots in 3D: Apptronik Apollo model in MuJoCo Menagerie (https://github.com/google-deepmind/mujoco_menagerie), Apache 2.0, simplified; licence text in land3d/plants-licence.txt
- Trees, shrubs, herbs, grasses and flowers in 3D: ThreeJSTreeGen by SamG-Coder and contributors (https://github.com/SamG-Coder/ProcThreeTree), MIT licence, see `land3d/plants-licence.txt`.
- Ground and stone close-ups: Poly Haven, CC0.
- Species photos: from iNaturalist, each with its own licence. Photographer and licence are shown when you open a species. Some licences do not allow commercial use.
- 3D view: three.js, MIT licence.
