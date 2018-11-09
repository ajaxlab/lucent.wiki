# Mathematics

## PI

> The ratio of the circumference of a circle to its diameter. <br>For d = 1, it's circumference is PI.

```
Circumference = PI * Diameter
```

* 180 deg = Math.PI radian
* 180 * radian = Math.PI * deg
* radian = deg * (Math.PI / 180)
* deg = radian * (180 / Math.PI)

## Trigonometry

* cos(rad) = adjacent / hypotenuse
* sin(rad) = opposite / hypotenuse
* tan(rad) = opposite / adjacent

## X, Y Coordinates on the Circumference

* x = r * cos(rad)
* y = r * sin(rad)

## Magnitude of Vector : The Pythagorean theorem

> The hypotenuse of any right triangle = The square root of the other two sides

```js
const hypotenuse = Math.sqrt(
    Math.pow(vect.x, 2)
    + Math.pow(vect.y, 2)
);
```

## Direction of Vector : Unit Vector

> Magnitude is always 1 unit.

```js
const vect = [x, y];
const magnitude = Math.sqrt(
    Math.pow(vect.x, 2)
    + Math.pow(vect.y, 2)
);
const unitVector = {
    x: vect.x / magnitude,
    y: vect.y / magnitude
};
```

## Add / Subtract Vectors

```js
const v1 = new Vector(1, 2);
const v2 = new Vector(3, 4);

const sum = v1.add(v2);

class Vector {
    ...
    add(vector) {
        return new Vector(
            this.x + vector.x,
            this.y + vector.y
        );
    }
}
```

> Subtraction between two Vectors yields a third
vector whose direction is coincident with the edge between the two vectors

```
// parallel
A-B =p= B-A =p= the edge vector AB.
```

## The Dot Product (The Inner Product)

```js
function dotProduct(A, B) {
    return (x1 * x2) + (y1 * y2);
}

function dotProduct(A, B) {
    return mag(A) * mag(B) * cos(rad);
};
```

### Cosine Similarity

```js
const similarity = dotProduct(A, B) / (mag(A) * mag(B));
const similarity = cos(rad);
```
> For similar vectors rad approaches 0, the product = 1. cos(0) => 1
<br> For orthogonal vectors, the product = 0. the cos(90 deg) => 0
<br> For opposite vectors rad approaches 180, the product = -1. cos(180 deg) => -1
<br> For positive product (0 < v < 1) it makes an acute angle with each other.
<br>For negative product (-1 < v < 0) it makes an obtuse angle.
