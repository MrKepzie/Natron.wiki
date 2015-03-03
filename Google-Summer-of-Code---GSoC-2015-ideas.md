This page contains ideas for development projects to be part of Google Summer of Code 2015. 

There are two main parts:
- things that have to be done in the main application (called the host), which require skills in Qt and C++.
- OpenFX plugins that have to be developped, which require skills in C++, computer graphics and image processing.

# Natron host

Github project:
- https://github.com/MrKepzie/Natron

Natron heavily uses [Qt](http://qt-project.org/), both for GUI and threads management. Natron still uses Qt 4, because the [python bindings](http://qt-project.org/wiki/Category:LanguageBindings::PySide) are still not available in Qt5. We will do the transition as soon as they become available.

The Natron code is split into two main parts: Engine and Gui.
Engine manages the images, projects (including loading and saving), parameters, interface with OpenFX plugins (via the HostSupport library), and the rendering itself.
Gui manages the graphical interfaces to all these things.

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

Github projects:
- https://github.com/devernay/openfx (reference library and sample plugins, used as a submodule in all projects)
- https://github.com/devernay/openfx-supportext (generic extensions to the support library, used by openfx-misc, openfx-io, openfx-opencv as a submodule)
- https://github.com/devernay/openfx-misc (more than 60 general purpose plugins)
- https://github.com/MrKepzie/openfx-io (readers and writers)
- https://github.com/devernay/openfx-opencv (plugins using OpenCV)


An OpenFX plugin is usually a few hundred lines of code and follows the same global pattern.

There are several documentation resources available:
- The [OpenFX programming guide](https://github.com/ofxa/openfx/blob/master/Guide/Doc/ofxProgrammingGuide.adoc) by Bruno Nicoletti
- The [OpenFX plugin programming guide](https://github.com/MrKepzie/Natron/wiki/OpenFX-plugin-programming-guide-%28C-and-CPP%29) by Alexandre Gauthier
- Plugin examples using the [Support library](https://github.com/devernay/openfx/tree/master/Support/Plugins)
- [The OFX Image Effect Plug-in API, 1.3, Programming Reference](http://openeffects.org/documentation/reference/). (also available as a [single HTML page](http://openfx.sourceforge.net/Documentation/1.3/ofxProgrammingReference.html))
 
## State-of-the-art multiscale image sampler

As of now, the image/texture samplers implemented in Natron do not take into account scaling or distortion effects. A consequence is that the transform nodes may produce aliasing artifacts when downscaling by a factor of 2 or more.

There are several solutions to this problem is the case where the same texture has to be mapped several times:

* Trilinear mipmapping (as implemented by OpenGL) still produces artifacts when scaling is anisotropic (i.e. the scaling factor is different along two directions)
* [Feline (McCormack, 1999)](http://www.hpl.hp.com/techreports/Compaq-DEC/WRL-99-1.pdf), which is close to what is proposed in [OpenGL's anisotropic texture filter](http://www.opengl.org/registry/specs/EXT/texture_filter_anisotropic.txt) is probably 4-5 times slower than mipmapping, but produces less artifacts
* [EWA (Heckbert 1989)](https://www.cs.cmu.edu/~ph/texfund/texfund.pdf) would give the highest quality, but is probably 20 times slower than mipmapping.

A sample implementation of the three methods is given in [Mesa 3D](http://mesa3d.org/)'s [software rasterizer, src/mesa/swrast/s_texfilter.c](http://cgit.freedesktop.org/mesa/mesa/tree/src/mesa/swrast/s_texfilter.c).

However, in our case, the texture usually has to be mapped only once. Thus it is more appropriate to use one of the techniques described in this document: <http://people.cs.clemson.edu/~dhouse/courses/405/notes/antialiasing.pdf>.

## Retiming / Warping / Distortion / Motion blur / Shutter unrolling
- All these functionalities require the same basic tool: given a displacement function D(x,y) defined at each pixel (x,y) in the image, giving the displacement in pixels to apply at that point, compute the displaced image (this is sometimes called "pushing pixels").
Retiming uses the optical flow from and to the next image to compute an intermediate image by blending "pushed" images.
- Warping uses a function which can be given by given by lens distortion, a low-resolution deformation grid, a spline function, etc., to push pixels.
- Motion blur is obtained by blending the generated images obtained over a range of displacements corresponding to the shutter time. It could work either by generating a fixed number of images over the shutter period and blending them, or by using an adaptative algorithm (see how it is implemented in ofxsTransform3x3.cpp using Metropolis sampling).
- Lens distortion and convertion from/to polar coordinates are easy to implement once these tools are available.
- Shutter unrolling is used to correct images taken with a rolling shutter camera (such as most CMOS-based cameras, including RED). In these images, each line is taken at a different time, causing deformation artifacts. Shutter unrolling consists in using the optical flow to generate a virtual image taken with a global shutter.

Pixel pushing may be implemented by drawing a warped mesh. A triangular mesh renderer has to be used (either an existing one with a compatible open-source licence, or one has to be written).

Corresponding Nuke nodes: Oflow, Kronos, Vectorblur, GridWarp, SplineMorph, LensDistortion, RollingShutter...

## Zdefocus

The goal of depth-dependent defocus is, given a depth image and a all-in-focus color image, to blur each piel in the color image depending on its depth. Many algorithms are available in the litterature have been proposed, but some of them produced coarse approximations of the result. The implementation in Natron should at least handle correctly occlusions by foreground objects.

## G'MIC meta-plugin

Work was started <https://github.com/MrKepzie/openfx-gmic> on writing a [G'MIC](http://gmic.eu/) meta-plugin, which should contain hundreds of plugins similar to what is available in GIMP's G'MIC plugin. There is also an interactive application with G'MIC, called ZArt, which implements a reduced number of effects.
Maybe we should start with the plugins implemented by ZArt first.
 
## ReGrain

## Natural image matting (without green/blue screen)

<http://www.wisdom.weizmann.ac.il/~levina/papers/Matting-Levin-Lischinski-Weiss-PAMI.pdf>

<http://www.wisdom.weizmann.ac.il/~levina/papers/Matting-Levin-Lischinski-Weiss-CVPR06.pdf>

Matlab code available: <http://people.csail.mit.edu/alevin/matting.tar.gz>

Eduardo S. L. Gastal and Manuel M. Oliveira, Shared Sampling for Real-Time Alpha Matting, Eurographics, 2010

KNN matting:
<http://dingzeyu.li/projects/knn/index.html>

For a comparison of matting methods:
<http://www.alphamatting.com/>

Available implementation(s): [vfx-matting](http://www.bytebucket.org/davll/vfx-matting)

To solve the sparse linear system, one may use [CSparse](https://www.cise.ufl.edu/research/sparse/CSparse/) or any other sparse linear system solver with a compatible licence.

See also:
- Z. Farbman, R. Fattal, D. Lischinski. [Diffusion maps for edge-aware image editing](https://www.researchgate.net/profile/Dani_Lischinski/publication/220183639_Diffusion_maps_for_edge-aware_image_editing/links/00b49524c4a9332da3000000.pdf), ACM Transactions on Graphics (TOG) 29 (6), 145
- Kartic Subr, Sylvain Paris, Cyril Soler, Jan Kautz. [Accurate Binary Image Selection from
Inaccurate User Input](https://hal.inria.fr/hal-00782232). Computer Graphics Forum, Wiley-Blackwell, 2013, 32 (2pt1), pp.41-50.


## Other plugins

Here is a non-exhaustive list of missing plugins in Natron. Some may be easy to implement, some may be much harder.

### Text

With proper font selection

### Convolve

Two inputs: Source and Filter, with optional mask. Using FFT.

### LibRAW reader

Can be ported from the TuttleOFX version

Issue:
- https://github.com/MrKepzie/Natron/issues/408

## FFmpeg reader/writer

Maybe we should rewrite the plugins from scratch using https://github.com/mikrosimage/avTranscoder (see <https://github.com/tuttleofx/TuttleOFX/tree/develop/plugins/image/io/AudioVideo>)

The writer should be simpler to use, with a few useful presets:
- Create XDCAM HD422 files in .mov or .mxf
- Create XDCAM IMX/D-10 files in .mov or .mxf
- Create AVID DNxHD files in .mov
- Create DVCPROHD files in .mov or .mxf
- Create ProRes 422 or 4444 files in .mov 

References:
- https://trac.ffmpeg.org/wiki/Encode/VFX , which unfortunately forgets about VC-3 / DNxHD
- http://www.itbroadcastanddigitalcinema.com/ffmpeg_howto.html (only the "Encoding" part)
- http://www.fallenempiredigital.com/blog/2013/02/28/avid-dnxhd-vs-apple-prores-vs-gopro-cineform-recompression-generation-loss/

Issues:
- https://github.com/MrKepzie/Natron/issues/126
- https://github.com/MrKepzie/Natron/issues/478

### SeExpr plugin

http://www.disneyanimation.com/technology/seexpr.html

The TuttleOFX version is a good starting point, but there is still place for improvement (there is no access to the input image)

Issues:
- https://github.com/MrKepzie/Natron/issues/304
- https://github.com/tuttleofx/TuttleOFX/issues/355


