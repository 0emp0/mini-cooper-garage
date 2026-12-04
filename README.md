# Kilau MINI Studio

Single-page MINI configurator: 3D builder (three.js r160), before/after sliders, packages, quote form.

## Run
Serve the folder over HTTP (opening index.html as a file blocks the model loading):

    npx serve .
    # or
    python3 -m http.server 8000

## Files
- index.html: all markup, CSS and JS
- models/cooper.glb, models/countryman.glb: compressed (quantized geometry, WebP textures)
- images/: before/after photos

## Edit points (in index.html)
- CARS: per-car material names, door parts, screen position, inside-camera position
- PAINTS, ROOFS, RIMS, BUMPERS, SEATS, TRIMS, AMBS: options and prices
- OWNER: WhatsApp number that receives quote requests (wa.me link, customer taps to send)

## Model licenses (CC BY 4.0, keep the credit in the footer)
- "Mini Cooper S Facelift" by Mona x Supercars: https://sketchfab.com/3d-models/mini-cooper-s-facelift-2baca439d2494e02b99596014b49ebd3
- "2017 MINI Countryman John Cooper Works" by Galaxy Car Showroom: https://sketchfab.com/3d-models/2017-mini-countryman-john-cooper-works-2b3e8afed5d64ffea7d91f477636ef30
Changes: textures compressed, materials made editable, doors made to open, body kit and screen added.
MINI is a trademark of BMW AG. The license covers the 3D files, not the brand.
