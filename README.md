# Radsketch

## What is it?
Radsketch is a browser based 2D vector drawing program. It is intended as a minimal baseline template for basic use or others to improve upon. It has few dependencies. It is intended to be able to run locally without needing a local http file server.
![screen shot](./radsketch.png)

## Usage
Radsketch is a 2D drawing app that uses Konva 2D drawing library resources to draw and edit. Images can be imported and converted to vertor line art. Import and Exports to/from SVG and DXF files are currently supported.

File Input/output: Import SVG, Import DXF, Export SVG, and Export DXF. 
    DXF units/pixel scale is how many DXF units equal one canvas pixel: export multiplies by it and import divides by it. 
    Settings sets the canvas size and one grid interval. A darker grid line is drawn every 5 intervals.
Toolbar
Select picks items. Drag on empty canvas to box-select. Drag a selection to move it, and use the handle above it to rotate. Shift stretches an image freely.
Add Line drags from one point to another. Polyline and Polygon add a point on each click. Enter finishes a polyline or closes a polygon. Double-click finishes when the last point is close to the one before it. Escape cancels, and Backspace removes the last point.
Pencil drags a freehand stroke. Circle drags from the center outward. Rectangle drags from one corner to the opposite corner.
Text places the word Text where you click, then you type. Enter commits, Shift+Enter starts a new line, and Escape cancels. Double-click existing text to edit it.
Snap is how close, in screen pixels, a dragged vertex must be to jump to another vertex.
Group joins two or more selected items so they select, move, and rotate together. The button reads Ungroup when the selection is exactly one group.
Copy selected copies the selection. Ctrl-C does the same. Ctrl-V pastes the copy with its center at the cursor.
Image places a picture on the canvas. Drag it to move it. Handles rescale it, and the handle above rotates it. Hide Image hides the selected image, or shows a hidden one.
Image2Lines traces the selected image into centerlines. Running it again replaces that image’s previous centerlines. The arrow beside it sets the threshold, invert, and max residual.
Properties and the canvas
With nothing selected, the panel on the right sets the style of new shapes. With a selection, it edits every selected shape and image. Mixed values are shown as Mixed.
Color and opacity apply to strokes, fills, and text. Stroke thickness is in screen pixels. Fill uses that color and opacity on closed shapes. Font and font size appear when text is selected.
Drag a vertex to reshape a line. Delete or Backspace removes the selection. Removing an image leaves its centerlines on the canvas.
The wheel zooms toward the cursor. Middle-drag or Alt-drag pans.

## Dependencies
- [Konva js](https://konvajs.org/), 
unpkg.com/konva@9/konva.min.js

- [skeleton-tracing js](https://github.com/LingDong-/skeleton-tracing), 
cdn.jsdelivr.net/npm/skeleton-tracing-js@1.0.4/dist/trace_skeleton.min.js

- [Demo Live](https://radker.com/radsketch), 

## To-do
- export dialog, select dxf/svg, filename
- Cubic spline curves
- Measurement Tools: distance, angle, ...

## Contributing to Radsketch
 
* You are welcome to take this code, make your own improvements, and make it your own.


## Copyright

Copyright (c) 2026 Jerry Radke, [MIT license](./license.txt)

