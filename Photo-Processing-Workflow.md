_Note: These are just notes on how to process RAW photos on the command line._

# Converting RAW to JPEG with Display P3 color profile

**Note:** This doesn't work.  Try http://ufraw.sourceforge.net/ instead?

1. Acquire Display P3 color profile
    * _Download:_ http://www.astramael.com/
2. Convert NEF to JPEG.
    * Acquire dcraw and mozjpeg.
    * _Usage:_ dcraw -o __display-p3-file__ -c __DSC_0000.NEF__ | cjpeg > __DSC_0000.jpg__
3. Copy EXIF tags from NEF file to JPEG.
    * _Usage:_ exiftool -TagsFromFile _DSC_0922.NEF_ --Orientation _DSC_0922.1.jpg_
4. Embed Display P3 color profile
    * _Usage:_ exiftool "-icc_profile<=**display-p3.icc**" **DSC_0922.1.jpg**