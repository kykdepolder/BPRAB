# ABeam Transformation Fit Finder

A Netlify-ready interactive service finder for ABeam Consulting Indonesia. This version moves beyond a single-article quiz and recommends a best-fit ABeam service area based on the user's selected business challenge, visible signal, desired outcome, urgency, and organization readiness.

## What changed
- Rebuilt the experience as a service-fit tool, not a quiz.
- Added uploaded visual assets: `assets/hero-mountain.jpg` and `assets/team-workshop.jpg`.
- Added ABeam-style service icons in `assets/icons/`.
- Extracted available smaller assets from `ABeam_Icon_WH.pptx` into `assets/abeam-icons/` for internal design reference.
- Kept Segoe UI as the forced font stack across the interface.
- Kept the ABeam logo as header logo and favicon.
- Removed social caption flow, slogan text, and prior partnership wording.

## Deploy on Netlify
1. Unzip this package.
2. Drag the extracted folder into Netlify Drop, or connect it to a Git repository.
3. Build command: leave blank.
4. Publish directory: `.`

## Brand/compliance note
The uploaded icon package includes usage restrictions. Please review with the appropriate ABeam brand or communications owner before publishing externally.


## Asset loading fix

Visible hero and workshop images are embedded as CSS data images, and service icons are rendered as inline SVG. This avoids broken image paths after deployment.

## Brand mention refinement

Third-party product or platform brand names have been removed from visible copy.


## Result score removal

The result page no longer displays the percentage score or the score label.


## Segoe UI Bold refinement

Emphasized text now uses a Segoe UI Bold font stack with `font-synthesis: none`, so browsers use the installed bold face rather than synthetic bold where supported.
