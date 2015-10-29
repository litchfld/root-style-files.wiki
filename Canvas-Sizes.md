## Standardised aspect ratios 
To standardize things a little I use a couple of standard Canvas generation macros
```C++
//Note that a TCanvas (as opposed to a TPad) has a 25 pixel toolbar
//at the top, so add 25 pixels to the height. When picking a canvas 
//aspect ratio note that the eye is good at judging gradients when  
//they are ~45 degrees.

//Square, good general purpose when there are no tails, and many 2D plots  
TCanvas* sqCanvas(){
  return new TCanvas("sq","square canvas",10,10,750,775);
}

//Two by three, about the same as ROOT's default. 
//Good general purpose, for peaks + tails or A/B distributions (e.g. classifier outputs)
TCanvas* ttCanvas(){
  return new TCanvas("tt","two by three",10,10,900,625);
}

//One by three.  Good for time series e.g. calibration history.
TCanvas* otCanvas(){
  return new TCanvas("ot","one by three",10,10,1500,525);
}

//Two by one. Mostly good for dividing into stacked pads (e.g. NH/IH or histogram/ratio) 
TCanvas* toCanvas(){
  return new TCanvas("to","two by one",10,10,500,1025);
}
```

Using these (and ROOT's modern style, tweaked to highlight the canvas size) I draw the same plot on 4 different canvases:
### Square Canvas
<img src="https://github.com/litchfld/root-style-files/blob/master/examples/750x750.png" width="500"> 

### 2x3 Canvas
<img src="https://github.com/litchfld/root-style-files/blob/master/examples/900x600.png" width="600"> 

### 1x3 Canvas
<img src="https://github.com/litchfld/root-style-files/blob/master/examples/1500x500.png" width="1000"> 

### 2x1 Canvas
<img src="https://github.com/litchfld/root-style-files/blob/master/examples/500x1000.png" width="333"> 

We can see that:
* Margins
 * The margins on the 2 square-ish canvases are reasonable (but might be wasteful if the stats box or colour axis wasn't there).
 * The margins on pads with more extreme geometries are very wasteful.
* Axes
 * Although the spacing of the x-axis labels and titles is fine, the y-axis labels tend to foul with the titles
 * This can be understood - the text size is expressed in proportion to the pad height, but the space available is proportional to the pad width. 

Therefore:
 * X-axis offsets should not need to change based on pad geometry
 * Y-axis offsets (and sometimes margins) need to change according to pad aspect ratio.

**Conlusion:** Ideally we should edit pad margins and histogram axis according to the pad aspect ratio.  *TODO.*