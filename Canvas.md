# Canvas

## Drawing Process

1. Draws the shape or image into an infinite, transparent bitmap, honoring the current fill, stroke, and line styles
2. Draws the <b>shadow</b> from the shape or image into <b>a second bitmap</b>, using the current context <b>shadow</b> settings
3. Multiplies every <b>shadow</b> pixel’s alpha component by the globalAlpha property of the context
4. Composites the <b>shadow</b> bitmap into the canvas clipped to the <b>clipping region</b>, using the current composition
5. Multiplies every pixel for the shape or image by the <b>globalAlpha</b> property of the context
6. Composites the shape or image bitmap into the <b>clipping region</b>

> ※ Steps 2–4 apply only when shadows are enabled

## APIs

### Immediately draws

> Except for these methods, others are path based.

```js
ctx.clearRect(x, y, w, h);
ctx.strokeRect(x, y, w, h);
ctx.fillRect(x, y, w, h);
ctx.strokeText(text, x, y [, maxWidth]);
ctx.fillText(text, x, y [, maxWidth]);
```

### Rectangles

```js
ctx.clearRect(x, y, w, h);
ctx.strokeRect(x, y, w, h);
ctx.fillRect(x, y, w, h);
ctx.rect(x, y, w, h); // requires ctx.fill() or ctx.stroke()
```

### Gradients

```js
ctx.createLinearGradient(x0, y0, x1, y1);
ctx.createRadialGradient(x0, y0, r0, x1, y1, r1);
```

```js
const gradient = ctx.createLinearGradient(200, 200, 300, 300);
gradient.addColorStop(0, 'green');
gradient.addColorStop(.5, 'cyan');
gradient.addColorStop(1, 'green');
ctx.fillStyle = gradient;
ctx.fillRect(200, 200, 100, 100);
```

```js
const radialGradient = ctx.createRadialGradient(50, 200, 0, 50, 200, 50);
radialGradient.addColorStop(0, 'green');
radialGradient.addColorStop(0.5, 'cyan');
radialGradient.addColorStop(1.0, 'green');
ctx.fillStyle = radialGradient;
ctx.beginPath();
ctx.arc(50, 200, 50, 0, 2 * Math.PI);
ctx.fill();
```

### Patterns

```js
CanvasPattern ctx.createPattern(CanvasImageSource image, DOMString repetition);
```

* CanvasImageSource
    * HTMLImageElement
    * HTMLVideoElement (by using the capture of the video)
    * HTMLCanvasElement
    * CanvasRenderingContext2D
    * ImageBitmap
    * ImageData
    * Blob

* DOMString
    * "repeat"
    * "repeat-x"
    * "repeat-y"
    * "no-repeat"

### Shadows

> The browser draws shadows only if you<br>
a) A color with the shadowColor property, which is not fully
transparent<br>
b) And a nonzero value for one of the other three shadow
properties: shadowBlur, shadowOffsetX, or shadowOffsetY.

```js
ctx.shadowColor = 'red';
ctx.shadowOffsetX = 1;
ctx.shadowOffsetY = 1;
ctx.shadowBlur = 2; // level (default 0)
```

> Shadows with negative offsets can be used to implement inset shadows.

> Shadows = An expensive operation.<br>
> It uses a secondary bitmap.

### Path Related

```js
void ctx.beginPath();
```

> Starts a new path by emptying(clearing) the list of sub-paths.<br>
> Call this method when you want to create a new path.

```js
void ctx.arc(x, y, radius, startAngle, endAngle [, anticlockwise = false]);
```

> Adds a circular arc to the current path.

```js
void ctx.rect(x, y, width, height);
```

> Creates a path for a rectangle at position (x, y) with a size that is determined by width and height. Those four points are connected by straight lines and the sub-path is marked as closed.

```js
void ctx.moveTo(x, y);
```

> Begins a new sub-path at the point specified by the given (x, y) coordinates.

```js
void ctx.lineTo(x, y);
```

> Connects the last point in the sub-path to the x, y coordinates with a straight line (but does not actually draw it). If there are no subpaths in the current path, this method acts as moveTo()

```js
void ctx.closePath();
```

> Causes the point of the pen to move back to the <u>"start"</u> of the current sub-path.

```js
ctx.fillStyle = "salmon";
ctx.strokeStyle = "#000";
ctx.strokeWidth = 1;

ctx.beginPath();
ctx.arc(150.5, 350.5, 60, 0, Math.PI * 3/2);
ctx.closePath();
ctx.rect(80.5, 150.5, 150, 100);
ctx.fill();
ctx.stroke();
```

### [Fill](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/fill) && [Stroke](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/stroke)

```js
void ctx.fill([fillRule]);
void ctx.fill(path[, fillRule = 'nonzero' | 'evenodd']);
```

> Fills the current or given path with the current fill style using a filling rule.

```js
void ctx.stroke();
void ctx.stroke(path);
```

> Strokes the current or given path with the current stroke style using the non-zero winding rule.

```js
context.beginPath();
context.arc(200, 200, 250, 0, Math.PI * 2, false); // CW
context.arc(200, 200, 150, 0, Math.PI * 2, true); // CCW
context.arc(200, 200, 100, 0, Math.PI * 2, false); // CW
context.fill();
context.stroke();
```

> Cutout with arc's winding directions.

## Cliping Region

* By default, the clipping region is the size of
the canvas

 ## Colors

```
* #ffffff
* #642
* rgba(100,100,100,0.8)
* rgb(255,255,0)
* hsl(20,62%,28%)
* hsla(40,82%,33%,0.6)
* antiquewhite
* burlywood
* cadetblue
```

## HSL

* Hue : colors are selected from a color wheel
    * Red : 0 degrees
    * Green : 120 degrees
    * Blue :  240 degrees

* Saturation
    * Full saturation : 100%
    * Gray : 0%
  
* Lightness
    * White : 100%
    * Normal : 50%
    * Black : 0%

