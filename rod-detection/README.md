# Rod detection and colouring

Detects single rods in a dense, layered packing (rods in a droplet) and colours each rod by its orientation.

## Files
- `SingleImageAnalysis_CodeOnly.nb`: Mathematica notebook with the code.
- `01_01.tif`: example image.

## Requirements
Requires the licensed software Wolfram Mathematica (https://www.wolfram.com/mathematica/online/).
Put the notebook and the image in the same folder, then evaluate the notebook.

## Method
1. Find which way the rods point everywhere in the image.
2. Blur only along that direction, so each rod becomes a clean line without merging with its neighbours.
3. Find the bright lines (the rods) and the dark gaps (rod ends and layer boundaries).
4. Cut the lines at those gaps, so each remaining piece is one rod.
5. Keep the long, thin pieces and measure their angle.

Rods can be coloured by absolute orientation (0 = horizontal) or relative to the radial direction from the droplet centre (0 = radial, 0.5 = tangential).

## Alternatives
- Similar processing can be done in Python 3, e.g. with scikit-image (https://www.python.org/ or https://conda-forge.org/miniforge/).
- For a simple, non-coding option, we recommend the Trainable Weka Segmentation plugin in FIJI (ImageJ) (https://imagej.net/Trainable_Weka_Segmentation). This video guides you through the interface: https://www.youtube.com/watch?v=A4HhCd8V138
