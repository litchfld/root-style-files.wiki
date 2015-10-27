== Standardised aspect ratios ==
To standardize things a little I use a couple of standard Canvas generation macros
```C++
//Note that a TCanvas (as opposed to a TPad) has an 25 pixel toolbar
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

Using these, and a style file that is close to ROOT's modern style I draw the same plot on 4 different canvases:
  