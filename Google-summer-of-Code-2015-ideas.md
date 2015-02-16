This page contains ideas for development projects that are in the todo list of the Natron developers. 

There are two main parts:
- things that have to be done in the main application (called the host)
- pOpenFX plugins that have to be developped

# Natron host

## Rotoscoping
- Render all roto shapes using Cairo mesh patterns (mixing mesh patterns and paths creates aliasing artifacts in Cairo). Implement the method described in ["Surface parameterization of nonsimply connected planar Bézier regions" by Orest Shardt, Computer Aided Design 2012](http://arxiv.org/pdf/1005.2822).
- Add freehand drawing tool, with the possibility of editing the freehand curve (the freehand curve is converted to a cubic b-spline first, using: Schneider, Philip J., "An Algorithm for Automatically Fitting Digitized Curves", Graphics Gems, p. 612-626 [FitCurves.c](http://tog.acm.org/resources/GraphicsGems/gems/FitCurves.c)
- Add basic image editing tools: clone, blur, smear. The behaviour should be close to the RotoPaint node in Nuke, but the paths should be editable (see previous item).

## Curves editing
- Curves consisting of many samples, such as tracking results or results from external algorithms, should be convertible to piecewise cubic curves for easier editing. Curves will be easier to edit if there are no cusp points at the junction (i.e. keyframes) between cubics (derivatives should be continuous). Several methods may be proposed and tested. Multi-dimensional parameters should share the same keyframes for all dimensions for easier editing.

## Vectorscope, Waveform, Image analysis
- Natron would benefit from vectorscope and waveform displays to complement the Histogram display.
- Image analysis and picking can be improved by adding the possibility to draw a profile of the image values along a segment drawn by the user.

# OpenFX plugins

## Retiming / Warping / Distortion / Motion blur / Shutter unrolling
- All these functionalities require the same basic tool: given a displacement function D(x,y) defined at each pixel (x,y) in the image, giving the displacement in pixels to apply at that point, compute the displaced image (this is sometimes called "pushing pixels").
Retiming uses the optical flow from and to the next image to compute an intermediate image by blending "pushed" images.
- Warping uses a function which can be given by given by lens distortion, a low-resolution deformation grid, a spline function, etc., to push pixels.
- Motion blur is obtained by blending the generated images obtained over a range of displacements corresponding to the shutter time. It could work either by generating a fixed number of images over the shutter period and blending them, or by using an adaptative algorithm (see how it is implemented in ofxsTransform3x3.cpp using Metropolis sampling).
- Lens distortion and convertion from/to polar coordinates are easy to implement once these tools are available.
- Shutter unrolling is used to correct images taken with a rolling shutter camera (such as most CMOS-based cameras, including RED). In these images, each line is taken at a different time, causing deformation artifacts. Shutter unrolling consists in using the optical flow to generate a virtual image taken with a global shutter.

Pixel pushing may be implemented by drawing a warped mesh.

Corresponding Nuke nodes: Oflow, Kronos, Vectorblur, GridWarp, SplineMorph, LensDistortion, RollingShutter...

## Zdefocus

## GMic meta-plugin

Work was started <https://github.com/MrKepzie/openfx-gmic> on writing a [GMic](http://gmic.eu/) meta-plugin, which should contain hundreds of plugins similar to what is available in GIMP's GMIC plugin. This work is available here: 
 
## ReGrain

## Automatic matting without screen

<http://www.wisdom.weizmann.ac.il/~levina/papers/Matting-Levin-Lischinski-Weiss-PAMI.pdf>

<http://www.wisdom.weizmann.ac.il/~levina/papers/Matting-Levin-Lischinski-Weiss-CVPR06.pdf>

Matlab code available: <http://people.csail.mit.edu/alevin/matting.tar.gz>

Eduardo S. L. Gastal and Manuel M. Oliveira, Shared Sampling for Real-Time Alpha Matting, Eurographics, 2010

KNN matting:
<http://dingzeyu.li/projects/knn/index.html>

For a comparison of matting methods:
<http://www.alphamatting.com/>

## GodRays (use Transform's motion blur on the same image)

## Frameblender

## Convolve
