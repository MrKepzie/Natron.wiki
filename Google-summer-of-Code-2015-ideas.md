This page contains ideas for development projects that are in the todo list of the Natron developers. 

# Natron host

## Rotoscoping
- Render all roto shapes using Cairo mesh patterns (mixing mesh patterns and paths creates aliasing artifacts in Cairo). Implement the method described in ["Surface parameterization of nonsimply connected planar Bézier regions" by Orest Shardt, Computer Aided Design 2012](http://arxiv.org/pdf/1005.2822).
- Add freehand drawing tool, with the possibility of editing the freehand curve (the freehand curve is converted to a cubic b-spline first, using: Schneider, Philip J., "An Algorithm for Automatically Fitting Digitized Curves", Graphics Gems, p. 612-626 [FitCurves.c](http://tog.acm.org/resources/GraphicsGems/gems/FitCurves.c)
- Add basic image editing tools: clone, blur, smear. The behaviour should be close to the RotoPaint node in Nuke.

## Curves editing
- Curves consisting of many samples, such as tracking results, should be convertible to piecewise cubic curves for easier editing. Curves will be easier to edit if there are no cusp points at the junction (i.e. keyframes) between cubics (derivatives should be continuous). Several methods may be proposed and tested. Multi-dimensional parameters should share the same keyframes for all dimensions for easier editing.

# OpenFX plugins

## Retiming / motion blur