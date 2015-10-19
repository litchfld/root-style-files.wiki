## Colour Palettes for z-axis
File [palettes.C](https://github.com/litchfld/root-style-files/blob/master/palettes.C) defines a function `SetUserPalette(int)` that can change the palette according to need.
* Palette 1 is a variation of the standard **Rainbow** palette.  I tried to reduce the "band effect" common to this kind of palette where the yellow and turquoise stand out too much. <br>
  ![Rainbow palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_1.png)
* Palette 2 is the **Blue-White-Red** palette for showing variations over \[-1, 1\] (e.g. covariance matrices) <br>
  ![Variance palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_2.png)
* Palette 3 primarily uses **Luminosity** with some colour.  This is supposedly better for showing fine detail.<br>
  ![Luminosity palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_3.png)
* Palette 4 is a **Red-tinted** palette that also uses luminosity.  It is intended to allow line overlays in blue or green with good contrast.<br>
  ![Reddish palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_4.png)
* Palette 5 is the **CubeHelix** palette as featured in ROOT 6.04.  It is primarily a luminosity palette so works well in B&W, but has some colour too.<br>
  ![CubeHelix palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_5.png)
* Palette 6 is my homebrew attempt at **Colourblind** palette.  It is designed to be about as good (or about as bad) for normal colour vision and all types of colour-blindness.  An obvious alternative is to use a greyscale palette, or anything without any tone variation.<br>
  ![Colourblind palette](https://github.com/litchfld/root-style-files/blob/master/examples/palette_6.png)

***

### (Printing to) Black & White
The next figure shows the six palettes above converted to greyscale.  Beware that the actual result will depend on how the printer does the conversion, in particular some will come out darker/lighter.  If the figure is designed to be greyscale the CubeHelix palette will convert well. The arrangement is

` 1 3 5` <br>` 2 4 6`   ![Converted to greyscale](https://github.com/litchfld/root-style-files/blob/master/examples/palette_all_bw.png)

