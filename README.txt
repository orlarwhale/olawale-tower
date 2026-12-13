OLAWALE TOWER — VERCEL UPDATE PACKAGE
====================================

CONTENTS
- index.html: the existing Olawale Tower portfolio with the CAD-based 3D viewer integrated.
- assets/olawale-tower-cad-massing.glb: the building massing model used by the viewer.

UPDATE YOUR EXISTING GITHUB-CONNECTED VERCEL PROJECT
1. Extract this ZIP.
2. Open the SAME GitHub repository connected to your existing Vercel project.
3. Replace the deployed site's current index.html with this index.html.
4. Upload the complete assets folder beside index.html. Do not rename the GLB file.
5. Keep your other existing project files unless you intentionally want to replace them.
6. Commit the changes to the branch configured as the Vercel Production Branch (commonly main).
7. Vercel will automatically create a deployment. Check that it reaches Ready, then test your existing domain.

IMPORTANT PATH CHECK
The GLB must be available at:
/assets/olawale-tower-cad-massing.glb
If your Vercel project serves the site from a subfolder (for example public/), put index.html and assets together in that configured output/root folder, not in an unrelated repository directory.

VIEWER CONTROLS
- Drag to orbit the model.
- Scroll or pinch to zoom.
- Auto rotate can be switched off.
- Reset view restores the complete model.
- Floor buttons isolate CAD-named facade components and the corresponding slab meshes.

TECHNICAL NOTES / LIMITATIONS
- The original portfolio content is retained; the CAD viewer is integrated as an additional section.
- The model is a CAD-derived architectural massing visualization, not a complete BIM/digital twin. It does not yet contain verified furnished interiors, walk-through navigation, or a fully detailed structural system.
- Floor isolation uses the separate level-labelled components in the supplied GLB. The displayed level names follow the CAD-derived model naming.
- Three.js, GLTFLoader and OrbitControls are loaded from jsDelivr CDN; the viewer requires an internet connection.
- The section-derived level sequence is 0, 4.2, 7.875, 11.55, 15.225 and 18.9 metres. The 22.575 m roof reference remains provisional and should be checked against the source sections.
- Do not use this visualization for construction setting-out, structural design, or certification. Verify all dimensions and engineering information against the original DWG and signed project documents.
