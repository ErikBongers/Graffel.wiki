The graffel language implements the following 3 main concepts.
* [Path](#Path)
* [Block](#Block)
* [Timeline](#Timeline)

# Path
A path is just that, a mathematical line, with no inherent thickness or color.
A path can be closed (a contour) or open.
(NOTE: Skia allows one path to contain multiple closed contours. Not sure if graffel will allow this)
TODO: explain verbs.
A path can contain the following segments:
* Line
* Conic (a conic cut, like a circle, ellipse, parabola (=parralel to cone's side) and hyperbola)
* Quad Bezier
* Cube Bezier

# Block
A block is a graphic unit - a drawing, a picture.
A block has it's own coordinate system. It can be seen as a (sub) canvas, a window.
It can have a size and can be clipped.
Blocks can be nested, and inherit all settings from the parent block.
It can contain all sorts of shapes in any color.
# Timeline
Timelines drive animations in graffel.
A timeline has exactly one block attached to it, possibly containing sub-blocks.
Timelines can also be nested