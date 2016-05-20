Generate tiles from raw game DDS tiles.

1. Convert highest resolution DDS tiles to PNG.

Use script `bin/dds_to_png.sh` in highest zoom directory.

2. Stitch PNG files together to create single giant image of entire map.

Adjust parameters in `bin/stitch_tiles.py` and run in the same directory to generate single stitched image.

3. Regenerate custom tiles in format usable by leaflet.

Important link: http://build-failed.blogspot.com/2012/11/zoomable-image-with-leaflet.html


