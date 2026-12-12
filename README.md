# Relief Studio

**From vector to ink.** A browser-based workshop for making 3D-printable relief printing blocks from SVG artwork.

## Use the workshop

Open `index.html` in a modern browser, or host the repository using GitHub Pages. No build step, backend, dependencies or API keys are required. Artwork processing happens locally in the browser.

1. Import an SVG or load the example artwork.
2. Select the ink colours to separate.
3. Set artwork size, base thickness, relief height, grid and registration options.
4. Review the print proof and mirrored block faces.
5. Export individual STL plates or a ZIP package. Optional Bambu Studio process presets are included as JSON, not embedded in the STL.

## Prototype v0.5

- Visible-colour separation, individual plate previews, mirrored relief geometry.
- Artwork-specific pin jig and registration template.
- Experimental Bambu Lab X2D 0.4 mm Fine, 0.4 mm Extra Fine and 0.2 mm Ultrafine process presets; optional manual height-range modifier instructions.
- Cream newsprint, carbon ink and lime spot-colour visual identity. Decorative texture is independent of geometry.

## Current limitations

The mesh uses a sampled grid, not exact vector extrusion. Gradients and transparency are approximated; trapping and overprint controls are not implemented. Check plate size against your actual build volume. The registration hardware and process presets need physical validation; verify slicing, narrow features, and pin fit before printing. The universal modular A5/A4 jig, calibration block, native 3MF projects and automatic height modifiers remain planned, not implemented.

## GitHub Pages

Create a public repository named `relief-studio`, upload the files in this archive to its root, and commit to `main`. In Settings > Pages, choose Deploy from a branch, `main`, `/ (root)`, and Save. The expected address for the Floyd-Paul account is https://floyd-paul.github.io/relief-studio/ once deployment succeeds.

## License

MIT (see LICENSE).
