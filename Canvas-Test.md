## Cursor

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>Page Title</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body {
            padding: 10px;
            margin: 0;
        }
        #container {
            padding: 20px;
            margin: 0;
            border: 1px solid lightseagreen;
        }
        #c {
            border: 30px solid lightskyblue;
            margin: 50px;
            cursor: none;
        }
    </style>
</head>
<body>
    <div id='container'>
        <canvas id='c'></canvas>
    </div>
    <script src="event-dispatcher.js"></script>
</body>
</html>

```
```js
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
canvas.width = 500;
canvas.height = 300;

canvas.addEventListener('mousemove', function (e) {
    const border = parseInt(
        window.getComputedStyle(canvas).borderWidth,
        10
    );
    //console.log(e.clientX, e.clientY);
    const rect = canvas.getBoundingClientRect();
    //console.log('rect', rect);
    const x = e.clientX - rect.left - border;
    const y = e.clientY - rect.top - border;
    console.log(x, y);
    ctx.clearRect(0, 0, 500, 300);
    ctx.save();
    ctx.lineWidth = 1;
    ctx.strokeStyle = 'red';
    ctx.beginPath();
    const D = 10;
    ctx.moveTo(x - D + 1, y + 0.5);
    ctx.lineTo(x + D, y + 0.5);
    ctx.moveTo(x + 0.5, y - D + 1);
    ctx.lineTo(x + 0.5, y + D);
    ctx.stroke();
    ctx.restore();
});

```

## Selection

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <title>Page Title</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body {
            padding: 10px;
            margin: 0;
        }
        #container {
            padding: 20px;
            margin: 0;
            border: 1px solid lightseagreen;
        }
        #c {
            border: 30px solid lightskyblue;
            margin: 50px;
            cursor: none;
        }
    </style>
</head>
<body>
    <div id='container'>
        <canvas id='c'></canvas>
    </div>
    <script src="selection.js"></script>
</body>
</html>

```

```js
const canvas = document.getElementById('c');
const container = document.getElementById('container');
const ctx = canvas.getContext('2d');
canvas.width = 500;
canvas.height = 300;
container.tabIndex = -1;
container.focus();

let isDrag = false;
let startPoint = {};
const rect = canvas.getBoundingClientRect();

function getCursorPoint(e) {
    const border = parseInt(
        window.getComputedStyle(canvas).borderWidth,
        10
    );
    return {
        x: e.clientX - rect.left - border,
        y: e.clientY - rect.top - border
    };
}

function drawCursor(p) {
    const x = p.x;
    const y = p.y;
    const D = 10;
    const C = 0.5;
    ctx.save();
    ctx.lineWidth = 1;
    ctx.strokeStyle = 'red';
    ctx.beginPath();
    ctx.moveTo(x - D + 1, y + C);
    ctx.lineTo(x + D, y + C);
    ctx.moveTo(x + C, y - D + 1);
    ctx.lineTo(x + C, y + D);
    ctx.stroke();
    ctx.restore();
}

function drawSelection(p) {
    const C = 0.5;
    const width = p.x - startPoint.x;
    const height = p.y - startPoint.y;
    ctx.save();
    ctx.lineWidth = 1;
    ctx.strokeStyle = '#000';
    ctx.setLineDash([3, 4]);
    ctx.beginPath();
    ctx.strokeRect(startPoint.x + C, startPoint.y + C, width, height);
    ctx.restore();
}

canvas.addEventListener('mousedown', function (e) {
    console.log('mousedown');
    isDrag = true;
    startPoint = getCursorPoint(e);
});

canvas.addEventListener('mouseup', function (e) {
    console.log('mouseup');
    isDrag = false;
});

canvas.addEventListener('mousemove', function (e) {
    ctx.clearRect(0, 0, 500, 300);
    const p = getCursorPoint(e);
    drawCursor(p);
    if (isDrag) {
        drawSelection(p);
    }
});

container.addEventListener('keypress', function (e) {
    console.log('keypress', e);
});

container.addEventListener('keydown', function (e) {
    console.log('keydown', e);
});

container.addEventListener('keyup', function (e) {
    console.log('keyup', e);
});

```

## Dashed Line

```js
function dash(ctx, x1, y1, x2, y2, dashes) {
    const lineLen = dashes[0];
    const offset = dashes[1];
    const dashUnit = offset + lineLen;
    const lineLenRatio = lineLen / dashUnit;
    const dx = x2 - x1;
    const dy = y2 - y1;
    const d = Math.sqrt(dx * dx + dy * dy);
    const dashCounts = d / dashUnit;
    const stepX = dx / dashCounts;
    const stepY = dy / dashCounts;
    const stepXLineLen = stepX * lineLenRatio;
    const stepYLineLen = stepY * lineLenRatio;
    const comp = ctx.lineWidth % 2 === 0 ? 0 : 0.5;
    for (let i = 1; i < dashCounts; i++) {
        const lineX = x1 + stepX * i + comp;
        const lineY = y1 + stepY * i + comp;
        const moveX = lineX - stepXLineLen;
        const moveY = lineY - stepYLineLen;
        ctx.moveTo(moveX, moveY);
        ctx.lineTo(lineX, lineY);
    }
    ctx.stroke();
}

const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');
canvas.width = 500;
canvas.height = 500;
ctx.lineWidth = 1;
ctx.strokeStyle = 'blue';

dash(ctx, 100, 100, 200, 200, [5, 2]);

ctx.setLineDash([5, 2]);
ctx.beginPath();
ctx.moveTo(200, 100);
ctx.lineTo(300, 200);
ctx.stroke();

```