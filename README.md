# Pondy, Together

A responsive, colourful two-day Pondicherry trip page for December 19–20, 2026. Trip, villa, train, crew and payment details are stored in a JavaScript array/object inside `index.html`. The supplied MP4 video and Pondicherry photos/GIF are bundled in `media/`. There is no build step or library dependency.

## Publish with GitHub Pages

1. Create a GitHub repository and upload `index.html` and the complete `media/` folder to the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select your publishing branch (usually `main`) and the `/(root)` folder. Save.
4. Once GitHub Pages finishes the deployment, open the site URL shown on the Pages settings screen.

To preview it locally, open `index.html` directly or run `python -m http.server 8000` from this folder and open `http://localhost:8000`.

To update trip, train, villa, or crew details, edit the `tripData` object near the bottom of `index.html`. Each crew member uses `name`, `confirmation`, and `paymentStatus`; use `null` for an amount that is not listed.

The attraction ideas are based on [Incredible India’s Puducherry guide](https://www.incredibleindia.gov.in/en/puducherry/puducherry/exploring-puducherry). Please confirm train timings against your tickets before travelling.

## Image credits

- White Town photo: [iMahesh](https://commons.wikimedia.org/wiki/File:Streets_of_White_town,_Puducherry.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Puducherry Beach photo: [Mahima Bhargava](https://commons.wikimedia.org/wiki/File:Puducherry_Beach.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Pondicherry Beach waves GIF: [Karthik Easvur](https://commons.wikimedia.org/wiki/File:Wave_6_pondicherry.gif), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- Rock Beach photo: [Devanshi07](https://commons.wikimedia.org/wiki/File:Rock_Beach_in_Puducherry.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Sacred Heart Basilica photo: [Tapanmajumdar](https://commons.wikimedia.org/wiki/File:Sacred_Heart_of_Jesus_Basilica,_Pondicherry.JPG), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

The page displays attendees’ names and payment amounts. Anyone who can access a public GitHub Pages site can view those details.
